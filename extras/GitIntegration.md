# Git Integration for GenAius Projects
## How files are stored today, what version control can realistically look like here, and how to build it

**Audience:** engineers working on `main_server/workspace`, `worker/backend/workspace`, and `frontend/src/js/ide`
**Status:** design report — nothing in here is implemented yet
**Date:** 2026-08-26

---

## 0. Executive summary

The short version, before the detail:

1. **We should not run the real `git` binary on the worker filesystem.** The worker disk is a *cache*, not the source of truth. Projects are re-assigned between workers, and the disk is repopulated from S3 by a checksum sync that has no idea what a `.git` directory is. A real `.git` would be shredded by that sync or would silently double the object count of every workspace.
2. **We should build an app-native version store** — commits, trees and blobs modelled on git's data model, stored in Postgres + S3, driven by the same gateway actions the file system already uses. This gives the user everything the GUI actually needs (history, diff, restore, branches later) without inheriting git's filesystem assumptions.
3. **Roughly 60% of the data model already exists in the codebase and is unwired.** `project_file_versions`, `file_blobs`, `ProjectService.commit_file/get_file_history/checkout_version`, and the content-addressable `FileStorage` class are all written but unreachable — the gateway never routes to them. A lot of Phase 1 is *connecting* code rather than writing it.
4. **Large and binary files must be pointer-tracked, not content-tracked** (git-LFS style). The platform already draws a hard 512 KB / binary-extension line; version control must draw the same line or it will try to shove 4 GB `.safetensors` files into Postgres.
5. **A GitHub/GitLab remote is a separate, later feature.** It is possible, but it is a credential-storage and network-egress problem, not a version-control problem, and it should not block the in-app history UI.

---

## 1. How files actually work today

You cannot design version control for this system without knowing exactly where a file lives, because there are three places and they disagree with each other by design.

### 1.1 The three tiers

```
┌──────────────────────────────────────────────────────────────────────┐
│ TIER 1 — Browser localStorage           (frontend/src/js/api/…)      │
│   CacheManager keyed by users→orgs→projects→files→<uuid>             │
│   Holds: path, name, file_type, content (text only), ui state        │
│   Purpose: instant editor open, offline-ish editing, dirty tracking  │
│   Truth?  NO. It is a cache and can be stale or evicted.             │
└──────────────────────────────────────────────────────────────────────┘
                    │  gateway POST /api  {m:"workspace", a:…}
                    ▼
┌──────────────────────────────────────────────────────────────────────┐
│ TIER 2 — Postgres `project_files`       (main_server/db/schema/…)    │
│   id (UUID, generated on the FRONTEND) ↔ path, file_type, metadata   │
│   Purpose: the authoritative UUID↔path map, auth, listing            │
│   Truth?  YES for *which files exist*. It stores NO file content.    │
└──────────────────────────────────────────────────────────────────────┘
                    │  router → worker  {workspace_hash, path, content}
                    ▼
┌──────────────────────────────────────────────────────────────────────┐
│ TIER 3a — Worker disk   FILESYSTEM/<workspace_hash>/<path>           │
│   worker/backend/workspace/handler.py:327                            │
│   Purpose: what the sandbox actually mounts and runs                 │
│   Truth?  NO. Ephemeral cache, rebuilt from S3.                      │
│                                                                       │
│ TIER 3b — S3   s3://<workspace-bucket>/<workspace_hash>/<path>       │
│   worker/backend/workspace/s3_storage.py:66                          │
│   Truth?  YES for *file content*. This is the durable store.         │
└──────────────────────────────────────────────────────────────────────┘
```

**The one-line rule to remember:** Postgres owns *the list of files*, S3 owns *the bytes*, the worker disk is a working copy, and localStorage is a UI cache. Any git feature has to be built consistently with that split — a "commit" is therefore *a Postgres row plus S3 blobs*, never "a thing on the worker's disk".

### 1.2 The workspace hash

`main_server/workspace/authorization.py:64`

```python
data = f"{owner_id}:{org_id}:{project_id}:{secret}"
return hashlib.sha256(data.encode()).hexdigest()[:16]
```

Notice it uses **`project.owner_id`**, not the calling user's id. That is deliberate — a shared or public project must resolve to the same prefix for every collaborator. It is computed on the fly and never stored.

**Why this matters for git:** every collaborator on a project already shares one filesystem prefix. There is no per-user working copy. So a "branch" cannot mean "a different checkout on disk" — two users on the same project are looking at literally the same bytes. Branching, if we ever add it, must be a *pointer in the database* with an explicit switch action, not a parallel directory.

### 1.3 The four file queries

`main_server/workspace/filemanagement.py` documents the whole contract. There are only four:

| Action | Name | Path taken | Notes |
|---|---|---|---|
| `sf` | Save file | worker write **first**, then DB upsert | Universal: create, update, rename, move |
| `rmf` | Remove file | worker delete, then DB delete | DB delete proceeds even if worker delete fails |
| `gf` | Get files | **DB only** | Never reaches the worker. Also warms the worker in the background |
| `gfc` | Get file content | DB lookup UUID→path, then worker read | Returns raw content as `d` |

Two properties of `sf` are important for version control:

- **Worker-first ordering.** If the write to disk fails, the DB is never touched. So the DB never claims a file exists that has no bytes. A commit operation must preserve this ordering or it can record history for content that was never persisted.
- **`sf` is also rename and move.** There is no separate rename action. The handler detects `old_path != path` and deletes the old path after writing the new one. History therefore has to reconstruct renames by looking at the stable `file_id`, not the path — which is fine, because the frontend generates the UUID and it never changes across a rename.

### 1.4 The upload path (multipart)

Anything binary or over 512 KB does **not** go through `/api`. It goes through `POST /upload` as `multipart/form-data` and is forwarded to the worker by `forward_multipart_upload_to_worker`. The `/api` gateway then sees only a placeholder.

