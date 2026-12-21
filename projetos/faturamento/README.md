# Faturamento & Recebíveis | Power BI — V2.0

**Barbara Veloso D'Almeida** · Business Intelligence & Análise Financeira

Um dashboard de gestão financeira que conecta o faturamento ao recebimento e transforma títulos em aberto em uma fila de cobrança priorizada.

> Projeto demonstrativo com base de dados fictícia. Os resultados abaixo são ilustrativos e não representam informações de empresas ou clientes reais.

## Acesse o projeto

| Arquivo | Descrição |
| --- | --- |
| [Dashboard Power BI (.pbix)](faturamento-v2.pbix) | Relatório final com duas páginas interativas e modelo incorporado |
| [Base de dados (.xlsx)](base-faturamento.xlsx) | 60 faturas fictícias para reprodução e validação |
| [Medidas DAX](medidas-dax.md) | Documentação das expressões e regras de negócio |

## 1. Desafio de negócio

Uma visão estática de receita não responde sozinha se o faturamento já se converteu em caixa, quanto está vencido e quais pagamentos precisam de atenção imediata. O projeto busca:

- Consolidar faturamento, recebimento e inadimplência em uma visão executiva.
- Separar a visão de gestão da operação de cobrança.
- Identificar a antiguidade dos saldos pendentes e priorizar títulos.
- Possibilitar a análise histórica pela data de referência, cliente e segmento.

## 2. Evolução da V1.0 para a V2.0

| V1.0 | V2.0 |
| --- | --- |
| Página única com foco no faturamento | Duas páginas com objetivos complementares |
| Indicadores agregados | Faturamento e recebimento calculados até uma data de corte |
| Análise de receita por período e cliente | Comparativo de emissão versus pagamento por mês e participação por segmento |
| Aging resumido | Aging dinâmico com faixas especiais para atrasos superiores a 180 dias |
| Sem fila individualizada de cobrança | Detalhamento de faturas com saldo, vencimento, atraso e prioridade |

A identidade visual em azul claro foi mantida, com verde suave para recebimentos e rosa para risco financeiro.

## 3. Páginas do dashboard

### Visão Executiva

Quatro KPIs — faturamento total, recebimento total, saldo vencido e taxa de inadimplência. Os gráficos apresentam a evolução mensal dos valores faturados e recebidos, o ranking de faturamento por cliente e a participação dos segmentos no total.

### Análise de Recebíveis

Foco na ação: quantidade de faturas pendentes, atraso médio e saldo crítico superior a 90 dias. O gráfico de aging permite identificar o saldo por faixa de atraso. A fila de cobrança exibe o ID interno, cliente, emissão, vencimento, saldo em aberto, dias de atraso e prioridade, com ordenação por atraso e saldo.

Ambas as páginas permitem selecionar data de referência, cliente e segmento, com filtros independentes.

## 4. Modelo de dados e tratamento

**Ferramentas:** Power BI Desktop · Power Query (M) · DAX · Excel.

A base possui 60 faturas, cinco clientes fictícios e três segmentos, com emissões de janeiro de 2025 a fevereiro de 2026 e pagamentos até setembro de 2026.

| Tabela | Função |
| --- | --- |
| Faturamento | Faturas, valores, clientes, segmentos e datas |
| Data Referencia | Seleção da data de corte |
| Calendario V2 | Eixo cronológico e agrupamento por mês |
| Faixas Aging V2 | Limites e ordem das faixas de atraso |

A consulta converte os campos para tipos adequados, preserva pagamentos ausentes como nulos e adiciona um identificador sequencial interno (não corresponde a uma nota fiscal real). As tabelas auxiliares são desconectadas; DAX aplica os contextos de data de corte e de período explicitamente, usando TREATAS nas medidas mensais.

## 5. Regras e indicadores

| Indicador | Definição |
| --- | --- |
| Faturamento | Soma das faturas emitidas até a data de corte |
| Recebimento | Soma dos títulos emitidos e pagos até a data de corte |
| Saldo em aberto | Faturamento menos recebimento |
| Saldo vencido | Saldo de títulos com vencimento anterior à data de corte, sem pagamento até a mesma data |
| Inadimplência | Saldo vencido / faturamento total até a data de corte |
| Atraso médio | Média simples de dias de atraso das faturas vencidas |
| Saldo crítico | Saldo vencido há mais de 90 dias |

A classificação de cobrança utiliza **crítica** (>90 dias), **alta** (31–90 dias), **atenção** (1–30 dias) e **a vencer** (sem atraso). São parâmetros demonstrativos, adaptáveis à política de cobrança de cada negócio.

## 6. Resultados ilustrativos

Data de referência: **21/12/2026**, sem filtros de cliente ou segmento.

| Indicador | Resultado |
| --- | ---: |
| Faturamento total | R$ 1.040.615,45 |
| Recebimento total | R$ 877.202,97 |
| Saldo em aberto e vencido | R$ 163.412,48 |
| Inadimplência | 15,70% |
| Faturas pendentes | 9 |
| Atraso médio | 551 dias |
| Saldo crítico (>90 dias) | R$ 163.412,48 |

**Insights:** todo o saldo em aberto está vencido há mais de 90 dias nessa data. A faixa de 541+ dias concentra R$ 89.606,26 (54,83% do saldo vencido), sinalizando a necessidade de priorização de recuperação. A receita por cliente e a participação dos segmentos permitem analisar concentração de faturamento.

## 7. Como abrir e explorar

1. Baixe o arquivo PBIX e abra-o no Power BI Desktop atualizado.
2. Navegue entre **Visão Executiva** e **Análise de Recebíveis**.
3. Selecione uma data de referência e filtre por cliente ou segmento.
4. Explore as faixas de aging e a fila de cobrança.

A base está incorporada ao modelo via Power Query, portanto o PBIX não depende de um caminho local para abrir. A planilha acompanha o projeto para auditoria dos resultados. Para usar novas faturas, adapte a consulta de origem e o intervalo das tabelas auxiliares.

## 8. Escopo e limitações

O conjunto demonstra recebimentos integrais por fatura; não contempla pagamentos parciais, renegociações, juros, cancelamentos ou provisões para perdas. A data padrão é 21/12/2026; o resultado histórico muda ao selecionar outra data. As regras são para fins educacionais e não representam uma política de cobrança real.

---

**Autora:** Barbara Veloso D'Almeida · [LinkedIn](https://www.linkedin.com/in/barbara-valmeida/) · [Portfólio](../../README.md)
