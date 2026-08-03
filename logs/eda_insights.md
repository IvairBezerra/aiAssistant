# Log versionado — Análise exploratória de expectativa de vida

**Última atualização:** 2026-08-03  
**Dataset completo:** `data/dados_originais.csv`  
**Amostra usada na pergunta 6:** `data/amostra.csv`

## Objetivo

Investigar fatores associados à expectativa de vida, documentando para cada
análise a decisão metodológica, a hipótese, o tratamento de valores ausentes e
outliers, os resultados e suas limitações.

## Escopo e proveniência

- As perguntas 1 a 5 foram calculadas sobre o dataset completo.
- A pergunta 6, sobre álcool e expectativa de vida, foi calculada sobre a
  amostra atual de 10 países.
- Resultados da amostra são exploratórios e não devem ser generalizados para o
  conjunto completo.
- Os dados originais são preservados; tratamentos são aplicados somente nas
  estruturas utilizadas em cada análise.

## 1. Validação do dataset completo

### Decisão

Validar estrutura, cobertura, duplicidades e ausências antes de corrigir,
excluir ou imputar valores.

### Hipótese

As ausências não se distribuem igualmente entre as variáveis, e indicadores
como população, vacinação e PIB devem concentrar a maior incompletude.

### Resultado

- Dimensões: **2.938 linhas e 19 colunas**.
- Países: **193**.
- Período: **2000 a 2015**.
- Linhas completamente duplicadas: **0**.
- Duplicidades na chave lógica `country-year`: **0**.
- Status: **2.426** linhas `Developing` e **512** linhas `Developed`.

### Valores ausentes no dataset completo

| Variável | Ausentes | Percentual |
|---|---:|---:|
| `population` | 652 | 22,19% |
| `hepatitisB` | 553 | 18,82% |
| `gdp` | 448 | 15,25% |
| `total_expenditure` | 226 | 7,69% |
| `alcohol` | 194 | 6,60% |
| `school` | 163 | 5,55% |
| `bmi` | 34 | 1,16% |
| `thinness_till19` | 34 | 1,16% |
| `thinness_till9` | 34 | 1,16% |
| `diphtheria` | 19 | 0,65% |
| `polio` | 19 | 0,65% |
| `life_expectancy` | 10 | 0,34% |
| `adult_mortality` | 10 | 0,34% |

### Decisão sobre valores ausentes

- Não imputar `life_expectancy`, pois é a variável de interesse.
- Usar exclusão pareada nas correlações: cada coeficiente utiliza apenas as
  linhas em que as duas variáveis necessárias estão preenchidas.
- Informar o número de pares utilizados em cada resultado.
- Não aplicar imputação global antes de investigar o padrão das ausências.
- Quando uma imputação for considerada, apresentá-la como análise de
  sensibilidade e não como dado observado.

## 2. Decisão geral sobre outliers

### Decisão

- Usar o intervalo interquartil (IQR) para sinalizar valores extremos.
- Não excluir automaticamente um outlier: um valor extremo pode representar
  uma situação sanitária real.
- Comparar resultados com e sem valores extremos quando eles alterarem
  substancialmente a conclusão.
- Preferir Spearman para relações monotônicas e assimétricas.
- Quando a pergunta for especificamente linear, usar Pearson e verificar
  visualmente a linearidade e a sensibilidade a outliers.
- Preservar sempre as colunas e observações originais.

### Hipótese

Contagens como sarampo, mortes infantis e população, além de PIB e HIV, podem
ter distribuições fortemente assimétricas. Por isso, médias e Pearson podem ser
dominados por poucas observações.

### Resultado

O IQR foi adotado como mecanismo de triagem, não como prova de erro. Valores
suspeitos de escala, especialmente em séries de `population` e `gdp`, precisam
ser verificados por país e ano antes de qualquer correção.

## 3. Pergunta 1 — Quais variáveis estão mais associadas à expectativa de vida?

### Decisão

Calcular correlações de Spearman com exclusão pareada, preservando valores
extremos e registrando o número de pares válidos.