### 1.5 The size and type rules that already exist

These are enforced in four places and they agree with each other. Version control must adopt the same numbers rather than inventing new ones.

| Rule | Value | Where |
|---|---|---|
| "Editable in the IDE" ceiling | **512 KB** | `frontend/src/js/api/ProjectManager.js:10`, `worker/backend/workspace/handler.py:584`, `worker/backend/workspace/s3_storage.py:25` |
| Binary extension denylist | ~70 extensions | `frontend/src/js/api/ProjectManager.js:12` — `.safetensors`, `.pt`, `.ckpt`, `.parquet`, `.zip`, `.mp4`, `.pdf`, … |
| Over-limit sentinel | the literal string `"_large_"` | `gfc` returns it instead of content; `sf` accepts it to mean "don't rewrite, content is already on disk" |
| Default `/api` body cap | **32 KB** | `RequestShapeGuard(max_body_kb=32)` |
| `workspace.sf` body cap | **500 MB** | per-action override in the same guard |
| `/upload` multipart cap | **500 MB** | same guard |
| Public image asset cap | 10 MB, 6 extensions | `main_server/workspace/asset_storage.py` |

The `_large_` sentinel deserves a callout because it is the single most important constraint on the whole design:

> When a file is over 512 KB **or** is not valid UTF-8, the backend never sends its bytes to the browser. It sends `"_large_"`. The frontend has literally never seen the content of that file.

That means **the browser can never compute a diff for a large or binary file**, and it means a naive "commit everything in the working tree" would be committing a lot of the string `_large_` over the real content. Both the snapshot logic and the UI have to treat these files as *tracked but opaque*.

### 1.6 What already exists for versioning (and is switched off)

This is the most useful discovery in the codebase. Four pieces of a version-control system are already written:

**a) The schema** — `main_server/db/schema/projects.py`

```python
class ProjectFileVersion(Base):          # immutable per-file version rows
    __tablename__ = "project_file_versions"
    file_id, version_number, content_hash, file_size,
    commit_message, committed_by, committed_at

class FileBlob(Base):                     # content-addressable blob store
    __tablename__ = "file_blobs"
    content_hash (PK), content (Text, nullable), storage_path,
    file_size, mime_type, file_id, created_at, ref_count
```

**b) The service layer** — `main_server/workspace/service.py` has `commit_file()`, `get_file_history()`, `checkout_version()`, with docstrings that literally say "like `git commit`" / "like `git log <file>`".

**c) The blob store** — `main_server/workspace/file_storage.py` implements SHA-256 content addressing with git's own `ab/cdef…` two-character fan-out directory layout and a 1 MB inline/external threshold.

**d) The wire actions** — `main_server/gateway/translation/commands.py:74`

```python
COMMIT_FILE       = "cf"   # Commit file (git commit)
GET_FILE_HISTORY  = "fh"   # Get file history (git log)
CHECKOUT_VERSION  = "cv"   # Checkout version (git checkout)
```

**Why none of it works right now:**

- `fh` and `cv` are **not in `ALLOWED_SHAPES`** in `gateway/security/request_shape_guard.py`. The middleware rejects any request whose `(module, action)` pair is not explicitly listed. So the frontend cannot reach them at all.
- `main_server/workspace/router.py` (the REST router that exposes `/history` and `/versions/{n}`) references a `get_db` symbol that does not exist and takes an untyped `request` parameter — it is dead code that would not even import cleanly if mounted.
- `ProjectService.commit_file()` writes blobs keyed by `(content_hash, file_id)` and **skips `project_file_versions` entirely** (its own comment says "SIMPLIFIED: … no file_versions table"), so `get_file_history()` would return an empty list even if it were reachable.
- The live path (`filemanagement.py`) never calls `ProjectService` at all.

**Reasoning about what to do with it:** keep `file_blobs`, keep `FileStorage`'s hashing and fan-out idea, and **replace** `project_file_versions`. Per-file linear version numbers are the wrong primitive — they cannot express "these five files changed together", which is the entire point of a commit. Git's model is snapshot-of-the-whole-tree, and that is what the UI needs to show. Details in §4.

### 1.7 Files the registry never sees

Three sources put bytes into the workspace without creating a `project_files` row:

1. **Sandbox output files.** `worker/sandbox/opt/sandbox/app/executors/sb_executor.py` mounts a throwaway `/output` directory `rw`, collects whatever the user's code wrote there, and returns it in the run result as `files`. Those never touch `project_files`.
2. **Read-write project mounts.** When the capability policy grants it, the sandbox mounts `/{workspace_hash}` writable and user code can create arbitrary files directly in the project. Those land on disk and get pushed to S3, but the DB does not know about them.
3. **The S3 sync manifest.** `.s3_manifest.json` is written into every `FILESYSTEM/<workspace_hash>/` by `_save_manifest()`.

**Consequence:** `gf` (which is DB-only) will not list any of these. A commit built from `gf` sees a *different* file set than a commit built from `list_objects()` on S3.

**Recommendation:** version-control the **DB registry view** (`gf`), not the raw disk. Reason: the registry is the set of files the user deliberately created and can see in the explorer. Snapshotting generated artefacts would mean every run produces a spurious "3 files changed", and would version model checkpoints and datasets that have no business in history. If we later want generated outputs tracked, the right fix is to *register* them as `project_files` on the run-completion callback, which is a separate, independently useful feature.

### 1.8 Projects move between workers

`main_server/router/worker_registry.py:63` — `ensure_project_worker_assignment()` picks the least-loaded active workspace worker, pins `projects.worker_id`, and calls `sync` to pull the whole prefix down from S3. If the pinned worker becomes unhealthy, `worker_id` is cleared and the project is re-pinned somewhere else.

