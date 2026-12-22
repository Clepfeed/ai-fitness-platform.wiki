# Воспроизводимость, артефакты и источники

![Seed](https://img.shields.io/badge/RANDOM__SEED-42-6C5CE7?style=flat-square)
![Repo](https://img.shields.io/badge/репозиторий-ai--fitness--platform-181717?style=flat-square&logo=github)
![License](https://img.shields.io/badge/license-AGPL--3.0-00B894?style=flat-square)

> Как поднять проект с нуля, проверить ожидаемое состояние БД, воспроизвести исследовательский пайплайн и где лежат исходные материалы курсовых работ.

---

## 1. Быстрый старт

### Требования
- **Python 3.11+**
- **Node.js 20+** и **pnpm 11+**
- **PostgreSQL 17** (локально или доступный инстанс)
- Git

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
cp .env.example .env            # Windows: copy .env.example .env
```

Создайте пользователя и БД в PostgreSQL и пропишите `.env` (пример безопасных плейсхолдеров):

```env
DATABASE_URL=postgresql+pg8000://user:password@localhost:5432/ai_fitness
JWT_SECRET_KEY=change-me-to-a-random-secret
CORS_ORIGINS=http://localhost:3000
```

Инициализация схемы и каталога:

```bash
python -m alembic upgrade head
python scripts/seed_db.py
python scripts/import_csv.py
python scripts/classify_exercises.py
uvicorn app.main:app --reload --port 8000
```

- API: <http://localhost:8000> · Swagger UI: <http://localhost:8000/docs>
- Администратор (опционально): `python scripts/create_admin.py --email admin@example.com --password <your-password> --name Admin`

**Проверка формы БД после полного сидинга** (ожидаемый вывод — `2909 4421 7c1f0a2b9d4e`):

```bash
python -c "from app.core.database import SessionLocal; from sqlalchemy import text; db=SessionLocal(); print(db.execute(text('select count(*) from exercises')).scalar(), db.execute(text('select count(*) from exercise_movement_patterns')).scalar(), db.execute(text('select version_num from alembic_version')).scalar())"
```

### Frontend

```bash
cd frontend
pnpm install
cp .env.example .env.local      # Windows: copy .env.example .env.local
pnpm dev
```

Приложение: <http://localhost:3000>; `frontend/.env.example` содержит `NEXT_PUBLIC_API_URL=http://localhost:8000`. На Windows можно запустить оба сервера из корня репозитория: `.\start_site.ps1`.

---

## 2. Тесты и проверки

```bash
# Backend: 194 pytest, гейт покрытия 80%
cd backend
pytest -q --cov=app --cov-branch --cov-report=term-missing

# Frontend: 40 Vitest (гейт 60%), lint, production build
cd ../frontend
pnpm lint
pnpm test:coverage
pnpm build

# Research: 15 pytest
cd ..
pip install -r research/requirements-test.txt
python -m pytest research/tests -q

# Целостность репозитория
python scripts/check_repo.py

# E2E: 6 сценариев Playwright (нужна БД ai_fitness_e2e)
cd backend && python scripts/prepare_e2e_db.py && cd ../e2e
pnpm install && pnpm test
```

Подробности по тестовым БД, гейтам и CI — на странице [Тестирование и CI](Testing).

---

## 3. Воспроизведение research-пайплайна

Все скрипты запускаются из корня репозитория с активированным venv backend; `RANDOM_SEED = 42`.

```bash
pip install -r research/requirements.txt

# Stage 1 — стратифицированные сплиты
python research/scripts/prepare_gold_splits.py

# Stages 2–3 — обогащение описаний и silver-разметка
python research/scripts/prepare_silver_enrich_batches.py
python research/scripts/validate_and_merge_silver.py
python research/scripts/validate_all_labels.py

# Stage 4 — бенчмарк, трансформеры, слепой LLM-бенчмарк, отчёты
python research/scripts/train_baselines.py
python research/scripts/train_transformer.py
python research/scripts/prepare_blind_test.py
python research/scripts/eval_llm_benchmark.py
python research/scripts/generate_stage4_report.py

# Stage 5 — интеграционная симуляция 600 анкет × 3 режима
python research/scripts/eval_stage5_integration.py --profiles 600
```

Некоторые скрипты ожидают локальные кэши или крупные веса, не включённые в публичный репозиторий — их нужно перегенерировать или адаптировать пути. Production-классификатор в `backend/ml_models/` не требует больших весов.

---

## 4. Карта репозитория

```text
ai-fitness-platform/
├── backend/                  # FastAPI, SQLAlchemy, Alembic, ML-инференс, pytest
│   ├── app/
│   ├── alembic/versions/
│   ├── ml_models/            # baseline_tfidf.joblib, .native.joblib, meta.json
│   ├── scripts/              # seed_db, import_csv, classify_exercises, populate_patterns, ...
│   ├── data/Dataset_features.csv
│   └── tests/
├── frontend/                 # Next.js 16 + React 19 + react-admin + Vitest
├── e2e/                      # Playwright smoke-сценарии
├── research/
│   ├── ANNOTATION_GUIDE.md   # таксономия 14 паттернов и правила разметки
│   ├── EXPERIMENT_LOG.md     # хронология экспериментов и среды
│   ├── PIPELINE_LOG.md       # журнал обогащения и разметки
│   ├── THESIS_NOTES.md       # заметки для пояснительной записки
│   ├── ARTIFACTS_LOCAL_ONLY.md
│   ├── data/splits/          # gold_dev, gold_test, silver_pool, silver_labeled
│   ├── data/processed/       # all_exercises_labeled, gold_labeled
│   ├── artifacts/            # figures/, tables/, models/ (лёгкие метаданные)
│   ├── reports/              # stage_01 … stage_05
│   ├── scripts/              # подготовка данных, обучение, оценка
│   ├── tests/                # 15 pytest для eval_utils
│   └── tools/                # annotator_app.py, batch_labeler.py
├── docs/                     # QUICK_START, TESTING_AND_CI, BACKUP_AND_RESTORE, THESIS_WRITING_MAP, images/
├── scripts/check_repo.py
├── .github/workflows/        # backend-ci, frontend-ci, repo-checks, e2e
├── start_site.ps1/.bat
├── LICENSE                   # GNU AGPL-3.0 © 2026 Alexey Shamyna
└── README.md
```

---

## 5. Артефакты: что есть и что намеренно исключено

| Включено в репозиторий | Назначение |
| --- | --- |
| `research/data/splits/*.csv`, `research/data/processed/*.csv` | Замороженные сплиты и размеченный датасет 2 909 × 28 |
| `research/reports/*.md` | Полные письменные отчёты этапов 1–5 |
| `research/artifacts/figures/*.png/.svg` | Готовые диаграммы и графики |
| `research/artifacts/tables/*.csv/.md/.json` | Сводные, абляционные, срезовые таблицы, CI/latency, интеграция, live demo |
| `research/artifacts/models/` | Лёгкие метаданные, токенизаторы, JSON-результаты, небольшие joblib-модели |
| `backend/ml_models/` | Production-классификатор `TF-IDF + LogReg` и метаданные |
| `research/scripts/`, `research/tools/` | Код воспроизведения и инструменты разметки |

**Исключено из публичного репозитория** (подробно — [`research/ARTIFACTS_LOCAL_ONLY.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/ARTIFACTS_LOCAL_ONLY.md)):

| Категория | Примеры / причина |
| --- | --- |
| Крупные веса (> 50 МБ / лимиты GitHub) | `model.onnx` (~115.2 МиБ), `best_model.pt` (~115 МБ) |
| Сырые research-кэши | `hf_cache/`, кэши обогащения, LLM-батчи входов/выходов, кэши эмбеддингов |
| Сырые предсказания и дубли neural-экспериментов | `predictions/`, `stage4_neural_outputs/` |
| Дампы и бэкапы локальной БД | `*.dump`, `*.bak` — могут содержать персональные данные и хеши паролей |
| Внутренние thesis/planning-бандлы | контексты диплома, обзоры прошлых работ, локальные трекеры, архивы |

**Пересборка крупных весов:** `pip install -r research/requirements.txt`, затем `python research/scripts/train_transformer.py` с замороженными сплитами и `RANDOM_SEED = 42`; либо распространять веса вне git (LFS, объектное хранилище, release assets). Для запуска приложения большие веса **не нужны**.

---

## 6. Исходные документы и отчёты

### Курсовые работы (рабочий репозиторий, не входят в публичный релиз)
| Документ | Содержание |
| --- | --- |
| `Курсовой проект.docx` (2025) | Этап 1: Streamlit MVP, каскад, функциональные тесты, перспективы |
| `Курсовая работа.docx` (2026) | Этап 2: SaaS на FastAPI + PostgreSQL + Next.js + react-admin |
| `Глава 1 4 курс Курсовая работа.docx` (2026) | Редакция главы 1 этапа 3 |
| `Шамына Алексей 4 курс курсовая работа.docx` (2026) | Полный текст этапа 3: главы 1–3, заключение, приложения А |
| `ШамынаАА_КурсоваяРабота.pdf` / `.ppt` | Презентационные материалы |
| `PAST_WORK_SUMMARY.md` | Выжимка и дословные фрагменты работ 2025/2026 |
| `PROJECT_CONTEXT.md` | Аудит архитектуры и данных перед ML-этапом (25.11.2026) |

### Документация портфолио-репозитория
- [`README.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/README.md) — главный обзор проекта
- [`docs/QUICK_START.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/docs/QUICK_START.md) — пошаговая настройка
- [`docs/TESTING_AND_CI.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/docs/TESTING_AND_CI.md) — тесты, покрытие, CI
- [`docs/BACKUP_AND_RESTORE.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/docs/BACKUP_AND_RESTORE.md) — резервное копирование и восстановление
- [`docs/THESIS_WRITING_MAP.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/docs/THESIS_WRITING_MAP.md) — карта «глава → артефакт» и список утверждений, которых стоит избегать
- [`research/README.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/README.md) — структура research-воркспейса
- [`research/EXPERIMENT_LOG.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/EXPERIMENT_LOG.md) — журнал экспериментов и среды
- [`research/PIPELINE_LOG.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/PIPELINE_LOG.md) — журнал пайплайна данных

### Ключевые отчёты
| Этап | Отчёт |
| --- | --- |
| 01 · Сплиты | [`stage_01_data_split_report.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_01_data_split_report.md) · [`stage_01_gold_annotation_stats.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_01_gold_annotation_stats.md) |
| 02 · Обогащение | [`stage_02_enrichment_report.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_02_enrichment_report.md) · [`stage_02_free_db_matching.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_02_free_db_matching.md) |
| 03 · Разметка | [`stage_03_labeling_audit.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_03_labeling_audit.md) · [`stage_03_silver_critic_report.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_03_silver_critic_report.md) |
| 04 · Модели | [`stage_04_final_comparison.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_04_final_comparison.md) · [`stage_04_baselines_report.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_04_baselines_report.md) · [`stage_04_baselines_summary.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_04_baselines_summary.md) · [`stage_04_colab_neural_results.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_04_colab_neural_results.md) · [`stage_04c_llm_composite_api.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_04c_llm_composite_api.md) |
| 05 · Интеграция | [`stage_05_integration_report.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_05_integration_report.md) · [`stage_05_balance_listing.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_05_balance_listing.md) |

---

## 7. Лицензия и авторство

- **Автор:** Шамына Алексей Артёмович (Alexey Shamyna), БГУ, ФПМИ, кафедра технологий программирования.
- **Научные руководители:** ст. преподаватель Д. Ю. Кваша (2025, 2026), ст. преподаватель Т. А. Зенько (курсовая работа 4 курса, 2026).
- **Лицензия:** [GNU Affero General Public License v3.0 (AGPL-3.0)](https://github.com/Clepfeed/ai-fitness-platform/blob/main/LICENSE), Copyright © 2026 Alexey Shamyna. Исходный код свободно доступен для тестирования, изучения, модификации и PR при условии распространения производных работ под AGPL-3.0 и предоставления полного соответствующего исходного кода, в том числе при сетевом взаимодействии (Раздел 13). Коммерческое или закрытое использование вне условий AGPL-3.0 без отдельного разрешения автора запрещено.
- **Статус рабочего репозитория:** курсовая сдана, тег `coursework-final-2026-12`; следующий этап — написание диплома.
