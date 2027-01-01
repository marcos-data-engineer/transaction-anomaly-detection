# Detecção de Anomalias em Transações de Cartão de Crédito

Projeto prático de detecção de fraude em transações reais de cartão de crédito (`284.807` transações, sendo apenas `492` fraudes — **`0,1727%`**).

- **Notebook executado (com todas as saídas, tabelas e curvas salvas):** [`fraud_detection.ipynb`](./fraud_detection.ipynb)
- **Base de dados (carregada direto via URL, não versionada no repo):** `https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv`

---

## 1. O Problema e Por que a Acurácia Engana

Com `99,8273%` de transações normais (`Class = 0`) e apenas `0,1727%` de fraudes (`Class = 1`), um modelo trivial que sempre responde "normal" atinge **99,83% de acurácia** sem detectar nenhuma fraude.

Por isso, o foco sai da acurácia e vai para a classe minoritária (`Fraude = 1`):
- **Recall:** quantas fraudes reais o modelo conseguiu capturar.
- **Precisão:** das transações marcadas como fraude, quantas eram fraude de fato.
- **F1-score:** equilíbrio harmônico entre Precisão e Recall.
- **Curva Precision-Recall (PR-AUC):** mais informativa que a ROC em cenários fortemente desbalanceados.

---

## 2. Preparação dos Dados

1. **Exploração (EDA):** `284.807` linhas, `31` colunas (`Time`, `V1`–`V28` PCA, `Amount`, `Class`), `0` valores nulos.
2. **Transformação:** criação de `Amount_log = np.log1p(Amount)` (removendo o `Amount` bruto) para reduzir a assimetria dos valores.
3. **Divisão Estratificada:** `train_test_split(..., test_size=0.2, stratify=y, random_state=42)`:
   - Treino: `227.845` linhas (`394` fraudes — `0,1729%`)
   - Teste: `56.962` linhas (`98` fraudes — `0,1720%`)
4. **Padronização sem vazamento:** `StandardScaler` encadeado em `Pipeline`, ajustado apenas nos dados de treino.

---

## 3. Comparação de Modelos (Classe de Fraude, Limiar `0.5`)

| Modelo | Recall | Precisão | F1-score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|
| **XGBoost (`scale_pos_weight=577.3`)** | **0.8367** | 0.7387 | **0.7847** | 0.9771 | **0.8553** |
| **Random Forest (`class_weight='balanced'`)** | 0.8265 | 0.7168 | 0.7678 | **0.9790** | 0.8236 |
| **Logistic Regression (baseline)** | 0.6531 | **0.8312** | 0.7314 | 0.9595 | 0.7386 |

### Undersampling vs. Oversampling (`SMOTE`)

| Estratégia (Logistic Regression) | Amostras Treino | Recall | Precisão | F1-score | PR-AUC |
|---|---:|---:|---:|---:|---:|
| **LogReg + Undersampling** | `788` | **0.9184** | 0.0373 | 0.0717 | 0.6067 |
| **LogReg + Oversampling (SMOTE)** | `454.902` | **0.9184** | 0.0581 | 0.1093 | **0.7215** |

Ambas as técnicas elevaram drasticamente o **Recall** (`0.6531 → 0.9184`), porém à custa de muitos falsos positivos na regressão logística linear; o `SMOTE` preservou melhor `PR-AUC` (`0.7215` vs. `0.6067`).

---

## 4. Limiar de Decisão e `GridSearchCV` (foco em Recall)

- **Melhores hiperparâmetros (`Random Forest` em `Pipeline`, `cv=3`, `scoring='recall'`):** `{'clf__max_depth': 8, 'clf__n_estimators': 120}` (`Recall CV = 0.8350`).
- **Comparação de limiares no teste:**
  - **Limiar `0.5`:** `Recall = 0.8571` | `Precisão = 0.5122` | `F1 = 0.6412`
  - **Limiar `0.3`:** **`Recall = 0.8980`** | `Precisão = 0.2479` | `F1 = 0.3885`

A redução de `0.5 → 0.3` prioriza capturar quase **90% das fraudes reais** (88 de 98 no teste), aceitando um aumento de alertas falsos para revisão humana.

---

## 5. Explicabilidade (SHAP)

Aplicando `shap.TreeExplainer` no **XGBoost** sobre amostra estratificada (todas as 98 fraudes do teste + 500 transações normais), as principais variáveis que impulsionaram a detecção de fraude (por `|SHAP|` médio) foram:

1. **`V14`** (`2.3407`)
2. **`V4`** (`1.5249`)
3. **`V12`** (`0.7487`)
4. **`V10`** (`0.7262`)
5. **`V11`** (`0.3728`)

---

## 6. O que foi evoluído além da base da aula

- Comparação explícita entre **Undersampling** (`RandomUnderSampler`) e **Oversampling** (`SMOTE`) no conjunto de treino.
- **`Random Forest` em `Pipeline` com `GridSearchCV` (`scoring='recall'`)** e comparação direta de limiares (`0.5` vs `0.3`).
- Uso de **`scale_pos_weight` calculado dinamicamente** no XGBoost e análise **SHAP** estratificada.
- Padronização encapsulada em `Pipeline` para eliminar *data leakage*.

---

## Como Executar

```bash
python3 -m venv .venv
.venv/bin/pip install nbformat jupyter nbclient nbconvert pandas numpy matplotlib seaborn scikit-learn xgboost shap imbalanced-learn
.venv/bin/jupyter nbconvert --to notebook --execute --inplace fraud_detection.ipynb
```
