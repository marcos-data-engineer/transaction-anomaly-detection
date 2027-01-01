# Detecção de Fraudes em Transações de Cartão de Crédito

Neste projeto eu trabalhei com uma base real de transações de cartão de crédito (284.807 registros, sendo apenas 492 fraudes) para treinar e comparar modelos de classificação. O desafio principal aqui é o desbalanceamento: menos de 0,2% das compras são fraudulentas, então a avaliação precisa ir muito além da acurácia.

Todo o código, tabelas e gráficos executados estão no notebook [fraud_detection.ipynb](./fraud_detection.ipynb).

---

## O problema: por que a acurácia engana

Na base original, 99,83% das transações são normais e só 0,17% são fraudes. Se um modelo simplesmente responder que nenhuma compra é fraude, ele acerta quase todas as vezes, mas não detecta nenhum golpe.

![Distribuição de classes em escala logarítmica](./images/distribuicao_classes.png)

Por isso, foquei nas métricas da classe de fraude:

- **Recall:** quantas fraudes reais o modelo conseguiu pegar.
- **Precisão:** entre as transações marcadas como fraude, quantas eram fraude de fato.
- **F1-score e curva de Precisão e Recall (PR-AUC):** mostram o equilíbrio entre bloquear golpes e evitar falsos alarmes.

---

## Preparação dos dados

O notebook lê o arquivo CSV direto pela URL oficial, sem subir a base para o repositório (ela passa do limite de 100 MB do GitHub). Apliquei uma transformação logarítmica no valor da compra para reduzir a diferença entre valores muito pequenos e muito altos. As variáveis V1 a V28 já vêm transformadas por PCA por privacidade.

Na hora de separar treino (80%) e teste (20%), usei divisão estratificada para manter a mesma proporção de fraudes nos dois lados. A padronização ficou dentro do pipeline para não vazar informação do teste para o treino.

---

## Comparação dos modelos

Comparei três modelos: comecei com uma Regressão Logística simples como baseline e depois testei Random Forest e XGBoost dando mais peso para a classe de fraude.

| Modelo | Recall | Precisão | F1 | PR-AUC |
|---|---:|---:|---:|---:|
| **XGBoost** | 83,7% | 73,9% | 78,5% | 0,855 |
| **Random Forest** | 82,7% | 71,7% | 76,8% | 0,824 |
| **Regressão Logística (baseline)** | 65,3% | 83,1% | 73,1% | 0,739 |

O XGBoost teve o melhor resultado geral, equilibrando bem a captura de fraudes com a qualidade dos alertas.

![Curvas ROC e Precision-Recall comparando os modelos](./images/curvas_roc_pr.png)

Também testei undersampling e oversampling (SMOTE) na regressão logística. Os dois elevaram o recall para 91,8%, mas aumentaram bastante os falsos positivos. Entre os dois, o SMOTE se saiu melhor na curva de Precisão e Recall (0,722 contra 0,607).

---

## Ajuste de limiar e hiperparâmetros

Além do corte padrão de 0,5, rodei uma busca de hiperparâmetros (GridSearchCV) no Random Forest focando em recall e baixei o limiar de decisão para 0,3. Com isso, o modelo passou a encontrar quase 90% das fraudes no teste (88 de 98).

![Matriz de confusão do Random Forest ajustado no limiar 0,3](./images/matriz_confusao.png)

Em troca, mais transações normais acabam sendo sinalizadas para verificação. Na prática, a escolha do limiar depende de quanto atrito com o cliente a operação aceita para reduzir o prejuízo com fraudes.

---

## O que mais pesou nas previsões

Usei o SHAP no XGBoost para entender quais variáveis mais influenciaram cada classificação. Mesmo com os nomes anonimizados por PCA, dá para ver claramente que V14, V4, V12, V10 e V11 foram os fatores de maior impacto.

![Gráfico SHAP mostrando o impacto das principais variáveis](./images/shap_summary.png)

---

## O que adicionei além da aula

Além do pipeline base, incluí a comparação entre undersampling e SMOTE, o ajuste do Random Forest dentro de um pipeline com GridSearchCV focado em recall, o cálculo automático do peso das classes no XGBoost e a análise SHAP em todas as fraudes do conjunto de teste.

---

## Conclusão

Nesse tipo de problema, olhar só para a acurácia esconde o que realmente interessa. Focar em recall, precisão, F1 e na curva de Precisão e Recall, testar o limiar de decisão e analisar o que levou o modelo a marcar uma transação ajudam a construir uma solução bem mais próxima do que faz sentido em produção.

---

## Como rodar

Basta abrir o arquivo [fraud_detection.ipynb](./fraud_detection.ipynb) no Google Colab ou em um Jupyter local. Todas as saídas e gráficos já estão salvos no notebook.
