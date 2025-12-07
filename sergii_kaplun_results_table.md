# NER Experiments Results

## Overview

This document contains comprehensive results from all Named Entity Recognition (NER) experiments conducted across 5 different language models using various prompt engineering techniques.

**Dataset:** Ukrainian NER with 13 entity types
**Validation Set:** 78 samples from training data
**Entity Types:** PERS, ORG, LOC, DATE, TIME, PERIOD, MON, PCT, QUANT, JOB, DOC, ART, MISC

## Results Summary Grid

### Metrics Format
Each cell contains: `F1 / Precision / Recall / Time(s)`
- F1, Precision, Recall: Micro-averaged scores
- Time: Inference time per sample in seconds

### Main Results Table

| Experiment | Qwen2.5-7B | Mistral-7B | Llama-3.2-3B | Llama-3.2-1B | Lapa-v0.1.2 |
|------------|------------|------------|--------------|--------------|-------------|
| **1. Baseline Zero-Shot** | 0.026 / 0.316 / 0.014 / 18.3s | 0.000 / 0.000 / 0.000 / 10.6s | 0.000 / 0.000 / 0.000 / 8.3s | 0.000 / 0.000 / 0.000 / 7.6s | 0.000 / 0.000 / 0.000 / 42.2s |
| **2. Enhanced Zero-Shot** | **0.191** / 0.475 / 0.120 / 20.8s | **0.173** / 0.244 / 0.134 / 11.4s | **0.054** / 0.203 / 0.031 / 13.0s | 0.000 / 0.000 / 0.000 / 8.3s | 0.000 / 0.000 / 0.000 / 42.0s |
| **3. Structured Output** | **0.212** / 0.428 / 0.141 / 22.2s | **0.146** / 0.247 / 0.103 / 23.5s | **0.058** / 0.132 / 0.037 / 10.9s | 0.000 / 0.000 / 0.000 / 3.7s | 0.000 / 0.000 / 0.000 / 42.2s |
| **4. Few-Shot (3 ex)** | **0.255** / 0.496 / 0.171 / 21.9s | 0.026 / 0.292 / 0.014 / 18.2s | **0.011** / 0.107 / 0.006 / 7.3s | **0.005** / 0.010 / 0.003 / 11.2s | 0.000 / 0.000 / 0.000 / 63.5s |
| **5. Few-Shot (5 ex)** | **✨ 0.264** / 0.525 / 0.177 / 26.2s | **0.200** / 0.361 / 0.138 / 26.4s | 0.008 / 0.107 / 0.004 / 6.9s | 0.001 / 0.023 / 0.000 / 11.1s | - |
| **6. Chain-of-Thought** | **0.206** / 0.457 / 0.133 / 26.7s | 0.000 / 0.000 / 0.000 / 31.9s | **0.030** / 0.187 / 0.016 / 25.1s | 0.000 / 0.000 / 0.000 / 9.5s | - |
| **7. Self-Consistency** | **0.162** / 0.475 / 0.098 / 30.8s | - | **0.039** / 0.275 / 0.021 / 40.0s | 0.000 / 0.000 / 0.000 / 21.8s | - |
| **8. Temperature Opt** | **0.202** (T=0.2) / - / - / - | - | - | - | - |
| **9. Two-Stage** | **0.197** / 0.285 / 0.151 / 13.8s | - | - | - | - |

**Legend:**
- ✨ = Best performing configuration for that model
- **Bold** = Non-zero F1 score
- `-` = Experiment not conducted

## Best Model Comparison

| Model | Best Experiment | Micro F1 | Precision | Recall | Inference Time |
|-------|----------------|----------|-----------|--------|----------------|
| **Qwen2.5-7B** | Few-Shot (5 ex) | **0.264** | 0.525 | 0.177 | 26.2s/sample |
| **Mistral-7B** | Few-Shot (5 ex) | **0.200** | 0.361 | 0.138 | 26.4s/sample |
| **Llama-3.2-3B** | Structured Output | **0.058** | 0.132 | 0.037 | 10.9s/sample |
| **Llama-3.2-1B** | Few-Shot (3 ex) | **0.005** | 0.010 | 0.003 | 11.2s/sample |
| **Lapa-v0.1.2** | All Zero | **0.000** | 0.000 | 0.000 | 42.2s/sample |

