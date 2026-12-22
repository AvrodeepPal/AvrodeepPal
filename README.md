<h1 align="center">Avrodeep Pal</h1>

<div align="center">

![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&duration=3500&pause=1000&color=00D9FF&center=true&vCenter=true&width=720&lines=SDE+%40+GenAIus+%C2%B7+LLM+infrastructure;I+build+ML+systems+that+survive+contact+with+reality;GPT-2+from+raw+tensors%2C+because+I+had+to+be+sure;Researching+reasoning+models+on+the+side)

[![Portfolio](https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=vercel&logoColor=white)](https://avrodeeppal-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/avrodeeppal)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:avrodeep.pal17@gmail.com)

![Profile Views](https://komarev.com/ghpvc/?username=AvrodeepPal&label=Profile%20views&color=00d9ff&style=flat-square)
![Followers](https://img.shields.io/github/followers/AvrodeepPal?label=Followers&style=flat-square&color=00d9ff&labelColor=black)

</div>

---

## 👋 Hey there

I'm a **Software Engineer at GenAIus Technology** and an **MCA graduate of Jadavpur University**. I got into machine learning for an unglamorous reason: I wanted to know *why* the model said yes. That question pulled me through credit-risk scorecards and adversarial fraud systems, and eventually into building GPT-2 from raw tensors just to prove to myself I understood attention.

Most of my work lives where **ML has consequences**: loan decisions, fraud flags, language that doesn't translate cleanly, and now LLMs that real organisations depend on. Those problems punish you for shipping a notebook and calling it a system, which is exactly why I like them.

I also think good engineering is mostly restraint. My RAG backend has no agents in it. Not because agents are bad, but because I couldn't yet justify one.

<table>
<tr>
<td>🎓 <b>MCA</b>, Jadavpur University: First Class, 8.90/10</td>
<td>🥇 <b>Rank 1</b>, WBSU (BSc CS): 9.91/10</td>
</tr>
<tr>
<td>🥈 <b>Rank 2</b>, WB-JECA 2024 (state MCA entrance)</td>
<td>⭐ <b>5★</b> Problem Solver, HackerRank</td>
</tr>
</table>

---

## 🧭 Right Now

| | |
|:--|:--|
| 🛠️ **At work** | Building LLM infrastructure at **GenAIus**, a B2B AI platform: RAG pipelines, agent workflows and model serving. Migrating our serving stack to **vLLM** gave **~17× throughput** on staging. Most of my days are the unglamorous layer underneath: making models fast to serve, deploys safe, and agents able to *act* inside a product without breaking it. |
| 🔬 **Researching** | Reasoning models and test-time compute: when a small model that *thinks* beats a bigger one that doesn't, and why. Working up from RL foundations (Sutton & Barto → policy gradients → TRPO/PPO/GRPO), with a side thread in quantum ML theory. |
| 🛡️ **Reading** | LLM security (prompt injection is still unsolved, and we ship anyway) and MCP for tool-augmented apps that don't turn into prompt spaghetti. |
| 🧱 **Tinkering** | A self-hosted home server on an old laptop over a WireGuard/Tailscale mesh, mostly to learn what *"it works on my machine"* really costs. |

---

## 📊 A Few Numbers

<div align="center">

| ~17× | 590K+ | 51K+ |
|:---:|:---:|:---:|
| LLM serving throughput after the vLLM migration | transactions modelled for fraud | loan applications risk-scored |

| 23,544 | 54 | 3× |
|:---:|:---:|:---:|
| idioms embedded across 3 languages | architecture notes written while building GPT-2 | faster placement outreach, in real use |

</div>

---

## ⭐ Featured Work

<div align="center">

<a href="https://github.com/AvrodeepPal/AStarBot"><img src="https://github-readme-stats.vercel.app/api/pin/?username=AvrodeepPal&repo=AStarBot&theme=tokyonight&hide_border=true" alt="AStarBot" /></a>
<a href="https://github.com/AvrodeepPal/Fraud_Detection_Analysis"><img src="https://github-readme-stats.vercel.app/api/pin/?username=AvrodeepPal&repo=Fraud_Detection_Analysis&theme=tokyonight&hide_border=true" alt="Fraud Detection" /></a>
<a href="https://github.com/AvrodeepPal/Credit_Risk_Analysis"><img src="https://github-readme-stats.vercel.app/api/pin/?username=AvrodeepPal&repo=Credit_Risk_Analysis&theme=tokyonight&hide_border=true" alt="Credit Risk" /></a>
<a href="https://github.com/AvrodeepPal/Cross-Lingual-Bengali-Idiom-Matching-Using-Multilingual-Sentence-Embeddings-Without-Translation"><img src="https://github-readme-stats.vercel.app/api/pin/?username=AvrodeepPal&repo=Cross-Lingual-Bengali-Idiom-Matching-Using-Multilingual-Sentence-Embeddings-Without-Translation&theme=tokyonight&hide_border=true" alt="Bengali Idiom Matching" /></a>

</div>

### 🤖 [AStarBot](https://github.com/AvrodeepPal/AStarBot) · *a grounded, stateless RAG assistant*
The assistant inside [my portfolio](https://github.com/AvrodeepPal/portfolio). Every factual answer comes from retrieval, or it doesn't get said.

- **Stateless by design.** No Redis, no database, no server sessions. The client carries a short message window plus a rolling summary the server rewrites when the window fills, so it scales horizontally and the entire memory state is readable as a string.
- **Degrades instead of dying.** A small primary model, a larger fallback and a fixed "technical snag" message as the last tier. A rate limit lowers quality; it never shows a stack trace.
- **Guarded both ways.** Input is screened by a regex and then a prompt-guard model; output is sanitised so prompt markers and reasoning tags can't leak, even mid-stream.
- **Retrieval.** One vector per knowledge entry (no chunking), BGE embeddings, Pinecone over-fetch, then a re-rank on cosine similarity plus editorial priority.

`Python` · `FastAPI` · `Pinecone` · `Groq` · `BGE` · `Docker` · `Render`

### 🕵️ [Fraud Detection](https://github.com/AvrodeepPal/Fraud_Detection_Analysis) · *IEEE-CIS, 590K transactions*
Fraud is rare, adversarial and time-dependent, which makes accuracy actively misleading at a 3.5% base rate. So I built it like a risk system, not a Kaggle entry:

- **Chronological splits** to kill temporal leakage; chunked ingestion for 600 MB+ files.
- **Pseudo-identities and velocity features** to catch bursty, automated behaviour.
- **SHAP** for per-transaction auditability, and a **cost-sensitive threshold** (0.62, not the default 0.5) because a missed fraud costs far more than a false alarm.
- **PSI drift monitoring**, so the model says when it has gone stale.

A weighted LightGBM/XGBoost/CatBoost ensemble lifted **PR-AUC to ~0.54** (ROC-AUC ~0.85).

`Python` · `LightGBM` · `XGBoost` · `CatBoost` · `SHAP`

### 🏦 [Credit Risk](https://github.com/AvrodeepPal/Credit_Risk_Analysis) · *51K loan applications, 87 features*
Four-tier risk classification (P1–P4) on a badly imbalanced target, where P2 alone is two-thirds of the data and the rare classes are the ones you most need right.

ANOVA F-tests cut the features by 55% with no loss in signal. I trained eight algorithms, then spent longer on the imbalance strategy than on the models, and it showed: **class-weighted XGBoost beat every ensemble on balanced accuracy (76.2%)**, while stacking only edged ahead on macro-F1. How you handle imbalance changed the answer more than which model you picked.

`Python` · `scikit-learn` · `XGBoost` · `CatBoost` · `imbalanced-learn`

### 🌐 [Cross-Lingual Bengali Idiom Matching](https://github.com/AvrodeepPal/Cross-Lingual-Bengali-Idiom-Matching-Using-Multilingual-Sentence-Embeddings-Without-Translation) · *MCA thesis*
"আকাশ কুসুম" literally means *sky flower*. It means an impossible dream. Can a multilingual embedder work that out across Bengali, English and Hindi with **no translation step**?

I built a 23K+ idiom triplet dataset and benchmarked mSBERT, LaBSE, BanglaBERT and XLM-R on similarity, retrieval and clustering. XLM-R scored a near-perfect **0.993** mean cosine similarity and was completely useless: every vector had collapsed to nearly the same point (σ ≈ 0.003, negative silhouette). LaBSE, with far humbler scores, won every retrieval metric and was the only model doing real cross-lingual work.

> *Best lesson of my degree: a beautiful number is a hypothesis, not a result.*

`Sentence-Transformers` · `Transformers` · Supervised by Prof. Diganta Saha, Dept. of CSE, JU

---

## 🧩 More I've Built

| Project | What it is | Why it's interesting |
|:--|:--|:--|
| 🧠 [**LLMsPractice**](https://github.com/AvrodeepPal/LLMsPractice) | GPT-2 from first principles: char-RNNs → custom BPE → causal multi-head attention → Pre-LN blocks → pretraining → real OpenAI weights → instruction fine-tuning | 24 notebooks and 54 architecture notes, written because I kept nodding along to explanations I couldn't reproduce |
| 🎪 [**LetsConnect**](https://github.com/AvrodeepPal/LetsConnect) · [live](https://letsconnect-jumca2026.streamlit.app/) | AI placement outreach for my university's placement cell, with OTP-secured multi-coordinator workflows | Used for real: **3× faster** outreach, 90%+ coordinator satisfaction. Every email is previewed and editable, because automation people can't override is automation they won't trust |
| 🌟 [**Portfolio**](https://github.com/AvrodeepPal/portfolio) · [live](https://avrodeeppal-portfolio.vercel.app/) | Next.js 15 / React 19 site with AStarBot streaming built in | Lazy-loaded chat, no-flash theming, AVIF/WebP images, one SVG sprite for every icon |
| 🧩 [**ReasoningPractice**](https://github.com/AvrodeepPal/ReasoningPractice) | My reading map for reasoning models: RL foundations, test-time compute and the DeepSeek family | Includes handwritten notes on serving DeepSeek's MoE/MLA models on vLLM |

<details>
<summary><b>📦 Smaller projects and practice repos</b></summary>
<br>

| Project | Summary |
|:--|:--|
| [ARMS_backend](https://github.com/AvrodeepPal/ARMS_backend) | Airline reservation REST API: Spring Boot, JPA, Spring Security with JWT, layered controller/service/repository design |
| [Time_Series_Analysis_LSTM](https://github.com/AvrodeepPal/Time_Series_Analysis_LSTM) | ReLU vs GELU in an otherwise identical LSTM. Finding: feature engineering mattered more than the activation |
| [Time_Series_Analysis_SARIMA](https://github.com/AvrodeepPal/Time_Series_Analysis_SARIMA) | SARIMA sales forecasts per SKU and warehouse, scored by MAPE |
| [feedback_AmazonMLChallenge2025](https://github.com/AvrodeepPal/feedback_AmazonMLChallenge2025) | EDA for Amazon ML Challenge 2025: price prediction from catalogue text and images, 75K products, scored on SMAPE |
| [PythonPractice](https://github.com/AvrodeepPal/PythonPractice) | Notes on core Python, Pandas/NumPy, CUDA, MCP, and my OWASP Top 10 for LLMs deep dive |
| [Star_Emporium](https://github.com/AvrodeepPal/Star_Emporium) | Team e-book store in Java Swing and MySQL (JDBC) |

</details>

---

## 🧰 What I Work With

**Languages** ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/-Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![Bash](https://img.shields.io/badge/-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**LLMs & ML** ![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![HuggingFace](https://img.shields.io/badge/-HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![vLLM](https://img.shields.io/badge/-vLLM-30A2FF?style=flat-square) ![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Pinecone](https://img.shields.io/badge/-Pinecone-000000?style=flat-square&logo=pinecone&logoColor=white) ![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white) ![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)

**Backend & Infra** ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Nginx](https://img.shields.io/badge/-Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

**Frontend** ![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=next.js&logoColor=white) ![Tailwind](https://img.shields.io/badge/-Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

---

## 📈 GitHub, At a Glance

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=AvrodeepPal&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" alt="GitHub stats" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=AvrodeepPal&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top languages" height="165" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=AvrodeepPal&theme=tokyonight&hide_border=true" alt="GitHub streak" />

</div>

---

## ✍️ I Write Things Down

If I can't explain a thing in writing, I don't understand it yet.

- **54 architecture notes** alongside the GPT-2 build, from BPE merge rules to why Pre-LayerNorm stabilises deep stacks
- **A technical guide to the OWASP Top 10 for LLM Applications**: attack mechanics, threat models and mitigations for prompt injection, insecure output handling and supply-chain risk
- **Infrastructure write-ups** on my self-hosted setup: WireGuard tunnels, NAT traversal, remote access without port forwarding
- **Thesis documentation**: reproducible pipelines, a resumable orchestrator, and an evaluation framework someone else could rerun

Reviewers shouldn't have to reverse-engineer intent from code.

---

## 💭 Opinions I'll Defend

> **The metric is the design decision.** Choosing PR-AUC over accuracy on imbalanced fraud data isn't a detail; it's the whole framing of the problem.

> **A holdout set is not a deployment.** Without drift monitoring and explainability you have a model, not a system.

> **Complexity should be earned.** I'll reach for an agent framework the day a deterministic pipeline genuinely stops working, and not one commit sooner.

> **Suspicious results are the interesting ones.** XLM-R's 0.993 taught me more than any experiment that worked.

---

## ☕ Off the Clock

Strong black tea, no sugar, usually the third cup by 1 AM. Anime OSTs on loop; I've debugged entire subsystems to the *Edgerunners* soundtrack. Weekend reading splits evenly between research papers and travel blogs, which I maintain is a balanced diet.

Long-term ambitions, in honest order: a German Shepherd, an ergonomic chair, and AI that makes someone's day genuinely easier.

---

<div align="center">

**Happy to talk about LLM serving, RAG, reasoning models, fraud modelling, low-resource NLP, or tea.**

[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/AvrodeepPal)
[![HackerRank](https://img.shields.io/badge/HackerRank-2EC866?style=flat-square&logo=hackerrank&logoColor=white)](https://www.hackerrank.com/profile/avrodeep_pal_17)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF5722?style=flat-square&logo=vercel&logoColor=white)](https://avrodeeppal-portfolio.vercel.app/)

*Built one midnight commit at a time* 🌙

</div>