### Hipótese

Escolaridade, PIB e vacinação terão associação positiva; HIV, mortalidade e
magreza terão associação negativa com a expectativa de vida.

### Resultado

| Variável | Spearman | Pares válidos | Interpretação |
|---|---:|---:|---|
| `school` | 0,814 | 2.768 | muito forte e positiva |
| `hiv` | -0,754 | 2.928 | forte e negativa |
| `adult_mortality` | -0,650 | 2.928 | forte e negativa |
| `gdp` | 0,642 | 2.485 | forte e positiva |
| `thinness_till9` | -0,621 | 2.896 | forte e negativa |

### Insight

Escolaridade apresenta a maior associação monotônica com expectativa de vida.
HIV e mortalidade adulta aparecem como os principais indicadores negativamente
associados. Essas associações não demonstram causalidade e podem compartilhar
determinantes socioeconômicos.

## 4. Pergunta 2 — Existem diferenças entre os grupos de status?

### Decisão

Comparar contagem, média e mediana. Devido à diferença de tamanho entre os
grupos, priorizar medianas e não interpretar a comparação como efeito causal do
status.

### Hipótese

O grupo `Developed` apresentará maior expectativa de vida, escolaridade e PIB,
além de menor mortalidade adulta.

### Resultado

| Indicador | Developed | Developing |
|---|---:|---:|
| Expectativa de vida — mediana | 79,25 | 69,00 |
| Expectativa de vida — média | 79,20 | 67,11 |
| Mortalidade adulta — mediana | 73,00 | 163,00 |
| Escolaridade — mediana | 15,80 | 11,70 |
| PIB — mediana | 13.560,72 | 1.246,02 |

### Insight

O grupo desenvolvido apresenta indicadores claramente mais favoráveis. A
diferença é descritiva e pode refletir renda, escolaridade, infraestrutura e
acesso à saúde, não apenas o rótulo de status.

## 5. Pergunta 3 — Como indicadores de mortalidade se relacionam com a expectativa de vida?

### Decisão

Usar Spearman e exclusão pareada. Manter valores extremos na análise principal.

### Hipótese

Mortalidade adulta, mortes infantis e HIV terão associações negativas.

### Resultado

| Indicador | Spearman | Pares válidos | Interpretação |
|---|---:|---:|---|
| `adult_mortality` | -0,650 | 2.928 | forte e negativa |
| `inf_death` | -0,601 | 2.928 | forte e negativa |
| `hiv` | -0,754 | 2.928 | forte e negativa |

### Insight

Os três indicadores se relacionam negativamente com expectativa de vida, com
HIV apresentando a associação mais intensa. `inf_death` é uma contagem absoluta
e deve ser transformada em taxa quando houver denominador populacional
confiável.

## 6. Pergunta 4 — Cobertura vacinal está associada à expectativa de vida?

### Decisão

Criar um índice como a média de `hepatitisB`, `polio` e `diphtheria`, exigindo
pelo menos duas coberturas preenchidas. Calcular Spearman por casos completos.

### Hipótese

Maior cobertura vacinal estará associada a maior expectativa de vida.

### Resultado

- Pares válidos: **2.909**.
- Spearman entre índice vacinal e expectativa de vida: **0,499**.
- Interpretação: associação moderada e positiva.

### Insight

Países-ano com maior cobertura vacinal tendem a apresentar maior expectativa
de vida. O índice resume três vacinas e pode ocultar diferenças específicas
entre elas.

## 7. Pergunta 5 — Escolaridade, PIB e gasto em saúde estão associados à expectativa de vida?

### Decisão

Usar Spearman com exclusão pareada. Utilizar escala logarítmica para visualizar
PIB devido à sua assimetria, sem alterar o valor original.

### Hipótese

Escolaridade e PIB terão associações positivas mais fortes que gasto total em
saúde.

### Resultado