## Macro-averaged Metrics (Best Experiments)

| Model | Best Experiment | Macro F1 | Macro Precision | Macro Recall |
|-------|----------------|----------|-----------------|--------------|
| **Qwen2.5-7B** | Few-Shot (5 ex) | 0.178 | 0.213 | 0.158 |
| **Mistral-7B** | Few-Shot (5 ex) | 0.154 | 0.193 | 0.139 |
| **Llama-3.2-3B** | Structured Output | 0.046 | 0.075 | 0.041 |
| **Llama-3.2-1B** | Few-Shot (3 ex) | 0.003 | 0.004 | 0.002 |
| **Lapa-v0.1.2** | - | 0.000 | 0.000 | 0.000 |

## Experiment Descriptions & Prompts

### Experiment 1: Baseline Zero-Shot
**Approach:** Minimal prompt with basic task description
**Parameters:** Temperature=0.1, max_tokens=1024

**Prompt Template:**
```
Знайди всі іменовані сутності в тексті:
{text}

Поверни у форматі JSON масиву:
[{"label": "КАТЕГОРІЯ", "text": "текст сутності"}]
```

---

### Experiment 2: Enhanced Zero-Shot
**Approach:** Detailed instructions with all 13 entity categories defined
**Parameters:** Temperature=0.1, max_tokens=1024

**Prompt Template:**
```
Ти експертна система розпізнавання іменованих сутностей для української мови.

Твоє завдання: проаналізувати текст та знайти всі іменовані сутності.

Категорії сутностей:
- PERS: імена людей, прізвища, повні імена
- ORG: організації, компанії, установи, агентства
- LOC: географічні локації, міста, країни, регіони
- DATE: конкретні дати, роки
- TIME: час, години
- PERIOD: часові періоди, тривалість
- MON: грошові суми, валюти
- PCT: відсотки, процентні значення
- QUANT: кількості, виміри, числові значення
- JOB: професії, посади, титули
- DOC: назви документів, законів, договорів
- ART: артефакти, продукти, системи, бренди
- MISC: інші іменовані сутності

ВАЖЛИВО:
1. Витягуй точний текст сутності як він з'являється в оригіналі
2. Не змінюй регістр, пунктуацію або написання
3. Повертай результат ТІЛЬКИ у форматі JSON масиву
4. Кожна сутність має бути об'єктом: {"label": "CODE", "text": "текст сутності"}

Текст для аналізу:
{text}

Результат (тільки JSON масив):
```

---

### Experiment 3: Structured Output Format
**Approach:** Strict JSON format enforcement with validation rules
**Parameters:** Temperature=0.05, max_tokens=1024

**Prompt Template:**
```
Ти експертна система розпізнавання іменованих сутностей для української мови.

Категорії сутностей:
[Same as Experiment 2]

ПРАВИЛА:
1. Витягуй точний текст як у оригіналі (зберігай регістр і пунктуацію)
2. Кожна сутність - окремий об'єкт
3. Якщо сутностей немає, поверни порожній масив []

ФОРМАТ ВИВОДУ (ОБОВ'ЯЗКОВО):
[
  {"label": "CATEGORY_CODE", "text": "точний текст з оригіналу"},
  {"label": "CATEGORY_CODE", "text": "точний текст з оригіналу"}
]

Текст:
{text}

JSON масив сутностей:
```

---

### Experiment 4: Few-Shot (3 examples)
**Approach:** 3 diverse examples from training set
**Parameters:** Temperature=0.1, max_tokens=1536

