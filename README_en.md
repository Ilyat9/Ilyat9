<p align="right">
<b>🇬🇧 English</b> · <a href="README.md">🇷🇺 Русский</a>
</p>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:2C5364,100:0F2027&height=230&section=header&text=Hi,%20I'm%20Ilya&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=LLM%20/%20AI%20/%20ML%20Engineer&descAlignY=58&descSize=18" width="100%"/>

<a href="https://t.me/NeIlyat9"><img src="https://img.shields.io/badge/Telegram-@NeIlyat9-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"/></a>
<a href="mailto:afrom205@gmail.com"><img src="https://img.shields.io/badge/Email-afrom205%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://pypi.org/user/Ilyat9/"><img src="https://img.shields.io/badge/PyPI-Ilyat9-3775A9?style=for-the-badge&logo=pypi&logoColor=white"/></a>
<img src="https://img.shields.io/badge/Moscow-2C5364?style=for-the-badge&logo=googlemaps&logoColor=white"/>

</div>

<br/>

3rd-year Applied Math & CS student at MAI, Moscow. For the past year I've been building systems around LLMs and NLP: multi-stage search pipelines, semantic search and reranking, deduplication, clustering, and paraphrase detection. Backend is the engineering foundation — it's what gets ML solutions to users as APIs. English: B2.

<br/>

## 📌 The gist in 30 seconds

<table>
<tr><td><b>Commercial LLM/OSINT</b></td><td>224 commits · multi-stage LLM pipeline · ~100+ Playwright e2e tests</td></tr>
<tr><td><b><a href="https://github.com/Ilyat9/cityfeed">CityFeed</a></b></td><td>End-to-end ML: deduplication, HDBSCAN clustering, personalized ranking, LLM summarization · NDCG@5 <b>0.611</b></td></tr>
<tr><td><b><a href="https://github.com/Ilyat9/semantic-plagiarism-detector">Semantic Plagiarism Detector</a></b></td><td>Bi-encoder → cross-encoder · calibrated on PAWS and a custom corpus · F1 <b>0.856</b>, ROC-AUC <b>0.935</b></td></tr>
<tr><td><b><a href="https://github.com/Ilyat9/mutagen-cli">mutagen-cli</a></b></td><td>LLM-driven mutation testing for pytest · PyPI · diff-based analysis · validated on five real-world projects</td></tr>
<tr><td><b>Hackathons</b></td><td>HSE × Wildberries — <b>top-10 solo</b> · Nuclear IT Hack MEPhI — <b>round of 16</b> · SBER HACK SPRING — <b>top-6</b></td></tr>
</table>

<br/>

## 💼 Experience

<table>
<tr>
<td width="100%">

**Junior Developer · Consulting Agency**

Corporate intelligence, due diligence · `March 2026 — present` · Moscow

`224 commits | team of 3+ developers`

Building an internal OSINT platform for counterparty due diligence: automated collection and synthesis of information about an entity into a structured report (web app + Telegram/email bots). The product is under NDA, so below are task categories without implementation details.

- **LLM-based entity research:** developed and extended a multi-stage LLM pipeline for automated collection, extraction, and consolidation of information about search targets. Ensured resilience through a fallback chain of backup models on provider failures/rate limits, moved prompt management into a separate layer, introduced configurable cost and search-depth limits.
- **Async check orchestrator:** improved the resilience of parallel execution of dozens of independent checks and error handling for external integrations; configured containerized deployment for new modules.
- **Network reconnaissance module (built from scratch):** implemented automated collection of open network data about an entity, with concurrency control and source prioritization by availability.
- **Resource relatedness scoring module (built from scratch):** implemented a system for matching entities across a set of independent signals with an overall confidence score; found and fixed sources of false positives in production.
- **Report generation system:** reworked the report generator to a new output format and rebuilt nearly the entire visual layer — responsive layout, a unified design system, JavaScript-independent interactive elements (for compatibility with restricted embedded browsers), export to common office formats directly from the interface. ~100+ automated end-to-end tests for cross-browser support, responsiveness, and accessibility.
- **Engineering discipline:** regular refactoring of monolithic modules into independent components with explicit dependencies, fixing security issues (log leaks, false-positive detectors).

