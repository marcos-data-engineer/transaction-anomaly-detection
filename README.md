# Detecção de Fraudes em Transações de Cartão de Crédito

Todos os dias, milhões de compras no cartão são processadas em segundos. A grande maioria é legítima, mas uma pequena fração corresponde a tentativas de fraude — e é justamente essa agulha no palheiro que bancos e fintechs precisam encontrar em tempo real, sem bloquear a compra de quem não fez nada de errado.

Este projeto percorre o caminho completo de análise e modelagem sobre um conjunto real com 284.807 transações (das quais apenas 492 são fraudes). Todo o passo a passo técnico, código e tabelas detalhadas estão salvos e executados no notebook [fraud_detection.ipynb](./fraud_detection.ipynb).

---

## O desafio: por que acertar 99,8% ainda é um resultado ruim?

Na base analisada, 99,83% das compras são normais e apenas 0,17% são fraudes. Isso cria uma armadilha clássica: se um programa simplesmente disser que nenhuma transação é fraude, ele vai acertar quase todas as vezes — mas deixará passar 100% dos golpes.

![Distribuição de classes em escala logarítmica](./images/distribuicao_classes.png)

Por isso, olhar apenas para a acurácia geral engana. Em fraude, as perguntas que realmente importam são:

- **Quantas fraudes reais conseguimos barrar?** (Recall)
- **Quando o sistema emite um alerta, com que frequência é fraude de verdade?** (Precisão)
- **Qual o equilíbrio entre proteger o cliente e evitar bloqueios indevidos?** (F1-score e curva de Precisão vs. Recall)

---

## Como os dados foram preparados

O arquivo original é carregado diretamente pela internet no próprio notebook, sem ser versionado neste repositório. Os valores das compras passaram por uma transformação em escala logarítmica para suavizar diferenças extremas entre compras muito pequenas e muito altas. As demais variáveis (V1 a V28) já vêm anonimizadas por questões de privacidade.

Na separação entre dados de treino (80%) e dados de teste (20%), mantivemos a mesma proporção de fraudes nos dois lados para que a avaliação refletisse a realidade do dia a dia.

---

## Comparação entre modelos

Testamos três abordagens diferentes — da mais simples até modelos mais sofisticados com peso maior para a classe de fraude:

| Modelo | Fraudes encontradas (Recall) | Acerto dos alertas (Precisão) | Equilíbrio (F1) | PR-AUC |
|---|---:|---:|---:|---:|
| **XGBoost** | 83,7% | 73,9% | 78,5% | 0,855 |
| **Random Forest** | 82,7% | 71,7% | 76,8% | 0,824 |
| **Regressão Logística (baseline)** | 65,3% | 83,1% | 73,1% | 0,739 |

O XGBoost entregou o melhor equilíbrio geral, combinando alta capacidade de capturar fraudes com uma boa confiabilidade nos alertas gerados.

![Curvas ROC e Precision-Recall comparando os modelos](./images/curvas_roc_pr.png)

Também comparamos duas técnicas clássicas de reequilíbrio dos dados na regressão logística — reduzir exemplos normais (undersampling) e gerar exemplos sintéticos de fraude (SMOTE). Ambas fizeram a detecção subir para 91,8% das fraudes, mas com um aumento forte de falsos alarmes; o SMOTE se mostrou mais estável na curva de Precisão vs. Recall (0,722 contra 0,607).

---

## Ajustando a sensibilidade do alerta

Em problemas de fraude, nem sempre o ponto de corte padrão (50%) é o mais interessante para o negócio. Ao ajustar o Random Forest em busca do maior poder de detecção e reduzir o limiar de alerta de 0,5 para 0,3, o modelo passou a capturar quase **90% das fraudes do conjunto de teste** (88 de 98).

![Matriz de confusão do Random Forest ajustado no limiar 0,3](./images/matriz_confusao.png)

O preço desse ganho é natural: mais compras legítimas acabam indo para uma segunda checagem. Na prática, esse ajuste depende do apetite de risco da operação — bloquear menos golpes ou incomodar menos clientes.

---

## O que pesou nas decisões do modelo?

Para abrir a "caixa-preta", usamos a técnica SHAP sobre o XGBoost. Mesmo sem conhecer o nome original das variáveis (anonimizadas por PCA), o gráfico mostra com clareza quais componentes mais empurraram uma transação na direção de fraude ou de normalidade — com destaque para V14, V4, V12, V10 e V11.

![Gráfico SHAP mostrando o impacto das principais variáveis](./images/shap_summary.png)

---

## O que foi além da aula base

Além do fluxo principal, o projeto incluiu a comparação prática entre undersampling e SMOTE, o ajuste de hiperparâmetros com foco em recall dentro de um pipeline único (evitando vazamento de informação entre treino e teste), o uso de peso automático no XGBoost e a análise de explicabilidade com SHAP sobre todas as fraudes do teste.

---

## Conclusão

Detectar fraude não é uma disputa por quem atinge o maior número na acurácia, mas sim um exercício de trade-off bem justificado. Escolher as métricas certas (Recall, Precisão, F1 e PR-AUC), calibrar o limiar de alerta de acordo com o custo do erro e explicar as decisões do modelo tornam a solução muito mais útil para um cenário real de negócio.

---

## Como reproduzir

Abra o arquivo [fraud_detection.ipynb](./fraud_detection.ipynb) no Google Colab ou em um ambiente Jupyter local. Todos os gráficos e tabelas já estão salvos no notebook para consulta imediata, sem necessidade de baixar a base manualmente.
