# DRE Gerencial | Power BI — V2.0

**Barbara Veloso D'Almeida** · Business Intelligence & Análise Financeira

Dashboard de demonstração do resultado gerencial que relaciona receita, custos, despesas e rentabilidade para explicar a evolução do desempenho financeiro.

> Projeto demonstrativo com dados fictícios e simulados. Os valores não representam resultados de uma empresa real.

## Acesse o projeto

| Arquivo | Descrição |
|---|---|
| [Dashboard Power BI (.pbix)](dre-v2.pbix) | Relatório final com duas páginas interativas e modelo incorporado |
| [Base de dados (.xlsx)](base-dre.xlsx) | 108 registros mensais simulados, de janeiro de 2025 a junho de 2026 |
| [Medidas DAX](medidas-dax.md) | 41 medidas, lógica de comparações, margens e estrutura da DRE |

## 1. Desafio de negócio

O crescimento da receita nem sempre significa melhoria da rentabilidade. O projeto procura responder:

- Como a receita líquida e o resultado operacional evoluem mensalmente?
- Quais custos e despesas mais comprometem a margem?
- Como o resultado se compara ao mesmo período do ano anterior?
- Qual é a participação de cada conta no resultado gerencial?

## 2. Evolução da V1.0 para a V2.0

| V1.0 | V2.0 |
|---|---|
| Uma página de indicadores e demonstrativo | Duas páginas com propósitos complementares |
| Custos proporcionais à receita | Sazonalidade e oscilações independentes de custos, deduções e despesas |
| Indicadores agregados | Receita líquida, resultado operacional, margem e resultado após financeiro, com comparação anual |
| Matriz resumida | DRE mensal estruturada, análises vertical e horizontal acumuladas |
| Evolução mensal do resultado | Gráficos de evolução, cascata e composição da receita líquida |

A identidade visual em tons claros mantém a coerência com o projeto de Faturamento & Recebíveis.

## 3. Páginas do dashboard

### Visão Executiva

- Quatro KPIs principais: receita líquida, resultado operacional, margem operacional e resultado após financeiro.
- Gráfico de evolução mensal da receita líquida e do resultado operacional.
- Cascata da receita bruta ao resultado após despesas financeiras.
- Comparativo com o mesmo período do ano anterior; variações de receita e resultados em percentual e da margem em pontos percentuais.

### DRE Analítica

- Matriz mensal com contas, subtotais gerenciais, margens e total do período.
- Tabela de comparação acumulada, análise vertical (AV) e análise horizontal (AH).
- Gráfico de composição da receita líquida.
- Filtros de ano e período independentes em cada página.

## 4. Modelo de dados e tratamento

**Ferramentas:** Power BI Desktop, Power Query (M), DAX e Excel.

A tabela de fatos contém 108 linhas: seis contas em cada um dos 18 meses. Receitas têm sinal positivo; deduções, custos e despesas têm sinal negativo. A versão 2.0 introduz variações de receita e despesas para simular um cenário empresarial mais dinâmico.

| Tabela | Função |
|---|---|
| DRE_Financeiro | Datas, ano, mês, categorias, contas, subcontas e valores |
| Meses | Ordenação e contexto mensal; relação 1:N com DRE_Financeiro |
| Ano e Período | Seletores desconectados; aplicados pelas medidas DAX |
| Linhas DRE | Ordem e estrutura das contas, subtotais e margens |
| Ponte DRE | Etapas do gráfico cascata |
| Composição | Componentes da receita líquida |
| Comparativo | Indicadores do período atual e anterior |

A origem é incorporada ao Power Query, sem dependência de caminho local. A planilha acompanha o relatório para reprodução e validação.

## 5. Regras e indicadores

| Indicador | Definição |
|---|---|
| Receita líquida | Receita bruta + deduções (negativas) |
| Resultado bruto | Receita líquida + custo operacional (negativo) |
| Resultado operacional | Resultado bruto + despesas administrativas e comerciais |
| Margem operacional | Resultado operacional / receita líquida |
| Resultado após financeiro | Resultado operacional + despesas financeiras |
| Margem após financeiro | Resultado após financeiro / receita líquida |
| Análise vertical | Valor da conta / receita líquida |
| Análise horizontal | (Valor atual − valor anterior) / valor absoluto do anterior |
| Variação de margem | Margem atual − margem anterior, em pontos percentuais |

Como as despesas têm sinal negativo, uma elevação da despesa aparece como variação horizontal negativa. Margens são calculadas sobre os totais do contexto selecionado, e não pela soma dos percentuais mensais.

## 6. Resultados ilustrativos

Comparação entre janeiro e junho de 2025 e de 2026.

| Indicador | 2025 | 2026 | Variação |
|---|---:|---:|---:|
| Receita líquida | R$ 996.718,74 | R$ 1.065.447,98 | +6,9% |
| Resultado operacional | R$ 296.914,78 | R$ 286.254,77 | −3,6% |
| Margem operacional | 29,8% | 26,9% | −2,9 p.p. |
| Resultado após financeiro | R$ 261.006,64 | R$ 240.105,33 | −8,0% |

**Insights:**

- O avanço da receita líquida não se traduziu em aumento do resultado operacional.
- O custo operacional aumentou 14,9% em valor absoluto; sua participação na receita líquida passou de aproximadamente 42,3% para 45,4%.
- Março de 2026 apresentou margem operacional de 19,0%, com recuperação nos meses de maio e junho para 32,6% e 34,4%, respectivamente.
- A pressão dos custos e das despesas financeiras explica parte da deterioração dos resultados.

## 7. Como abrir e explorar

1. Baixe o PBIX e abra-o no Power BI Desktop atualizado.
2. Navegue entre **Visão Executiva** e **DRE Analítica**.
3. Escolha o ano e o período em cada página. Sem seleção, o modelo utiliza janeiro a junho de 2026.
4. Explore o comparativo, a cascata e as contas da DRE.

## 8. Escopo e limitações

A base é simulada e não contém orçamento, IRPJ/CSLL ou outras rubricas necessárias ao lucro líquido contábil; por isso, o relatório usa a denominação **resultado após financeiro**. Os dados de 2026 terminam em junho. Não há dados de 2024 para comparação com 2025. Para analisar os dados de um novo período, ajuste a origem e a lógica de seleção temporal.

**Autora:** Barbara Veloso D'Almeida · [LinkedIn](https://www.linkedin.com/in/barbara-valmeida/) · [Portfólio](../../README.md)