Shipped two more internal tools to end users *(repositories private)*:

- **Standalone version of the search engine** — ported the core algorithm into an isolated service with its own interface, real-time execution progress, and run history. Delivered with no extra environment setup required.
- **GUI report-to-spreadsheet converter** — a desktop app with drag-and-drop and a batch-processing mode, fully local processing with no external services. Supports customizable templates and persisted settings between runs; unit tests; builds for the major OSes.

</td>
</tr>
</table>

<br/>

## 🧠 ML / NLP Projects

<br/>

### 📰&nbsp; [CityFeed](https://github.com/Ilyat9/cityfeed)
<sub>end-to-end ML system for a personalized news feed</sub>

Collects city news from media outlets and Telegram channels, merges summaries into events, groups events into storylines, and learns from each user's 👍/👎. Every component has a baseline, a reproducible report (`cityfeed eval`), and error analysis.

| Component | Approach | Result |
|---|---|---|
| Deduplication | blocking + a trainable pairwise scorer over 9 features + complete-linkage guard | F1 **1.000** vs. 0.967 for the TF-IDF baseline; blocking's recall ceiling is 0.884 |
| Clustering | HDBSCAN over a 3-day sliding window, storylines live longer than a day | ARI 0.373 — on par with KMeans given the true `k` |
| Ranking | global → personal backoff, features frozen at impression time | NDCG@5 **0.611** vs. 0.521 for the heuristic and 0.390 for random order |
| Summarization | local LLM (Ollama) + programmatic evidence verification | verification failure → retry → graceful degradation to extractive summarization, no hallucinations |

> Metrics were measured on a synthetic corpus with known ground truth. Personalization's gain over global (+0.008) falls within the confidence interval — this is shown honestly in the report, not hidden.

<p>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white"/>
<img src="https://img.shields.io/badge/sentence--transformers-FF6F00?style=flat-square&logo=huggingface&logoColor=white"/>
<img src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square"/>
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/>
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
</p>

<br/>

### 🔍&nbsp; [Semantic Plagiarism Detector](https://github.com/Ilyat9/semantic-plagiarism-detector)
<sub>plagiarism and paraphrase detection</sub>

Web service: document (`.docx` / `.pdf` / `.txt`) → source search on the web → a verdict per fragment (verbatim / paraphrase / original) → PDF report.

Two-stage comparison: a bi-encoder filters out irrelevant candidates, a cross-encoder re-checks the top-k. Thresholds calibrated on the PAWS dev set and a custom labeled corpus (125 pairs, including hard negatives).

**Ablation, PAWS test (n=2000):**

| Approach | F1 | ROC-AUC | STS-B Spearman |
|---|---|---|---|
| TF-IDF + cosine (baseline) | 0.645 | 0.708 | 0.709 |
| Bi-encoder MiniLM | 0.608 | 0.650 | 0.867 |
| Bi → Cross-encoder stsb-roberta (zero-shot, pipeline default) | 0.619 | 0.613 | **0.919** |
| Bi → Cross-encoder **fine-tuned** (PAWS train, 2 epochs) | **0.856** | **0.935** | 0.883 |

> Fine-tuning gives +24pp F1 — and breaks the calibration of graded similarity (STS-B Pearson 0.920 → 0.724). The product verdict is built on an absolute-score threshold, so the pipeline's default stayed the zero-shot model: **the best number in the table and the right choice for the task don't coincide here.**

Seven failure-analysis cases are written up: why the PAWS-optimal threshold is systematically worse on natural text, why a retrieval cross-encoder is a poor similarity scorer, and how a sigmoid on top of a normalized output destroyed class separation.

<p>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/sentence--transformers-FF6F00?style=flat-square&logo=huggingface&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
</p>

<br/>

### 🕹️&nbsp; [Agentalyze](https://github.com/Ilyat9/agentalyze)
<sub>eval harness for browser-based LLM agents</sub>

A benchmark of 30 hand-written agentic web tasks (6 categories, each targeting a specific failure mode — wrong tool choice, hallucinated element, looping) run on local HTML fixtures and real Chromium.

