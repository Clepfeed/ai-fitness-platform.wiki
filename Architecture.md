# Архитектура и модель данных (итоговое состояние)

![Backend](https://img.shields.io/badge/backend-FastAPI%20·%20SQLAlchemy%202%20·%20Alembic-009688?style=flat-square)
![DB](https://img.shields.io/badge/БД-PostgreSQL%2017%20·%2014%20таблиц-4169E1?style=flat-square)
![Frontend](https://img.shields.io/badge/frontend-Next.js%2016%20·%20React%2019%20·%20react--admin-000000?style=flat-square)
![ML](https://img.shields.io/badge/ML-in--process%20TF--IDF%20%2B%20LogReg-F7931E?style=flat-square)

> Итоговая архитектура портфолио-релиза: как устроены клиенты, REST API, ML-инференс и хранение данных после трёх этапов развития.

![Интеграционная архитектура](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/fig_integration_architecture.png)

*Высокоуровневая интеграция: Next.js-клиент, react-admin, FastAPI, PostgreSQL и in-process классификатор паттернов движения.*

---

## 1. Технологический стек

| Слой | Технологии |
| --- | --- |
| **Backend** | Python 3.11, FastAPI 0.165, SQLAlchemy 2 (`DeclarativeBase`, `Mapped`), Alembic, Pydantic v2 + pydantic-settings, PostgreSQL 17 (`pg8000`), python-jose, bcrypt, pandas, NumPy, scikit-learn 1.9.1, joblib |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript 5, Tailwind CSS 4, MUI, react-admin 5 + `ra-data-simple-rest`, Axios |
| **ML / Research** | scikit-learn, LightGBM, PyTorch, Transformers, ONNX Runtime, sentence-transformers, pandas, Matplotlib |
| **Тестирование и CI** | pytest, pytest-cov, Vitest 5, jsdom, React Testing Library, Playwright, GitHub Actions |
| **Доставка** | Монорепозиторий: независимые `backend/`, `frontend/`, `e2e/`, `research/`; `start_site.ps1/.bat` для Windows |

---

## 2. Компоненты backend

```text
backend/
├── app/
│   ├── main.py                  # FastAPI, CORS, lifespan-загрузка классификатора, подключение роутеров
│   ├── api/
│   │   ├── utils.py             # пагинация, разбор range/sort/filter, заголовок Content-Range
│   │   └── endpoints/
│   │       ├── users.py         # регистрация, JWT-логин, /me, зависимости get_current_user / get_current_admin
│   │       ├── workouts.py      # form-data, generate, feedback, history
│   │       ├── exercises.py     # публичный каталог: поиск, фильтры, паттерны, пагинация
│   │       └── admin.py         # CRUD справочников, пользователей и упражнений, верификация/пересчёт паттернов
│   ├── core/
│   │   ├── config.py            # DATABASE_URL, JWT_SECRET_KEY, CORS_ORIGINS из .env
│   │   ├── database.py          # engine, SessionLocal, get_db
│   │   └── security.py          # bcrypt-хеширование, создание/проверка JWT
│   ├── models/models.py         # 13 ORM-сущностей
│   ├── schemas/                 # exercise.py, low_code.py, user.py, workout.py
│   └── services/
│       ├── data_bridge.py       # БД → DataFrame + кэш 60 с + слова сложности + MinMaxScaler
│       ├── filters.py           # SafetyFilter: инвентарь и медицинские флаги
│       ├── recommender.py       # RecommenderSystem: взвешенное косинусное сходство
│       ├── template_engine.py   # слоты, база/изоляция, баланс паттернов, порядок, растяжка
│       ├── movement_classifier.py # MovementPatternClassifier (TF-IDF + LogReg, пороги, fallback)
│       └── movement_patterns.py # единый справочник 14 паттернов, русские подписи, группы баланса
├── alembic/versions/            # 5be46a8d2e60_baseline_schema.py, 7c1f0a2b9d4e_add_movement_patterns.py
├── ml_models/                   # baseline_tfidf.joblib, baseline_tfidf.native.joblib, baseline_tfidf_meta.json
├── scripts/                     # seed_db, import_csv, classify_exercises, populate_patterns, create_admin, prepare_e2e_db
└── tests/                       # unit/ и integration/, conftest с отдельной тестовой БД
```

---

## 3. Модель данных

![ER-модель данных](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/fig_er_data_model.png)

*Целевая ER-модель: пользователь и профиль, тренировки, упражнения, конфигурация Low-Code.*

| Домен | Таблицы | Назначение |
| --- | --- | --- |
| **Пользователь и профиль** | `users`, `equipment`, `user_equipment`, `injuries`, `user_injuries` | Аккаунт (`name`, `email` UNIQUE, `role`, `password_hash`, `level`), инвентарь и травмы пользователя (M:N) |
| **Тренировки** | `workout_history`, `workout_items`, `feedback`, `saved_plans` | История планов (`plan_data` JSONB), позиции плана (`order`, `slot_type`, `is_skipped`), отзывы (1:0..1 к позиции: `rating`, `perceived_difficulty`, `comment`), сохранённые планы |
| **Упражнения** | `exercises`, `exercise_movement_patterns` | Карточка упражнения (`title`, `desc`, `desc_source`, `body_part`, `equipment`, `level`, `type`, `is_compound`, `features` JSONB на 34 ключа); паттерны движения (`pattern`, `confidence`, `is_verified`, `model_version`, `UNIQUE(exercise_id, pattern)`, `ON DELETE CASCADE`) |
| **Конфигурация Low-Code** | `difficulty_level_words`, `system_settings` | Слова сложности с модификаторами; веса алгоритма (`weight_body`, `weight_equip`, `weight_level`, `is_active`) |

- `alembic_version` — служебная таблица миграций; итоговое число таблиц — **14**.
- Инвариант после полного сидинга: **2 909** упражнений, **4 421** назначение паттернов, ревизия Alembic **`7c1f0a2b9d4e`**.

---

## 4. REST API

| Префикс | Ключевые маршруты | Доступ |
| --- | --- | --- |
| `/` | `GET /` — health-check | публичный |
| `/api/users` | `POST /register`, `POST /login` (OAuth2 form → JWT), `GET /me` | публичный / по JWT |
| `/api/workouts` | `GET /form-data` (мышцы, инвентарь, травмы, 14 паттернов); `POST /generate` (`preferred_patterns`); `POST /feedback`; `GET /history` | `generate`/`feedback`/`history` — по JWT |
| `/api/exercises` | `GET /` (`q`, `body_part`, `equipment`, `pattern`, `skip`, `limit`), `GET /{id}` | публичный каталог |
| `/api/admin/...` | CRUD `difficulty-words`, `injuries`, `settings`, `users`; `GET/POST/PUT` `exercises`; `PUT /{id}/patterns` (ручная верификация); `POST /{id}/reclassify` | **только администратор** (`Depends(get_current_admin)` на всём роутере) |

- Пагинация в стиле react-admin: заголовок **`Content-Range`**, разбор `range`, `sort`, `filter` (`app/api/utils.py`).
- CORS: `allow_origins` из `CORS_ORIGINS`, `expose_headers=["Content-Range"]`.

---

## 5. Поток генерации тренировки (итоговый)

```mermaid
sequenceDiagram
    actor U as Пользователь (Next.js)
    participant API as FastAPI /api/workouts/generate
    participant DB as DataBridge / PostgreSQL
    participant SF as SafetyFilter
    participant TE as TemplateEngine
    participant RS as RecommenderSystem
    participant H as workout_history / items

    U->>API: POST /generate + JWT<br/>мышцы, инвентарь, травмы, время, уровень, preferred_patterns
    API->>DB: get_exercises_dataframe(db)<br/>exercises + movement_patterns (selectinload), кэш 60 с
    DB-->>API: DataFrame с признаками, сложностью и паттернами
    API->>SF: filter_data(equipment, injuries)
    SF-->>API: безопасные кандидаты
    API->>TE: generate_workout(target_muscles, duration, level, preferred_patterns)
    TE->>RS: similarity по мышце, инвентарю и сложности
    RS-->>TE: ранжированные кандидаты
    TE->>TE: _pattern_score: preferred, новизна, штрафы за повторы, баланс push/pull и knee/hip
    TE->>TE: _balance_order: без повторов ведущего паттерна/мышцы подряд
    TE->>TE: растяжка: Type=Stretching или mobility_stretch
    TE-->>API: plan + cooldown
    API->>H: атомарное сохранение истории и позиций
    API-->>U: plan[] с паттернами, confidence, is_verified · cooldown[]
```

---

## 6. ML-инференс в production

- **Модель:** `TF-IDF + LogisticRegression (OneVsRest)`, обучена на `silver_labeled` (2 459), пороги откалиброваны на `gold_dev`, оценена на `gold_test`.
- **Загрузка:** один раз на процесс в `lifespan` через `init_classifier()` + `warmup()`; результат в `app.state.movement_classifier`.
- **Вход:** `"{Title}. {desc_effective}"` или `"{Title}"`; выход — список `(pattern, confidence)`, `is_verified=false`, `model_version="tfidf_logreg_v1"`.
- **Совместимость:** артефакт `baseline_tfidf.native.joblib` проверен на идентичность вероятностей (Δ = 0.0) на всех 2 909 упражнениях при переходе scikit-learn 1.5.2 → 1.9.1.
- **Почему не LLM/ONNX:** `TF-IDF + LogReg` имеет лучший composite (0.8310), p50 ≈ 4 мс и 2.24 МиБ; крупные веса (`model.onnx` ~115.2 МиБ, `*.pt`) не входят в репозиторий и не нужны для запуска приложения.

---

## 7. Frontend

```text
frontend/src/
├── app/
│   ├── layout.tsx                  # корневой layout, шрифт Inter, <Header/>
│   ├── page.tsx                    # генератор тренировок (главная)
│   ├── login/page.tsx              # вход
│   ├── register/page.tsx           # регистрация
│   ├── profile/page.tsx            # история тренировок
│   └── admin/[[...index]]/page.tsx # монтирование react-admin
├── components/
│   ├── Header.tsx                  # навигация, имя пользователя, выход
│   └── admin/
│       ├── AdminApp.tsx            # ресурсы: exercises, difficulty-words, injuries, settings, users
│       ├── dataProvider.ts         # ra-data-simple-rest
│       ├── authProvider.ts         # вход/выход/проверка токена и роли
│       └── {Exercises,DifficultyWords,Injuries,Settings,Users}.tsx
├── lib/api.ts                      # NEXT_PUBLIC_API_URL, обёртки запросов
└── test/setup.ts                   # настройка Vitest
```

- JWT хранится в `localStorage` под единым ключом; `authProvider` проверяет токен и роль администратора.
- Генератор: чипы мышц/инвентаря/травм + выбор **предпочтительных паттернов**, карточки с паттернами и процентом уверенности, cool-down, оценка и «Заменить (Скип)».
- Админка: фильтр упражнений по паттерну, `desc_source`, зелёные подтверждённые и серые модельные теги, `PatternEditor` (добавить/удалить паттерн, подтвердить, пересчитать моделью).

---

## 8. Безопасность и конфигурация

| Механизм | Реализация |
| --- | --- |
| Аутентификация | JWT (Bearer), bcrypt-хеши паролей |
| Авторизация | Роли `user` / `admin`; весь роутер `/api/admin` закрыт `get_current_admin`; отзыв привязан к владельцу |
| Конфигурация | `.env` → `DATABASE_URL`, `JWT_SECRET_KEY`, `CORS_ORIGINS` (pydantic-settings) |
| Валидация | Pydantic-схемы, проверки границ оценок и параметров, проверка известности кодов паттернов |
| Целостность | Alembic-миграции, `UNIQUE(exercise_id, pattern)`, каскадное удаление паттернов, идемпотентный импорт CSV |
| Производительность | Кэш DataFrame на 60 с с инвалидацией при записи, `selectinload` для связей, singleton-модель |

---

## 9. Ключевые архитектурные решения и компромиссы

| Решение | Почему так |
| --- | --- |
| In-process `TF-IDF + LogReg` вместо внешнего LLM | Автономность, 4 мс задержки, детерминизм, 2.24 МиБ; LLM (Macro-F1 0.9042) остаётся teacher/upper bound и инструментом разметки |
| Отдельная таблица `exercise_movement_patterns` | Индексируемая фильтрация по паттернам, хранение `confidence`, `model_version`, `is_verified`; не смешивается с `features` JSONB |
| Нормализованные пороги в `baseline_tfidf_meta.json` | Индивидуальная калибровка под дисбаланс 14 классов + воспроизводимость версии модели |
| Кэш DataFrame 60 с | Снижает стоимость `SELECT` + сборки признаков на каждый запрос; инвалидация при изменении паттернов |
| `DataBridge` как мост БД → pandas | Позволил перенести ML-ядро из прототипа без переписывания алгоритмов; справочники стали динамическими |
| Метаданные не подаются в TF-IDF | Абляция показала −0.0377 Macro-F1 от шумных `Type`/`Is_Compound`/`BodyPart` в разреженной модели |
| `preferred_patterns` как явный бонус | Даёт +98.1% попаданий в предпочтения ценой снижения нейтрального разнообразия — осознанный продуктовый выбор |
