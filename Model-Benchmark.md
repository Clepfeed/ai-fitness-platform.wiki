# Эксперименты: 20 конфигураций, абляция и выбор production-модели

![Benchmark](https://img.shields.io/badge/эксперимент-20%20конфигураций%20·%204%20семейства-6C5CE7?style=flat-square)
![Winner](https://img.shields.io/badge/Macro--F1-0.8727-00B894?style=flat-square)
![Latency](https://img.shields.io/badge/CPU%20p50-4.01%20мс-E17055?style=flat-square)

> Вся экспериментальная часть курсовой работы 4 курса: протокол, метрики, 20 конфигураций, абляция обогащения и метаданных, доверительные интервалы, задержки, поклассовый анализ, ошибки, нейросети на Colab T4 и слепой бенчмарк DeepSeek.

---

## 1. Протокол оценки

- `train` = `silver_labeled` (**2 459**), `dev` = `gold_dev` (**150**), `test` = `gold_test` (**300**). `RANDOM_SEED = 42`.
- Пороги $t_k$ подбираются **только на `gold_dev`** (сетка 0.15…0.85, шаг 0.02) по F1 каждого класса.
- `gold_test` не использовался для обучения, early stopping, подбора порогов и гиперпараметров; итоговый замер — однократный.
- **LLM-бенчмарк слепой:** из `gold_test` выгружены только текст и метаданные, без меток и `annotation_notes`; 300 строк разбиты на 6 изолированных батчей по 50 упражнений. Zero-shot — только определения 14 меток; few-shot — краткий гайд и 22 калиброванных примера из `gold_dev`.
- Проверка ответов LLM: 0 пропущенных строк, 0 пустых предсказаний, 0 неизвестных кодов, 0 строк с >4 метками.

### Аппаратно-программная среда

| Параметр | Локальный стенд (CPU-only) | Облачный стенд (Google Colab T4) |
| --- | --- | --- |
| ОС | Windows 10 (сборка 19045) | Linux 6.6.159+ (x86_64) |
| Процессор / ОЗУ | Intel Core i7-9700 (8 ядер) / 31.9 ГиБ | Виртуальная среда Colab |
| GPU | GTX 1660 SUPER (не использовалась: сборка PyTorch без CUDA) | NVIDIA Tesla T4 (15.6 ГБ) |
| Python | 3.11.9 | 3.13.16 |
| Ключевые библиотеки | scikit-learn 1.5.2, LightGBM 4.7.0, torch 2.15.0, transformers 5.26.0, onnxruntime 1.31.1 | torch 2.14.1+cu130, transformers 5.26.0, onnxruntime 1.32.0 |

### Входные данные моделей

- **Text-only:** строка `"Title. desc_effective"` (или только `"Title"`, если описание было пустым и не восстановлено).
- **Text+Meta:** к тексту добавляются категориальные поля `Type`, `BodyPart`, `Equipment`, `Is_Compound`.
- **Raw vs Enriched:** `Raw` — исходные описания (у 53.3% пусто), `Enriched` — обогащённый `desc_effective` (покрытие 97.0%).

---

## 2. Метрики и критерий выбора

При дисбалансе классов ключевые метрики — **Macro-F1** (равный вес 14 классов), **Micro-F1** и **Example-F1** (средняя F1 по упражнениям):

$$
\text{Macro-F1} = \frac{1}{K}\sum_{k=1}^{K}\frac{2\,TP_k}{2\,TP_k + FP_k + FN_k}, \qquad
\text{Micro-F1} = \frac{2\sum_k TP_k}{2\sum_k TP_k + \sum_k FP_k + \sum_k FN_k},
$$

$$
\text{Example-F1} = \frac{1}{N}\sum_{i=1}^{N}\frac{2\,|Y_i \cap \hat{Y}_i|}{|Y_i| + |\hat{Y}_i|}.
$$

Дополнительно: коэффициент Жаккара по примерам, **Subset Accuracy** (доля полных совпадений набора меток), **Hamming Loss**, ранговые **mAP** и **LRAP**.

### Production-критерий (composite)

Модуль должен работать внутри веб-сервера с минимальной задержкой и без внешних платных сервисов, поэтому итоговый выбор определяется композитной оценкой:

$$
\text{composite} = 0.60 \times \text{Macro-F1} + 0.30 \times \frac{1}{1 + \text{latency}_{ms}/10} + 0.10 \times \text{autonomy},
$$

где $\text{autonomy} = 1$ для локально разворачиваемых моделей и $0$ для внешнего API LLM.

---

## 3. Семейства моделей

| Уровень | Семейство | Состав и гиперпараметры |
| --- | --- | --- |
| **L1** | Разреженные линейные и градиентные | TF-IDF: словесные 1–2-граммы (до 10 000), символьные 3–5-граммы `char_wb` (до 15 000), `sublinear_tf=True`; `OneVsRest(LogisticRegression)` (`C=1.0`, `class_weight=balanced`, `liblinear`), `ClassifierChain`, `LightGBM` (250 деревьев, lr 0.05, 31 лист) |
| **L2A** | Замороженные векторные представления | `BAAI/bge-small-en-v1.5`, 384-мерные эмбеддинги; поверх — `LogisticRegression` или `MLP` (скрытые слои 256 и 128, early stopping) |
| **L2B (CPU)** | Дообучаемые трансформеры | `google/bert_uncased_L-4_H-512_A-8` (BERT-small): CPU-only, 4 эпохи, `max_length=96`, batch 64, lr `3e-5`, weight decay 0.01, `BCEWithLogitsLoss(pos_weight)` с `pos_weight = (N_neg/N_pos).clamp(max=15)`, **Description Dropout 35%**; экспорт в ONNX (opset 17) |
| **L2B (Colab T4)** | GPU-трансформеры | `DistilBERT`, `distilroberta-base`, `BERT-small`: 4 эпохи, `max_length=160` |
| **L3** | Большие языковые модели | `DeepSeek V4.1 Flash 1017`: zero-shot и few-shot (22 примера из `gold_dev`) |

---

## 4. Полная таблица: 20 конфигураций на `gold_test`

| Группа | Модель и конфигурация | dev Macro-F1 | test Macro-F1 | Micro-F1 | Example-F1 | Jaccard | Subset Acc | Hamming | Latency (single), мс | Артефакт, МиБ |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Разреженные | **TF-IDF + LogReg (Enriched Text-only)** | **0.9232** | **0.8727** | **0.8746** | **0.8811** | 0.8421 | 0.7100 | 0.0274 | 4.4620 | 2.2378 |
| Разреженные | TF-IDF + LogReg (Raw Text-only) | 0.9109 | 0.8429 | 0.8584 | 0.8610 | 0.8318 | 0.7367 | 0.0298 | 4.2057 | 2.0093 |
| Разреженные | TF-IDF + LightGBM (Enriched Text+Meta) | 0.9041 | 0.8585 | 0.8637 | 0.8656 | 0.8281 | 0.7067 | 0.0283 | 23.2655 | 7.3662 |
| Разреженные | TF-IDF + LogReg (Raw Text+Meta) | 0.8776 | 0.8196 | 0.8322 | 0.8517 | 0.8103 | 0.6867 | 0.0357 | 6.5624 | 2.0071 |
| Разреженные | TF-IDF + LogReg (Enriched Text+Meta) | 0.8683 | 0.8206 | 0.8268 | 0.8312 | 0.7867 | 0.6433 | 0.0369 | 6.7768 | 2.2396 |
| Разреженные | TF-IDF + ClassifierChain (Enriched Text+Meta) | 0.8657 | 0.8025 | 0.8156 | 0.8192 | 0.7768 | 0.6400 | 0.0393 | 17.3752 | 2.2399 |
| Векторные | Frozen bge-small + MLP (Enriched Text+Meta) | 0.9061 | 0.8429 | 0.8591 | 0.8783 | 0.8397 | 0.7200 | 0.0293 | 38.6946 | 1.4310 |
| Векторные | Frozen bge-small + LogReg (Enriched Text+Meta) | 0.8965 | 0.8033 | 0.8133 | 0.8258 | 0.7744 | 0.6033 | 0.0402 | 41.6992 | 0.0410 |
| Векторные | Frozen bge-small + MLP (Enriched Text-only) | 0.8913 | 0.8282 | 0.8393 | 0.8574 | 0.8151 | 0.6867 | 0.0331 | 33.0536 | 1.4287 |
| Векторные | Frozen bge-small + LogReg (Enriched Text-only) | 0.8632 | 0.7997 | 0.8082 | 0.8205 | 0.7617 | 0.5600 | 0.0424 | 34.4031 | 0.0410 |
| Трансформеры (CPU) | BERT-small (Enriched Text-only) | 0.6917 | 0.6230 | 0.6471 | 0.6505 | 0.5764 | 0.3533 | 0.0774 | 31.5872 | 109.7758 |
| Трансформеры (CPU) | BERT-small (Enriched Text+Meta, ONNX) | 0.6843 | 0.6501 | 0.6589 | 0.6679 | 0.5901 | 0.3633 | 0.0764 | 48.0110 | 115.1740 |
| Трансформеры (T4) | Colab T4: DistilBERT (Enriched Text-only) | 0.8557 | 0.8117 | 0.8120 | 0.8254 | 0.7801 | 0.6300 | 0.0402 | — | — |
| Трансформеры (T4) | Colab T4: DistilBERT (Enriched Text+Meta) | 0.8523 | 0.8041 | 0.8150 | 0.8313 | 0.7833 | 0.6200 | 0.0388 | — | — |
| Трансформеры (T4) | Colab T4: distilroberta-base (Enriched Text-only) | 0.8511 | 0.7465 | 0.7830 | 0.7938 | 0.7478 | 0.6000 | 0.0450 | — | — |
| Трансформеры (T4) | Colab T4: distilroberta-base (Enriched Text+Meta) | 0.8222 | 0.7789 | 0.7933 | 0.8116 | 0.7563 | 0.5733 | 0.0440 | — | — |
| Трансформеры (T4) | Colab T4: BERT-small (Enriched Text-only) | 0.7511 | 0.6712 | 0.6913 | 0.7013 | 0.6483 | 0.4800 | 0.0636 | — | — |
| Трансформеры (T4) | Colab T4: BERT-small (Enriched Text+Meta) | 0.7396 | 0.7007 | 0.7094 | 0.7323 | 0.6708 | 0.4833 | 0.0605 | — | — |
| Языковые модели | DeepSeek Zero-shot (LLM API) | — | **0.9042** | 0.9122 | 0.9217 | 0.8956 | 0.8100 | 0.0183 | — | — |
| Языковые модели | DeepSeek Few-shot (22 примера) | — | 0.8960 | **0.9139** | **0.9220** | **0.8986** | **0.8200** | **0.0179** | — | — |

*Latency single — средний замер одиночного запроса на CPU в общем прогоне (как в таблице 2.2 работы). Выделенный бенчмарк batch=1 после 20 прогревочных вызовов и 300 замеров даёт квантили p50/p95/p99 — см. раздел 6.*

![Основные модели: качество и composite](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/model_comparison_f1_composite_main.png)

*Качество (Macro-F1, Micro-F1) и composite-оценка основных кандидатов на `gold_test` (N=300); зелёным выделен production-выбор.*

![Сравнение семейств моделей](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/fig_2_3_model_family_comparison.png)

*Сравнение семейств моделей по метрикам на `gold_test`.*

### Ключевые наблюдения

- На относительно небольшом обучающем наборе (2 459 строк) и насыщенной терминологией предметной области **линейная модель `TF-IDF + LogReg (Enriched Text-only)`** достигает Macro-F1 **0.8727** и Example-F1 **0.8811**, опережая `LightGBM` (0.8585) и плотные представления `bge-small + MLP` (0.8429).
- **DeepSeek Zero-shot** показал наивысшую точность без обучения (**Macro-F1 0.9042**). Few-shot повысил Subset Accuracy (0.8100 → 0.8200) и Micro-F1 (0.9139), но снизил Macro-F1 до 0.8960 из-за смещения в сторону частых классов.
- **DistilBERT на T4** — лучший GPU-результат (0.8117; dev Macro-F1 0.8557), но без ONNX-артефакта и CPU-замера задержки, поэтому исключён из composite.
- **BERT-small на CPU** за 4 эпохи дал 0.6501 — он остался недообученным (dev Macro-F1 рос до последней эпохи), это нижняя граница качества при выбранном бюджете, а не потолок архитектуры.

---

## 5. Абляционный анализ: обогащение описаний и метаданные

Четыре конфигурации `TF-IDF + OneVsRest(LogReg)` на `gold_test`:

| Конфигурация | dev Macro-F1 | test Macro-F1 | Micro-F1 | Example-F1 | Subset Acc | Hamming | mAP | LRAP |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Raw (Text-only) | 0.9109 | 0.8429 | 0.8584 | 0.8610 | 0.7367 | 0.0298 | 0.9056 | 0.9310 |
| Raw (Text+Meta) | 0.8776 | 0.8196 | 0.8322 | 0.8517 | 0.6867 | 0.0357 | 0.9211 | 0.9389 |
| **Enriched (Text-only)** | **0.9232** | **0.8727** | **0.8746** | **0.8811** | 0.7100 | **0.0274** | **0.9461** | **0.9478** |
| Enriched (Text+Meta) | 0.8683 | 0.8206 | 0.8268 | 0.8312 | 0.6433 | 0.0369 | 0.9260 | 0.9259 |

![Абляция: обогащение описаний и метаданные](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/ablation_raw_vs_enriched.png)

*Слева — вклад обогащения описаний и метаданных для TF-IDF + LogReg; справа — вклад метаданных для BERT-small (Уровень 2Б).*

**Два важных вывода:**
1. **Обогащение описаний полезно.** В режиме Text-only Macro-F1 вырос на **+0.0298** (0.8429 → 0.8727), mAP — на **+0.0405**. На срезах `gold_test` качество на записях с исходным описанием (`has_desc=True`, 150 строк) — **Macro-F1 0.8910**, на изначально пустых (`has_desc=False`, 150 строк) — **0.8611**. Резервное правило «минимум одна метка» сработало на **14 из 300** тестовых строк и подняло Example-F1 с 0.8588 до 0.8811.
2. **Метаданные вредят разреженной модели.** Добавление `Type`/`BodyPart`/`Equipment`/`Is_Compound` к TF-IDF в среднем снижает Macro-F1 на **0.0377** и Example-F1 на **0.0296**: разреженные индикаторы шумных полей провоцируют переобучение линейного классификатора на ложных корреляциях. В плотных моделях (`bge-small + MLP` +0.0147, `BERT-small` +0.0272) метаданные, наоборот, дают небольшой прирост, так как объединяются в единое векторное пространство.

---

## 6. Доверительные интервалы и задержка

Методика: **bootstrap** — 1 000 повторных выборок с возвращением на 300 строках `gold_test`, `RANDOM_SEED = 42`; задержка — **batch=1**, CPU, 20 прогревочных вызовов + 300 замеров.

| Модель | Macro-F1 [95% ДИ] | Micro-F1 [95% ДИ] | p50, мс | p95, мс | p99, мс |
| --- | --- | --- | ---: | ---: | ---: |
| DeepSeek Zero-shot | 0.9042 [0.8757; 0.9281] | 0.9122 [0.8907; 0.9330] | — | — | — |
| **TF-IDF + LogReg (Enriched Text-only)** | 0.8727 [0.8432; 0.8961] | 0.8746 [0.8525; 0.8982] | **4.014** | **4.761** | **5.078** |
| Frozen bge-small + MLP (Enriched Text+Meta) | 0.8429 [0.7991; 0.8734] | 0.8591 [0.8293; 0.8861] | 34.508 | 44.350 | 46.787 |
| Colab T4: DistilBERT (Enriched Text-only) | 0.8117 [0.7752; 0.8407] | 0.8120 [0.7819; 0.8405] | — | — | — |
| BERT-small (Enriched Text+Meta, ONNX) | 0.6501 [0.6052; 0.6867] | 0.6589 [0.6247; 0.6929] | 9.371 | 21.756 | 32.623 |

> Средняя end-to-end задержка внешнего DeepSeek API в composite-бенчмарке — **2 971.8 мс** (≈2.97 с); она измерялась в изолированных API-сессиях и не сопоставима напрямую с локальным CPU-микробенчмарком.

---

## 7. Composite-оценка и выбор модели

| Модель | Macro-F1 | Задержка, мс | Составляющая скорости | Автономность | Composite |
| --- | ---: | ---: | ---: | ---: | ---: |
| **TF-IDF + LogReg (Enriched Text-only)** | **0.8727** | 4.4620 | 0.6915 | 1.0 | **0.8310** |
| TF-IDF + LogReg (Raw Text-only) | 0.8429 | 4.2057 | 0.7039 | 1.0 | 0.8169 |
| TF-IDF + LogReg (Raw Text+Meta) | 0.8196 | 6.5624 | 0.6038 | 1.0 | 0.7729 |
| TF-IDF + LogReg (Enriched Text+Meta) | 0.8206 | 6.7768 | 0.5961 | 1.0 | 0.7712 |
| TF-IDF + LightGBM (Enriched Text+Meta) | 0.8585 | 23.2655 | 0.3006 | 1.0 | 0.7053 |
| TF-IDF + ClassifierChain (Enriched Text+Meta) | 0.8025 | 17.3752 | 0.3653 | 1.0 | 0.6911 |
| Frozen bge-small + MLP (Enriched Text+Meta) | 0.8429 | 38.6946 | 0.2054 | 1.0 | 0.6673 |
| BERT-small (Enriched Text+Meta, ONNX) | 0.6501 | 48.0110 | 0.1724 | 1.0 | 0.5418 |
| DeepSeek V4.1 Flash Zero-shot *(внешний API)* | 0.9042 | 2971.8 | 0.0034 | 0.0 | 0.5435 |

**Выбор для production:** `TF-IDF + LogReg | Enriched (Text-only)` (`tfidf_logreg_v1`, composite **0.8310**) — лучший локальный Macro-F1 (0.8727), p50 4.014 мс, артефакт 2.24 МиБ, полная детерминированность и автономность. DeepSeek даёт более высокий сырой Macro-F1, но остаётся **teacher / upper bound** и инструментом разметки: внешний API, сетевая задержка, стоимость, недетерминированность и риск дрейфа версии.

**Параметры модели-победителя** (`baseline_tfidf_meta.json`):
- `input_mode = Text-only`, `desc_field = desc_effective`, `include_meta = false`, `text_template = "{Title}. {desc_effective}"`;
- пороги `t_k`: `knee_dominant` 0.61 · `hip_dominant` 0.53 · `lunge_unilateral` 0.59 · `horizontal_push` 0.40 · `vertical_push` 0.42 · `horizontal_pull` 0.53 · `vertical_pull` 0.57 · `core_flexion_ext` 0.79 · `core_anti_movement` 0.61 · `rotation_spiral` 0.57 · `carry_locomotion` 0.25 · `explosive_plyometric` 0.37 · `mobility_stretch` 0.45 · `local_isolation` 0.72;
- `min_one_label = true`; SHA-256 артефакта зафиксирован в метаданных.

---

## 8. Поклассовые метрики победителя (`gold_test`)

| Паттерн | Precision | Recall | F1 | Экземпляров | Предсказано | Порог $t_k$ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `knee_dominant` | 0.9524 | 0.9231 | **0.9375** | 65 | 63 | 0.61 |
| `hip_dominant` | 0.8065 | 0.9615 | 0.8772 | 26 | 31 | 0.53 |
| `lunge_unilateral` | 1.0000 | 0.9167 | **0.9565** | 24 | 22 | 0.59 |
| `horizontal_push` | 0.9318 | 0.8913 | 0.9111 | 46 | 44 | 0.40 |
| `vertical_push` | 0.8571 | 0.9474 | 0.9000 | 19 | 21 | 0.42 |
| `horizontal_pull` | 0.9375 | 1.0000 | **0.9677** | 15 | 16 | 0.53 |
| `vertical_pull` | 1.0000 | 0.9000 | 0.9474 | 10 | 9 | 0.57 |
| `core_flexion_ext` | 0.9259 | 0.8065 | 0.8621 | 31 | 27 | 0.79 |
| `core_anti_movement` | 0.8444 | 0.7451 | 0.7917 | 51 | 45 | 0.61 |
| `rotation_spiral` | 0.7000 | 0.7000 | **0.7000** | 20 | 20 | 0.57 |
| `carry_locomotion` | 0.6207 | 1.0000 | 0.7660 | 18 | 29 | 0.25 |
| `explosive_plyometric` | 0.8413 | 0.9815 | 0.9060 | 54 | 63 | 0.37 |
| `mobility_stretch` | 0.7500 | 0.9474 | 0.8372 | 19 | 24 | 0.45 |
| `local_isolation` | 0.8654 | 0.8491 | 0.8571 | 53 | 52 | 0.72 |

**11 из 14 классов** имеют F1 выше 0.83 (до 0.9677 у `horizontal_pull` и 0.9565 у `lunge_unilateral`). Самые сложные — редкий `rotation_spiral` (F1 0.7000, 20 примеров) и `carry_locomotion` (0.7660): низкий порог 0.25 даёт recall 1.0 ценой ложноположительных срабатываний.

---

## 9. Анализ ошибок: 12 показательных кейсов

| row_idx | Упражнение | Истинные метки | Предсказанные метки | Ошибка |
| ---: | --- | --- | --- | --- |
| 1256 | HM Hi-Low | `hip_dominant` | `carry_locomotion`, `mobility_stretch` | лишние: carry, mobility; пропущена hip |
| 2399 | FYR2 Reverse Burpee to Regular Burpee | `knee_dominant`, `core_flexion_ext`, `explosive_plyometric` | `knee_dominant`, `horizontal_push`, `core_anti_movement`, `explosive_plyometric` | лишние: push, anti; пропущена flexion |
| 31 | Holman Kettlebell Up to Elbow Down | `core_anti_movement` | `explosive_plyometric` | лишняя explosive; пропущена anti |
| 61 | Dumbbell Get-Up Sit-Up | `core_flexion_ext`, `core_anti_movement` | `core_flexion_ext`, `rotation_spiral` | лишняя rotation; пропущена anti |
| 142 | Holman Seated Killer Abs Overhead Press | `vertical_push`, `core_anti_movement` | `vertical_push`, `core_flexion_ext` | лишняя flexion; пропущена anti |
| 221 | Lower Back Curl | `core_flexion_ext` | `mobility_stretch` | лишняя mobility; пропущена flexion |
| 358 | HM Dead Bug | `core_anti_movement` | `core_flexion_ext` | лишняя flexion; пропущена anti |
| 567 | Hang from bar | `vertical_pull` | `mobility_stretch` | лишняя mobility; пропущена pull |
| 681 | Lateral cone hop | `knee_dominant`, `explosive_plyometric` | `carry_locomotion`, `explosive_plyometric` | лишняя carry; пропущена knee |
| 1038 | FYR2 Push-Up-Breakdancer-Shoulder-Tap Complex | `horizontal_push`, `core_anti_movement`, `rotation_spiral` | `core_anti_movement` | пропущены push, rotation |
| 1282 | Medicine ball duck walk | `knee_dominant`, `carry_locomotion` | `carry_locomotion`, `explosive_plyometric` | лишняя explosive; пропущена knee |
| 1415 | Barbell pull-over to press | `horizontal_push`, `vertical_pull` | `vertical_pull`, `local_isolation` | лишняя isolation; пропущена push |

**Три источника ошибок линейного классификатора:**
1. **Нет текста и жаргонные названия** — `HM Hi-Low` (row_idx=1256) и `Holman Kettlebell Up to Elbow Down` (31) остались `not_found` даже после обогащения; модель опиралась только на слова названия.
2. **Лексическая близость динамической и статической работы корпуса** — `HM Dead Bug` (358) и `Holman Seated Killer Abs Overhead Press` (142): слово «пресс» смещает вероятности к более частому `core_flexion_ext` вместо `core_anti_movement`.
3. **Сложные многофазные связки** — в комплексах из 3+ паттернов второстепенная фаза не преодолевает порог либо заменяется частыми ассоциациями (`horizontal_push`, `local_isolation`).

---

## 10. Colab T4 и ONNX-эксперименты

| Модель | dev Macro-F1 | Macro-F1 | Micro-F1 | Example-F1 | Subset Acc | Hamming |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Colab T4: DistilBERT (Enriched Text-only) | 0.8557 | **0.8117** | 0.8120 | 0.8254 | 0.6300 | 0.0402 |
| Colab T4: DistilBERT (Enriched Text+Meta) | 0.8523 | 0.8041 | 0.8150 | 0.8313 | 0.6200 | 0.0388 |
| Colab T4: distilroberta-base (Enriched Text-only) | 0.8511 | 0.7465 | 0.7830 | 0.7938 | 0.6000 | 0.0450 |
| Colab T4: distilroberta-base (Enriched Text+Meta) | 0.8222 | 0.7789 | 0.7933 | 0.8116 | 0.5733 | 0.0440 |
| Colab T4: BERT-small (Enriched Text-only) | 0.7511 | 0.6712 | 0.6913 | 0.7013 | 0.4800 | 0.0636 |
| Colab T4: BERT-small (Enriched Text+Meta) | 0.7396 | 0.7007 | 0.7094 | 0.7323 | 0.4833 | 0.0605 |

![Кривые обучения трансформеров в Google Colab T4](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/fig_2_2_colab_training_curves.png)

*Динамика функции потерь и dev Macro-F1 при дообучении трансформеров в Google Colab T4.*

- **Почему Colab-модели вне composite:** у `DistilBERT` нет ONNX-артефакта и CPU-замера задержки (исходный сбой на fused-операторе `_activation_cuda_...::gelu_forward`, доэкспорт отменён). Он оставлен честным GPU-экспериментом; папка `movement_classifier_onnx/` закреплена за `BERT-small ONNX` (proof of concept, Macro-F1 0.6501).
- **ONNX-проверка `BERT-small`:** opset 17, размер `model.onnx` **115.2 МиБ**; max $|\Delta p|$ PyTorch vs ONNX = **5.088e-07**, mean = 6.533e-08 (порог проверки 1e-4 — пройден); CPUExecutionProvider, 8 потоков; batch latency 17.97 мс/упражнение, single 48.01 мс.
- **Обучение BERT-small на CPU:** Text-only — dev Macro-F1 по эпохам 0.3678 → 0.5822 → 0.6721 → 0.6917; Text+Meta — 0.4229 → 0.6013 → 0.6645 → 0.6843. Early stopping не сработал: модель осталась недообученной за 4 эпохи.

---

## 11. Слепой бенчмарк DeepSeek V4.1 Flash

| Режим | Macro-F1 | Micro-F1 | Example-F1 | Jaccard | Subset Acc | Hamming |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Zero-shot | **0.9042** | 0.9122 | 0.9217 | 0.8956 | 0.8100 | 0.0183 |
| Few-shot (22 примера) | 0.8960 | **0.9139** | **0.9220** | **0.8986** | **0.8200** | **0.0179** |

**Интерпретация:** few-shot не улучшает Macro-F1: калиброванные примеры смещают модель к более частым/«безопасным» меткам и повышают Micro-F1 и Subset Accuracy ценой recall редких классов (например, `rotation_spiral`: F1 0.6875 → 0.6000; `lunge_unilateral`: 0.9796 → 0.9200). Few-shot — не автоматическое улучшение, а изменение trade-off между частыми и редкими паттернами.

![Сравнение локальных моделей и Colab-экспериментов](https://raw.githubusercontent.com/wiki/Clepfeed/ai-fitness-platform/images/colab_vs_local_model_comparison.png)

*Сопоставление локальных моделей и GPU-экспериментов Colab.*

---

## 12. Ограничения эксперимента

- `gold_test` — 300 строк; для редких классов (`vertical_pull`, `carry_locomotion`) доверительные интервалы широкие.
- LLM-прогон выполнялся через изолированные субагенты OpenCode; стоимость API в долларах не замерялась и в composite не входит.
- BERT-small обучен в CPU-бюджете 4 эпохи → 0.6501 — нижняя граница, а не потолок архитектуры.
- Description Dropout снижает зависимость от `Desc`, но не устраняет шум метаданных.
- Пороги $t_k$ подобраны на 150 строках `gold_dev`; на другом домене потребуется перекалибровка.

---

## 13. Артефакты и отчёты

- Полное сравнение: [`research/reports/stage_04_final_comparison.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_04_final_comparison.md)
- LLM-бенчмарк и composite: [`research/reports/stage_04c_llm_composite_api.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_04c_llm_composite_api.md)
- Colab-результаты: [`research/reports/stage_04_colab_neural_results.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_04_colab_neural_results.md)
- Базовые модели: [`research/reports/stage_04_baselines_report.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_04_baselines_report.md) · [`stage_04_baselines_summary.md`](https://github.com/Clepfeed/ai-fitness-platform/blob/main/research/reports/stage_04_baselines_summary.md)
- Сводные таблицы: `research/artifacts/tables/stage_04_final_summary.{csv,md}`, `stage_04_ci_latency.{md,csv,json}`, `stage_04_ablation.csv`, `stage_04_per_class_best_l1.csv`, `stage_04_error_cases.csv`
- Лёгкие метаданные моделей: `research/artifacts/models/baseline_tfidf_meta.json`, `baseline_tfidf.meta.json`, `llm_benchmark_results.json`, `transformer_results.json`, `movement_classifier_onnx/`
- Скрипты: `train_baselines.py`, `train_transformer.py`, `compute_ci_and_latency.py`, `prepare_blind_test.py`, `eval_llm_benchmark.py`, `generate_stage4_report.py`, `colab_stage4_neural.py`, `analyze_colab_neural.py`

**Дальше:** [Интеграция и симуляция 600 анкет](Integration-and-Simulation) → [Тестирование и CI](Testing).
