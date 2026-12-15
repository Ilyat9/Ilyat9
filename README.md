<!-- ↑ ↑ ↓ ↓ ← → ← → B A -->

<div align="center">

# Илья

**LLM / NLP / ML engineer** · студент 3 курса ПМИ, МАИ · Москва

<a href="https://t.me/NeIlyat9"><img src="https://img.shields.io/badge/telegram-@NeIlyat9-26A5E4?style=flat-square&logo=telegram&logoColor=white"/></a>
<a href="mailto:afrom205@gmail.com"><img src="https://img.shields.io/badge/mail-afrom205@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"/></a>
<a href="https://pypi.org/user/Ilyat9/"><img src="https://img.shields.io/badge/pypi-mutagen--cli-3775A9?style=flat-square&logo=pypi&logoColor=white"/></a>

<br/>

<img src="assets/room.jpg" width="100%" alt="Моя комната, собранная в Blender"/>

<sub>Моя комната, собранная в Blender. Интерактивная версия скоро.</sub>

</div>

<p align="right"><sub><a href="README_en.md">EN</a> · RU</sub></p>

Последний год строю системы вокруг LLM и NLP: многостадийные поисковые пайплайны, семантический поиск, реранжирование, дедупликацию, детекцию перефраза. Бэкенд для меня не отдельная профессия, а способ довезти модель до пользователя в виде API, а не оставить её в ноутбуке. Английский B2.

<br/>

## Проекты

<table>
<tr>
<td><a href="https://github.com/Ilyat9/cityfeed"><img src="assets/card-cityfeed.svg" width="420" alt="cityfeed"/></a></td>
<td><a href="https://github.com/Ilyat9/semantic-plagiarism-detector"><img src="assets/card-plagiarism.svg" width="420" alt="semantic-plagiarism-detector"/></a></td>
</tr>
<tr>
<td><a href="https://github.com/Ilyat9/agentalyze"><img src="assets/card-agentalyze.svg" width="420" alt="agentalyze"/></a></td>
<td><a href="https://github.com/Ilyat9/mutagen-cli"><img src="assets/card-mutagen.svg" width="420" alt="mutagen-cli"/></a></td>
</tr>
</table>

<details>
<summary><b>cityfeed</b> · персональная новостная лента в Telegram</summary>

<br/>

Городские новости из СМИ и пабликов → события → сюжеты → персональная лента. Учится на 👍/👎 каждого пользователя. Тяжёлый дневной прогон на ноутбуке, лёгкий бот 24/7 на сервере. У каждого компонента есть бейзлайн, воспроизводимый отчёт `cityfeed eval` и разбор ошибок.

| Этап | Решение | Результат |
|---|---|---|
| Дедупликация | blocking + парный скорер на 9 признаках + guard | F1 **1.000** (TF-IDF 0.967) |
| Кластеризация | HDBSCAN, скользящее окно 3 дня | ARI ≈ 0.37, столько же у KMeans с подсказанным k |
| Ранжирование | backoff: global → personal | NDCG@5 **0.611** (эвристика 0.521, random 0.390) |
| Суммаризация | Ollama + программная проверка evidence | провал проверки → ретрай → экстрактив без галлюцинаций |

Тяжёлые зависимости (`sentence-transformers`, `hdbscan`, `lightgbm`, `telethon`) опциональны. Без них ядро работает на задокументированных фолбэках, их же гоняет CI. Какой бэкенд отработал, пишется в отчёт.

</details>

<details>
<summary><b>semantic-plagiarism-detector</b> · детекция заимствований и перефраза</summary>

<br/>

`.docx` / `.pdf` / `.txt` → поиск источников в сети → вердикт по каждому фрагменту (verbatim / paraphrase / original) → PDF-отчёт. Bi-encoder отсекает мусор, cross-encoder перепроверяет top-k. Пороги откалиброваны на PAWS dev и собственном корпусе из 80 пар, accuracy на нём 0.752.

| PAWS test, n=2000 | F1 | ROC-AUC | STS-B Spearman |
|---|---:|---:|---:|
| TF-IDF + cosine (baseline) | 0.645 | 0.708 | 0.709 |
| Bi-encoder MiniLM | 0.608 | 0.650 | 0.867 |
| Bi → cross-encoder, zero-shot (дефолт) | 0.619 | 0.613 | **0.919** |
| Bi → cross-encoder, fine-tuned | **0.856** | **0.935** | 0.883 |

