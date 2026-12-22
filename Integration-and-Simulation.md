# Интеграция в продукт и симуляция 600 профильных анкет

![DB](https://img.shields.io/badge/PostgreSQL-4421%20назначение%20паттернов-4169E1?style=flat-square)
![API](https://img.shields.io/badge/FastAPI-classify%20p50%207.74%20мс-009688?style=flat-square)
![Simulation](https://img.shields.io/badge/симуляция-600%20анкет%20·%201800%20планов-6C5CE7?style=flat-square)

> Как исследовательская модель `tfidf_logreg_v1` превратилась в работающую часть продукта: миграция БД, загрузка в `lifespan`, балансировка генератора, интерфейс пользователя и админки, замеры задержек, live demo и масштабная проверка на 1 800 планах.

![Архитектура интеграции модуля классификации](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/fig_integration_architecture.png)

*Архитектура встраивания модуля классификации паттернов движения в систему (Next.js, react-admin, FastAPI, PostgreSQL).*

---

## 1. Миграция базы данных (Alembic)

- Миграция **`7c1f0a2b9d4e_add_movement_patterns.py`** (PostgreSQL 17.10): число таблиц увеличилось с **13 до 14**.
- В таблицу `exercises` добавлено поле **`desc_source`** (`VARCHAR(50)`) — источник описания (`original`, `free_exercise_db`, `llm_composed`, `ddgs_web`, `not_found`).
- Создана нормализованная таблица **`exercise_movement_patterns`**:

| Столбец | Назначение |
| --- | --- |
| `id` | PK |
| `exercise_id` | FK → `exercises.id`, **ON DELETE CASCADE** |
| `pattern` | код одного из 14 паттернов |
| `confidence` | вероятность модели |
| `is_verified` | подтверждён ли паттерн администратором (по умолчанию `false`) |
| `model_version` | версия модели (`tfidf_logreg_v1`) |

Индексы: по `exercise_id`, по `pattern`; уникальное ограничение **`UNIQUE(exercise_id, pattern)`**. Отдельная таблица выбрана, чтобы быстро фильтровать каталог по паттернам, хранить уверенность и версию модели, поддерживать ручное подтверждение и не смешивать семантические метки с техническими признаками `features` JSONB.

- В SQLAlchemy-модель `Exercise` добавлена связь `movement_patterns` с каскадным удалением дочерних записей.

---

## 2. Серверный классификатор `MovementPatternClassifier`

- Файл: [`backend/app/services/movement_classifier.py`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/backend/app/services/movement_classifier.py); справочник паттернов — [`movement_patterns.py`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/backend/app/services/movement_patterns.py).
- **Однократная загрузка на процесс при старте FastAPI** в обработчике `lifespan` + прогревочный вызов `warmup()`; экземпляр хранится в `app.state.movement_classifier` (singleton). При ошибке загрузки приложение остаётся доступным, а классификация пытается инициализироваться лениво и возвращает понятную ошибку.
- Входная строка строго воспроизводит формат обучения: `"{Title}. {desc_effective}"` при наличии описания, иначе `"{Title}"`. Пороги `t_k` загружаются из `baseline_tfidf_meta.json`; действует резервное правило `min_one_label` (argmax).
- **Совместимость версий:** модель обучалась на scikit-learn **1.5.2**, а сервер использует **1.9.1**. Поэтому исходный артефакт сохранён в автономный файл `baseline_tfidf.native.joblib` и проверен на полное совпадение вероятностей (**Δ = 0.0**) на всех **2 909** упражнениях.
- `scripts/populate_patterns.py` выполняет пакетную классификацию (`classify_batch`) и `bulk upsert` паттернов; `POST /api/admin/exercises` классифицирует новое упражнение сразу при создании.

```python
def init_classifier(model_path=None, meta_path=None, backend="tfidf") -> MovementPatternClassifier:
    global _classifier
    if _classifier is None:
        logger.info("Loading MovementPatternClassifier (backend=%s)...", backend)
        _classifier = MovementPatternClassifier(
            model_path=model_path, meta_path=meta_path, backend=backend
        )
        _classifier.warmup()
        logger.info(
            "MovementPatternClassifier ready: %s labels, %s features, thresholds loaded",
            len(_classifier.labels), _classifier.n_features,
        )
    return _classifier
```

---

## 3. `DataBridge` и pattern-aware `TemplateEngine`

- **`DataBridge`** извлекает упражнения вместе с паттернами через `selectinload` и кэширует таблицу признаков на **60 секунд**; при записи паттернов кэш инвалидируется.
- В генератор `TemplateEngine` к базовой оценке косинусного сходства добавлена **функция балансировки по паттернам**:

| Компонент добавки | Значение |
| --- | --- |
| Попадание в `preferred_patterns` пользователя | `+1.0 + 0.25 × (len(hits) − 1)` |
| Паттерн ещё не использовался в плане | `+0.06` |
| Ведущий паттерн совпадает с предыдущим слотом | `−0.45` |
| Ведущий паттерн уже встречался ≥ 2 раз | `−0.25` |
| Push при перекосе `push < pull` / Pull при `pull < push` | `+0.12` |
| Knee при `knee < hip` / Hip при `hip < knee` | `+0.10` |

```python
def _pattern_score(self, row, context: dict, preferred: Sequence[str]) -> float:
    """Добавка/штраф к similarity за биомеханический баланс."""
    score = float(row.get("Similarity", 0.0) or 0.0)
    patterns = set(_patterns_of(row))
    primary = _primary_pattern(row)
    if preferred:
        hits = patterns.intersection(preferred)
        if hits:
            score += 1.0 + 0.25 * (len(hits) - 1)       # предпочтение пользователя
    if patterns - context["used_patterns"]:
        score += 0.06                                  # новизна паттерна
    if primary:
        if primary == context["last_primary"]:
            score -= 0.45                              # повтор подряд
        if context["counts"].get(primary, 0) >= 2:
            score -= 0.25                              # частый паттерн
        if primary in PUSH_PATTERNS and context["push"] < context["pull"]:
            score += 0.12
        if primary in PULL_PATTERNS and context["pull"] < context["push"]:
            score += 0.12
        if primary in KNEE_PATTERNS and context["knee"] < context["hip"]:
            score += 0.10
        if primary in HIP_PATTERNS and context["hip"] < context["knee"]:
            score += 0.10
    return score
```

- После подбора упражнений **жадная перестановка `_balance_order`** исключает одинаковый ведущий паттерн или целевую мышцу в соседних позициях (сортирует кандидатов по приоритету: другой паттерн, другая мышца, similarity, id).
- Блок **растяжки** формируется из упражнений с `Type == 'Stretching'` **или** паттерном `mobility_stretch` при сохранении всех ограничений `SafetyFilter`.

---

## 4. Изменения в API и интерфейсах

### Backend API
- `GET /api/workouts/form-data` возвращает 14 паттернов с русскими подписями (`id`, `label_ru`).
- `POST /api/workouts/generate` принимает `preferred_patterns`; в ответе у каждого упражнения есть паттерны с `confidence` и `is_verified`.
- Публичный каталог: `GET /api/exercises` (поиск `q`, фильтры `body_part`, `equipment`, `pattern`, пагинация `skip`/`limit` с `Content-Range`), `GET /api/exercises/{id}`.
- Админка: `GET/POST/PUT /api/admin/exercises`, `PUT /api/admin/exercises/{ex_id}/patterns` (ручная верификация), `POST /api/admin/exercises/{ex_id}/reclassify` (пересчёт моделью), фильтр по паттерну.
- Автоматическая классификация при создании упражнения; ручное подтверждение (`is_verified = true`) и пересчёт моделью (`is_verified = false`).

### Frontend (Next.js 16.2.6, React 19.2.6)
- На экране генератора — выбор предпочтительных паттернов (`preferred_patterns`, 14 вариантов).
- Карточки плана и заминки — цветные бейджи с русскоязычными названиями и **процентом уверенности модели**, восстановленные описания техники.

### Admin (react-admin)
- Фильтр списка упражнений по любому из 14 паттернов.
- Отображение источника описания (`desc_source`).
- Визуальное разделение тегов: **зелёные** — подтверждённые (`is_verified = true`), **серые** — модельные предсказания.
- Компонент **`PatternEditor`**: добавить/удалить паттерн, сохранить подтверждённую разметку, запустить пересчёт моделью после уточнения описания.

Скриншоты ниже сняты с запущенного приложения на демо-аккаунтах (`Demo Athlete`, `Demo Coach`) и не содержат персональных данных.

| Генератор тренировок | Каталог упражнений в админке |
| --- | --- |
| ![Генератор тренировок](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/ui_generator.png) | ![Каталог упражнений в админке](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/ui_admin.png) |
| `ui_generator.png` — настройка профиля, предпочтительные паттерны и план с бейджами уверенности | `ui_admin.png` — каталог, отфильтрованный по паттерну «Горизонтальная тяга» |

| Профиль и история тренировок | Редактор паттернов (`PatternEditor`) |
| --- | --- |
| ![Профиль и история тренировок](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/ui_profile.png) | ![Редактор паттернов](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/ui_admin_editor.png) |
| `ui_profile.png` — история с раскрывающимся планом и пропущенными упражнениями | `ui_admin_editor.png` — добавление/удаление паттернов, ручное подтверждение и пересчёт моделью |

| Вход в аккаунт | Слова сложности (динамическая конфигурация) |
| --- | --- |
| ![Вход в аккаунт](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/ui_login.png) | ![Слова сложности](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/ui_admin_difficulty.png) |
| `ui_login.png` — форма JWT-авторизации (регистрация: `ui_register.png`) | `ui_admin_difficulty.png` — маркеры сложности и штрафные модификаторы |

**Полный план тренировки и заминка:**

![План тренировки и заминка](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/ui_generator_plan.png)

*`ui_generator_plan.png` — все упражнения плана с паттернами и уверенностью модели, кнопки «Заменить (Скип)» и оценки 1–10, блок заминки.*

Дополнительно в `docs/images/`: `ui_generator_full.png` (вся страница генератора), `ui_register.png` (регистрация), `ui_admin_settings.png` (веса алгоритма `weight_body` / `weight_equip` / `weight_level`).

---

## 5. Аудит базы после заполнения

| Показатель | Значение |
| --- | ---: |
| Покрытие упражнений паттернами | **100%** (2 909 / 2 909), 0 упражнений без меток |
| Назначений в `exercise_movement_patterns` | **4 421** (`model_version = tfidf_logreg_v1`) |
| Среднее число паттернов на упражнение | **1.52** |
| Диапазон числа паттернов (production-пороги) | от **1 до 5** (в production независимые пороги не ограничены сверху четырьмя метками) |

**Чаще всего модель предсказала:** `knee_dominant` (596), `local_isolation` (543), `explosive_plyometric` (503), `core_anti_movement` (405), `horizontal_push` (404). **Реже всего:** `horizontal_pull` (150), `vertical_pull` (108).

> Расхождение с таблицей распределения ручной разметки (раздел «Таксономия и данные») объясняется влиянием калиброванных порогов $t_k$ и отсутствием жёсткого ограничения сверху на число одновременно сработавших классификаторов.

---

## 6. Задержки и проверка классификатора

### Задержка операций серверного API (CPU, TestClient)

| Операция / маршрут | p50, мс | p95, мс | Примечание |
| --- | ---: | ---: | --- |
| Загрузка модели при старте (`lifespan`) | 292.8 | 322.4 | Однократно при запуске сервера |
| `classifier.classify()` | **7.74** | 9.58 | Одиночный вызов, scikit-learn 1.9.1 |
| `GET /api/exercises?pattern=knee_dominant` | 12.1 | 14.1 | Фильтрация каталога по паттерну + загрузка связей |
| `POST /api/admin/exercises` | 24.1 | 74.4 | Создание упражнения, классификация, запись в БД |
| `POST /api/workouts/generate` | 147.9 | 543.9 | Полный цикл генерации плана и сохранения истории |

Вызов классификатора занимает менее 10 мс; основное время генерации приходится на матрицы сходства `TemplateEngine` и транзакции записи истории, при этом ответ укладывается в рамки интерактивного веб-запроса.

### Live demo на 8 контрольных упражнениях
По 100 последовательных вызовов после прогрева (`live_demo_8.py`): среднее время **7.064 мс** (от 6.647 до 8.573 мс), резервное правило не потребовалось ни разу.

| Упражнение (row_idx) | Источник описания | Истинные метки | Предсказанные метки (уверенность) | Среднее время, мс |
| --- | --- | --- | --- | ---: |
| Push-press (1795) | original | `vertical_push`, `explosive_plyometric` | `vertical_push` (0.96), `explosive_plyometric` (0.67), `horizontal_push` (0.55) | 7.040 |
| Single-leg depth squat (1775) | original | `knee_dominant`, `lunge_unilateral` | `knee_dominant` (0.94), `lunge_unilateral` (0.88) | 6.692 |
| Sledgehammer swing (96) | original | `hip_dominant`, `explosive_plyometric` | `explosive_plyometric` (0.83), `hip_dominant` (0.64) | 6.647 |
| Dumbbell farmer's walk (1192) | original | `core_anti_movement`, `carry_locomotion` | `carry_locomotion` (0.97), `core_anti_movement` (0.89) | 8.573 |
| Toe Touchers (220) | original | `core_flexion_ext` | `core_flexion_ext` (0.97) | 6.714 |
| FYR2 Banded Frog Pump (6) | gemini_search | `hip_dominant` | `hip_dominant` (0.87) | 6.848 |
| Incline Dumbbell Curl – Gethin Variation (766) | original | `local_isolation` | `local_isolation` (0.98) | 6.731 |
| Barbell Ab Rollout – On Knees (9) | original | `core_anti_movement` | `core_anti_movement` (0.86) | 7.267 |

**7 из 8** предсказаний полностью совпали с эталоном (у Push-press добавилась лишняя метка `horizontal_push` 0.55 при пороге 0.40). Модель корректно справилась с тремя показательными случаями: `Toe Touchers` распознано как `core_flexion_ext` вопреки ошибочному `Type=Stretching`; `Barbell Ab Rollout` отнесено к `core_anti_movement` вопреки `Is_Compound=0`; для `FYR2 Banded Frog Pump` верный `hip_dominant` определён благодаря обогащённому описанию.

---

## 7. Симуляция: 600 профильных анкет × 3 режима = 1 800 планов

**Дизайн** (`eval_stage5_integration.py`, `RANDOM_SEED = 42`):
- **600 анкет**, стратифицированных по **15 ячейкам** (3 уровня × 5 длительностей: 30, 45, 60, 90, 120 мин; по 40 анкет в каждой).
- **14 комбинаций целевых мышц**, **4 профиля инвентаря**, **5 профилей травм**, **4 тренировочные цели** (`strength`, `hypertrophy`, `conditioning`, `mobility`), задающие синтетические `preferred_patterns`.
- Каждая анкета прогонялась через три варианта генератора:
 - **`legacy`** — исходная логика без паттернов;
 - **`pattern_balance`** — балансировка по паттернам без пользовательских предпочтений;
 - **`pattern_preferred`** — балансировка с учётом предпочтительных паттернов.

### Сводные показатели (по 600 анкетам на режим)

| Режим генератора | Уникальных паттернов | Доля дубликатов | Соседние повторы | Разница жим/тяга | Разница колено/таз | Попадания в предпочтения | Сред. время, мс | p95 времени, мс | Растяжка: mobility hits |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `legacy` (без паттернов) | 3.647 | 0.331 | 1.017 | 1.380 | 0.450 | 4.170 | 59.13 | 129.8 | 1.680 |
| `pattern_balance` (баланс) | **5.123** | **0.202** | **0.042** | **0.738** | **0.227** | 3.735 | 98.86 | 215.7 | 1.960 |
| `pattern_preferred` (с предпочтениями) | 4.887 | 0.374 | 0.213 | 1.330 | 0.350 | **7.398** | 134.00 | 282.2 | **2.005** |

Все **1 800 генераций успешны** (100% заполнение слотов и покрытие целевых мышц, **0 нарушений `SafetyFilter`**) во всех трёх режимах.

![Сводка по трём режимам генератора](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/table_generator_modes.png)

### Парные сравнения (bootstrap 95% ДИ, 1 000 итераций, 600 пар)

| Переход режимов | Метрика | Средняя разность | 95% ДИ | Относительный эффект |
| --- | --- | ---: | --- | ---: |
| `legacy → pattern_balance` | Уникальные паттерны | **+1.477** | [+1.343; +1.608] | **+40.5%** |
| `legacy → pattern_balance` | Доля дубликатов паттернов | **−0.130** | [−0.143; −0.117] | **−39.2%** |
| `legacy → pattern_balance` | Соседние повторы ведущего паттерна | **−0.975** | [−1.100; −0.855] | **−95.9%** |
| `legacy → pattern_balance` | Дисбаланс жим/тяга | **−0.642** | [−0.748; −0.530] | **−46.5%** |
| `legacy → pattern_balance` | Дисбаланс колено/таз | **−0.223** | [−0.288; −0.165] | **−49.6%** |
| `legacy → pattern_balance` | Покрытие семейств паттернов | +0.121 | [+0.110; +0.133] | +35.0% |
| `legacy → pattern_balance` | Время генерации, мс | +39.73 | [+37.37; +42.18] | +67.2% |
| `legacy → pattern_balance` | Попадания в предпочтения | −0.435 | [−0.543; −0.330] | −10.4% |
| `pattern_balance → pattern_preferred` | Попадания в предпочтения | **+3.663** | [+3.408; +3.930] | **+98.1%** |
| `pattern_balance → pattern_preferred` | Доля дубликатов паттернов | +0.172 | [+0.161; +0.185] | +85.5% |
| `pattern_balance → pattern_preferred` | Дисбаланс жим/тяга | +0.592 | [+0.500; +0.692] | +80.1% |
| `pattern_balance → pattern_preferred` | Время генерации, мс | +35.14 | [+32.93; +37.60] | +35.5% |

**Срезы по уровню (по 200 анкет):**

| Уровень | Режим | Доля дубликатов | Жим/тяга | Колено/таз | Попадания в предпочтения |
| --- | --- | ---: | ---: | ---: | ---: |
| Beginner | legacy / balance / preferred | 0.345 / 0.221 / 0.386 | 1.410 / 0.785 / 1.420 | 0.500 / 0.195 / 0.340 | 4.330 / 4.000 / 7.800 |
| Intermediate | legacy / balance / preferred | 0.345 / 0.224 / 0.400 | 1.590 / 0.840 / 1.385 | 0.435 / 0.240 / 0.350 | 4.765 / 4.195 / 8.100 |
| Expert | legacy / balance / preferred | 0.304 / 0.160 / 0.335 | 1.140 / 0.590 / 1.185 | 0.415 / 0.245 / 0.360 | 3.415 / 3.010 / 6.295 |

**Срезы по длительности (по 120 анкет):** эффект балансировки растёт с длительностью — доля дубликатов в `pattern_balance` vs `legacy`: 30 мин — 0.000 / 0.000; 45 мин — 0.088 / 0.226; 60 мин — 0.209 / 0.386; 90 мин — 0.282 / 0.464; 120 мин — **0.428 / 0.581**; разница жим/тяга при 120 мин — **1.075 vs 2.308**.

### Инженерный компромисс `pattern_preferred`
Когда пользователь явно задаёт целевые паттерны, их приоритет в формуле повышает попадания в предпочтения почти вдвое (**+98.1%**: 3.735 → 7.398), закономерно снижая нейтральное разнообразие (дубликаты 0.202 → 0.374) и увеличивая время генерации. Это осознанный обмен «баланс → следование предпочтениям», а не регрессия.

### Пример плана до и после интеграции

Контрольный профиль: `Intermediate`, 60 минут, `Chest + Middle Back`, предпочтительные паттерны `horizontal_pull`, `vertical_pull`, `core_anti_movement`.

| Позиция / показатель | До интеграции (без предпочтений) | После интеграции (баланс + предпочтения) |
| --- | --- | --- |
| Упражнение 1 | Clapping Push-Up (`horizontal_push` 97%, `explosive_plyometric` 87%) | Clapping Push-Up (`horizontal_push` 97%, `explosive_plyometric` 87%) |
| Упражнение 2 | Mixed Grip Chin (`vertical_pull` 95%) | Mixed Grip Chin (`vertical_pull` 95%) |
| Упражнение 3 | MetaBurn Pike Push-Up (`vertical_push` 78%, `core_anti_movement` 72%) | Holman Hand-Elevated Push-Up with Hand Row (`horizontal_push` 67%, `core_anti_movement` 64%, `horizontal_pull` 57%) |
| Упражнение 4 | Rhomboids SMR (`mobility_stretch` 96%) | TBS Pull-Up (`vertical_pull` 96%) |
| Упражнение 5 | MetaBurn Push-Up To Frogger (`horizontal_push` 94%, `knee_dominant` 91%) | MetaBurn Pike Push-Up (`vertical_push` 78%, `core_anti_movement` 72%) |
| Растяжка | UNS Foam Roll Pecs, Spinal Stretch | UNS Foam Roll Pecs, Rhomboids SMR |
| Баланс жим / тяга | 3 / 1 | **3 / 2** |
| Попаданий в предпочтения | 3 | **5** |
| Последовательность ведущих паттернов | жим, тяга, жим, мобильность, жим | **жим, тяга, жим, тяга, жим** |

В обновлённом плане самомассаж `Rhomboids SMR` переместился из основного силового блока в растяжку, увеличилось число тяговых движений и обеспечено строгое чередование жимов и тяг.

### Дополнительные showcase-планы из отчёта
В [`stage_05_integration_report.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_05_integration_report.md) разобраны 4 показательных анкеты. Например, **P0321** (`Intermediate`, 60 мин, `Chest + Middle Back`, цель `strength`, инвентарь `mixed`, травмы `knee_shoulder`):
- `legacy`: 5 упражнений, push/pull 3/2, дубликаты 0.40, ведущие паттерны `push → pull → push → vertical_pull → push`;
- `pattern_balance`: 5 упражнений, push/pull 2/2, дубликаты 0.17, `Swimming` (`carry_locomotion` 91%) вместо третьего жима;
- `pattern_preferred`: push/pull 2/2, preferred-hits **8** (было 4), в плане появляются `core_anti_movement` и многопаттерновые упражнения.

---

## 8. Ограничения интеграционного исследования

- Оценивается **структурная сбалансированность** планов по предсказанным паттернам, а не физиологический тренировочный эффект (это не RCT).
- `preferred_patterns` — синтетические предпочтения по цели и мышечной группе, а не ответы реальных пользователей.
- Часть анкет с травмами и ограниченным инвентарём может иметь меньше кандидатов — это отражено в `success_rate` и `slot_fulfillment`.
- Ошибки классификатора наследуются метриками планов.

---

## 9. Выводы по главе 3

- Все **13 тестов pytest** на момент сдачи пройдены; сборка Next.js без ошибок; классификация одного упражнения в FastAPI — **7.74 мс p50**; live demo на 8 примерах подтвердило устойчивость к искажённым исходным признакам.
- На **600 анкетах** (1 800 планов) при **0 нарушениях безопасности** `pattern_balance` снизил дубли паттернов на **39.2%**, соседние повторы — на **95.9%**, дисбаланс жим/тяга — на **46.5%**, колено/таз — на **49.6%**.
- `pattern_preferred` повышает попадания в предпочтения на **98.1%** за счёт осознанного снижения нейтрального разнообразия.
- Интерфейсы Next.js и react-admin обеспечивают визуализацию уверенности модели и ручную верификацию; модуль — готовая база для переработки `SafetyFilter` и объяснений в дипломной работе.

**Материалы:** [`stage_05_integration_report.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_05_integration_report.md) · [`stage_05_balance_listing.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_05_balance_listing.md) · `research/artifacts/tables/stage_05_integration_*.csv` · `research/artifacts/tables/live_demo_8.json`.
