<p align="right">
<a href="README_en.md">🇬🇧 English</a> · <b>🇷🇺 Русский</b>
</p>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:2C5364,100:0F2027&height=230&section=header&text=Привет,%20я%20Илья&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=LLM%20/%20AI%20/%20ML%20Engineer&descAlignY=58&descSize=18" width="100%"/>

<a href="https://t.me/NeIlyat9"><img src="https://img.shields.io/badge/Telegram-@NeIlyat9-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"/></a>
<a href="mailto:afrom205@gmail.com"><img src="https://img.shields.io/badge/Email-afrom205%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://pypi.org/user/Ilyat9/"><img src="https://img.shields.io/badge/PyPI-Ilyat9-3775A9?style=for-the-badge&logo=pypi&logoColor=white"/></a>
<img src="https://img.shields.io/badge/Москва-2C5364?style=for-the-badge&logo=googlemaps&logoColor=white"/>

</div>

<br/>

Студент 3 курса ПМИ МАИ, Москва. Последний год строю системы вокруг LLM и NLP: многостадийные поисковые пайплайны, семантический поиск и реранжирование, дедупликацию, кластеризацию и детекцию перефраза. Бэкенд — инженерный фундамент: ML-решения доезжают до пользователей в виде API. Английский — B2.

<br/>

## 📌 Главное за 30 секунд

<table>
<tr><td><b>Коммерческий LLM/OSINT</b></td><td>224 коммита · многостадийный LLM-пайплайн · ~100+ e2e-тестов на Playwright</td></tr>
<tr><td><b><a href="https://github.com/Ilyat9/cityfeed">CityFeed</a></b></td><td>End-to-end ML: дедупликация, HDBSCAN-кластеризация, персональное ранжирование, LLM-суммаризация · NDCG@5 <b>0.611</b></td></tr>
<tr><td><b><a href="https://github.com/Ilyat9/semantic-plagiarism-detector">Semantic Plagiarism Detector</a></b></td><td>Bi-encoder → cross-encoder · калибровка на PAWS и своём корпусе · F1 <b>0.856</b>, ROC-AUC <b>0.935</b></td></tr>
<tr><td><b><a href="https://github.com/Ilyat9/mutagen-cli">mutagen-cli</a></b></td><td>LLM-driven mutation testing для pytest · PyPI · diff-based анализ · проверено на пяти реальных проектах</td></tr>
<tr><td><b>Хакатоны</b></td><td>ВШЭ × Wildberries — <b>топ-10 соло</b> · Nuclear IT Hack МИФИ — <b>1/8 финала</b> · SBER HACK SPRING — <b>топ-6</b></td></tr>
</table>

<br/>

## 💼 Опыт работы

<table>
<tr>
<td width="100%">

**Младший разработчик · консалтинговое агентство**

Корпоративная разведка, due diligence · `март 2026 — настоящее время` · Москва

`224 коммита | команда 3+ разработчиков`

Разрабатываю внутреннюю OSINT-платформу для проверки контрагентов: автоматизированный сбор и синтез информации об объекте в структурированный отчёт (веб-приложение + Telegram/email-боты). Продукт под NDA, поэтому ниже — классы задач без деталей реализации.

- **LLM-исследование сущностей:** развивал и расширял многостадийный LLM-конвейер для автоматизированного сбора, извлечения и консолидации информации об объектах поиска. Обеспечил устойчивость через fallback-цепочку резервных моделей при отказах/ограничениях провайдера, вынес управление промптами в отдельный слой, ввёл настраиваемые лимиты на стоимость и глубину анализа.
- **Асинхронный оркестратор проверок:** дорабатывал устойчивость параллельного выполнения десятков независимых проверок и обработку ошибок внешних интеграций; настраивал контейнеризованный деплой под новые модули.
- **Модуль сетевой разведки (с нуля):** реализовал автоматизированный сбор открытых сетевых данных об объекте с контролем параллелизма и приоритизацией источников по доступности.
- **Модуль оценки связанности ресурсов (с нуля):** реализовал систему сопоставления объектов по набору независимых признаков с итоговым скорингом уверенности; нашёл и устранил источники ложных срабатываний в проде.
- **Система формирования отчётов:** переработал генератор итогового отчёта на новый формат вывода и практически полностью пересобрал визуальный слой — адаптивная вёрстка, единая дизайн-система, интерактивные элементы без зависимости от JavaScript (для совместимости с ограниченными встроенными браузерами), экспорт в распространённые офисные форматы прямо из интерфейса. ~100+ автоматизированных end-to-end тестов на кросс-браузерность, отзывчивость и доступность.
- **Инженерная дисциплина:** регулярный рефакторинг монолитных модулей на независимые компоненты с явными зависимостями, устранение проблем безопасности (утечки в логи, ложные детекторы).