- **The model doesn't decide the verdict.** Success is determined by a programmatic verifier on the final DOM (12 verifiers: page markers, field values, cookies, selectors) — not LLM-as-a-judge self-assessment.
- **Full tracing.** Every step of the ReAct loop is dumped as JSON: context, model response, tool called, DOM hash, screenshot, tokens, latency.
- **Regression gate for CI.** Detects regressions between two runs with standardized exit codes (0/1/2), ready to block a pull request.
- Compares models on identical tasks and tools, with a report on metrics, cost, and latency; supports any OpenAI-compatible provider plus local Ollama.

<p>
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white"/>
<img src="https://img.shields.io/badge/Chromium-4285F4?style=flat-square&logo=googlechrome&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
</p>

<br/>

### 🧬&nbsp; [mutagen-cli](https://github.com/Ilyat9/mutagen-cli)
<sub>LLM-driven mutation testing for pytest · <code>pip install mutagen-cli</code></sub>

The CLI plants plausible bugs into changed code — off-by-one errors, a forgotten cache invalidation, swapped arguments — and reruns the tests. A surviving mutant is reported as a concrete failure scenario. The LLM reads the function and its tests and targets blind spots instead of a fixed set of operators. Works diff-based, doesn't touch the source, and runs only the relevant tests.

Validated on five real-world projects with already-green tests — three of my own and two independent third-party ones:

| Project | Scope | Mutation score |
|---|---|---:|
| semantic-plagiarism-detector | `core/` (33 functions) | **21%** (5/24 killed) |
| cityfeed | `rank/` / `dedup/` | **20%** / **24%** |
| CogniWeb_Agent | `agent/`, `infrastructure/`, `utils/` | 12% / 5% / 4% |
| parse (third-party, 1.8k★) | `parse/__init__.py` | **68%** (17/25) |
| parsy (third-party, 451★) | `src/parsy/__init__.py` | **75%** (18/24) |

Sub-25% on my own projects with green CI — and noticeably higher on mature third-party libraries with years of contributors, which is expected and serves as a sanity check for the tool. On the built-in offline benchmark, mutations caught 18 of 22 documented blind spots plus 7 undocumented ones, with a non-viable mutant rate of around 5%. Supports OpenRouter and the direct Anthropic API as providers.

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/>
<img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white"/>
<img src="https://img.shields.io/badge/PyPI-3775A9?style=flat-square&logo=pypi&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
</p>

<br/>

### 🎨&nbsp; [SkilLet](https://github.com/Ilyat9/SkilLet)
<sub>a full-stack skill-tree learning platform with an interactive canvas</sub>

An RPG-style learning platform where progress is represented as a directed acyclic graph (DAG) of skills, not a linear course. When an AI product or agentic pipeline needs a custom, non-trivial UI — graphs, nodes, a drag-and-drop canvas — that Streamlit/Gradio can't provide, I build it myself.

- **Interactive canvas** — DAG visualization and editing on `@xyflow/react` (ReactFlow): draggable nodes, skill dependencies, progress state.
- **AI Tree Generator** — generates an 8–20 node tree from a topic via an OpenAI-compatible API; edges returned by the model are filtered by cycle detection (self-loops, duplicates, and edges that would break the DAG invariant are dropped).
- **Engineering:** Next.js 15 (App Router, Server Actions), React 19, TypeScript 5 (zero-any policy), Feature-Sliced Design, PostgreSQL + Prisma ORM, Vitest against a real database, Docker.

<p>
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/ReactFlow-FF0072?style=flat-square"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white"/>
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
</p>

<br/>

## 🏆 Hackathons