| Indicador | Spearman | Pares válidos | Interpretação |
|---|---:|---:|---|
| `school` | 0,814 | 2.768 | muito forte e positiva |
| `gdp` | 0,642 | 2.485 | forte e positiva |
| `total_expenditure` | 0,294 | 2.702 | fraca e positiva |

### Insight

Escolaridade é o indicador socioeconômico com associação mais forte. PIB
também apresenta relação relevante, enquanto gasto total em saúde isoladamente
tem associação mais fraca. A eficiência e a distribuição do gasto podem ser
mais importantes que seu nível agregado.

## 8. Pergunta 6 — Qual é a relação entre expectativa de vida e consumo de álcool?

**Fonte específica:** amostra atual de 10 países em `data/amostra.csv`.

### Decisão

- Usar Pearson porque a pergunta foi reformulada para avaliar relação linear.
- Excluir apenas registros sem `life_expectancy` ou `alcohol`.
- Não imputar `alcohol`, pois preencher 10% de uma amostra tão pequena poderia
  alterar artificialmente o coeficiente.
- Comparar Pearson com e sem outliers de álcool identificados pelo IQR.
- Manter os outliers no resultado principal e usar sua retirada somente como
  análise de sensibilidade.

### Hipótese

Pode existir uma relação linear entre as variáveis, mas a associação pode ser
influenciada por países com consumo elevado e por confundidores como renda,
escolaridade, status e acesso à saúde.

### Tratamento de valores ausentes

- Observações na amostra: **10**.
- Ausências em `life_expectancy`: **0**.
- Ausências em `alcohol`: **1 (10%)**.
- Registro sem álcool: **Malta**, com `life_expectancy = 81,7`.
- Método: exclusão pareada, sem imputação.
- Pares completos utilizados: **9**.

Malta tem expectativa de vida elevada. Sua exclusão pode afetar o resultado;
por isso, a correlação deve ser interpretada como condicional aos nove pares
observados, e não como retrato completo dos dez países.

### Tratamento de outliers

- Limite superior de álcool pelo IQR na amostra: **6,64**.
- Outliers sinalizados: **Bulgária (10,80)** e **Polônia (11,63)**.
- Esses valores não foram considerados erros; representam observações reais a
  serem preservadas.

### Resultado

| Cenário | n | Pearson | Spearman |
|---|---:|---:|---:|
| Nove pares completos | 9 | 0,631 | 0,494 |
| Sem Bulgária e Polônia | 7 | 0,121 | -0,090 |

### Insight

Com os nove pares completos, Pearson sugere uma relação linear positiva
moderadamente forte. Contudo, ao retirar os dois valores extremos, Pearson cai
para 0,121 e a relação fica muito fraca. Portanto, a associação inicial não é
robusta e é fortemente influenciada por Bulgária e Polônia.

Não há evidência suficiente, nesta amostra, para afirmar que maior consumo de
álcool esteja associado a maior expectativa de vida. Além dos outliers, a
ausência de Malta e possíveis confundidores impedem uma conclusão causal.

### Próximo passo

Repetir a análise no dataset completo, onde `alcohol` possui 194 ausências
(6,60%). Avaliar o padrão dessas ausências, estratificar por `status` e usar um
modelo que controle pelo menos `school`, `gdp`, ano e país.

## Limitações gerais

- Correlação não implica causalidade.
- Há medidas repetidas por país ao longo dos anos; correlações simples não
  modelam essa dependência temporal.
- Algumas variáveis são contagens absolutas e dependem do tamanho populacional.
- A população contém ausências e aparentes problemas de escala, o que limita o
  cálculo imediato de taxas.
- Exclusão pareada produz tamanhos amostrais diferentes entre análises.
- Resultados da amostra de 10 países não devem ser extrapolados para o dataset
  completo.

## Histórico de revisão

- **2026-08-03:** log reconciliado. Resultados das perguntas 1–5 foram
  identificados corretamente como provenientes do dataset completo. A pergunta
  6 foi atualizada com a amostra corrente, incluindo Malta como valor ausente
  de `alcohol`, exclusão pareada e sensibilidade a outliers.