Fine-tuning даёт +24 п.п. F1 и ломает калибровку градуированного сходства: STS-B Pearson падает с 0.920 до 0.724. Вердикт строится на пороге по абсолютному скору, поэтому в дефолте осталась zero-shot модель. Лучшая строка в таблице и правильный выбор для задачи не совпали. Семь кейсов failure analysis разобраны письменно.

</details>

<details>
<summary><b>agentalyze</b> · eval harness для браузерных LLM-агентов · <a href="https://agentalyze-demo.onrender.com/demo">live demo</a></summary>

<br/>

30 рукописных задач в 6 категориях, каждая целится в свой failure mode: не тот инструмент, галлюцинация элемента, зацикливание. Реальный Chromium и локальные HTML-фикстуры.

- Вердикт выносит не модель. 12 программных верификаторов проверяют финальный DOM, cookies и значения полей. LLM-as-a-judge нет.
- Каждый шаг ReAct-цикла дампится в JSON: контекст, ответ, tool call, хэш DOM, скриншот, токены, латентность.
- Regression-гейт для CI между двумя прогонами, exit-коды 0 / 1 / 2.
- Любой OpenAI-совместимый провайдер и локальная Ollama. 232 теста, `mypy --strict`.

</details>

<details>
<summary><b>mutagen-cli</b> · mutation testing, где мутантов пишет LLM · <code>pip install mutagen-cli</code></summary>

<br/>

Читает функцию и её тесты, подсаживает правдоподобные баги (off-by-one, забытая инвалидация кэша, перепутанные аргументы) и перезапускает тесты. Выживший мутант приходит как конкретный сценарий отказа. Работает по диффу, исходники не трогает, гоняет только релевантные тесты. Аудит модуля стоит $0.13–0.35.

| Проект | Mutation score | Что нашлось |
|---|---:|---|
| Полигон (ground truth) | **43%** | инструмент работает |
| semantic-plagiarism-detector | **21%** | пороги можно перепутать; язык определяется по первой букве |
| cityfeed | **20% / 24%** | guard склейки событий обходится; off-by-one в n-граммах |
| CogniWeb_Agent | **7%** | топ-3 мутанта — инверсии проверок безопасности |
| parse (чужой, 1.8k★) | **68%** | boundary-условия на часовых поясах; hex/octal/binary литералы |
| parsy (чужой, 451★) | **75%** | проглоченное исключение, неверная граница, потерянный index |

Ниже 25% на собственных проектах с зелёным CI и 68–75% на зрелых чужих библиотеках. Это ожидаемо и служит sanity-check для самого инструмента.

</details>

<br/>

## Достижения

<div align="center">
<img src="assets/achievements.svg" width="840" alt="хакатоны"/>
</div>

<details>
<summary>Кто что делал</summary>

<br/>