**Prompt Template:**
```
Ти експертна система розпізнавання іменованих сутностей.

Категорії:
[Same entity definitions]

ПРИКЛАД 1:
Текст: {example_1_text}
Результат: {example_1_entities}

ПРИКЛАД 2:
Текст: {example_2_text}
Результат: {example_2_entities}

ПРИКЛАД 3:
Текст: {example_3_text}
Результат: {example_3_entities}

ТВОЄ ЗАВДАННЯ:
Текст: {text}

Результат (JSON масив у форматі [{"label": "CODE", "text": "текст"}]):
```

---

### Experiment 5: Few-Shot (5 examples)
**Approach:** 5 examples covering all 13 entity types
**Parameters:** Temperature=0.1, max_tokens=2048

**Prompt Template:**
```
Ти експертна система розпізнавання іменованих сутностей для української мови.

Категорії сутностей (всі 13 типів):
[Same entity definitions]

Приклади правильного розпізнавання:

ПРИКЛАД 1:
Текст: {example_1_text[:150]}...
Результат: {example_1_entities}

ПРИКЛАД 2:
Текст: {example_2_text[:150]}...
Результат: {example_2_entities}

ПРИКЛАД 3:
Текст: {example_3_text[:150]}...
Результат: {example_3_entities}

ПРИКЛАД 4:
Текст: {example_4_text[:150]}...
Результат: {example_4_entities}

ПРИКЛАД 5:
Текст: {example_5_text[:150]}...
Результат: {example_5_entities}

ТВОЄ ЗАВДАННЯ:
Текст: {text}

Результат (JSON масив у форматі [{"label": "CODE", "text": "текст"}]):
```

---

### Experiment 6: Chain-of-Thought Reasoning
**Approach:** Step-by-step reasoning before final answer
**Parameters:** Temperature=0.2, max_tokens=2048

**Prompt Template:**
```
Ти експертна система розпізнавання іменованих сутностей.

Категорії:
[Same entity definitions]

ІНСТРУКЦІЯ (виконуй покроково):
1. Спочатку визнач всі потенційні іменовані сутності в тексті
2. Потім для кожної сутності визнач найбільш відповідну категорію
3. Поясни чому ти обрав саме цю категорію
4. Дай фінальний результат ОБОВ'ЯЗКОВО у такому JSON форматі:
   [{"label": "CODE", "text": "текст сутності"}, ...]

Текст: {text}

Розмірковування (крок за кроком):
```

---

### Experiment 7: Self-Consistency (3 runs)
**Approach:** Multiple runs with majority voting
**Parameters:** num_runs=3, temperature=0.3, majority_threshold=2

**Implementation:** Same as Enhanced Zero-Shot prompt, but run 3 times with higher temperature. Results are aggregated using majority voting - an entity is included in final output if it appears in at least 2 out of 3 runs.

---

### Experiment 8: Temperature Optimization
**Approach:** Test different temperature values to find optimal
**Parameters:** temperatures=[0.01, 0.05, 0.1, 0.2, 0.3, 0.5]

**Best Result:** Temperature 0.2 achieved micro F1 of 0.202

**Implementation:** Used Enhanced Zero-Shot prompt with varying temperature values.

---

### Experiment 9: Two-Stage Prompting
**Approach:** First identify entities, then classify them
**Parameters:** Temperature=0.1

**Stage 1 - Identification Prompt:**
```
Твоє завдання: знайти всі потенційні іменовані сутності в тексті.

Шукай:
- Власні назви (імена людей, назви організацій, місць)
- Дати та часові вирази
- Числові значення (гроші, відсотки, кількості)
- Посади та професії
- Назви документів та артефактів

Текст:
{text}

Список всіх знайдених сутностей (кожна з нового рядка):
```

**Stage 2 - Classification Prompt:**
```
Класифікуй кожну сутність за однією з 13 категорій.

Категорії:
[Same entity definitions]

Оригінальний текст:
{text}

Сутності для класифікації:
{candidates_list}

Результат у JSON форматі:
[{"label": "CODE", "text": "сутність"}]

JSON:
```

---

*Generated: 2025-12-07*
*Total Experiments Conducted: 33 across 5 models*
*Validation Dataset: 78 samples, 13 entity types*