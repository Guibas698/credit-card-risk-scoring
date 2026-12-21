# Credit Card Risk Scoring

**Com o histórico de seis meses de cartão, quão bem conseguimos estimar a inadimplência do mês seguinte?**

O LightGBM calibrado, escolhido na validação, reduziu em **21,87%** o erro quadrático das probabilidades em relação à previsão constante da prevalência do treino. No teste com 6.000 clientes, identificou **729 dos 1.327 casos** e gerou **632 falsos positivos** no limiar de F1 máximo definido na validação.

[Resultados em CSV](reports/avaliacao_v1/teste.csv) · [Metodologia e experimentos](EXPERIMENTOS.md) · [Abrir avaliação no Colab](https://colab.research.google.com/github/Guibas698/credit-card-risk-scoring/blob/main/05_avaliacao.ipynb) · [Fonte UCI](https://doi.org/10.24432/C55S3H)

## Desempenho no teste

| Modelo | Brier ↓ | ROC-AUC | PR-AUC | Precisão | Recall | F1 | Limiar | Ajuste CPU |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| LightGBM · sigmoide | 0,13458 | 0,7814 | 0,5576 | 53,56% | 54,94% | 0,5424 | 0,2903 | 0,612 s |
| XGBoost · sigmoide | 0,13450 | 0,7820 | 0,5564 | 53,86% | 54,71% | 0,5428 | 0,2984 | 0,814 s |
| Regressão logística · original | 0,13776 | 0,7655 | 0,5267 | 52,03% | 54,94% | 0,5345 | 0,2758 | 0,501 s |

**O XGBoost teve o menor Brier no teste.** A diferença LightGBM menos XGBoost foi +0,000083. O [intervalo de 95%](reports/avaliacao_v1/bootstrap.json) de −0,000280 a +0,000426 inclui zero. As 2.000 réplicas pareadas reamostram clientes com os modelos fixos. O resultado é inconclusivo sobre qual dos dois generaliza melhor. Mantivemos o LightGBM como modelo principal conforme a [decisão anterior ao teste](reports/validacao_v1/decisoes.json).

O Brier de referência foi 0,17225. A probabilidade média do LightGBM foi 22,06%, próxima da taxa observada de 22,12%. A curva de calibração permite examinar diferenças por faixa que essa média pode ocultar. A PR-AUC usa integração trapezoidal. Os [tempos](reports/avaliacao_v1/ajustes.csv) medem um ajuste de cada pipeline nos 18.000 clientes do treino, sem busca ou calibração.

![Curvas ROC, precisão e recall e calibração no teste](reports/avaliacao_v1/curvas.png)

## O efeito do limiar sobre a carga de revisão

Reduzir o corte de 0,50 para 0,2903 teria gerado **619 revisões adicionais** no teste. Dessas, 236 identificariam inadimplentes e 383 seriam falsos positivos. Sem custos por erro, o F1 funciona como referência experimental.

| Regra escolhida na validação | Corte | Alertas no teste | Precisão | Recall | Falsos positivos | Casos perdidos |
|---|---:|---:|---:|---:|---:|---:|
| Capacidade de 10% | 0,5662 | 631 | 68,78% | 32,71% | 197 | 893 |
| Padrão | 0,5000 | 742 | 66,44% | 37,15% | 249 | 834 |
| F1 máximo | 0,2903 | 1.361 | 53,56% | 54,94% | 632 | 598 |
| Meta de 80% de recall | 0,1484 | 2.964 | 35,36% | 78,98% | 1.916 | 279 |

O corte que sinalizou 10% na validação sinalizou 10,52% no teste. Uma equipe com capacidade para 600 revisões receberia 31 alertas além do limite. A regra de 80% de recall também ficou aquém da meta. [Todos os cenários](reports/avaliacao_v1/cenarios.csv)

![Matrizes de confusão no teste com os limiares de F1 da validação](reports/avaliacao_v1/matrizes.png)

## Quais informações mais contribuíram?

Na comparação controlada, acrescentar os estados de pagamento e as variáveis derivadas melhorou o Brier em todas as nove comparações pareadas. Para o LightGBM, a média caiu de 0,14987 para 0,13367. A otimização posterior levou a 0,13328 nas mesmas dobras. O conjunto de atributos teve um efeito maior que a busca de hiperparâmetros neste experimento. [Comparações por dobra](reports/modelagem_v1/comparacao.csv)

**Recência e atraso máximo** lideraram a importância média absoluta de SHAP em ambas as árvores. Recência zero indica atraso em setembro e seis indica ausência de códigos positivos na janela. O gráfico usa 800 clientes da validação. Cada ponto representa a contribuição de um atributo para a margem bruta do modelo, antes da calibração. Valores à direita elevam essa margem.

![Distribuição dos valores SHAP do LightGBM na validação](reports/avaliacao_v1/LightGBM_shap.png)

Na regressão, o indicador do código 1 de setembro teve coeficiente −0,577 e o do código 2 teve +0,475. Como a codificação preservou todas as categorias, a diferença entre coeficientes do mesmo mês é mais informativa que um sinal isolado. Os estados mensais e as medidas derivadas se sobrepõem. As associações não identificam efeitos causais.

[SHAP do XGBoost](reports/avaliacao_v1/XGBoost_shap.png) · [Coeficientes](reports/avaliacao_v1/coeficientes.csv) · [Gráfico da regressão](reports/avaliacao_v1/coeficientes.png)

## Auditoria e limites de uso

Sexo, idade, escolaridade e estado civil ficaram fora dos preditores. A auditoria aplica o mesmo corte de 0,2903 aos grupos do LightGBM. O erro médio é a probabilidade média prevista menos a frequência observada.

| Grupo na base | Clientes | Recall | Taxa de falsos positivos | Erro médio |
|---|---:|---:|---:|---:|
| SEX = 1 | 2.402 | 54,90% | 15,21% | −0,76 p.p. |
| SEX = 2 | 3.598 | 54,96% | 12,43% | +0,40 p.p. |

O recall foi semelhante, mas a taxa de falsos positivos diferiu em 2,78 pontos percentuais. Variáveis financeiras podem refletir diferenças demográficas. A análise é descritiva e não certifica equidade. A [auditoria completa](reports/avaliacao_v1/grupos.csv) omite grupos com menos de 30 clientes e sinaliza denominadores pequenos. A faixa de 60 anos ou mais, por exemplo, reúne somente 76 clientes.

Os dados são de clientes de cartão em Taiwan, de abril a setembro de 2005, com valores em novos dólares taiwaneses. A divisão aleatória de uma única coorte não mede desempenho em períodos futuros, outros países ou novos solicitantes. **Estudo de portfólio sem validação para concessão real de crédito.**

## Como reproduzir no Google Colab

Cada notebook baixa a fonte da UCI e incorpora as decisões anteriores. Para reproduzir apenas a avaliação, abra o 05 em uma sessão CPU nova e selecione **Executar tudo**. Para acompanhar o estudo, siga a ordem abaixo. Os botões abrem o código diretamente.

| Etapa | Notebook | Google Colab | Relatório |
|---|---|---|---|
| 01 | [Piloto](01_piloto.ipynb) | [![Abrir Piloto no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/credit-card-risk-scoring/blob/main/01_piloto.ipynb) | [Resultados](validacao_piloto.csv) |
| 02 | [Exploração](02_eda.ipynb) | [![Abrir Exploração no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/credit-card-risk-scoring/blob/main/02_eda.ipynb) | [Resultados](reports/eda_v1) |
| 03 | [Modelagem](03_modelagem.ipynb) | [![Abrir Modelagem no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/credit-card-risk-scoring/blob/main/03_modelagem.ipynb) | [Resultados](reports/modelagem_v1) |
| 04 | [Calibração e limiares](04_validacao.ipynb) | [![Abrir Calibração e limiares no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/credit-card-risk-scoring/blob/main/04_validacao.ipynb) | [Resultados](reports/validacao_v1) |
| 05 | [Avaliação final](05_avaliacao.ipynb) | [![Abrir Avaliação final no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/credit-card-risk-scoring/blob/main/05_avaliacao.ipynb) | [Resultados](reports/avaliacao_v1) |

### Protocolo

1. **Divisão estratificada** com semente 42 em treino (18.000), validação (6.000) e teste (6.000). A exploração orientada à modelagem usou o treino. O ID foi excluído dos preditores.
2. **Treino** com transformações dentro das dobras, regressão regularizada e dois modelos de árvores. Três dobras, 87 ajustes ampliados e nove controles. Seleção por Brier médio. A distribuição original das classes foi preservada.
3. **Validação** para escolher entre probabilidades originais e calibração sigmoide ajustada nas previsões fora da dobra do treino. A seleção do modelo principal usou o menor Brier e os limiares de cada modelo foram fixados nessa etapa.
4. **Teste** após reproduzir as probabilidades da validação por hash nos três modelos. Nenhum hiperparâmetro, calibrador ou limiar foi ajustado com o teste. Os resultados são apresentados na ordem definida pela validação.

Nos notebooks 02 a 05, autorize o Drive para salvar checkpoints em **Meu Drive/CreditCardRiskScoring**. Para retomar, execute tudo na mesma versão e ambiente. Mantenha os checkpoints privados e remova saídas com exemplos individuais antes de publicar cópias executadas. O piloto oferece comparação opcional com GPU. Os resultados publicados usam CPU.

[Dependências do Colab](requirements.txt) · [Ambiente da avaliação](reports/avaliacao_v1/manifesto.json) · [Histórico metodológico](EXPERIMENTOS.md)

## Fonte e atribuição

I-Cheng Yeh e Che-hui Lien. [Default of Credit Card Clients](https://doi.org/10.24432/C55S3H). UCI Machine Learning Repository, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). O estudo derivou atributos financeiros, tabelas agregadas e gráficos da base. Artigo de referência de 2009, [The comparisons of data mining techniques for the predictive accuracy of probability of default of credit card clients](https://doi.org/10.1016/j.eswa.2007.12.020).