- **[Nuclear IT Hack](https://github.com/K4rens/geobustards-messenger)** · МИФИ, март 2026, 30 часов, команда из трёх. Mesh-мессенджер без интернета. Мой слой: весь сетевой. Mesh на asyncio, flooding-маршрутизация с дедупликацией, файлы и голос по TCP/UDP, шифрование Fernet.
- **[SBER HACK SPRING](https://github.com/Egor-Pomidor-pdf/SBER_HACK_SPRING_2026)** · март 2026. GigaChat подбирает рацион под остаток КБЖУ и собирает корзину в Купере. Моя зона: вся LLM-часть. `GigaChatService`, `PromptBuilder`, аллергии, валидация JSON с retry.
- **[RosEltorg](https://github.com/Ilyat9/RosEltorg)** · апрель 2026, команда из четырёх. Семантический подбор госзакупок: pgvector (ivfflat, ANN top-20) → rubert-tiny2 (top-3), всё локально, без внешних LLM API. Моя зона: backend матчинга. Двухстадийный поиск, ОКПД2-префильтр с откатом, батчевая векторизация, матчинг в `run_in_executor`.
- **ВШЭ × Wildberries «Ритмы продаж»** · январь 2026, топ-10 соло. Прогноз продаж на временных рядах.

</details>

<br/>

## Опыт

**Младший разработчик · консалтинговое агентство** (корпоративная разведка, due diligence)
март 2026 — декабрь 2026 · 224 коммита · команда 3+

Внутренняя OSINT-платформа для проверки контрагентов: веб-приложение, Telegram и email-боты, на выходе структурированный отчёт. Продукт под NDA, поэтому только классы задач.

- Многостадийный LLM-конвейер: fallback-цепочка моделей, промпты в отдельном слое, настраиваемые лимиты на стоимость и глубину.
- Асинхронный оркестратор: десятки независимых проверок параллельно, устойчивость к сбоям внешних интеграций, контейнеризованный деплой модулей.
- С нуля: модуль сетевой разведки с контролем параллелизма и приоритизацией источников.
- С нуля: оценка связанности ресурсов по независимым признакам со скорингом уверенности. Нашёл и убрал источники ложных срабатываний в проде.
- Генератор отчётов: новый формат вывода и почти полностью переписанный визуальный слой. Адаптив, единая дизайн-система, интерактив без JS, экспорт в офисные форматы, 100+ e2e-тестов.
- Рефакторинг монолитов на независимые компоненты, закрытие утечек в логи, замена ложных детекторов.

Ещё два внутренних инструмента, доведённых до пользователей (репозитории закрытые): standalone-версия поискового движка с прогрессом в реальном времени и историей запусков; desktop GUI-конвертер отчётов в таблицы с drag-and-drop, пакетной обработкой и сборками под основные ОС.

<br/>

## Стек

<div align="center">
<img src="assets/hotbar.svg" width="840" alt="python, pytorch, fastapi, postgres, docker, redis, ollama, playwright, pytest"/>
</div>

Ещё в ходу: scikit-learn, sentence-transformers, lightgbm, catboost, pgvector, pandas, numpy, sqlalchemy, alembic, pydantic, celery, GitHub Actions, Prometheus, Grafana, ruff, mypy, Gemini, Claude API, GigaChat.

<br/>

## Другие проекты

| | |
|---|---|
| [**Fortress-api**](https://github.com/Ilyat9/Fortress-api) | FastAPI со слоями API → Service → Repository, PostgreSQL + Redis, OpenTelemetry + Jaeger, Prometheus + Grafana, `mypy --strict` в CI |
| [**CogniWeb_Agent**](https://github.com/Ilyat9/CogniWeb_Agent) | ReAct веб-агент: 24 инструмента, context compaction для слабых моделей, checkpoint/resume с авто-роллбэком, детекция зацикливаний, работает в 16k контексте free-tier модели |
| [**FakeDetect**](https://github.com/Ilyat9/FakeDetect) | Детектор контрафакта на маркетплейсах через vision-модели: парсинг WB / Ozon / Яндекс Маркет, агрегация вердиктов нескольких моделей, 178 тестов, нагрузка на Locust с SLO |
| [**SkilLet**](https://github.com/Ilyat9/SkilLet) · [demo](https://skil-let.vercel.app) | Обучающая RPG на графах навыков (DAG): ReactFlow-канвас, AI-генератор деревьев с фильтрацией циклов, Next.js 15 / React 19 / strict TS, Prisma + PostgreSQL |

<br/>

## Вне кода

Электрогитара и Vox amPlug по вечерам. Цифровая иллюстрация на планшете. Стихи и книга «Они снова не понимают». Свой Minecraft-сервер с кастомными квестами для друзей и кооп до утра. Комната на рендере выше собрана из всего этого.

<br/>

## Как я работаю

1. У каждого ML-компонента есть бейзлайн и ablation. Если выигрыш внутри шума, так и пишу.
2. Ошибки разбираю письменно: кейс, причина, фикс, что осталось.
3. `docker compose up` должен поднимать проект. Не поднялось — баг.

<br/>

<div align="center">

<img src="https://raw.githubusercontent.com/Ilyat9/Ilyat9/output/snake.svg" alt="contribution snake" width="100%"/>

<br/>

<img src="https://github-readme-stats-one-bice.vercel.app/api?username=Ilyat9&show_icons=true&hide_border=false&count_private=true&bg_color=0b1117&title_color=39d353&icon_color=39d353&text_color=c9d1d9&border_color=1f2a35" height="165"/>
<img src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=Ilyat9&layout=compact&hide_border=false&bg_color=0b1117&title_color=39d353&text_color=c9d1d9&border_color=1f2a35" height="165"/>

</div>
