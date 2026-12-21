# Experimentos de desenvolvimento

[Voltar à avaliação final](README.md)

Os resultados abaixo documentam as decisões anteriores ao teste. A validação preliminar do piloto usa apenas 13 variáveis e não faz parte da seleção final.

## Validação preliminar do piloto 01

18.000 clientes no treino, 6.000 na validação e 6.000 reservados para teste. Divisão estratificada em duas etapas com semente 42. Prevalência no treino de 22,12%. Sem ajuste de hiperparâmetros, calibração ou seleção de limiar.

| Modelo | Brier ↓ | ROC-AUC ↑ | PR-AUC ↑ | Ajuste em CPU (s) |
|---|---:|---:|---:|---:|
| Prevalência do treino | 0,17225 | 0,50000 | — | 0,00121 |
| Regressão logística | 0,16497 | 0,65617 | 0,35982 | 0,04015 |
| XGBoost | 0,15096 | 0,72726 | 0,44402 | 0,14361 |
| LightGBM | 0,15112 | 0,72535 | 0,44221 | 0,11625 |

Os dois modelos de árvores reduziram o erro quadrático das probabilidades em relação à referência constante. A diferença de Brier entre eles foi de cerca de 0,00016. Uma única divisão não estabelece uma vantagem consistente. Os tempos medem uma chamada de ajuste por modelo e dependem do hardware. A área PR usa integração trapezoidal, omitida para o escore constante por falta de pontos intermediários.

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
- **Redundância.** As faturas de agosto e setembro apresentam correlação de Pearson de 0,951 e de Spearman de 0,910. Aplicamos regularização na regressão e interpretamos os coeficientes com cautela. [Pearson](reports/eda_v1/04_correlacoes/pearson.png) · [Spearman](reports/eda_v1/04_correlacoes/spearman.png)
- **Auditoria demográfica.** As taxas nos grupos 1 e 2 de SEX foram 24,01% e 20,89%. A diferença descreve prevalências. A avaliação de erros e calibração por grupo depende dos modelos treinados. [Tabelas por grupo](reports/eda_v1/05_grupos)

[Resultados agregados do Colab](reports/eda_v1) · [Versões, partição e hashes](reports/eda_v1/manifesto.json) · [Taxas e intervalos de Wilson](reports/eda_v1/03_historico/atrasos.csv)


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

## Validação · Escolha do modelo e dos limiares

**LightGBM com calibração sigmoide** obteve o menor Brier entre os 6.000 clientes da validação, dos quais 1.327 tiveram inadimplência. O XGBoost ficou a 0,000206 de diferença. A comparação final usou bootstrap pareado desses dois modelos no teste, mantendo a escolha da validação.

| Modelo | Brier original | Brier sigmoide | Versão escolhida | ROC-AUC | PR-AUC | Ajuste no treino |
|---|---:|---:|---|---:|---:|---:|
| LightGBM | 0,134350 | 0,134329 | Sigmoide | 0,78391 | 0,54778 | 0,569 s |
| XGBoost | 0,134551 | 0,134535 | Sigmoide | 0,78302 | 0,54696 | 0,437 s |
| Regressão logística | 0,136359 | 0,136362 | Original | 0,76809 | 0,53672 | 0,510 s |

A calibração reduziu o Brier em cerca de 0,000021 no LightGBM e 0,000015 no XGBoost. Na regressão, o erro aumentou ligeiramente. As transformações monotônicas preservaram a ordenação dos clientes. Os tempos acima medem um ajuste nos 18.000 clientes de treino, excluindo ajuste do calibrador e geração de previsões fora da dobra.

![Curvas de confiabilidade e distribuição das probabilidades na validação](reports/validacao_v1/calibracao.png)

### Quanto custa em alertas identificar mais casos?

| Cenário do LightGBM | Limiar | Alertas | Precisão | Recall | F1 | Falsos positivos | Casos perdidos |
|---|---:|---:|---:|---:|---:|---:|---:|
| Padrão | 0,5000 | 714 | 68,07% | 36,62% | 0,4762 | 228 | 841 |
| F1 máximo | 0,2903 | 1.365 | 54,21% | 55,76% | 0,5498 | 625 | 587 |
| Recall de 80% | 0,1484 | 2.961 | 35,87% | 80,03% | 0,4953 | 1.899 | 265 |
| Capacidade de 10% | 0,5662 | 600 | 70,00% | 31,65% | 0,4359 | 180 | 907 |

Passar de 0,50 para o limiar de F1 máximo identificou 254 casos adicionais e gerou 397 falsos positivos a mais. A meta de 80% de recall exigiu sinalizar 49,35% da amostra. Sem custos de erro ou capacidade real de atendimento, esses cenários são experimentais.

Os limiares de F1 máximo foram 0,2903 para LightGBM, 0,2984 para XGBoost e 0,2758 para regressão. O teste usou os valores completos registrados no JSON. A escolha na validação pode favorecer essas métricas e os volumes de alerta podem mudar no teste.

[Decisões congeladas](reports/validacao_v1/decisoes.json) · [Cenários dos três modelos](reports/validacao_v1/cenarios.csv) · [Curvas de limiares](reports/validacao_v1/limiares.png) · [Tempos](reports/validacao_v1/tempos.csv) · [Manifesto](reports/validacao_v1/manifesto.json)


## Rastreabilidade da avaliação

Os 13 arquivos de resultados do teste conferem com os hashes do [manifesto recebido](reports/avaliacao_v1/manifesto_recebido.json), assim como o hash das decisões de validação. O arquivo recebido também continha uma referência inválida ao seu próprio hash. O [manifesto normalizado](reports/avaliacao_v1/manifesto.json) remove apenas essa entrada. A exportação do notebook 05 foi corrigida para evitar autorreferência ao repetir a célula. Nenhuma métrica ou decisão foi alterada.

O piloto foi executado em CPU local com Python 3.13.1, NumPy 2.2.3, Pandas 2.2.3 e Scikit-learn 1.9.1. Para as etapas 02 a 05, consulte as versões do Colab em [requirements.txt](requirements.txt). A primeira execução usa CPU. A recuperação de checkpoints depende da versão do ambiente.