Довёл до пользователей ещё два внутренних инструмента *(репозитории закрытые)*:

- **Standalone-версия поискового движка** — портированный основной алгоритм в изолированный сервис с собственным интерфейсом, отображением хода выполнения в реальном времени и историей запусков. Доставка без установки дополнительного окружения.
- **GUI-конвертер отчётов в табличный формат** — desktop-приложение с drag-and-drop и режимом пакетной обработки, полностью локальная обработка без внешних сервисов. Поддержка настраиваемых шаблонов и сохранения состояния между запусками; юнит-тесты; сборка под основные ОС.

</td>
</tr>
</table>

<br/>

## 🧠 ML / NLP проекты

<br/>

### 📰&nbsp; [CityFeed](https://github.com/Ilyat9/cityfeed)
<sub>end-to-end ML-система персональной новостной ленты</sub>

Собирает городские новости из СМИ и Telegram-пабликов, сливает пересказы в события, группирует события в сюжеты и учится на 👍/👎 каждого пользователя. У каждого компонента — бейзлайн, воспроизводимый отчёт (`cityfeed eval`) и разбор ошибок.

| Компонент | Решение | Результат |
|---|---|---|
| Дедупликация | blocking + обучаемый парный скорер на 9 признаках + complete-linkage guard | F1 **1.000** против 0.967 у TF-IDF-бейзлайна; потолок recall блокинга — 0.884 |
| Кластеризация | HDBSCAN по скользящему окну 3 дня, сюжеты живут дольше суток | ARI 0.373 — вровень с KMeans, которому подсказали истинное `k` |
| Ранжирование | бэкофф global → personal, признаки фиксируются в момент показа | NDCG@5 **0.611** против 0.521 у эвристики и 0.390 у случайного порядка |
| Суммаризация | локальная LLM (Ollama) + программная верификация evidence | провал проверки → ретрай → деградация до экстрактива без галлюцинаций |

> Метрики сняты на синтетическом корпусе с известной ground truth. Выигрыш персонализации над global (+0.008) лежит **внутри доверительного интервала** — это честно показано в отчёте, а не спрятано.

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
<sub>детекция заимствований и перефраза</sub>

Веб-сервис: документ (`.docx` / `.pdf` / `.txt`) → поиск источников в интернете → вердикт по каждому фрагменту (verbatim / paraphrase / original) → PDF-отчёт.

Двухстадийное сравнение: би-энкодер отсекает нерелевантное, кросс-энкодер перепроверяет топ-k. Пороги откалиброваны на PAWS dev и собственном размеченном корпусе (125 пар, включая hard negatives).

**Ablation, PAWS test (n=2000):**

| Подход | F1 | ROC-AUC | STS-B Spearman |
|---|---|---|---|
| TF-IDF + cosine (baseline) | 0.645 | 0.708 | 0.709 |
| Bi-encoder MiniLM | 0.608 | 0.650 | 0.867 |
| Bi → Cross-encoder stsb-roberta (zero-shot, дефолт пайплайна) | 0.619 | 0.613 | **0.919** |
| Bi → Cross-encoder **fine-tuned** (PAWS train, 2 эпохи) | **0.856** | **0.935** | 0.883 |

> Fine-tuning даёт +24pp F1 — и ломает калибровку градуированного сходства (STS-B Pearson 0.920 → 0.724). Продуктовый вердикт строится на пороге по абсолютному значению скора, поэтому в дефолте пайплайна осталась zero-shot модель: **лучший результат в таблице и правильный выбор для задачи здесь не совпадают.**

Семь кейсов failure analysis разобраны письменно: почему оптимальный на PAWS порог систематически хуже на естественных текстах, почему retrieval-кросс-энкодер — плохой скорер сходства, как sigmoid поверх нормализованного выхода уничтожил разделение классов.

<p>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/sentence--transformers-FF6F00?style=flat-square&logo=huggingface&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
</p>

<br/>

