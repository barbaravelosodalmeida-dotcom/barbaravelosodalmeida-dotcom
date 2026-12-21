# Projetos demonstrativos | BI e Finanças

Estudos de caso didáticos construídos a partir de temas do meu portfólio profissional. Todos os registros, clientes e valores neste documento são **fictícios**. As tabelas e consultas abaixo ilustram possibilidades de análise, não resultados de empresas reais nem dashboards publicados em produção. Os exemplos foram estruturados com auxílio de IA para fins de portfólio e estudo.

## 01 · Faturamento e contas a receber

**Projeto completo publicado:** [Faturamento & Recebíveis — V2.0 (Power BI)](https://github.com/barbaravelosodalmeida-dotcom/barbaravelosodalmeida-dotcom/tree/main/projetos/faturamento). Inclui o PBIX, a base fictícia de 60 faturas e as medidas DAX. O exemplo simplificado abaixo é independente do dashboard completo.

**Problema:** identificar valores recebidos, vencidos e a vencer, priorizando o acompanhamento financeiro.

**Modelo:** uma linha por título; chave ID; cliente fictício, valor, valor recebido e data de vencimento. Data de referência: 30/11/2026.

| ID | Cliente | Valor (R$) | Recebido (R$) | Vencimento |
|---|---|---:|---:|---|
| 1 | Cliente A | 12.000 | 12.000 | 2026-11-05 |
| 2 | Cliente B | 8.000 | 0 | 2026-11-15 |
| 3 | Cliente C | 5.000 | 0 | 2026-12-10 |
| 4 | Cliente A | 15.000 | 15.000 | 2026-11-20 |

| Indicador | Resultado demonstrativo |
|---|---:|
| Total faturado | R$ 40.000 |
| Total recebido | R$ 27.000 |
| Saldo em aberto | R$ 13.000 |
| Saldo vencido | R$ 8.000 |
| Vencido / total faturado | 20% |

**Exemplo SQL (SQLite):**

```sql
WITH titulos(id, cliente, valor, recebido, vencimento) AS (
  VALUES (1,'A',12000,12000,'2026-11-05'),
         (2,'B',8000,0,'2026-11-15'),
         (3,'C',5000,0,'2026-12-10'),
         (4,'A',15000,15000,'2026-11-20')
)
SELECT SUM(valor) AS faturado,
       SUM(recebido) AS recebido,
       SUM(valor - recebido) AS saldo_aberto,
       SUM(CASE WHEN vencimento < '2026-11-30'
           THEN valor - recebido ELSE 0 END) AS saldo_vencido
FROM titulos;
```

**Aplicação em Power BI:** cards de totais, aging por faixa de atraso, tabela de títulos e filtro por cliente e vencimento. Medida sugerida: `Saldo Aberto = SUM(Titulos[Valor]) - SUM(Titulos[Recebido])`.

## 02 · DRE gerencial e orçamento

**Projeto completo publicado:** [DRE Gerencial — V2.0 (Power BI)](https://github.com/barbaravelosodalmeida-dotcom/barbaravelosodalmeida-dotcom/tree/main/projetos/dre). Inclui o PBIX, a base simulada de 108 registros e 41 medidas DAX. O dashboard compara períodos equivalentes de 2025 e 2026, com análises vertical e horizontal. O exemplo simplificado de orçamento abaixo é independente do dashboard publicado.

**Problema:** acompanhar lucratividade e compreender a diferença entre o orçamento e o desempenho realizado.

**Modelo:** valor por período, conta contábil e cenário (Realizado ou Orçado). Custos e despesas são valores positivos, subtraídos no cálculo do resultado. Exemplo simplificado, sem itens financeiros ou impostos sobre lucro.

| Conta | Orçado (R$) | Realizado (R$) | Realizado - Orçado (R$) |
|---|---:|---:|---:|
| Receita líquida | 110.000 | 100.000 | -10.000 |
| Custos | 52.000 | 50.000 | -2.000 |
| Despesas operacionais | 24.000 | 20.000 | -4.000 |
| Resultado operacional | 34.000 | 30.000 | -4.000 |
| Margem operacional | 30,9% | 30,0% | -0,9 p.p. |

```sql
WITH dre(conta, orcado, realizado, sinal) AS (
  VALUES ('Receita liquida',110000,100000,1),
         ('Custos',52000,50000,-1),
         ('Despesas operacionais',24000,20000,-1)
)
SELECT SUM(orcado*sinal) AS resultado_orcado,
       SUM(realizado*sinal) AS resultado_realizado,
       SUM((realizado-orcado)*sinal) AS variacao_resultado
FROM dre;
```

**Aplicação em Power BI:** evolução mensal, cascata de resultados, indicadores de margem e comparação entre períodos.

## 03 · Checking de mídia e controle de PIs

**Projeto completo publicado:** [Controle de Checking — V2.0 (Power BI)](https://github.com/barbaravelosodalmeida-dotcom/barbaravelosodalmeida-dotcom/tree/main/projetos/checking). Inclui o PBIX, uma base inteiramente fictícia de 300 PIs e a documentação de 17 medidas DAX.

**Problema:** acompanhar pedidos de inserção, identificar pendências de notas fiscais e divergências e facilitar a conferência documental.

**Modelo:** registros sintéticos com identificador de PI, cliente, veículo, período de veiculação, negociação (Normal ou Pagto. Antecipado), informações de NF e status de verificação.

| Indicador | Resultado da base fictícia |
|---|---:|
| Total de PIs | 300 |
| Concluídos | 183 |
| Não veiculados | 13 |
| Nota não lançada | 38 |
| NF a conferir | 39 |
| Divergências | 27 |

**Exemplo SQL (SQLite, base ilustrativa independente):**

```sql
WITH pis(id, cliente, status) AS (
  VALUES (1,'Cliente A','Concluido'),
         (2,'Cliente B','NF a conferir'),
         (3,'Cliente A','Divergencia'),
         (4,'Cliente B','NF a conferir')
)
SELECT cliente, COUNT(*) AS total_pis,
       SUM(CASE WHEN status = 'NF a conferir' THEN 1 ELSE 0 END) AS nf_a_conferir
FROM pis
GROUP BY cliente;
```

**Aplicação em Power BI:** painel de acompanhamento operacional por cliente e negociação, e página de detalhamento individual do PI com informações de faturamento e observações.

Nenhum registro de cliente real é utilizado na base demonstrativa.
