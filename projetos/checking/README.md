# Controle de Checking de Mídia | Power BI — V2.0

**Barbara Veloso D'Almeida** · Business Intelligence & Análise de Processos

Dashboard de acompanhamento de pedidos de inserção (PIs) e notas fiscais de veículos de mídia, com foco em conferência documental, controle de pendências e consulta individual de pedidos.

> Projeto demonstrativo, construído com dados inteiramente fictícios. Não contém nomes reais de clientes, números de pedidos ou notas fiscais reais, nem valores comerciais de uma empresa.

## Acesse o projeto

| Arquivo | Descrição |
|---|---|
| [Dashboard Power BI (.pbix)](checking-v2.pbix) | Relatório com duas páginas e modelo incorporado |
| [Base de dados (.xlsx)](base-checking.xlsx) | 300 PIs fictícios, seis clientes e dicionário de dados |
| [Medidas DAX](medidas-dax.md) | 17 medidas de contagem, seleção individual e detalhamento |

## 1. Desafio de negócio

O checking de mídia exige acompanhar a documentação de cada PI, identificar notas ainda não recebidas ou conferidas e investigar divergências antes de finalizar o pedido.

O dashboard responde:

- Qual é o volume total de PIs e quantos foram concluídos ou não veiculados?
- Quais clientes concentram notas não lançadas e NFs a conferir?
- Quais pedidos exigem análise e qual é sua situação individual?
- Como consultar os dados do veículo, a modalidade de negociação, as NFs e a observação operacional de um PI?

## 2. Evolução da versão 2.0

A versão 2.0 preserva o layout original, com fundo claro, cabeçalhos azul-marinho, cinco indicadores, três tabelas operacionais e gráficos por cliente. Para o portfólio, o modelo foi reconstruído com dados sintéticos, mantendo a navegação por PI e introduzindo categorias de negociação padronizadas.

## 3. Páginas do dashboard

### Início

- Indicadores: total de PIs, concluídos, não veiculados, notas não lançadas e NFs a conferir.
- Tabela de PIs com NF a conferir.
- Gráfico de distribuição de NFs a conferir por cliente.
- Tabela de verificação por pedido (NF não lançada e divergência).
- Ranking de notas não lançadas por cliente.
- Listagem de PIs concluídos.
- Filtros de cliente e negociação.

### Detalhamento do PI

Ficha individual com pedido, status de verificação, cliente, veículo, negociação e competência de veiculação; informações de NF ajustada, NF do veículo, NF final, vencimento e observação operacional. O filtro de pedido permite consultar um PI específico; o botão de detalhamento usa drillthrough.

## 4. Modelo e tratamento dos dados

**Ferramentas:** Power BI Desktop, Power Query (M), DAX e Excel.

A tabela `Tabela_BASE_NF` contém uma linha por PI simulado. A granularidade adotada permite no máximo uma NF original e uma eventual NF ajustada por pedido. A origem está incorporada ao Power Query, sem dependência de caminho local.

| Campo | Descrição |
|---|---|
| Pedido | Identificador textual sintético |
| Grupo Cliente | Cliente A a Cliente F |
| Meio / Veículo | Canal de mídia e veículo fictício |
| Negociação | Normal ou Pagto. Antecipado |
| Veiculação | Data de veiculação simulada |
| NF. Veiculo / NF Ajustada / NF Final | Identificadores fictícios das notas fiscais |
| Status de Verificação | Situação atual do PI |
| Controle | Motivo ou próxima ação simulada |
| Prazo da etapa / Dias em atraso / Prioridade | Campos de controle da base de exemplo |
| Vencimento NF Veiculo | Data de recebimento + 30 dias, simulada no modelo |

## 5. Indicadores e regras

Contagem distinta de Pedido no contexto dos filtros. Os estados são mutuamente exclusivos; divergências aparecem na tabela de verificação e não possuem cartão próprio, para preservar o desenho original.

| Status | Definição |
|---|---|
| Concluído | Conferência finalizada, com NF final |
| Não veiculado | Veiculação cancelada |
| NF não lançada | PI veiculado, sem NF recebida |
| NF a conferir | NF recebida, pendente de conferência |
| Divergência | Inconsistência documental em análise |

## 6. Resultados ilustrativos

Período de junho a novembro de 2026, data-base fixa de 30/11/2026, sem filtros.

| Indicador | PIs |
|---|---:|
| Total | 300 |
| Concluídos | 183 |
| Não veiculados | 13 |
| NF não lançada | 38 |
| NF a conferir | 39 |
| Divergências | 27 |
| Pendências em aberto (três etapas acima) | 104 |

A taxa de conclusão ilustrativa entre PIs veiculados é **63,8%** (183 / 287). A negociação Normal representa 244 PIs; Pagto. Antecipado, 56.

**Insights:**
- Cliente A concentra 13 das 38 notas não lançadas (34,2%).
- Cliente A também possui o maior volume de NFs a conferir: 11 de 39 (28,2%).
- As 104 pendências abrangem três etapas distintas: solicitação/lançamento da NF, conferência e tratamento de divergência.

## 7. Como abrir e explorar

1. Baixe o PBIX e abra no Power BI Desktop atualizado.
2. Explore os filtros de cliente e negociação na página Início.
3. Selecione um PI em uma tabela e use o botão de detalhamento; alternativamente, acesse a segunda página e escolha o pedido no filtro.
4. Use a planilha de exemplo para reproduzir os resultados e consultar o dicionário de dados.

## 8. Escopo e limitações

A simulação não representa SLAs, contratos, valores ou procedimentos internos de uma empresa. A data-base é fixa; os prazos e prioridades são ilustrativos. O relatório demonstra controle de checking e fluxo documental, não uma conciliação contábil completa.

**Autora:** Barbara Veloso D'Almeida · [LinkedIn](https://www.linkedin.com/in/barbara-valmeida/) · [Portfólio](../../README.md)
