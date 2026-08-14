# Привет, я Илья 👋

> ### 🔎 Ищу позицию LLM / AI / ML Engineer — [Telegram](https://t.me/NeIlyat9) · afrom205@gmail.com

### LLM / AI Engineer · baseline, ablation, калибровка и разбор ошибок

Студент 3 курса ПМИ МАИ, Москва. Последний год строю системы вокруг LLM и NLP: многостадийные поисковые пайплайны, семантический поиск и реранжирование, дедупликацию, кластеризацию и детекцию перефраза. Бэкенд — мой инженерный фундамент: ML-решения доезжают до пользователей в виде API. Английский — B2.

## 📌 Главное за 30 секунд

| | |
|---|---|
| **Коммерческий LLM/OSINT** | 13-этапный пайплайн · 17 внешних API · 50+ параллельных проверок · 72 тестовых модуля |
| **[CityFeed](https://github.com/Ilyat9/cityfeed)** | End-to-end ML: дедупликация, HDBSCAN-кластеризация, персональное ранжирование, LLM-суммаризация · NDCG@5 **0.611** |
| **[Semantic Plagiarism Detector](https://github.com/Ilyat9/semantic-plagiarism-detector)** | Bi-encoder → cross-encoder · калибровка на PAWS и своём корпусе · fine-tuned F1 **0.856**, ROC-AUC **0.935** |
| **[mutagen-cli](https://github.com/Ilyat9/mutagen-cli)** | LLM-driven mutation testing для pytest · PyPI · diff-based анализ · проверено на пяти реальных проектах |
| **Хакатоны** | ВШЭ × Wildberries — **топ-10 соло** · Nuclear IT Hack МИФИ — **1/8 финала** · SBER HACK SPRING — **топ-6** |

---

## 💼 Опыт работы

**Разработчик · консалтинговое агентство (корпоративная разведка, due diligence)**
`март 2026 — настоящее время` · Москва

Разрабатываю внутреннюю OSINT-платформу для проверки контрагентов: домен → структурированный отчёт о компании, владельцах и связях. Продукт под NDA, поэтому ниже — классы задач.

- **LLM-пайплайн (13 этапов):** извлечение сущностей → глубокий батч-поиск → консолидация графа связей без потери фактов. Промпты версионируются и не завязаны на одну юрисдикцию; факты получают уровень уверенности.
- **Асинхронная оркестрация:** 50+ параллельных проверок (WHOIS, DNS, TLS) и 17 интеграций с внешними API с обработкой их недоступности.
- **Качество и стоимость:** проверка ссылок и фактов, фолбэк на резервную модель, лимиты глубины, сущностей и токенов для предсказуемой стоимости прогона.
- **Инженерия:** анализ связей по 29 сигналам · HTML-отчёт из 14 секций · Docker-деплой · 72 тестовых модуля, включая кросс-браузерные e2e на Playwright.

**Довёл до пользователей ещё два внутренних инструмента** *(репозитории закрытые)*: OSINT-утилиту для аналитиков со стримингом этапов и сборкой в `.exe`, а также GUI-конвертер PDF-отчётов в Excel с drag-and-drop.

---

## 🧠 ML / NLP проекты

### 📰 [CityFeed](https://github.com/Ilyat9/cityfeed) — end-to-end ML-система персональной новостной ленты

Собирает городские новости из СМИ и Telegram-пабликов, сливает пересказы в события, группирует
события в сюжеты и учится на 👍/👎 каждого пользователя. У каждого компонента —
бейзлайн, воспроизводимый отчёт (`cityfeed eval`) и разбор ошибок.

| Компонент | Решение | Результат |
|---|---|---|
| Дедупликация | blocking + обучаемый парный скорер на 9 признаках + complete-linkage guard | F1 **1.000** против 0.967 у TF-IDF-бейзлайна; отдельно показан потолок recall блокинга — 0.884 |
| Кластеризация | HDBSCAN по скользящему окну 3 дня, сюжеты живут дольше суток | ARI 0.373 — вровень с KMeans, которому подсказали истинное `k` |
| Ранжирование | бэкофф global → personal, признаки фиксируются в момент показа | NDCG@5 **0.611** против 0.521 у эвристики и 0.390 у случайного порядка |
| Суммаризация | локальная LLM (Ollama) + программная верификация evidence | провал проверки → ретрай → деградация до экстрактива, который не галлюцинирует по построению |

Метрики сняты на синтетическом корпусе с известной ground truth: сначала проверяется контур измерений, затем тот же код считает метрики на реальных данных. Выигрыш персонализации над global (+0.008) лежит **внутри доверительного интервала**; like rate на exploration-слотах втрое ниже обычного.

![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![sentence-transformers](https://img.shields.io/badge/sentence--transformers-FF6F00?style=flat-square&logo=huggingface&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### 🔍 [Semantic Plagiarism Detector](https://github.com/Ilyat9/semantic-plagiarism-detector) — детекция заимствований и перефраза

Веб-сервис: документ (`.docx` / `.pdf` / `.txt`) → поиск источников в интернете →
вердикт по каждому фрагменту (verbatim / paraphrase / original) → PDF-отчёт.

Двухстадийное сравнение: би-энкодер отсекает нерелевантное, кросс-энкодер
перепроверяет топ-k. Пороги не подобраны на глаз — откалиброваны на PAWS dev и
собственном размеченном корпусе (125 пар, включая hard negatives), значения лежат
в репозитории.

**Ablation, PAWS test (n=2000):**

| Подход | F1 | ROC-AUC | STS-B Spearman |
|---|---|---|---|
| TF-IDF + cosine (baseline) | 0.645 | 0.708 | 0.709 |
| Bi-encoder MiniLM | 0.608 | 0.650 | 0.867 |
| Bi → Cross-encoder stsb-roberta (zero-shot, дефолт пайплайна) | 0.619 | 0.613 | **0.919** |
| Bi → Cross-encoder **fine-tuned** (PAWS train, 2 эпохи) | **0.856** | **0.935** | 0.883 |

Fine-tuning даёт +24pp F1 — и ломает калибровку градуированного сходства
(STS-B Pearson 0.920 → 0.724). Продуктовый вердикт строится на пороге по
абсолютному значению скора, а не на ранжировании, поэтому в пайплайне по умолчанию
осталась zero-shot модель: **лучший результат в таблице и правильный выбор для
задачи здесь не совпадают.**

Семь кейсов failure analysis разобраны письменно: почему оптимальный на PAWS порог
систематически хуже на естественных текстах, почему retrieval-кросс-энкодер плохой
скорер сходства, как sigmoid поверх уже нормализованного выхода модели уничтожил
разделение классов.

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![sentence-transformers](https://img.shields.io/badge/sentence--transformers-FF6F00?style=flat-square&logo=huggingface&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### 🧬 [mutagen-cli](https://github.com/Ilyat9/mutagen-cli) — LLM-driven mutation testing для pytest

CLI (`pip install mutagen-cli`) подсаживает в изменённый код правдоподобные баги — off-by-one, забытую инвалидацию кэша, перепутанные аргументы — и перезапускает тесты. Выживший мутант репортится как конкретный сценарий отказа. В отличие от классического mutation testing с фиксированным набором операторов, LLM читает функцию и её тесты и целится в слепые пятна. Инструмент работает diff-based, не меняет исходники и запускает только релевантные тесты.

Проверено не на фикстурах, а на пяти реальных проектах с уже зелёными тестами —
три собственных и два независимых чужих:

| Проект | Скоуп | Mutation score |
|---|---|---:|
| semantic-plagiarism-detector | `core/` (33 функции) | **21%** (5/24 killed) |
| cityfeed | `rank/` / `dedup/` | **20%** / **24%** |
| CogniWeb_Agent | `agent/`, `infrastructure/`, `utils/` | 12% / 5% / 4% |
| parse (чужой репозиторий, 1.8k★) | `parse/__init__.py` | **68%** (17/25) |
| parsy (чужой репозиторий, 451★) | `src/parsy/__init__.py` | **75%** (18/24) |

Sub-25% на всех собственных проектах, прошедших ревью и зелёный CI, — и
заметно выше на зрелых чужих библиотеках с годами контрибьюторов, что
ожидаемо и служит sanity-check для самого инструмента. На встроенном
бенчмарке с заранее задокументированными слепыми пятнами (`python
scripts/benchmark.py`, офлайн и детерминированно) мутации поймали 18 из 22
известных пятен плюс 7 незадокументированных, при доле непригодных
(non-viable) мутантов около 5%. Поддерживает OpenRouter и прямой Anthropic
API как провайдеры, стоимость и число неприменимых мутантов — часть отчёта
о каждом прогоне.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![PyPI](https://img.shields.io/badge/PyPI-3775A9?style=flat-square&logo=pypi&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## 🏆 Хакатоны

**«Ритмы продаж» — ВШЭ × Wildberries, Data-интенсив «ML в маркетплейсе»** · январь 2026 · **Топ-10 · участие в одиночку**
Анализ и прогнозирование динамики продаж: обработка больших массивов данных,
выявление закономерностей в поведении покупателей.

**[Nuclear IT Hack 2026 — НИЯУ МИФИ](https://github.com/K4rens/geobustards-messenger)** · март 2026 · **1/8 финала**
Децентрализованный mesh-мессенджер, работающий **полностью без интернета**: узлы
сами строят сеть и передают сообщения, файлы и голосовые звонки напрямую через TCP/UDP.
С нуля за 30 часов, команда из трёх. Моя зона — **весь сетевой слой**: mesh-сеть
на asyncio, flooding-маршрутизация с дедупликацией, передача файлов и голоса,
шифрование хранилища Fernet.

**[SBER HACK SPRING 2026](https://github.com/Egor-Pomidor-pdf/SBER_HACK_SPRING_2026)** · март 2026 · **топ-6**
Фича «Что поесть» для приложения «Худеем на здоровье»: GigaChat генерирует рацион
под остаток КБЖУ пользователя с учётом уже съеденного, система находит ингредиенты
в ближайших магазинах Купера и собирает корзину с редиректом на оплату. Моя зона —
**вся LLM-часть**: GigaChatService, GigaChatClient, PromptBuilder (строгая обработка
аллергий, consumed-meals tracking, валидация JSON с retry, сырой ответ модели
сохраняется до парсинга).

**[RosEltorg](https://github.com/Ilyat9/RosEltorg) — семантический подбор госзакупок** · апрель 2026
Бэкенд сервиса, сопоставляющего товарную номенклатуру компании с лотами закупок.
Всё считается локально, без внешних LLM API. Двухстадийный поиск: **pgvector**
отбирает топ-20 кандидатов по ANN-индексу (ivfflat, `vector(312)`), **rubert-tiny2**
пересчитывает косинусную близость и оставляет топ-3 с объяснением `reason`.
Плюс пред-фильтр по ОКПД2 с откатом на поиск без фильтра, когда кандидатов мало;
батчевая векторизация всего корпуса лотов на старте; матчинг вынесен
в `run_in_executor`, чтобы не блокировать event loop.

---

## 🧱 Инженерная база

До ML я год закрывал бэкенд — и это ровно та часть, без которой ML не доезжает
до пользователя.

| Проект | Что это |
|---|---|
| 🏰 [Fortress API](https://github.com/Ilyat9/Fortress-api) | FastAPI-сервис с полной наблюдаемостью: слои API → Service → Repository, PostgreSQL + Redis, OpenTelemetry + Jaeger, Prometheus + Grafana, structlog, mypy strict в CI. Весь стек — `docker compose up` |
| 🤖 [CogniWeb Agent](https://github.com/Ilyat9/CogniWeb_Agent) | Автономный веб-агент на ReAct: 11 инструментов, детекция зацикливаний, снимки состояния при сбоях, работа в рамках 16k контекста free-tier модели. Отдельный SELF_REVIEW — где и почему приняты компромиссы |
| 🛡 [FakeDetect](https://github.com/Ilyat9/FakeDetect) | Детектор контрафакта на маркетплейсах через vision-модели: парсинг WB / Ozon / Яндекс Маркет, батч-обработка, агрегация вердиктов нескольких моделей |
| ⚡ [AI Summary](https://github.com/Ilyat9/ai-summary) | Суммаризация YouTube-видео и веб-страниц через Gemini: Celery + Redis, запрос отдаёт `task_id` мгновенно, тяжёлое уходит в фон; фронт на React + Vite |
| 🌳 [SkilLet](https://github.com/Ilyat9/SkilLet) | Фуллстек-платформа обучения по skill-деревьям: Next.js 15 / React 19 / TypeScript strict, Prisma + PostgreSQL, NextAuth (GitHub OAuth), ReactFlow, Feature-Sliced Design |
| 🕸 [Web Data Extraction](https://github.com/Ilyat9/web-data-extraction-service) | Асинхронный ETL-сервис на asyncio + Playwright: валидация данных перед загрузкой, отчёты Allure, изоляция среды в Docker |
| 🎬 [MovieScore Aggregator](https://github.com/Ilyat9/moviescore-aggregator) | Telegram-бот на aiogram 3: сводит IMDb и Кинопоиск во взвешенный балл и подсвечивает «спорный контент», когда оценки расходятся больше чем на 1.5 |

---

## 🛠 Стек

**ML / NLP**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![sentence-transformers](https://img.shields.io/badge/sentence--transformers-FF6F00?style=flat-square&logo=huggingface&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

`калибровка порогов` `ablation` `bootstrap-CI` `failure analysis` `HDBSCAN`

**LLM**

![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)

`prompt engineering` `многостадийные агентные пайплайны` `ReAct` `верификация фактов` `контроль стоимости прогона`

**Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-6BA81E?style=flat-square)

**Infra**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![ruff](https://img.shields.io/badge/ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=astral&logoColor=white)

**Ещё**

![C++](https://img.shields.io/badge/C++_14/17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

---

## ✅ Как я работаю

- **Число важнее демо.** У каждого ML-компонента есть бейзлайн, ablation и
  доверительный интервал. Если выигрыш лежит внутри шума — я так и пишу, а не
  выношу его в заголовок.
- **Ошибки разбираю письменно.** В ML-проектах есть failure analysis: кейс,
  причина, что сделано, что осталось. Это быстрее возвращает к работе, чем память.
- **Docker-first.** Основные проекты поднимаются одной командой — без «у меня локально
  работало».

---

[![Stats](https://github-readme-stats-one-bice.vercel.app/api?username=Ilyat9&show_icons=true&theme=radical)](https://github.com/Ilyat9)
[![Langs](https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=Ilyat9&layout=compact&theme=radical)](https://github.com/Ilyat9)

## 📫 Контакты

**Telegram:** [@NeIlyat9](https://t.me/NeIlyat9) · **Email:** afrom205@gmail.com

> *Если у вас есть задача — напишите. Разберёмся.*
