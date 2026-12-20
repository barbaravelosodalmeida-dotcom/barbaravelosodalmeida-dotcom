# Projetos demonstrativos | BI e Finanças

Estudos de caso didáticos construídos a partir de temas do meu portfólio profissional. Todos os registros, clientes e valores neste documento são **fictícios**. As tabelas e consultas abaixo ilustram possibilidades de análise, não resultados de empresas reais nem dashboards publicados em produção. Os exemplos foram estruturados com auxílio de IA para fins de portfólio e estudo.

## 01 · Faturamento e contas a receber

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
         ('Despesas',24000,20000,-1)
)
SELECT SUM(orcado * sinal) AS resultado_orcado,
       SUM(realizado * sinal) AS resultado_realizado,
       SUM((realizado - orcado) * sinal) AS variacao_resultado,
       ROUND(100.0 * SUM(realizado * sinal) /
             NULLIF(SUM(CASE WHEN sinal = 1 THEN realizado ELSE 0 END),0),2)
             AS margem_realizada_pct
FROM dre;
```

**Interpretação:** custos e despesas menores compensaram parcialmente a queda de receita; o resultado ficou R$ 4 mil abaixo do planejado. A margem realizada foi de 30%.

**Aplicação em Power BI:** matriz hierárquica de DRE, gráfico de variações, evolução mensal e segmentação por unidade e conta.

## 03 · Checking de mídia e validação de documentos

**Problema:** acompanhar pedidos de inserção (PIs), conferir notas fiscais de veículos e sinalizar divergências para tratamento.

**Modelo:** uma linha por PI, identificador de NF, valor previsto e valor apresentado. Nesta amostra, considera-se uma única nota por PI e tolerância zero.

| PI | Cliente | Valor PI (R$) | NF | Valor NF (R$) | Status |
|---|---|---:|---|---:|---|
| PI-001 | A | 10.000 | NF-101 | 10.000 | Conforme |
| PI-002 | B | 7.500 | — | — | NF pendente |
| PI-003 | C | 12.000 | NF-103 | 11.500 | Divergência |
| PI-004 | A | 5.000 | NF-104 | 5.000 | Conforme |

```sql
WITH checking(pi, cliente, valor_pi, nf, valor_nf) AS (
  VALUES ('PI-001','A',10000,'NF-101',10000),
         ('PI-002','B',7500,NULL,NULL),
         ('PI-003','C',12000,'NF-103',11500),
         ('PI-004','A',5000,'NF-104',5000)
), validacao AS (
  SELECT *, CASE WHEN nf IS NULL THEN 'NF pendente'
                 WHEN valor_nf IS NULL OR valor_nf <> valor_pi THEN 'Divergencia'
                 ELSE 'Conforme' END AS status
  FROM checking
)
SELECT status, COUNT(*) AS quantidade, SUM(valor_pi) AS valor_pi_total
FROM validacao
GROUP BY status;
```

**Resultado da amostra:** 2 PIs conformes (50%), 1 pendente de nota (25%) e 1 com divergência (25%). A diferença do PI-003 é de R$ 500.

**Aplicação em Power BI:** etapas de ETL para padronizar chaves, relacionar registros de PI e NF, identificar pendências, monitorar status e permitir detalhamento por cliente e período.

---

## Como reproduzir

As três consultas usam apenas SQLite e registros fornecidos nas cláusulas CTE. Copie cada bloco SQL para um editor SQLite e execute separadamente. As sugestões de visualização e DAX servem como roteiro de modelagem para Power BI; não são arquivos .pbix executáveis.
