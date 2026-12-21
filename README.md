# Credit Card Risk Scoring

Estimativa da probabilidade de inadimplência no mês seguinte a partir de seis meses de histórico financeiro de clientes de cartão em Taiwan. O projeto compara regressão logística, XGBoost e LightGBM pelo erro das probabilidades previstas, pela discriminação e pelo efeito dos limiares de alerta.

**04 · Calibração e limiares** [![Abrir validação no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/credit-card-risk-scoring/blob/main/04_validacao.ipynb) · [Ver código](04_validacao.ipynb)

**03 · Modelagem** [![Abrir modelagem no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/credit-card-risk-scoring/blob/main/03_modelagem.ipynb) · [Ver código](03_modelagem.ipynb)
**02 · Análise exploratória** [![Abrir EDA no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/credit-card-risk-scoring/blob/main/02_eda.ipynb) · [Ver código](02_eda.ipynb)

**01 · Piloto** [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/credit-card-risk-scoring/blob/main/01_piloto.ipynb) · [Ver notebook executado](01_piloto.ipynb) · [Baixar métricas](validacao_piloto.csv)

## Etapa atual · Validação no Colab

Execute apenas o notebook 04 em CPU com o Drive autorizado. Ele já contém os parâmetros do notebook 03. Em caso de queda, execute tudo de novo na mesma versão. Os ajustes de base são recuperados e a calibração é refeita. Compartilhe apenas **Meu Drive/CreditCardRiskScoring/04_validacao/v1/validacao_v1.zip**. Os checkpoints privados contêm probabilidades por cliente.

A etapa compara as versões original e calibrada por regressão sigmoide ajustada com previsões fora da dobra no treino. Os 6.000 clientes de validação orientam a escolha pelo Brier e os limiares. O cenário principal maximiza F1. Também medimos o corte 0,50, a meta ilustrativa de 80% de recall e a capacidade de sinalizar até 10% da validação. Os resultados da etapa 04 ainda estão pendentes.

## Modelagem · Resultados do Colab

**A ampliação dos atributos reduziu o erro nas nove comparações pareadas.** Mantendo os parâmetros fixos, o Brier médio caiu de 0,16372 para 0,13495 na regressão, de 0,15023 para 0,13368 no XGBoost e de 0,14987 para 0,13367 no LightGBM. A comparação mede o efeito conjunto dos códigos de pagamento e dos atributos derivados. As reduções adicionais obtidas pela busca foram inferiores a 0,0004 em cada família.

![Brier médio dos modelos com atributos financeiros e ampliados](reports/modelagem_v1/atributos.png)

### Configuração selecionada em cada família

| Modelo | Brier médio ± DP | ROC-AUC | PR-AUC | Ajustes da família | Tempo acumulado |
|---|---:|---:|---:|---:|---:|
| LightGBM | 0,13328 ± 0,00162 | 0,78718 | 0,56557 | 39 | 27,70 s |
| XGBoost | 0,13343 ± 0,00158 | 0,78642 | 0,56374 | 39 | 37,98 s |
| Regressão logística | 0,13472 ± 0,00195 | 0,77933 | 0,54846 | 18 | 55,54 s |

Os 96 ajustes em CPU somaram **121,22 s** de treinamento, incluindo os controles. Os tempos excluem leitura, previsões e gravação. As métricas são médias de três dobras estratificadas em 18.000 clientes de treino. O desvio padrão entre dobras não é um intervalo de confiança. Como as mesmas dobras orientaram a busca, as médias podem ser otimistas. A diferença de 0,00015 entre os dois modelos de árvores não estabelece superioridade consistente.

[Parâmetros escolhidos](reports/modelagem_v1/selecionados.json) · [Detalhes por dobra](reports/modelagem_v1/dobras.csv) · [Comparação pareada](reports/modelagem_v1/comparacao.csv) · [Ambiente e configurações](reports/modelagem_v1/manifesto.json)

### Reproduzir a modelagem no Colab

Abra somente o notebook 03 em CPU, selecione **Executar tudo** e autorize o Drive. A etapa verifica a partição contra o manifesto da EDA, gera os atributos e executa 96 ajustes nas mesmas três dobras do treino. O teste fica reservado.

- **Comparação controlada** — 9 ajustes com os 13 campos financeiros e 9 com o conjunto ampliado, mantendo os parâmetros de cada família. Estes últimos já integram os 87 ajustes da busca.
- **Retomada** — execute tudo novamente com a mesma versão e ambiente. Os ajustes concluídos são lidos do Drive. Se mudar o código, incremente a versão.
- **Saída** — Meu Drive/CreditCardRiskScoring/03_modelagem/v1/modelagem_v1.zip. O pacote inclui os tempos de ajuste, métricas por dobra, gráfico comparativo, parâmetros escolhidos e manifesto. O notebook 04 usará esses parâmetros na etapa de calibração.

## O que o histórico de pagamentos revela?

Entre os 18.000 clientes de treino, 3.982 tiveram inadimplência no mês seguinte (22,12%). A frequência de códigos positivos de atraso separou grupos com riscos observados bem diferentes.

![Inadimplência por frequência de atrasos com intervalos de Wilson de 95% e comportamento mensal](reports/eda_v1/03_historico/historico.png)

| Meses com código positivo | Clientes | Inadimplentes | Taxa | IC de 95% |
|---:|---:|---:|---:|---:|
| 0 | 11.888 | 1.352 | 11,37% | 10,81% a 11,96% |
| 1 | 2.691 | 816 | 30,32% | 28,61% a 32,09% |
| 2 | 1.136 | 452 | 39,79% | 36,98% a 42,66% |
| 3 | 718 | 365 | 50,84% | 47,18% a 54,48% |
| 4 | 589 | 341 | 57,89% | 53,87% a 61,82% |
| 5 | 195 | 114 | 58,46% | 51,45% a 65,15% |
| 6 | 783 | 542 | 69,22% | 65,90% a 72,35% |

O grupo sem atraso positivo ainda concentrou 1.352 dos 3.982 eventos. Uma regra que sinalizasse apenas clientes com algum atraso deixaria cerca de 34% dos casos sem alerta no treino. Os intervalos se sobrepõem nos grupos com quatro e cinco meses. A associação observada motiva testar frequência e recência em validação cruzada.

### Decisões de modelagem apoiadas pela EDA

- **Códigos de pagamento.** O código 1 aparece 2.269 vezes em setembro e 17 em agosto. Essa discrepância exige cautela ao interpretar a alta mensal como deterioração real. Preservamos os estados de cada mês como categorias, inclusive −2 e 0, sem lhes atribuir significados ausentes do dicionário. [Contagens](reports/eda_v1/01_integridade/codigos.csv)
- **Uso do limite.** Há 1.183 clientes com fatura negativa e 2.347 acima do limite em pelo menos um mês. Todos os limites são positivos. Mantemos valores extremos e criamos indicadores separados. Há 20 perfis repetidos adicionais com IDs distintos no treino. Mantemos essas linhas pela ausência de evidência de duplicidade cadastral. [Auditoria](reports/eda_v1/01_integridade/auditoria.csv) · [Distribuições](reports/eda_v1/02_distribuicoes/distribuicoes.png)
- **Redundância.** As faturas de agosto e setembro apresentam correlação de Pearson de 0,951 e de Spearman de 0,910. Aplicamos regularização na regressão e interpretaremos os coeficientes com cautela. [Pearson](reports/eda_v1/04_correlacoes/pearson.png) · [Spearman](reports/eda_v1/04_correlacoes/spearman.png)
- **Auditoria demográfica.** As taxas nos grupos 1 e 2 de SEX foram 24,01% e 20,89%. A diferença descreve prevalências. A avaliação de erros e calibração por grupo depende dos modelos treinados. [Tabelas por grupo](reports/eda_v1/05_grupos)

[Resultados agregados do Colab](reports/eda_v1) · [Versões, partição e hashes](reports/eda_v1/manifesto.json) · [Taxas e intervalos de Wilson](reports/eda_v1/03_historico/atrasos.csv)


## Executar a EDA no Colab

Abra o notebook 02, mantenha **USAR_DRIVE** e **BAIXAR_ZIP** ativados, clique em **Executar tudo** e autorize a montagem do Drive. A análise usa somente o treino. CPU é suficiente, inclusive no Colab Pro. A execução no Colab foi concluída.

- **Retomada** — execute tudo novamente com a mesma versão. O notebook refaz a leitura e a separação, recupera os blocos concluídos e recalcula os incompletos. Mudanças nas bibliotecas, na partição ou na versão iniciam outro conjunto de checkpoints.
- **Saída** — o arquivo Meu Drive/CreditCardRiskScoring/02_eda/v1/eda_v1.zip reúne PNGs, CSVs agregados, tempos por bloco e manifesto. O download é automático. Guarde o ZIP para revisão. Sem Drive, os arquivos da sessão podem ser perdidos.


## Executar o piloto no Google Colab

1. Abra o botão acima e conecte-se a uma sessão Python. CPU é suficiente para o piloto.
2. Para comparar o XGBoost em CPU e GPU no Colab Pro, selecione uma GPU em **Ambiente de execução → Alterar tipo de ambiente de execução** e marque **COMPARAR_GPU** na primeira célula. O notebook confirma se o treinamento usou CUDA.
3. Selecione **Executar tudo**. O notebook instala os complementos, baixa o Excel da UCI, verifica o SHA-256 e registra as versões. Dispensa Drive, tokens e clonagem.
4. Baixe validacao_piloto.csv pelo painel de arquivos antes de encerrar a sessão. Salve uma cópia do notebook no Drive para preservar suas alterações.

A execução publicada foi feita localmente em CPU com Python 3.13.1 e as [versões registradas](requirements.txt). No Colab, mantemos NumPy, Pandas e Scikit-learn do ambiente e exibimos suas versões. A execução hospedada e o caminho CUDA ainda precisam de verificação.

## Validação preliminar do piloto 01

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
| 02 · Exploração concluída | Distribuições e correlações no treino com Matplotlib e Seaborn, categorias ambíguas, faturas negativas e perfis repetidos | Regras de tratamento documentadas |
| 03 · Modelagem concluída | Frequência e recência de atrasos, utilização, tendências e testes de alinhamento mensal. Comparar com os 13 atributos do piloto | Pipelines sem vazamento, 3 dobras e 5/12/12 configurações por algoritmo, com tempos reais |
| 04 · Validação publicada, execução pendente | Calibração sigmoide com previsões fora da dobra no treino, curvas de confiabilidade, Brier, limiares e volume de alertas | Escolher pelo Brier na validação, registrar limiares de 0,50 e máximo F1, congelar configurações e versões |
| 05 · Avaliação e interpretação | Teste único, ROC-AUC, PR-AUC, precisão, recall, F1, Brier, matrizes de confusão e bootstrap pareado. SHAP das árvores e coeficientes na validação | Gráficos, auditoria por grupo, limitações e relatório final |

A CPU será a referência comum. A comparação opcional com [CUDA no XGBoost](https://xgboost.readthedocs.io/en/stable/gpu/) mantém os parâmetros fixos. Os resultados de GPU serão reportados em separado.

## Fonte e limites

[Yeh e Lien, Default of Credit Card Clients, UCI](https://doi.org/10.24432/C55S3H) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Histórico de abril a setembro de 2005 em Taiwan, em novos dólares taiwaneses. O piloto seleciona 13 dos 23 preditores e padroniza os dados da regressão usando o treino. Há 56 linhas adicionais com preditores originais idênticos e IDs distintos. Serão investigadas antes da modelagem final.

A divisão aleatória não mede desempenho futuro ou transferência para outro país. A amostra reúne clientes que já possuem cartão. Excluir atributos demográficos dos preditores não elimina possíveis vieses indiretos. Estudo de portfólio sem validação para concessão de crédito.



