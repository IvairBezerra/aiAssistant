# Log da análise exploratória

Dataset: `dados/dados_originais.csv`

<!-- ETAPA_1_INICIO -->
## Etapa 1 — Carregamento e inspeção inicial

**Atualizado em:** 2026-08-02T22:15:15-03:00

**Decisão**

Manter inicialmente as 19 colunas e preservar os dados originais. Nenhuma imputação, exclusão ou correção será realizada antes da avaliação da qualidade.

**Hipótese**

As ausências e possíveis erros de escala não estão distribuídos aleatoriamente entre países e anos.

**Resultado**

O dataset possui 2.938 linhas e 19 colunas. O esquema corresponde ao esperado. Foram observados valores ausentes em diversas variáveis. Population, hepatitisB e gdp apresentam visualmente maior volume de ausências. Nos primeiros registros do Afeganistão, population e gdp mostram variações que podem indicar perda de dígitos ou diferenças de escala; isso ainda não foi confirmado.

**Próximo passo**

Quantificar valores ausentes, duplicidades, cobertura temporal e valores fora de faixas plausíveis.
<!-- ETAPA_1_FIM -->

<!-- ETAPA_2_INICIO -->
## Etapa 2 — Avaliação da qualidade dos dados

**Atualizado em:** 2026-08-02T22:17:27-03:00

**Decisão**

Quantificar ausências e inconsistências antes de escolher regras de remoção, correção ou imputação. A combinação country-year será tratada como chave lógica do dataset.

**Hipótese**

Population, hepatitisB e gdp concentram as maiores proporções de ausência. Também podem existir erros de escala em séries históricas de população ou PIB.

**Resultado**

O dataset contém 0 linhas completamente duplicadas e
0 duplicidades da chave `country-year`.

A cobertura vai de 2000 a 2015, com
193 países e 16 anos distintos.

Principais ausências:

- `population`: 652 (22.19%)
- `hepatitisB`: 553 (18.82%)
- `gdp`: 448 (15.25%)
- `total_expenditure`: 226 (7.69%)
- `alcohol`: 194 (6.60%)
- `school`: 163 (5.55%)
- `bmi`: 34 (1.16%)
- `thinness_till19`: 34 (1.16%)

Violações encontradas pelos testes básicos:

- Nenhuma violação foi encontrada nos testes básicos.

**Próximo passo**

Examinar a distribuição das variáveis, detectar valores extremos e investigar especialmente as séries de population e gdp.
<!-- ETAPA_2_FIM -->