`sync_to_local()` (`s3_storage.py:304`) then walks the **entire** `<workspace_hash>/` prefix, compares MD5 against a local manifest, and downloads whatever differs. It has no exclude list.

**This is the argument against real git, stated concretely:**

- A `.git` directory for a modest project is thousands of small loose objects. Every one of them becomes an S3 object under the workspace prefix, and every worker re-pin downloads all of them through a `ThreadPoolExecutor(max_workers=8)`. Sync time and S3 request cost go up by an order of magnitude for a feature the user never sees.
- The sync is *one-directional per operation* and last-writer-wins per object. Git's index (`.git/index`) and refs (`.git/HEAD`, `.git/refs/*`) are mutable single files. Two workers touching the same project during a re-pin window, or an S3 eventual-consistency hiccup, gives you a corrupt index — which git surfaces as a hard failure the user cannot recover from through our GUI.
- The sandbox mounts the project read-only by default (`sb_executor.py:109-111`). Running `git` inside the sandbox is therefore not even possible without loosening the security posture.
- `git` is not installed on the worker hosts (no `apt-get install git` anywhere in `deployment/` or `worker/`), and no Python git binding (`GitPython`, `dulwich`, `pygit2`) is in either `requirements.txt`. The only hit for "gitpython" is in the *user-facing package allowlist* — i.e. something a user's sandboxed code may import, not something we run.

---

## 2. What "git" should mean in this product

Three models are on the table. They are not mutually exclusive; they are phases.

### Model A — Real git on the worker filesystem

Install `git`, run `git init` in `FILESYSTEM/<workspace_hash>/`, shell out for `add`/`commit`/`log`/`diff`, parse the output.

**Pros:** familiar semantics for free; real merge; a real remote is trivial afterwards.
**Cons:** all of §1.8. Plus: `git status` on a workspace containing a 4 GB checkpoint is slow; shelling out to git means parsing porcelain output as an API; and index corruption during worker re-pin is a data-loss class of bug with no GUI recovery path.

**Verdict: no.** Not because git is bad, but because our filesystem is a cache and git assumes it is not.

### Model B — App-native version store (recommended)

Borrow git's *data model* — immutable content-addressed blobs, a tree snapshot per commit, a parent pointer — and store it in Postgres + S3 alongside everything else. Expose it through new gateway actions. Render it with Monaco's built-in diff editor.

**Pros:**
- Survives worker re-pins and worker loss, because it lives in the durable tier.
- Handles the 512 KB / binary problem cleanly: a tree entry can be a *pointer* (hash + size + S3 key) rather than content.
- Reuses `file_blobs`, `FileStorage`, the existing HMAC hashing in `hash_utils.py`, and the existing auth enrichment.
- History is queryable SQL, so "which commits touched this file" is an index scan, not a `git log --follow` subprocess.
- Access control is already solved — commits inherit `project_id`, and the gateway's project-access enrichment applies unchanged.

**Cons:**
- We implement it ourselves, including the parts that are boring (garbage collection, retention).
- No three-way merge. Realistically: **we do not want three-way merge in v1 anyway.** There is one shared working copy per project; two people are not editing divergent branches; the conflict story is "someone else saved this file after you opened it", which is a *last-write* warning, not a merge.

**Verdict: yes.** This is the design in §4–§6.

### Model C — Connect to an external GitHub/GitLab remote

"Connect repository", store an OAuth token or a deploy key, push snapshots as real commits, pull changes back.

**Pros:** users get their code where their CI and their team already are; solves backup and portability.
**Cons:** it is a *credentials and egress* project, not a version-control project — token storage and rotation (there is an `api_credentials` schema that could host it), outbound network policy from the worker, webhook ingestion for pull, and merge conflicts become real because the remote can diverge.

**Verdict: phase 3.** Model B is a prerequisite: once we have immutable snapshots, "push" is a translation step, not new semantics.

---

## 3. Feasibility matrix

| Capability | Verdict | Why |
|---|---|---|
| Commit history for a project (list of snapshots, author, message, time) | ✅ Straightforward | New tables, mirrors existing patterns |
| Per-file history ("show me this file's changes") | ✅ Straightforward | Index on `(file_id, commit_id)` |
| Side-by-side diff of a text file between two commits | ✅ Straightforward | Monaco 0.44 has `createDiffEditor` built in; already loaded (`common/MonacoLoader.js`) |
| "Uncommitted changes" list in the sidebar | ✅ Straightforward | Compare each file's current hash against the HEAD commit's tree — hashing already exists in `hash_utils.py` |
| Restore a single file to an older version | ✅ Straightforward | Read the blob, call `sf` — nothing new on the write path |
| Restore the whole project to an older commit | ✅ Possible, needs care | Multi-file `sf` + `rmf` batch; must be all-or-nothing at the DB level and reconcile the worker after |
| Diff of a **workflow** (`.fork`) file | ⚠️ Possible, needs custom work | It is JSON with unstable key order. `hash_utils.normalize_workflow_content_for_hashing()` already canonicalises it for hashing — reuse that for a semantic node/edge/variable diff. A raw text diff would be unreadable |
| Version tracking of files > 512 KB or binary | ⚠️ Pointer-only | We can record hash + size + S3 key and show "changed / added / removed". We cannot show a content diff, and restore means "re-copy that S3 object" |
| Version tracking of ML weights, datasets, media | ⚠️ Pointer-only, and opt-in | Same as above. Default to **excluded** — see §5.3 |
| Branches | ⚠️ Possible later, awkward | Only one shared working copy per project exists (§1.2). A branch is a DB pointer plus an explicit, destructive-feeling "switch" that rewrites the working copy. Worth doing only if users ask |
| Three-way merge / conflict resolution | ❌ Not in scope | Requires divergent working copies, which the architecture does not have |
| Real `git` semantics on disk (`.git` dir, `git` CLI in terminal) | ❌ Do not do | §1.8 |
| Committing sandbox-generated output files | ❌ Not without a prior feature | They are not in `project_files` (§1.7). Register them first, then they come along for free |
| Push/pull to GitHub | 🔜 Phase 3 | Credential storage + egress policy, not version control |
| `git blame` | 🔜 Later | Derivable from per-file history, but needs line-level attribution — real work |