<table>
<tr>
<td width="30%"><b>"Sales Rhythms"</b><br/><sub>HSE × Wildberries · January 2026</sub></td>
<td width="15%" align="center"><b>Top-10</b><br/><sub>solo</sub></td>
<td>Time-series analysis and forecasting of sales dynamics: processing large datasets, identifying patterns in customer behavior.</td>
</tr>
<tr>
<td><b><a href="https://github.com/K4rens/geobustards-messenger">Nuclear IT Hack 2026</a></b><br/><sub>MEPhI · March 2026</sub></td>
<td align="center"><b>Round of 16</b></td>
<td>A decentralized, internet-free mesh messenger: nodes build a network and pass messages, files, and voice directly over TCP/UDP. Built from scratch in 30 hours, team of three. <b>My area — the entire network layer</b>: an asyncio-based mesh, flooding routing with deduplication, file and voice transfer, Fernet encryption.</td>
</tr>
<tr>
<td><b><a href="https://github.com/Egor-Pomidor-pdf/SBER_HACK_SPRING_2026">SBER HACK SPRING 2026</a></b><br/><sub>March 2026</sub></td>
<td align="center"><b>Top-6</b></td>
<td>The "What to eat" feature: GigaChat generates a meal plan based on the remaining calorie/macro budget, and the system finds ingredients at Kuper stores and builds a cart. <b>My area — the entire LLM part</b>: GigaChatService, PromptBuilder, allergy handling, JSON validation with retries.</td>
</tr>
<tr>
<td><b><a href="https://github.com/Ilyat9/RosEltorg">RosEltorg</a></b><br/><sub>April 2026 · team of 4</sub></td>
<td align="center"><b>Top-10</b></td>
<td>Semantic matching for public procurement: pgvector (ivfflat, ANN top-20) → rubert-tiny2 (cosine similarity, top-3). Fully local, no external LLM APIs. <b>My area — the backend matching pipeline</b> (`matcher.py`, `database.py`): two-stage search, an OKPD2 pre-filter with fallback, batched vectorization, offloading matching to `run_in_executor`.</td>
</tr>
</table>

<br/>

## 🧱 Engineering Foundations

<sub>Before ML — a year of backend. Exactly the part without which ML never reaches the user.</sub>

| | Project | What it is |
|---|---|---|
| 🏰 | [**Fortress API**](https://github.com/Ilyat9/Fortress-api) | A fully observable FastAPI service: API → Service → Repository, PostgreSQL + Redis, OpenTelemetry + Jaeger, Prometheus + Grafana, strict mypy in CI |
| 🤖 | [**CogniWeb Agent**](https://github.com/Ilyat9/CogniWeb_Agent) | An autonomous ReAct-based web agent: 11 tools, loop detection, state snapshots on failure, runs within a free-tier model's 16k context |
| 🛡 | [**FakeDetect**](https://github.com/Ilyat9/FakeDetect) | A counterfeit detector for marketplaces using vision models: parsing WB / Ozon / Yandex Market, batch processing, aggregating verdicts from multiple models, 206 tests (139 pytest + 67 Vitest) |

<br/>

## 🛠 Stack

<table>
<tr>
<td valign="top" width="50%">

**ML / NLP**

<table><tr><td>

<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white"/> <img src="https://img.shields.io/badge/sentence--transformers-FF6F00?style=flat-square&logo=huggingface&logoColor=white"/><br/>
<img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square"/> <img src="https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black"/><br/>
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white"/> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>

</td></tr></table>

<br/>

**Infra & Quality**

<table><tr><td>

<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/> <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/><br/>
<img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"/> <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/> <img src="https://img.shields.io/badge/ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black"/>

</td></tr></table>

</td>
<td valign="top" width="50%">

**Backend**

<table><tr><td>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/><br/>
<img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white"/> <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white"/> <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white"/><br/>
<img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white"/> <img src="https://img.shields.io/badge/Alembic-6BA81E?style=flat-square"/>

</td></tr></table>

<br/>

**LLM**

<table><tr><td>

<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"/> <img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white"/>

</td></tr></table>

</td>
</tr>
</table>

<br/>

## ✅ How I Work

- **Numbers over demos.** Every ML component has a baseline, an ablation, and a confidence interval. If a gain falls within the noise, I say so plainly instead of putting it in the headline.
- **I write up failures.** ML projects include failure analysis: the case, the cause, what was done, what's left.
- **Docker-first.** Core projects spin up with one command — no "works on my machine."

<br/>

<div align="center">

<img src="https://github-readme-stats-one-bice.vercel.app/api?username=Ilyat9&show_icons=true&theme=radical&hide_border=true&count_private=true" height="165"/>
<img src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=Ilyat9&layout=compact&theme=radical&hide_border=true" height="165"/>

<br/><br/>

[Telegram](https://t.me/NeIlyat9) · [afrom205@gmail.com](mailto:afrom205@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:2C5364,100:0F2027&height=100&section=footer"/>

</div>