### 🕹️&nbsp; [Agentalyze](https://github.com/Ilyat9/agentalyze)
<sub>eval harness для браузерных LLM-агентов</sub>

Бенчмарк из 30 рукописных агентных веб-задач (6 категорий, каждая целится в конкретный failure mode — неверный выбор инструмента, галлюцинация элемента, зацикливание) на локальных HTML-фикстурах и реальном Chromium.

- **Вердикт решает не модель.** Успех определяет программный верификатор по финальному DOM (12 верификаторов: маркеры на странице, значения полей, cookies, селекторы) — не самооценка LLM-as-a-judge.
- **Полная трассировка.** Каждый шаг ReAct-цикла — JSON-дамп: контекст, ответ модели, вызванный инструмент, хэш DOM, скриншот, токены, латентность.
- **Regression-гейт для CI.** Detect деградации между двумя прогонами со стандартизированными exit-кодами (0/1/2), готово для блокировки в pull request.
- Сравнение моделей на равных задачах и инструментах, с отчётом по метрикам, цене и латентности; поддержка любого OpenAI-совместимого провайдера и локальной Ollama.

<p>
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white"/>
<img src="https://img.shields.io/badge/Chromium-4285F4?style=flat-square&logo=googlechrome&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
</p>

<br/>

### 🧬&nbsp; [mutagen-cli](https://github.com/Ilyat9/mutagen-cli)
<sub>LLM-driven mutation testing для pytest · <code>pip install mutagen-cli</code></sub>

CLI подсаживает в изменённый код правдоподобные баги — off-by-one, забытую инвалидацию кэша, перепутанные аргументы — и перезапускает тесты. Выживший мутант репортится как конкретный сценарий отказа. LLM читает функцию и её тесты и целится в слепые пятна вместо фиксированного набора операторов. Работает diff-based, не меняет исходники, запускает только релевантные тесты.

Проверено на пяти реальных проектах с уже зелёными тестами — трёх собственных и двух независимых чужих:

| Проект | Скоуп | Mutation score |
|---|---|---:|
| semantic-plagiarism-detector | `core/` (33 функции) | **21%** (5/24 killed) |
| cityfeed | `rank/` / `dedup/` | **20%** / **24%** |
| CogniWeb_Agent | `agent/`, `infrastructure/`, `utils/` | 12% / 5% / 4% |
| parse (чужой репозиторий, 1.8k★) | `parse/__init__.py` | **68%** (17/25) |
| parsy (чужой репозиторий, 451★) | `src/parsy/__init__.py` | **75%** (18/24) |

Sub-25% на собственных проектах с зелёным CI — и заметно выше на зрелых чужих библиотеках с годами контрибьюторов, что ожидаемо и служит sanity-check для инструмента. На встроенном офлайн-бенчмарке мутации поймали 18 из 22 задокументированных слепых пятен плюс 7 незадокументированных, при доле non-viable мутантов около 5%. Поддерживает OpenRouter и прямой Anthropic API как провайдеры.

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/>
<img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white"/>
<img src="https://img.shields.io/badge/PyPI-3775A9?style=flat-square&logo=pypi&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
</p>

<br/>

### 🎨&nbsp; [SkilLet](https://github.com/Ilyat9/SkilLet)
<sub>фуллстек-платформа обучения на графах навыков с интерактивным канвасом</sub>

RPG-платформа обучения, где прогресс представлен направленным ациклическим графом (DAG) навыков, а не линейным курсом. Когда AI-продукту или агентному пайплайну нужен кастомный сложный UI — графы, ноды, drag-and-drop канвас — которого не даст Streamlit/Gradio, делаю его сам.

- **Интерактивный канвас** — визуализация и редактирование DAG на `@xyflow/react` (ReactFlow): перетаскивание узлов, зависимости между навыками, состояние прогресса.
- **AI Tree Generator** — по теме генерирует дерево из 8–20 узлов через OpenAI-совместимый API; связи от модели фильтруются проверкой на циклы (самопетли, дубликаты и рёбра, ломающие DAG-инвариант, отбрасываются).
- **Инженерия:** Next.js 15 (App Router, Server Actions), React 19, TypeScript 5 (zero-any policy), Feature-Sliced Design, PostgreSQL + Prisma ORM, Vitest на реальной БД, Docker.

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

## 🏆 Хакатоны

