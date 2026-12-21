# Credit Card Risk Scoring

**02 · Análise exploratória** [![Abrir EDA no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/credit-card-risk-scoring/blob/main/02_eda.ipynb) · [Ver código](02_eda.ipynb)

**01 · Piloto** [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/credit-card-risk-scoring/blob/main/01_piloto.ipynb) · [Ver notebook executado](01_piloto.ipynb) · [Baixar métricas](validacao_piloto.csv)

**Etapa atual · 02 · Análise exploratória no Colab**  
Qual é a probabilidade de inadimplência no mês seguinte, dado o histórico de um cliente de cartão de crédito? Este primeiro experimento mede o que se consegue prever com limite, faturas e pagamentos, antes de incorporar os códigos de atraso.

## Executar a EDA no Colab

Abra o notebook 02, mantenha **USAR_DRIVE** e **BAIXAR_ZIP** ativados, clique em **Executar tudo** e autorize a montagem do Drive. A análise usa somente o treino. CPU é suficiente, inclusive no Colab Pro. O notebook foi publicado sem execução local. Os resultados estão pendentes da primeira execução no Colab.

- **Retomada** — execute tudo novamente com a mesma versão. O notebook refaz a leitura e a separação, recupera os blocos concluídos e recalcula os incompletos. Mudanças nas bibliotecas, na partição ou na versão iniciam outro conjunto de checkpoints.
- **Saída** — o arquivo Meu Drive/CreditCardRiskScoring/02_eda/v1/eda_v1.zip reúne PNGs, CSVs agregados, tempos por bloco e manifesto. O download é automático. Guarde o ZIP para revisão. Sem Drive, os arquivos da sessão podem ser perdidos.
- **Próximas etapas** — as buscas de hiperparâmetros serão divididas por modelo, configuração e dobra. Cada ajuste concluído terá seu resultado persistido. Uma queda durante o ajuste exige repetir apenas aquela unidade. Os relatórios serão exportados separadamente dos arquivos internos de retomada.

## Executar o piloto no Google Colab

1. Abra o botão acima e conecte-se a uma sessão Python. CPU é suficiente para o piloto.
2. Para comparar o XGBoost em CPU e GPU no Colab Pro, selecione uma GPU em **Ambiente de execução → Alterar tipo de ambiente de execução** e marque **COMPARAR_GPU** na primeira célula. O notebook confirma se o treinamento usou CUDA.
3. Selecione **Executar tudo**. O notebook instala os complementos, baixa o Excel da UCI, verifica o SHA-256 e registra as versões. Dispensa Drive, tokens e clonagem.
4. Baixe validacao_piloto.csv pelo painel de arquivos antes de encerrar a sessão. Salve uma cópia do notebook no Drive para preservar suas alterações.

A execução publicada foi feita localmente em CPU com Python 3.13.1 e as [versões registradas](requirements.txt). No Colab, mantemos NumPy, Pandas e Scikit-learn do ambiente e exibimos suas versões. A execução hospedada e o caminho CUDA ainda precisam de verificação.

## Validação preliminar

18.000 clientes no treino, 6.000 na validação e 6.000 reservados para teste. Divisão estratificada em duas etapas com semente 42. Prevalência no treino de 22,12%. Sem ajuste de hiperparâmetros, calibração ou seleção de limiar.

| Modelo | Brier ↓ | ROC-AUC ↑ | PR-AUC ↑ | Ajuste em CPU (s) |
|---|---:|---:|---:|---:|
| Prevalência do treino | 0,17225 | 0,50000 | — | 0,00121 |
| Regressão logística | 0,16497 | 0,65617 | 0,35982 | 0,04015 |
| XGBoost | 0,15096 | 0,72726 | 0,44402 | 0,14361 |
| LightGBM | 0,15112 | 0,72535 | 0,44221 | 0,11625 |

Os dois modelos de árvores reduziram o erro quadrático das probabilidades em relação à referência constante. A diferença de Brier entre eles foi de cerca de 0,00016. Uma única divisão não estabelece uma vantagem consistente. Os tempos medem uma chamada de ajuste por modelo e dependem do hardware. A área PR usa integração trapezoidal, omitida para o escore constante por falta de pontos intermediários.

## Roteiro no Colab

Cada etapa terá um notebook com botão próprio, dados obtidos diretamente da UCI e a mesma divisão por ID. Para evitar dependência de sessões anteriores, o notebook de modelagem deverá reproduzir as transformações e exportar as decisões em JSON. A avaliação final deverá carregar as decisões congeladas e verificar a partição antes de usar o teste.

| Etapa | Trabalho | Critério de conclusão |
|---|---|---|
| 01 · Piloto concluído | Integridade, estratificação, baseline e três modelos | Probabilidades válidas e CSV de validação |
| 02 · Exploração publicada, execução pendente | Distribuições e correlações no treino com Matplotlib e Seaborn, categorias ambíguas, faturas negativas e perfis repetidos | Regras de tratamento documentadas |
| 03 · Modelagem | Frequência e recência de atrasos, utilização, tendências e testes de alinhamento mensal. Comparar com os 13 atributos do piloto | Pipelines sem vazamento, 3 dobras e 5/12/12 configurações por algoritmo, com tempos reais |
| 04 · Validação | Calibração sigmoide com previsões fora da dobra no treino, curvas de confiabilidade, Brier, limiares e volume de alertas | Escolher pelo Brier na validação, registrar limiares de 0,50 e máximo F1, congelar configurações e versões |
| 05 · Avaliação e interpretação | Teste único, ROC-AUC, PR-AUC, precisão, recall, F1, Brier, matrizes de confusão e bootstrap pareado. SHAP das árvores e coeficientes na validação | Gráficos, auditoria por grupo, limitações e relatório final |

A CPU será a referência comum. A comparação opcional com [CUDA no XGBoost](https://xgboost.readthedocs.io/en/stable/gpu/) mantém os parâmetros fixos. Os resultados de GPU serão reportados em separado.

## Fonte e limites

[Yeh e Lien, Default of Credit Card Clients, UCI](https://doi.org/10.24432/C55S3H) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Histórico de abril a setembro de 2005 em Taiwan, em novos dólares taiwaneses. O piloto seleciona 13 dos 23 preditores e padroniza os dados da regressão usando o treino. Há 56 linhas adicionais com preditores originais idênticos e IDs distintos. Serão investigadas antes da modelagem final.

A divisão aleatória não mede desempenho futuro ou transferência para outro país. A amostra reúne clientes que já possuem cartão. Excluir atributos demográficos dos preditores não elimina possíveis vieses indiretos. Estudo de portfólio sem validação para concessão de crédito.