---

## 4. Data model

Three new tables. Keep `file_blobs`; drop `project_file_versions` in favour of a commit-tree model.

### 4.1 Why a tree, not per-file version numbers

`project_file_versions` gives each file its own counter. If a user changes `main.py` and `utils.py` in one save, you get `main.py v7` and `utils.py v3` and **no record that they belong together**. Restoring "the state of the project before I broke it" is then a guessing game across timestamps.

Git's answer — and ours — is that a commit points at a *complete* snapshot of the file set. Restoring means "make the working copy equal to that snapshot", which is unambiguous. The storage cost is near-zero because unchanged files reuse the same blob hash; a tree row is a few hundred bytes.

### 4.2 Schema

Add to `main_server/db/schema/projects.py`:

```python
class ProjectCommit(Base):
    """One immutable snapshot of a project's tracked file set."""
    __tablename__ = "project_commits"

    id             = Column(String, primary_key=True, default=lambda: str(uuid4()))
    project_id     = Column(String, ForeignKey("projects.id", ondelete="CASCADE"),
                            nullable=False, index=True)
    parent_id      = Column(String, ForeignKey("project_commits.id"), nullable=True)
    branch         = Column(String, nullable=False, default="main")

    message        = Column(Text, nullable=False)
    author_id      = Column(String, nullable=False)      # users.id
    author_name    = Column(String, nullable=True)       # denormalised for display
    created_at     = Column(DateTime, default=datetime.utcnow, index=True)

    # Cheap summary so the history list renders without joining the tree.
    files_added    = Column(Integer, nullable=False, default=0)
    files_modified = Column(Integer, nullable=False, default=0)
    files_removed  = Column(Integer, nullable=False, default=0)

    # Marks snapshots the system took on its own (see §5.3 auto-commits).
    kind           = Column(String, nullable=False, default="manual")  # manual | auto | restore

    __table_args__ = (
        Index("idx_project_commits_project_created", "project_id", "created_at"),
        Index("idx_project_commits_branch", "project_id", "branch"),
    )


class ProjectCommitEntry(Base):
    """One file as it existed inside one commit. The 'tree'."""
    __tablename__ = "project_commit_entries"

    id           = Column(String, primary_key=True, default=lambda: str(uuid4()))
    commit_id    = Column(String, ForeignKey("project_commits.id", ondelete="CASCADE"),
                          nullable=False, index=True)
    file_id      = Column(String, nullable=False, index=True)   # the stable frontend UUID
    path         = Column(String, nullable=False)               # path AT THIS COMMIT
    file_type    = Column(String, nullable=False)

    content_hash = Column(String, nullable=True, index=True)    # → file_blobs.content_hash
    file_size    = Column(BigInteger, nullable=False, default=0)

    # 'inline'  → bytes live in file_blobs.content or file_blobs.storage_path
    # 'pointer' → too big / binary; only the S3 key + hash are recorded
    # 'absent'  → file did not exist at this commit (used to express deletion)
    storage_mode = Column(String, nullable=False, default="inline")
    s3_key       = Column(String, nullable=True)

    __table_args__ = (
        Index("idx_commit_entries_commit_path", "commit_id", "path"),
        Index("idx_commit_entries_file", "file_id", "commit_id"),
    )


class ProjectBranch(Base):
    """Named pointer to a commit. v1 has exactly one row per project: 'main'."""
    __tablename__ = "project_branches"

    id         = Column(String, primary_key=True, default=lambda: str(uuid4()))
    project_id = Column(String, ForeignKey("projects.id", ondelete="CASCADE"),
                        nullable=False, index=True)
    name       = Column(String, nullable=False, default="main")
    head_commit_id = Column(String, ForeignKey("project_commits.id"), nullable=True)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)

    __table_args__ = (
        Index("uq_project_branch_name", "project_id", "name", unique=True),
    )
```

**Why `path` is stored on the entry and not looked up from `project_files`:** because `sf` is also rename (§1.3). If a file moved between two commits, the diff should say "renamed `a/x.py` → `b/x.py`", and it can only say that if each commit remembers the path it saw. `file_id` stays constant, so rename detection is a trivial comparison.

**Why `ProjectBranch` exists in v1 even though there is only one branch:** so that "what is HEAD?" is a single indexed row lookup instead of `ORDER BY created_at DESC LIMIT 1`, and so adding branches later is additive rather than a migration of every query.

### 4.3 Blob storage rules

Reuse `file_blobs`, with a clear threshold and a rewrite of what `ref_count` means.

| Condition | `storage_mode` | Where the bytes go |
|---|---|---|
| Text, ≤ 64 KB | `inline` | `file_blobs.content` (Postgres `Text`) |
| Text, 64 KB – 512 KB | `inline` | S3 under `_versions/<hash[:2]>/<hash[2:]>`, `file_blobs.storage_path` set |
| > 512 KB, or binary extension, or invalid UTF-8 | `pointer` | Nothing copied. Record `content_hash`, `file_size`, and the live `s3_key` |
| File deleted in this commit | `absent` | Nothing |