<table>
<tr>
<td width="30%"><b>«Ритмы продаж»</b><br/><sub>ВШЭ × Wildberries · январь 2026</sub></td>
<td width="15%" align="center"><b>Топ-10</b><br/><sub>соло</sub></td>
<td>Анализ и прогнозирование динамики продаж на временных рядах: обработка больших массивов данных, выявление закономерностей в поведении покупателей.</td>
</tr>
<tr>
<td><b><a href="https://github.com/K4rens/geobustards-messenger">Nuclear IT Hack 2026</a></b><br/><sub>НИЯУ МИФИ · март 2026</sub></td>
<td align="center"><b>1/8 финала</b></td>
<td>Децентрализованный mesh-мессенджер без интернета: узлы строят сеть и передают сообщения, файлы, голос напрямую через TCP/UDP. С нуля за 30 часов, команда из трёх. <b>Моя зона — весь сетевой слой</b>: mesh на asyncio, flooding-маршрутизация с дедупликацией, передача файлов и голоса, шифрование Fernet.</td>
</tr>
<tr>
<td><b><a href="https://github.com/Egor-Pomidor-pdf/SBER_HACK_SPRING_2026">SBER HACK SPRING 2026</a></b><br/><sub>март 2026</sub></td>
<td align="center"><b>Топ-6</b></td>
<td>Фича «Что поесть»: GigaChat генерирует рацион под остаток КБЖУ, система находит ингредиенты в магазинах Купера и собирает корзину. <b>Моя зона — вся LLM-часть</b>: GigaChatService, PromptBuilder, обработка аллергий, валидация JSON с retry.</td>
</tr>
<tr>
<td><b><a href="https://github.com/Ilyat9/RosEltorg">RosEltorg</a></b><br/><sub>апрель 2026 · команда 4 чел.</sub></td>
<td align="center"><b>Топ-10</b></td>
<td>Семантический подбор госзакупок: pgvector (ivfflat, ANN top-20) → rubert-tiny2 (косинусная близость, топ-3). Всё локально, без внешних LLM API. <b>Моя зона — backend-пайплайн матчинга</b> (`matcher.py`, `database.py`): двухстадийный поиск, ОКПД2-префильтр с откатом, батчевая векторизация, вынос матчинга в `run_in_executor`.</td>
</tr>
</table>

<br/>

## 🧱 Инженерная база

<sub>До ML — год бэкенда. Ровно та часть, без которой ML не доезжает до пользователя.</sub>

| | Проект | Что это |
|---|---|---|
| 🏰 | [**Fortress API**](https://github.com/Ilyat9/Fortress-api) | FastAPI-сервис с полной наблюдаемостью: API → Service → Repository, PostgreSQL + Redis, OpenTelemetry + Jaeger, Prometheus + Grafana, mypy strict в CI |
| 🤖 | [**CogniWeb Agent**](https://github.com/Ilyat9/CogniWeb_Agent) | Автономный веб-агент на ReAct: 11 инструментов, детекция зацикливаний, снимки состояния при сбоях, работа в 16k контексте free-tier модели |
| 🛡 | [**FakeDetect**](https://github.com/Ilyat9/FakeDetect) | Детектор контрафакта на маркетплейсах через vision-модели: парсинг WB / Ozon / Яндекс Маркет, батч-обработка, агрегация вердиктов нескольких моделей, 206 тестов (139 pytest + 67 Vitest) |

<br/>

## 🛠 Стек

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

## ✅ Как я работаю

- **Число важнее демо.** У каждого ML-компонента есть бейзлайн, ablation и доверительный интервал. Если выигрыш лежит внутри шума — я так и пишу, а не выношу его в заголовок.
- **Ошибки разбираю письменно.** В ML-проектах есть failure analysis: кейс, причина, что сделано, что осталось.
- **Docker-first.** Основные проекты поднимаются одной командой — без «у меня локально работало».

<br/>

<div align="center">

<img src="https://github-readme-stats-one-bice.vercel.app/api?username=Ilyat9&show_icons=true&theme=radical&hide_border=true&count_private=true" height="165"/>
<img src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=Ilyat9&layout=compact&theme=radical&hide_border=true" height="165"/>

<br/><br/>

[Telegram](https://t.me/NeIlyat9) · [afrom205@gmail.com](mailto:afrom205@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:2C5364,100:0F2027&height=100&section=footer"/>

</div>
