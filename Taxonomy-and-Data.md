# Таксономия 14 паттернов и подготовка данных

![Data](https://img.shields.io/badge/данные-2909%20упражнений%20·%203%20сплита-0984E3?style=flat-square)
![Labels](https://img.shields.io/badge/метки-14%20паттернов%20·%204153%20назначения-6C5CE7?style=flat-square)
![Coverage](https://img.shields.io/badge/покрытие%20описаниями-97.0%25-00B894?style=flat-square)

> Эта страница объединяет главу 1 курсовой работы 4 курса и отчёты `stage_01`–`stage_03`: как из шумного датасета на 2 909 упражнений получился чистый multi-label датасет с 14 биомеханическими паттернами.

---

## 1. Таксономия 14 биомеханических паттернов

Классическая схема из 7–9 базовых паттернов не покрывает датасет: 660 упражнений на мышцы живота с разной механикой, 147 записей `Stretching`, 97 `Plyometrics`, крупный массив односуставных упражнений на бицепс, трицепс, голень, дельты и шею. Генератору `TemplateEngine` также нужны отдельные метки для изоляции и растяжки. Поэтому принята таксономия из **14 паттернов**, зафиксированная в [`ANNOTATION_GUIDE.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/ANNOTATION_GUIDE.md).

| № | Код паттерна | Наименование в системе | Группа баланса | Рабочее определение и якорные примеры |
| ---: | --- | --- | --- | --- |
| 1 | `knee_dominant` | Доминирование колена | `KNEE_PATTERNS` | Активное сгибание/разгибание коленного сустава (приседания, жим ногами, Leg Extension) |
| 2 | `hip_dominant` | Доминирование таза | `HIP_PATTERNS` | Разгибание/сгибание бедра, работа задней цепи (становая, румынская тяга, Hip Thrust, Leg Curl) |
| 3 | `lunge_unilateral` | Выпад / одностороннее | `LOWER_BODY_PATTERNS` | Односторонняя опора ноги или разножка (выпады, Bulgarian Split Squat, Step-Up, Single-Leg RDL) |
| 4 | `horizontal_push` | Горизонтальный жим | `PUSH_PATTERNS` | Отталкивание или сведение рук перед корпусом (Bench Press, Push-Up, Dumbbell Fly) |
| 5 | `vertical_push` | Вертикальный жим | `PUSH_PATTERNS` | Жим или выталкивание веса вверх над головой (Overhead Press, Push-Press, Thruster) |
| 6 | `horizontal_pull` | Горизонтальная тяга | `PULL_PATTERNS` | Тяга к корпусу в горизонтальной плоскости (Bent-Over Row, Seated Row, Face Pull) |
| 7 | `vertical_pull` | Вертикальная тяга | `PULL_PATTERNS` | Тяга сверху вниз или подтягивание (Pull-Up, Chin-Up, Lat Pulldown, Pullover) |
| 8 | `core_flexion_ext` | Сгибание/разгибание корпуса | общая | Динамическое изменение угла между тазом и грудной клеткой (Crunch, Sit-Up, Back Extension) |
| 9 | `core_anti_movement` | Анти-движение корпуса | общая | Изометрическое сопротивление сгибанию, ротации или наклону (Plank, Pallof Press, Ab Wheel Rollout) |
| 10 | `rotation_spiral` | Ротация / спираль | общая | Динамическое вращение туловища вокруг оси или по диагонали (Russian Twist, Woodchopper, Bicycle Crunch) |
| 11 | `carry_locomotion` | Переноска / локомоция | общая | Циклическое перемещение тела с отягощением или без него (Farmer's Walk, Sled Push, Bear Crawl) |
| 12 | `explosive_plyometric` | Взрывное / плиометрика | общая | Взрывной импульс, фаза полёта, резкое ускорение (Box Jump, Snatch, Clean & Jerk, Kettlebell Swing) |
| 13 | `mobility_stretch` | Мобильность / растяжка | общая | Развитие гибкости, подвижности суставов, самомассаж (Hamstring Stretch, Foam Roll, Shoulder Dislocate) |
| 14 | `local_isolation` | Локальная изоляция | общая | Односуставная работа локальной группы (Curl, Triceps Pushdown, Lateral Raise, Calf Raise, Shrug) |

![Функциональные группы таксономии](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/table_target_taxonomy.png)

*Функциональные группы таксономии: нижняя часть тела, верхняя часть тела, кор и перемещение, специальные метки.*

### Методические правила

1. **`local_isolation` и `mobility_stretch` выделены отдельно:** при 73.0% записей с `Is_Compound = 0` это отсекает односуставные движения от планок и прыжков, а `mobility_stretch` заменяет ненадёжный флаг `Type = Stretching` при подборе растяжки.
2. **Модификаторы `lunge_unilateral` и `explosive_plyometric`** ставятся вместе с основным паттерном (например, выпрыгивания из приседа → `knee_dominant + explosive_plyometric`).
3. **Работа корпуса разделена на три паттерна:** динамические скручивания (`core_flexion_ext`), статическое удержание (`core_anti_movement`), вращения (`rotation_spiral`).
4. **От 1 до 4 меток:** хотя бы одна метка обязательна; лимит 4 не даёт подменять механику перечислением второстепенных мышц.
5. **Текст важнее метаданных:** если `Desc`/`Title` противоречат `Type`/`BodyPart`/`Is_Compound`, истинной считается механика из текста; расхождение фиксируется в `annotation_notes` с префиксом `noise:`, для нехватки информации — пометки `conf=medium` / `conf=low`.

### Эталонные правила разметки пограничных и составных случаев

| Упражнение / категория | Принятое правило таксономии | Целевые метки |
| --- | --- | --- |
| Push-press (row_idx=1795) | Короткий подсед ногами — вспомогательный импульс, `knee_dominant` не ставится | `vertical_push`, `explosive_plyometric` |
| Thruster | Полноамплитудный присед и жим вверх равнозначны | `knee_dominant`, `vertical_push` |
| Kettlebell Swing | Взрывное разгибание бедра без приседа | `hip_dominant`, `explosive_plyometric` |
| Leg Extension / Leg Curl | Односуставное движение с выраженным коленным/тазовым вектором | `knee_dominant` / `hip_dominant` + `local_isolation` |
| Dumbbell Fly, Cable Crossover, Pec Deck | Сведения на грудные относятся к плоскости горизонтального жима (без `local_isolation`) | `horizontal_push` |
| Reverse Fly, Shrug, Upright Row, Curl | Локальная работа на задние дельты, трапеции и руки (не тяга и не жим) | `local_isolation` |
| Plank with Hand Tap, Stir-The-Pot | Корпус удерживает положение против вращения (анти-ротация) | `core_anti_movement` |
| Dumbbell farmer's walk (row_idx=1192) | Хват — сопутствующая нагрузка, в `local_isolation` не выделяется | `carry_locomotion`, `core_anti_movement` |
| Статические растяжки и миофасциальный релиз | Строго одна метка; вторая допустима только для динамических связок | `mobility_stretch` |

---

## 2. Стратифицированное разбиение

`RANDOM_SEED = 42`. Исходный набор — **2 909 упражнений** (`row_idx` 0…2908), три непересекающиеся выборки:

| Выборка | Строк | Доля | Назначение |
| --- | ---: | ---: | --- |
| `gold_dev` | **150** | 5.2% | Подбор индивидуальных порогов `t_k` и анализ ошибок |
| `gold_test` | **300** | 10.3% | Единственный итоговый замер качества; изолирована от обучения, выбора гиперпараметров и порогов |
| `silver_pool` | **2 459** | 84.5% | Основная обучающая выборка (полуавтоматическая разметка) |
| **Итого** | **2 909** | **100%** | |

**Баланс по наличию исходного описания `has_desc` — строго 50/50 в gold:**

| `has_desc` | Исходный | `gold_dev` | `gold_test` | `silver_pool` |
| --- | ---: | ---: | ---: | ---: |
| `False` (описания не было) | 1 550 | 75 | 150 | 1 325 |
| `True` (описание было) | 1 359 | 75 | 150 | 1 134 |

- Редкие страты (`Neck` — 8, `Expert` — 13, `Strongman` — 22) распределялись вручную: пропорционально с минимальной квотой 1 и перераспределением излишка (без `train_test_split(stratify=...)`).
- **Покрытие `BodyPart`:** `gold_dev` — 15/17, `gold_test` — 17/17, объединённый gold — 17/17, `silver_pool` — 17/17.
- Инварианты проверены: нет пересечений по `row_idx` и `Title`, сумма 2 909, все `row_idx` 0…2908 на месте.
- Файлы: `research/data/splits/{gold_dev,gold_test,silver_pool,silver_labeled}.csv`, `research/data/processed/all_exercises_labeled.csv`.

### Почему исходные метаданные нельзя использовать как эталон

![Проблемы метаданных исходного датасета](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/table_metadata_problems.png)

*Четыре проблемы исходного датасета: нет описаний, смещение `Is_Compound`, шум метаданных, ограниченность исходной таксономии.*

---

## 3. Гибридный конвейер обогащения описаний

У 1 550 из 2 909 упражнений (**53.3%**) описание отсутствовало. Конвейер из четырёх шагов восстановил **1 463 описания (94.4%)** и поднял покрытие до **2 822 / 2 909 (97.0%)**.

```mermaid
flowchart TD
    A["Пустые Desc: 1 550<br/>silver_pool 1 325 · gold 225"] --> B["1 · free-exercise-db (876 упражнений)<br/>difflib.SequenceMatcher: ≥ 0.90 или ≥ 0.84<br/>при совпадении BodyPart + Equipment"]
    B -->|"390 (349 точных + 41 нечёткое)"| G["Заполнено"]
    B -->|"935 осталось"| C["2 · LLM-восстановление<br/>батчи по 40, изолированные агенты<br/>без шаблонов и упоминания 14 паттернов"]
    C -->|"827 (llm_composed)"| G
    C -->|"108 неуверенных (< 85%)"| D["3 · Веб-поиск ddgs<br/>108 запросов: 51 непустой, 55 пустых, 2 таймаута"]
    D -->|"25 (ddgs_web)"| G
    D -->|"83 без надёжных данных"| E["not_found"]
```

### Воронка обогащения `silver_pool`

| Показатель | Значение |
| --- | ---: |
| Пустых `Desc` в `silver_pool` | 1 325 |
| Найдено в `free_exercise_db` | **390** (349 точных + 41 нечёткое) |
| Восстановлено LLM (`llm_composed`) | **827** |
| Найдено через веб-поиск (`ddgs_web`) | **25** |
| **Всего найдено описаний** | **1 242** |
| `not_found` (проверено, надёжного описания нет) | 83 |
| Итоговый охват `silver_pool` | **93.7%** (с учётом 1 134 исходных — **96.6%**) |

**Защиты от ложных совпадений:** запрет антонимичных модификаторов (`incline/decline`, `barbell/dumbbell`), запрет потери паттернообразующих слов (`jump`, `split`, `plyo`, `isometric`), проверка совпадения содержательных токенов. Записи `gold_*` и `free_exercise_db` не перезаписывались; перед слиянием делались бэкапы кэша.

**LLM-восстановление:** системные инструкции запрещали шаблонные формулировки и любое упоминание 14 паттернов — чтобы исключить утечку разметки в текст описания. При уверенности менее 85% агент обязан был отправить запись на веб-поиск (`ddgs`); 55 запросов вернули пустые результаты, 2 — таймауты.

**Gold и итог:** в `gold_dev` восстановлено 74 из 75 пустых описаний, в `gold_test` — 147 из 150; каждое описание gold и спорные случаи silver просмотрены и отредактированы человеком. Итого найдено **1 463 / 1 550 (94.4%)** → покрытие **2 822 / 2 909 (97.0%)**. В `silver_labeled.csv` поле `desc_source`: `original` 1 134, `llm_composed` 827, `free_exercise_db` 390, `ddgs_web` 25, `not_found` 83.

---

## 4. Разметка: человек + LLM (Generator–Critic)

### Gold (`gold_dev` + `gold_test`) — человек
- Разработано локальное веб-приложение **`annotator_app.py`** (описание, перевод, метаданные и 14 меток) и инструмент пакетной разметки/эвристического аудита **`batch_labeler.py`**.
- Автор вручную разметил и обогатил эталонные выборки; ранние батчи Gold проходили через пакетную LLM-разметку с последующим аудитом (в истории репозитория — `gemini_batch`), итоговая разметка gold подтверждена человеком.

### Silver (`silver_pool`, 2 459) — DeepSeek V4.1 Flash 1017, «Генератор → Критик»
- **Генератор:** 55 батчей по 45 упражнений (последний — 29), 11 волн изолированных субагентов; размечены все **2 459 / 2 459 (100%)**, 0 невалидных строк, 0 повторов.
- **Эвристический аудит** выделил **152 подозрительные записи**.
- **Критик** проверил все 152, подтвердил 132 и исправил **20** (0.81% от 2 459; преимущественно удаление 4-й второстепенной метки и пограничные кейсы вроде `Dumbbell Halo` → `mobility_stretch`). Все подозрительные случаи дополнительно рассмотрены человеком.

| Причина срабатывания аудита | Строк |
| --- | ---: |
| `compound_only_isolation` (`Is_Compound=1` с единственной меткой `local_isolation`) | 84 |
| `four_labels` (4 метки) | 26 |
| `stretching_not_mobility` (`Type=Stretching` без `mobility_stretch`) | 15 |
| `press_keyword_local_isolation` | 13 |
| `isolation_keyword_compound` | 12 |
| `lunge_without_leg_driver` | 4 |
| `pulse_good_morning_explosive` | 3 |

**Финальная валидация** (`validate_all_labels.py`): все **2 909** строк размечены, 0 пустых ячеек, 0 строк без меток; 297 информационных эвристических флагов (в основном шумовые `Is_Compound`/`Type`) не блокируют валидацию. Итоговый файл — **`all_exercises_labeled.csv` (2 909 × 28)**.

---

## 5. Распределение меток

| Код паттерна | `gold_dev` (N=150) | `gold_test` (N=300) | `silver_labeled` (N=2 459) | Всего (N=2 909) | Доля, % |
| --- | ---: | ---: | ---: | ---: | ---: |
| `knee_dominant` | 34 | 65 | 503 | **602** | 20.69 |
| `hip_dominant` | 20 | 26 | 273 | **319** | 10.97 |
| `lunge_unilateral` | 14 | 24 | 205 | **243** | 8.35 |
| `horizontal_push` | 24 | 46 | 306 | **376** | 12.93 |
| `vertical_push` | 10 | 19 | 176 | **205** | 7.05 |
| `horizontal_pull` | 8 | 15 | 120 | **143** | 4.92 |
| `vertical_pull` | 4 | 10 | 92 | **106** | 3.64 |
| `core_flexion_ext` | 17 | 31 | 258 | **306** | 10.52 |
| `core_anti_movement` | 16 | 51 | 334 | **401** | 13.78 |
| `rotation_spiral` | 8 | 20 | 123 | **151** | 5.19 |
| `carry_locomotion` | 6 | 18 | 82 | **106** | 3.64 |
| `explosive_plyometric` | 31 | 54 | 330 | **415** | 14.27 |
| `mobility_stretch` | 12 | 19 | 174 | **205** | 7.05 |
| `local_isolation` | 24 | 53 | 498 | **575** | 19.77 |

![Распределение 14 меток паттернов по выборкам](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/fig_label_distribution_by_split.png)

*Распределение 14 паттернов по `gold_dev`, `gold_test` и `silver_labeled`.*

**Наблюдения:**
- Распределения между train и контрольными выборками согласованы, но выражен **дисбаланс классов**: от 20.69% (`knee_dominant`) и 19.77% (`local_isolation`) до 3.64% (`vertical_pull`, `carry_locomotion`).
- Всего проставлено **4 153 метки**: 1 метка — у 66.41% записей, 2 — у 24.85%, 3 — у 8.28%, 4 — у 0.45%. Среднее число меток: `gold_dev` 1.52 · `gold_test` 1.50 · `silver_labeled` 1.41.
- Самые частые совместные пары в эталонной выборке (450 строк): `explosive_plyometric + knee_dominant` (45 случаев) и `knee_dominant + lunge_unilateral` (32).

---

## 6. Воспроизведение и артефакты

```bash
python research/scripts/prepare_gold_splits.py
python research/scripts/prepare_silver_enrich_batches.py
python research/scripts/validate_and_merge_silver.py
python research/scripts/validate_all_labels.py
```

| Артефакт | Путь в репозитории |
| --- | --- |
| Сплиты | `research/data/splits/` (`gold_dev.csv`, `gold_test.csv`, `silver_pool.csv`, `silver_labeled.csv`) |
| Объединённый датасет 2 909 × 28 | `research/data/processed/all_exercises_labeled.csv` |
| Отчёт по сплитам | [`research/reports/stage_01_data_split_report.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_01_data_split_report.md) |
| Отчёт по обогащению | [`research/reports/stage_02_enrichment_report.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_02_enrichment_report.md) |
| Отчёт по free-exercise-db | [`research/reports/stage_02_free_db_matching.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_02_free_db_matching.md) |
| Отчёт критика | [`research/reports/stage_03_silver_critic_report.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_03_silver_critic_report.md) |
| Аудит разметки | [`research/reports/stage_03_labeling_audit.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_03_labeling_audit.md) |
| Журнал пайплайна | [`research/PIPELINE_LOG.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/PIPELINE_LOG.md) |
| Руководство по разметке | [`research/ANNOTATION_GUIDE.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/ANNOTATION_GUIDE.md) |

**Дальше:** [Бенчмарк 20 моделей](Model-Benchmark) → [Интеграция и симуляция](Integration-and-Simulation).