**Reasoning for the 64 KB inline cut-off** (lower than `FileStorage.SIZE_THRESHOLD`'s current 1 MB): the row is read on every history render. Postgres `Text` above ~64 KB gets TOASTed and detoasted on every read, and it inflates backups. 64 KB comfortably covers virtually every source file while keeping the hot table small. Above that, S3 costs one extra round trip on a cold read, which only happens when someone actually opens a diff.

**Reasoning for `pointer` mode:** the alternative is copying a 4 GB checkpoint into version storage on every commit. Even with content addressing (so an unchanged file costs nothing), the *first* commit after uploading a large model would copy it, and a model that is genuinely re-trained produces a new hash every time. Storage growth would be unbounded and invisible to the user. Pointer mode still lets the UI say "`model.safetensors` changed (2.1 GB → 2.3 GB)", which is the honest and useful answer. **The trade-off must be stated in the UI**: restoring an old commit cannot bring back a pointer-mode file's old bytes unless that exact S3 object still exists.

**`ref_count` semantics:** increment when a `ProjectCommitEntry` references a hash, decrement when an entry is deleted. Delete the blob only at `ref_count == 0`. `FileStorage.delete()` already implements the physical delete and empty-directory cleanup.

### 4.4 Migration

One Alembic revision under `main_server/db/alembic/versions/`, following the shape of `20260707_01_app_versions.py`:

```
Revision ID: 20260901_01_project_commits
Revises:     20260821_01_main_nodes_ver_json
```

`upgrade()` creates the three tables plus indexes. Leave `project_file_versions` in place but stop referencing it; drop it in a follow-up revision once nothing imports it, so a rollback is cheap.

---

## 5. Backend implementation

### 5.1 New gateway actions

Follow the existing two-letter convention in `gateway/translation/commands.py`. Add to `WorkspaceAction`:

| Action | Meaning | Reaches worker? | Payload |
|---|---|---|---|
| `gst` | Get status — uncommitted changes vs HEAD | No (DB + hashes only) | `{users, orgs, projects}` |
| `mkc` | Make commit | No | `{users, orgs, projects, message, file_ids[]?}` |
| `glg` | Get log — commit list, paginated | No | `{users, orgs, projects, branch?, limit?, before?}` |
| `gcd` | Get commit detail — entries + per-file change kind | No | `{users, orgs, projects, commit_id}` |
| `gvc` | Get versioned content — one file's bytes at one commit | No (blob read) | `{users, orgs, projects, commit_id, file_id}` |
| `rvf` | Restore file to a commit's version | **Yes** — writes via `sf` | `{users, orgs, projects, commit_id, file_id}` |
| `rvp` | Restore whole project to a commit | **Yes** | `{users, orgs, projects, commit_id}` |

Everything except `rvf`/`rvp` is main-server-only. That is a deliberate design goal: **history reads must never depend on a healthy worker**, so a user can browse and diff history while their worker is re-pinning.

### 5.2 Wiring, in order

**1. `gateway/translation/commands.py`** — add the enum members.

**2. `gateway/security/request_shape_guard.py`** — add an `ALLOWED_SHAPES` entry per action. **This is the step that is easy to forget and produces a confusing 400.** Every entry needs the standard `users`/`orgs`/`projects` triple:

```python
("workspace", "mkc"): {
    "users":    {"allowed": {"id": {"type": str, "optional": False}}},
    "orgs":     {"allowed": {"id": {"type": int, "optional": False}}},
    "projects": {"allowed": {"id": {"type": str, "optional": False}}},
    "message":  {"type": str, "required": True},
    "file_ids": {"type": list, "required": False},
},
```

**Size budgets.** The default `/api` cap is 32 KB (`max_body_kb=32`). All seven actions fit in that on the *request* side — none of them send file content up; `mkc` sends only a message and a list of UUIDs, because the server already has the content. Responses are not capped by the guard. `gvc` responses can be up to 512 KB, which is fine.

> **Design note — why `mkc` does not carry content.** The obvious alternative is "frontend sends the full working tree with the commit". That would need a 500 MB budget like `sf`, would duplicate megabytes over the wire on every commit, and — critically — would let the browser's *stale* localStorage cache define what gets committed. Having the server read from its own authoritative state means a commit is always a snapshot of what is really stored. The cost is that the frontend must `sf` its dirty buffers *before* committing, which is one extra step and matches how the IDE already behaves on save (`ide/index.js:709 saveFileToBackend`).

**3. `gateway/project_access_enrichment.py`** — add the mutating actions to `WRITE_PROJECT_ACCESS_ACTIONS`:

```python
(ModuleType.WORKSPACE, "mkc"),
(ModuleType.WORKSPACE, "rvf"),
(ModuleType.WORKSPACE, "rvp"),
```

Read actions (`gst`, `glg`, `gcd`, `gvc`) fall through to the default read authorization, which is correct — a read-only collaborator should be able to browse history.

**4. `main_server/workspace/handler.py`** — extend `process_api_query`:

```python
if action in {"gst", "mkc", "glg", "gcd", "gvc", "rvf", "rvp"}:
    from .versioning import handle_version_query
    return await handle_version_query(command)
```

**5. New file `main_server/workspace/versioning.py`** — the whole feature. Mirror the structure of `filemanagement.py`: one entry point, one private handler per action, the same `_enriched_project_context()` helper for `project_id` / `org_id` / `workspace_hash`.

### 5.3 The snapshot algorithm (`mkc`)

```
1. Load the file set:  SELECT * FROM project_files
                       WHERE project_id = ? AND is_deleted = false
2. Drop excluded files (see the table below)
3. Resolve HEAD:       project_branches.head_commit_id for branch='main'
                       Load its entries into { file_id → entry }
4. For each surviving file:
     a. read metadata_json['hash']  ← already maintained by sf, no re-read needed
     b. if HEAD entry exists and hash matches and path matches → carry the entry
        forward unchanged (no I/O, no blob write)
     c. else → this file changed. Decide storage_mode:
          - pointer if size > 512 KB, binary extension, or not valid UTF-8
          - inline otherwise → gfc the content, store the blob, bump ref_count
5. Any HEAD entry whose file_id is gone → record as removed (no entry in the new
   commit; the absence IS the deletion)
6. INSERT the commit + entries in ONE transaction; move branch HEAD last
```

**Why step 4a is the whole performance story.** `sf` already computes and stores an HMAC-SHA256 of every file it writes into `project_files.metadata_json['hash']` (`main_server/workspace/hash_utils.py`, applied in `filemanagement.py:_handle_save_file`). For workflows it hashes a *canonicalised* form, so cosmetic JSON reordering does not register as a change. So `mkc` on a 200-file project where 2 files changed does **two** content reads, not 200. Without this, every commit would round-trip the whole project through the worker.

> ⚠️ **Known gap to fix first.** `_handle_save_file` explicitly *skips* the hash update when content is the `_large_` sentinel (`file_metadata = None`). So large files have no hash and would look "changed" on every commit. Fix: when the worker writes a large file (multipart or `_large_` path), have it return the size and an MD5 — S3 already computes one for the manifest (`s3_storage._local_md5`) — and store that as `metadata_json['hash']` with a `hash_kind: "md5"` marker. Small, self-contained, and it should land before `mkc` does.

**Exclusion rules — what is *not* snapshotted, and why:**

| Excluded | Reason |
|---|---|
| `metadata_json.kind == "variable_backing_file"` | Already hidden from the explorer by `_is_variable_backing_file()` in `filemanagement.py`. Versioning invisible files would confuse the change count |
| Files named `_.is` | Empty folder markers, not content (`ProjectManager.createLocalFile` creates them for the `.is` extension) |
| `.s3_manifest.json` | Worker sync bookkeeping, not user data |
| Anything not in `project_files` | Sandbox outputs and rw-mount artefacts (§1.7). Excluded because they are machine-generated and would produce noise on every run |
| Files over a configurable `VERSIONING_POINTER_MAX_BYTES` (suggest 2 GB) | Above this, even recording a pointer is questionable — surface it as "too large to track" in the UI rather than pretending |

**Auto-commits.** Worth adding behind a per-project setting, `kind='auto'`, taken on a debounce (say, first save after 30 minutes of inactivity). Reasoning: the most common real complaint about in-app version control is "I never remembered to commit". Auto-commits give a safety net; the `kind` column lets the UI collapse or filter them so the manual history stays readable.

### 5.4 Restore (`rvf`, `rvp`)

Restore is **not** a special write path. It reads the blob and calls the same `_handle_save_file()` that a normal save uses:

```python
content = load_blob(entry.content_hash)          # inline only
await _handle_save_file(db, synthetic_command, workspace_hash, project_id,
                        auto_commit=False)        # the flag already exists
```

**Why reuse `sf`:** it already does worker-first ordering, S3 upload, path-change handling, hash recomputation, and `project.updated_at`. Any parallel write path would drift from it. Note `_handle_save_file` already accepts `auto_commit: bool = False` — it was written to be composable, which is exactly what a multi-file restore needs.

**Rules that make restore safe:**

1. **Restore is a forward operation.** It never rewrites history. `rvp` takes an automatic `kind='restore'` commit of the *current* state first, so "undo the restore" is one click. This is the single most important safety property — users click restore expecting a preview and get a mutation.
2. **`rvp` is transactional at the DB level, best-effort at the worker level.** All `project_files` rows update in one transaction; worker writes happen inside it and a worker failure aborts the whole thing. If the worker is unreachable, refuse the restore rather than half-applying it.
3. **Pointer-mode files are skipped and reported.** The response includes `skipped: [{file_id, path, reason}]`, and the UI must show it — "3 large files were left as they are" — rather than silently doing nothing.
4. **Files added since the target commit are deleted by `rvp`.** This is what "restore the project" means, but it must be spelled out in a confirmation dialog listing exactly what will be removed.

### 5.5 Diff

**Compute diffs in the browser, not the server.** Monaco 0.44 (already loaded from CDN in `common/MonacoLoader.js`) ships `monaco.editor.createDiffEditor`, which does the diffing itself. Sending both sides of the file and letting Monaco render is less code, zero server CPU, and gives inline/side-by-side toggling, word-level highlighting and navigation for free.

The server's job is only to answer `gvc` — "give me file X as of commit Y" — for the two sides.

**Workflow (`.fork`) files are the exception.** A raw text diff of workflow JSON is unreadable. Reuse `hash_utils.normalize_workflow_content_for_hashing()`, which already sorts nodes by id, sorts edges by endpoints, sorts ports by index, and normalises variables. Diff the *canonical* forms and render a structural summary:

```
Workflow changed
  + node  "HTTP Request"   (http_request v2)
  - node  "CSV Parser"
  ~ node  "LLM Call"       model: gpt-4 → claude-opus-5
  + edge  LLM Call:0 → Output:0
```

Note that this function deliberately nulls out values of inputs marked `editable_at_runtime`, so run-time parameter tweaks correctly do not show as workflow changes.

### 5.6 Garbage collection

A blob with `ref_count == 0` is unreachable. Reasons it happens: a commit is pruned by retention, or a project is deleted (`ON DELETE CASCADE` removes the entries).

Add a `main_server/scripts/gc_file_blobs.py` following the pattern of the existing scripts in that directory, safe to run on a cron:

```
DELETE FROM file_blobs
 WHERE ref_count <= 0 AND created_at < now() - interval '7 days';
-- then FileStorage.delete() for any storage_path rows removed
```

The 7-day grace period is there because a bug that wrongly decrements `ref_count` is recoverable within a week and unrecoverable after the bytes are gone.

**Retention policy** (suggest making it plan-dependent, since `billing` already models plans): keep all manual commits; keep auto-commits for 30 days; cap total commits per project at some N with oldest-first pruning that never prunes the initial commit. State the limit in the UI — silent history loss is worse than a visible cap.

### 5.7 Files to touch

| File | Change |
|---|---|
| `main_server/db/schema/projects.py` | + 3 model classes |
| `main_server/db/alembic/versions/20260901_01_project_commits.py` | new migration |
| `main_server/workspace/versioning.py` | **new** — all seven handlers |
| `main_server/workspace/blob_store.py` | **new** — store/load/refcount, wrapping `FileStorage` + `organizer.s3_storage` |
| `main_server/workspace/handler.py` | + route the 7 actions |
| `main_server/workspace/filemanagement.py` | fix the `_large_` hash gap (§5.3) |
| `main_server/gateway/translation/commands.py` | + enum members |
| `main_server/gateway/security/request_shape_guard.py` | + 7 `ALLOWED_SHAPES` entries |
| `main_server/gateway/project_access_enrichment.py` | + 3 write actions |
| `main_server/workspace/models.py` | re-export the new models |
| `main_server/scripts/gc_file_blobs.py` | **new** |
| `main_server/workspace/service.py`, `router.py`, `file_storage.py` | mark legacy / delete dead paths in a cleanup pass |

---

## 6. Frontend implementation

### 6.1 The activity bar entry

`LeftPanel.js:104` **already has a `case 'git':`** rendering a "Git integration coming soon..." placeholder with a `SOURCE CONTROL` header. `ActivityBar.js` does not yet render an icon for it. So step one is genuinely three lines: add an `.activity-item` with `data-view="git"` between `files` and `build`, using the standard 24×24 stroke SVG the other items use (a branch glyph — two nodes and a fork line).

Then replace the placeholder in `LeftPanel.renderActiveView()`:

```js
case 'git':
  this.sourceControlView = new SourceControlView();
  container.appendChild(this.sourceControlView);
  break;
```

and mirror the existing side-effect convention in `handleViewChange()` — selecting `git` should switch the right panel to `logs`, the same as `files` does, so the layout does not jump.

### 6.2 Component tree

```
frontend/src/js/ide/left-panel/git/
├── SourceControlView.js     extends SessionElement — the panel container
├── ChangesList.js           uncommitted changes, grouped, with per-file actions
├── CommitBox.js             message textarea + Commit button + file-count
├── HistoryList.js           commit log, lazy-paginated, auto/manual filter
├── CommitDetail.js          one commit: entries + change kind + Restore
└── git.css                  or fold into ide/main.css alongside the others
```

`SourceControlView` extends `SessionElement` (not `BasicElement`) because it must re-render on `Session.updateSession({ files: true })` — the same signal the explorer listens to, dispatched by `ide/index.js` after every save.

### 6.3 What the sidebar looks like

```
┌─ SOURCE CONTROL ────────────────── ⟳ ⋯ ┐
│ ┌────────────────────────────────────┐ │
│ │ Message (⌘Enter to commit)         │ │
│ └────────────────────────────────────┘ │
│         [  ✓ Commit 3 files  ]         │
│                                        │
│ ▼ CHANGES (3)                          │
│   M  main.py            src/     ↺ ⊕   │
│   A  helpers.py         src/     ↺ ⊕   │
│   M  pipeline.fork      workflows ↺ ⊕  │
│                                        │
│ ▸ NOT TRACKED (2)                      │
│   ⊘ model.safetensors   2.1 GB         │
│   ⊘ dataset.parquet     840 MB         │
│                                        │
│ ▼ HISTORY                              │
│   ● Fix retry logic                    │
│     you · 10 minutes ago · 2 files     │
│   ● Add CSV loader                     │
│     you · yesterday · 5 files          │
│   ○ Auto-save                          │
│     · 2 days ago · 1 file              │
└────────────────────────────────────────┘
```

Design decisions worth defending:

- **`M` / `A` / `D` letter badges** rather than colour alone — colour-only status fails for colour-blind users and does not survive the light theme (`ThemeManager` supports both).
- **A separate "NOT TRACKED" section** instead of hiding pointer-mode files. Users must be able to see that their 2 GB model is *not* protected by history. Hiding it is the kind of omission that gets discovered during a recovery attempt.
- **`↺` (restore this file) and `⊕` (open diff) per row**, no checkboxes in v1. Partial-staging (git's index) is a power feature that adds a whole state machine; "commit everything that changed" covers the actual use case. `mkc` already accepts an optional `file_ids[]`, so staging can be added later without a protocol change.
- **Auto-commits get a hollow dot (`○`)** and manual ones a filled dot (`●`), so the eye can skip the noise.

### 6.4 Computing the changes list

`gst` returns the answer, but the panel should also be able to render optimistically from local state so it does not flash on every keystroke:

```js
// A file is "dirty vs HEAD" if any of these hold:
//   - ui.explorer.needsSync is true  (edited but not yet sf'd)
//   - its metadata hash differs from the HEAD entry's content_hash
//   - it has no HEAD entry at all    → Added
//   - a HEAD entry has no matching file → Deleted
```

`needsSync` and the `isLocal` flag are already maintained — `ide/index.js:740` sets `needsSync` false after a successful save, and `ProjectManager.saveToBackend()` clears `isLocal`. Reuse them rather than adding a parallel dirty flag.

**Call `gst` on:** panel open, `Session.updateSession({files:true})`, and after any commit or restore. Do **not** poll.

### 6.5 The diff view

Open diffs as a **tab in the middle panel**, not a modal — they are read-heavy and users compare them against the live editor.

`Editors.js` currently maps one `EditorInstance` per `fileId`. Add a sibling `DiffEditorInstance` keyed by `diff:<commitId>:<fileId>`, so a diff tab cannot collide with a real file tab (the codebase already uses a prefix convention for this — `wm:<moduleId>:<relPath>` for webmaster tabs, checked by `isWebmasterTabId`).

```js
const diffEditor = monaco.editor.createDiffEditor(container, {
  readOnly: true,
  renderSideBySide: true,
  automaticLayout: true,
  theme: getAppMonacoTheme(),        // reuse the app theme helper
});
diffEditor.setModel({
  original: monaco.editor.createModel(oldContent, language),
  modified: monaco.editor.createModel(newContent, language),
});
```

Both sides come from `gvc` (or, for the modified side of an uncommitted change, straight from the open editor buffer). Mirror `EditorInstance`'s theme `MutationObserver` and its `dispose()` so switching themes and closing tabs do not leak Monaco models.

For `.fork` files, render the structural summary from §5.5 instead of a text diff, in a plain scrollable list.

### 6.6 Restore UX

Restore mutates the project. It needs friction proportional to blast radius:

- **Single file** (`rvf`) — one confirm: "Replace the current `src/main.py` with the version from *Fix retry logic*?" The current content is recoverable from the next commit anyway.
- **Whole project** (`rvp`) — a dialog that **lists** what will change, split into modified / added-back / **deleted**, plus the pointer-mode skip list, plus a plain sentence: *"A snapshot of your current files is saved first, so you can undo this."*

Reuse the existing `popup_ui.js` / `BasicElement` dialog patterns rather than `window.confirm` — the explorer currently uses `alert()` for errors, but a destructive multi-file operation deserves a real dialog with an itemised list.

### 6.7 Frontend files to touch

| File | Change |
|---|---|
| `frontend/src/js/ide/left-panel/ActivityBar.js` | + git `.activity-item` |
| `frontend/src/js/ide/left-panel/LeftPanel.js` | replace the `case 'git'` placeholder (line 104) |
| `frontend/src/js/ide/left-panel/git/*` | **new** — 5 components + styles |
| `frontend/src/js/api/VersionApi.js` | **new** — thin wrapper over `ProjectManager._gateway` for the 7 actions |
| `frontend/src/js/ide/middle-panel/DiffEditorInstance.js` | **new** |
| `frontend/src/js/ide/middle-panel/Editors.js` | + `diff:` tab kind |
| `frontend/src/js/ide/index.js` | + open-diff / restore event handlers |
| `frontend/src/js/ide/main.css` | + source-control styles |

---

## 7. Limitations — stated plainly, with the reason

Every one of these is a consequence of an existing architectural decision, not an oversight. They should be visible in the product, not buried here.

| Limitation | Why it exists | What the user sees |
|---|---|---|
| Files > 512 KB have no content history | `gfc` returns `_large_`; the bytes never reach the browser or the version store | "Tracked by name and size only" in a separate section |
| Binary files (~70 extensions) have no content history | Same denylist that already governs upload transport | Same |
| ML weights / datasets are not restorable to old bytes | Pointer mode records the current S3 key; the old object may be gone | Explicit warning in the restore dialog |
| Sandbox-generated files are not versioned | They never enter `project_files` (§1.7) | Not shown in the changes list at all |
| No merge, no conflict resolution | One shared working copy per project; no divergent branches to merge | N/A — feature absent |
| No branches in v1 | Same reason; a branch switch would rewrite the one working copy everyone sees | Only `main` in the UI |
| Two people can overwrite each other between commits | `sf` is last-writer-wins today, and version control does not change that | Optional later: warn if a file's hash changed since you opened it |
| History is capped by retention | Unbounded snapshots for every project is an unbounded storage bill | Show the cap in the history panel footer |
| `git` in the sandbox terminal will not see this history | It is not a real repo; there is no `.git` | Documented; the terminal is for running code, not source control |
| Restore needs a healthy worker | Writes go through `sf`, which is worker-first by design | Clear error, not a partial restore |

---

## 8. Phased plan

**Phase 0 — prerequisites (small, ship independently)**
- Fix the `_large_` hash gap in `filemanagement.py` so every file has a comparable hash (§5.3).
- Delete or clearly mark the dead `workspace/router.py` and the unreachable `ProjectService` version methods, so nobody builds on them by accident.

**Phase 1 — read-only history**
- Migration + the three models.
- `mkc`, `glg`, `gcd`, `gst`, `gvc` on the server.
- Activity-bar icon, `SourceControlView`, changes list, commit box, history list.
- Text diff via Monaco.
- *Deliverable:* a user can commit, see history, and diff. Nothing is destructive yet — which makes this the right thing to put in front of users first.

**Phase 2 — restore and polish**
- `rvf`, `rvp` with the safety commit and the itemised confirm dialog.
- Structural `.fork` diff.
- Auto-commits + retention + the GC script.

**Phase 3 — external remotes (separate project)**
- Credential storage (extend `api_credentials`), connect flow, push snapshots as real commits, optional pull.
- Needs its own security review for outbound egress from the worker.

---

## 9. Open decisions

1. **Auto-commit default: on or off?** On is safer for users, and costs storage that grows with every active project. Recommendation: on, with a 30-day auto-commit retention and a per-project toggle.
2. **Retention cap and whether it varies by plan.** The `billing` module can express it; someone needs to pick numbers.
3. **The inline blob threshold (64 KB suggested).** Worth measuring against the actual file-size distribution in the `staging` project set before committing to it.
4. **Does the frontend get a "commit" affordance outside the git panel?** For example a keyboard shortcut, or a prompt when closing a project with many uncommitted changes. Probably yes, but it should not be decided before Phase 1 is in real use.
5. **Should `gst` be authoritative or advisory?** Rendering purely from local state is instant but can disagree with the server after a multi-device edit. Recommendation: render locally, reconcile from `gst`, and let the server win.
