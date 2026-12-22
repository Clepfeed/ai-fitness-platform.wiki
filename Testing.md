# Тестирование и CI

![Tests](https://img.shields.io/badge/автотесты-255%20(194%20%2B%2040%20%2B%2015%20%2B%206)-00B894?style=flat-square)
![Coverage](https://img.shields.io/badge/покрытие-90.8%25%20backend%20·%2063.3%25%20frontend-0984E3?style=flat-square)
![CI](https://img.shields.io/badge/CI-4%20workflow%20GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

> Полная картина проверки качества: что и как тестировалось на каждом этапе, все цифры из курсовых работ и итоговая пирамида тестов портфолио-релиза.

---

## 1. Итоговая пирамида тестов

| Набор | Тестов | Инструменты | Покрытие / охват |
| --- | ---: | --- | --- |
| **Backend** | **194** pytest-кейса | pytest, PostgreSQL, FastAPI TestClient | **90.8%** строк (**88.3%** с ветвлениями); CI-гейт **≥ 80%** |
| **Frontend** | **40** Vitest-тестов | Vitest 5, jsdom, React Testing Library, user-event, coverage-v8 | **63.3%** строк; CI-гейт **≥ 60%** |
| **Research** | **15** pytest-тестов | pytest | Метрики, пороги, сборка текстов, инварианты сплитов |
| **E2E** | **6** сценариев Playwright | Chromium в CI / Microsoft Edge на Windows | Auth, генератор, guest prompt, тренировка, guard профиля, админка |
| **Целостность репозитория** | `check_repo.py` | Python-скрипт | Размеры и метки сплитов, JSON, ссылки docs, лимит файлов 50 МБ |
| **Итого автотестов** | **255** | — | 194 + 40 + 15 + 6 |

---

## 2. Как менялось тестирование по этапам

| Этап | Что проверялось | Инструмент | Результат |
| --- | --- | --- | --- |
| **2025 · Streamlit MVP** | Safety Layer, ранжирование k-NN, Template Engine | Функциональные сценарии | 2 918 → 1 617 → 1 269 упражнений; адаптация выдачи Beginner/Expert; 3-слотовый план на 60 минут |
| **2026 · SaaS** | Панель администрирования и динамическая конфигурация | Сценарий через react-admin | Изменение веса `plyo` → немедленное влияние на выдачу без перезапуска; сравнительный анализ архитектур |
| **2026 · Курсовая 4 курса (на момент сдачи)** | Сервисы и интеграция паттернов, задержки, классификатор, генератор | pytest + TestClient + PostgreSQL 17.10; live demo; симуляция | **13 pytest** (8 unit + 5 integration) — все пройдены за 4.79–5.37 с; live demo 7/8; 1 800 планов без нарушений безопасности |
| **2026 · Портфолио-релиз (18.12.2026; тесты обновлены 21.12.2026)** | Весь монорепозиторий: API, сервисы, фронтенд, research, E2E | pytest + Vitest + Playwright + GitHub Actions | **194 + 40 + 15 + 6**, покрытие 90.8% строк backend (88.3% с ветвлениями) / 63.3% frontend, 4 CI-workflow с гейтами |

---

## 3. Тестирование в курсовых работах

### 3.1 Этап 1 · 2025 · Функциональное тестирование

**Safety Layer** (инвентарь `Dumbbell` + `Body Only`, травма колена):

| Этап | Условие | Упражнений | Примеры исключённых |
| --- | --- | ---: | --- |
| Исходный датасет | — | 2 918 | — |
| Фильтр оборудования | Только `Dumbbell` и `Body Only` | 1 617 | Barbell Squat, Machine Press |
| Медицинский фильтр | Травма `Knee (Колени)` | **1 269** | Dumbbell Lunge, Jump Squat |

**Ранжирование k-NN** (грудные мышцы, одинаковое оборудование): Beginner → Reverse-grip hands-elevated push-up, Wide push-up, Judo push-up; Expert → Decline Push-Up, Total Fitness Plyo Push-Up, Clapping Push-Up. Вывод: адаптация по уровню работает, но для начинающих встречаются биомеханически сложные упражнения — подтверждение «шума» датасета.

**Template Engine** (Intermediate, 60 минут, всё оборудование, без травм, «Грудные» + «Середина спины»): 3 упражнения — Clapping Push-Up (база, грудные, 0.91), HM Alternating Bent-Over Quick Row (база, середина спины, 0.91), Smith machine weighted push-up (изоляция, грудные, 0.91). Логика слотов, приоритета мышц и чередования подтверждена.

Полные таблицы и выводы — на странице [Streamlit MVP](Stage-1-Streamlit-MVP).

### 3.2 Этап 2 · 2026 · Проверка админки и динамической конфигурации

- **Сценарий:** специалист в разделе «Слова сложности» меняет штраф для `plyo` на **1.5** → `POST`/`PUT` к API → запись в `difficulty_level_words` → со следующего запроса генерации `DataBridge` пересчитывает сложность, `MinMaxScaler` относит такие упражнения к более высокому уровню.
- **Доступ:** `/admin` закрыт ролевой моделью; на этапе портфолио-релиза дополнительно закрыт весь роутер `/api/admin` зависимостью `get_current_admin`.
- **Сравнительный анализ архитектур** (прототип vs SaaS) по 5 критериям: монолит → REST API; ограниченный многопользовательский доступ → stateless JWT; CSV → PostgreSQL; текстовый лог → БД с привязкой к пользователю; hardcode весов → GUI-конфигурация. См. [SaaS-платформа](Stage-2-SaaS-Platform).

### 3.3 Этап 3 · 2026 · 13 pytest на момент сдачи курсовой

Окружение: `pytest tests -q`, `TestClient` (FastAPI 0.165.0), реальная PostgreSQL 17.10. Все **13 тестов пройдены** (время серии контрольных запусков **4.79–5.37 с**).

**8 модульных тестов — `tests/test_services.py`:**
- разбор параметров пагинации, сортировки и фильтрации;
- фильтр безопасности `SafetyFilter`;
- ранжирование `RecommenderSystem`;
- расчёт числа мест (слотов) в тренировочном плане;
- валидация границ входных данных и оценок обратной связи.

**5 интеграционных тестов — `tests/test_movement_integration.py`:**
- выдача 14 паттернов с русскими подписями в `GET /api/workouts/form-data`;
- автоматическая классификация при создании упражнения `POST /api/admin/exercises`;
- фильтрация публичного и административного каталогов по паттерну;
- влияние `preferred_patterns` на итоговый план и работу блока растяжки;
- цикл ручной верификации: `is_verified=True` → пересчёт моделью → `is_verified=False`.

**Дополнительные проверки этапа 3:**

| Проверка | Результат |
| --- | --- |
| Аудит БД после заполнения | 2 909 / 2 909 упражнений с паттернами (**100%**), **4 421** назначение, модель `tfidf_logreg_v1`, 0 упражнений без меток |
| Задержки API (CPU, TestClient) | `lifespan` загрузка модели 292.8 / 322.4 мс (p50/p95); `classify()` **7.74 / 9.58 мс**; `GET /api/exercises?pattern=…` 12.1 / 14.1 мс; `POST /api/admin/exercises` 24.1 / 74.4 мс; `POST /api/workouts/generate` 147.9 / 543.9 мс |
| Live demo 8 упражнений (`live_demo_8.py`) | 100 вызовов на упражнение после прогрева: среднее **7.064 мс** (6.647–8.573), 7/8 полных совпадений, резервное правило не потребовалось |
| Сборка Next.js | Выполнена без ошибок |
| Симуляция генератора | 600 анкет × 3 режима = **1 800** генераций: 100% успех, 100% заполнение слотов и покрытие мышц, **0** нарушений `SafetyFilter` |

Подробные таблицы задержек и live demo — на странице [Интеграция и симуляция](Integration-and-Simulation).

---

## 4. Backend: 194 теста и покрытие 90.8% строк (88.3% с ветвлениями)

> После исправлений BUG-001/002/003 (21.12.2026) backend вырос со 191 до 194 тестов (добавлены проверки `DataBridge` и граничных сценариев генерации/истории тренировок), а frontend — с 37 до 40 (добавлен `adminRouting.test.ts` для hash-навигации react-admin).

```bash
cd backend
# активируйте venv
pip install -r requirements.txt -r requirements-dev.txt
pytest -q
pytest -q --cov=app --cov-branch --cov-report=term-missing
```

**Что покрыто:**
- JWT, хеширование паролей, истёкшие и некорректные токены;
- разбор `range` / `sort` / `filter` и заголовок `Content-Range`;
- Pydantic-схемы и границы валидации;
- таксономия 14 паттернов и поведение классификатора (вероятности, пороги, fallback, batch, отсутствующая модель);
- `SafetyFilter`, `RecommenderSystem`, `TemplateEngine`, `DataBridge`;
- аутентификация, роли, ответы 401/403/404/422;
- каталог упражнений, поиск, фильтры, пагинация;
- админский CRUD и защита админ-маршрутов;
- генерация тренировки, отзывы и история;
- консистентность БД: 2 909 упражнений, у каждого есть паттерны.

**Файлы тестов:** `test_api_utils.py`, `test_config.py`, `test_schemas.py`, `test_security.py`, `test_auth.py`, `test_admin_access.py`, `test_admin_crud.py`, `test_exercises_api.py`, `test_workouts.py`, `test_consistency.py`, `test_data_bridge.py`, `test_filters.py`, `test_recommender.py`, `test_template_engine.py`, `test_movement_patterns.py`, `test_movement_classifier.py`, `test_services.py`, `test_movement_integration.py`.

### Тестовая база `conftest.py`

1. Читает `TEST_DATABASE_URL`; иначе берёт `DATABASE_URL` из `.env` и переписывает имя БД на `ai_fitness_test`.
2. **Отказывается запускаться**, если имя БД не содержит `test`.
3. Создаёт БД, если её нет (локальной роли PostgreSQL нужно право `CREATE DATABASE`).
4. Один раз загружает 2 909 упражнений и классифицирует их.
5. Откатывает транзакцию после каждого теста.

> В CI используется сервис-контейнер PostgreSQL 17 с БД `ai_fitness_test`.

### Гейт покрытия в CI

```bash
python -m pytest -q --cov=app --cov-branch \
  --cov-report=term-missing --cov-report=xml \
  --cov-fail-under=80 --timeout=180
```

---

## 5. Frontend: 40 тестов и покрытие 63.3%

```bash
cd frontend
pnpm install
pnpm lint
pnpm test
pnpm test:coverage
pnpm build
```

**Стек:** Vitest 5, jsdom, React Testing Library, user-event, coverage-v8.

**Покрытые области:**
- `API_URL` и fallback-поведение;
- `authProvider`: вход, выход, `checkAuth`, `checkError`;
- `dataProvider`: заголовки, пагинация, сортировка, фильтры, CRUD;
- `Header`: гость, пользователь, администратор, ошибка `/me`, выход;
- вход и регистрация: успех, ошибки, загрузка, редирект;
- генератор тренировок: form-data, чипы, генерация, отображение паттернов, cool-down, skip/оценка, ошибки API;
- профиль: пустая история, 401, отсутствующие упражнения;
- admin routing: преобразование legacy-путей `/admin/...` в hash-маршруты react-admin (`legacyAdminPathToHash`).

**Файлы:** `src/app/page.test.tsx`, `login/page.test.tsx`, `profile/page.test.tsx`, `register/page.test.tsx`, `components/Header.test.tsx`, `components/admin/authProvider.test.ts`, `components/admin/dataProvider.test.ts`, `components/admin/adminRouting.test.ts`, `lib/api.test.ts`.

CI требует **≥ 60%** покрытия строк; остальные метрики мягче, так как тонкие обёртки react-admin покрываются E2E-сценариями (в коммите `b05dd37` пороги по не-строчным метрикам ослаблены осознанно).

---

## 6. Research: 15 тестов

```bash
pip install -r research/requirements-test.txt
python -m pytest research/tests -q
```

Проверяется `research/scripts/eval_utils.py`: Macro/Micro/Example-F1, Hamming loss, Jaccard, subset accuracy, mAP/LRAP, порогование и fallback, `build_texts`, JSON/Markdown-хелперы, `text_frame`, инварианты сплитов (`research/tests/test_eval_utils.py`).

---

## 7. E2E: 6 сценариев Playwright

```bash
# 1. Подготовить e2e-БД (пересоздаёт ai_fitness_e2e)
cd backend
export DATABASE_URL='postgresql+pg8000://user:password@localhost:5432/ai_fitness_e2e'
python scripts/prepare_e2e_db.py

# 2. Установить и запустить Playwright
cd ../e2e
pnpm install
pnpm test
```

- На Windows Playwright использует установленный **Microsoft Edge** (`channel: 'msedge'`), поэтому Chromium не скачивается; в Linux CI Chromium ставится автоматически.
- Если venv бэкенда в нестандартном месте — задайте `E2E_PYTHON`. `E2E_DATABASE_URL` принимается `prepare_e2e_db.py` наравне с `DATABASE_URL`.

**Что делает `prepare_e2e_db.py`:**
- отказывается работать, если имя БД не содержит `e2e` или `test`;
- пересоздаёт БД;
- применяет Alembic-миграции;
- загружает 2 909 упражнений и паттерны движения;
- создаёт тестового администратора `admin@example.com` / `admin-password` (фикстура, не production-секрет).

**Сценарии (`e2e/tests/`, 6 тестов в 4 spec-файлах):**
1. `smoke.spec.ts` — главная страница, форма тренировки, ссылки для гостя.
2. `smoke.spec.ts` — гостю предлагается войти перед генерацией тренировки.
3. `auth.spec.ts` — регистрация → вход → имя пользователя в Header.
4. `auth.spec.ts` — guard профиля: гость перенаправляется на страницу входа.
5. `workout.spec.ts` — генерация → паттерны движения → cool-down → skip → история.
6. `admin.spec.ts` — администратор открывает каталог упражнений.

Отладочные артефакты: `pnpm test:headed`; трассы и скриншоты — в `e2e/test-results/`.

---

## 8. Целостность репозитория

```bash
python scripts/check_repo.py
```

Проверяет:
- число строк и инвариант «≥ 1 метка из 14, значения 0/1» для `gold_dev` (150), `gold_test` (300), `silver_labeled` (2 459) и `all_exercises_labeled` (2 909);
- значения `split` в объединённом CSV (`silver_labeled`, `gold_dev`, `gold_test`);
- валидность JSON во всех артефактах;
- битые относительные ссылки в `README.md`, `research/README.md`, `docs/*.md`;
- отсутствие отслеживаемых файлов больше 50 МБ.

---

## 9. GitHub Actions

| Workflow | Файл | Триггеры | Что делает |
| --- | --- | --- | --- |
| **Backend CI** | `.github/workflows/backend-ci.yml` | push/PR по `backend/**` | PostgreSQL 17; pytest + branch coverage + гейт **≥ 80%**; выгрузка `coverage.xml`; отдельная job **migrations** — `alembic upgrade head` + `alembic current` на чистой БД `ai_fitness_migrations` |
| **Frontend CI** | `.github/workflows/frontend-ci.yml` | push/PR по `frontend/**` | Node 22, pnpm 11; `pnpm lint`, `pnpm test:coverage` (гейт **≥ 60%**), `pnpm build`; выгрузка `frontend/coverage` |
| **Repository checks** | `.github/workflows/repo-checks.yml` | push/PR (всегда) | 15 research-тестов, `python scripts/check_repo.py`, `git diff --check` |
| **E2E** | `.github/workflows/e2e.yml` | push/PR/`workflow_dispatch` | PostgreSQL 17 `ai_fitness_e2e`; `prepare_e2e_db.py`; установка Chromium; 6 Playwright-сценариев против реального backend/frontend; артефакты при падении |

Во всех workflow настроены `concurrency`-группы с `cancel-in-progress: true` — устаревшие запуски отменяются. Для backend/frontend CI дополнительно включено path-фильтрование и кэш зависимостей.

---

## 10. Troubleshooting

| Проблема | Решение |
| --- | --- |
| Backend integration tests падают | Убедитесь, что PostgreSQL запущен и у роли есть право создавать `ai_fitness_test` (`CREATE DATABASE`) |
| Нужен подробный вывод frontend-тестов | `pnpm test -- --reporter=verbose` |
| E2E падают | `pnpm test:headed`, смотрите `e2e/test-results/` и `playwright-report/` |
| Отчёты покрытия | backend: `backend/htmlcov/index.html` или `backend/coverage.xml`; frontend: `frontend/coverage/index.html` |
| Ошибка E2E-БД | Подготовьте `ai_fitness_e2e` через `python scripts/prepare_e2e_db.py`, имя БД должно содержать `e2e` или `test` (либо задайте `E2E_DATABASE_URL`) |

**Исходные документы:** [`docs/TESTING_AND_CI.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/docs/TESTING_AND_CI.md) · [`e2e/README.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/e2e/README.md) · `.github/workflows/`
