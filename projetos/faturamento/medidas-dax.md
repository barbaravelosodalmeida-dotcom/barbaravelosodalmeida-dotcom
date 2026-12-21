# Medidas DAX — Faturamento & Recebíveis

As medidas abaixo fazem parte do modelo da V2.0. As tabelas auxiliares são desconectadas; os filtros de referência e calendário são aplicados pelas medidas.

## Data de corte

Data de referência selecionada; quando não há uma única seleção, utiliza 21/12/2026.

```dax
Data de corte =
SELECTEDVALUE('Data Referencia'[Date], DATE(2026,12,21))
```

## Faturado

```dax
Faturado =
VAR Corte = [Data de corte] RETURN COALESCE(SUMX(FILTER(Faturamento, Faturamento[Data_Fatura] <= Corte), Faturamento[Valor_Fatura]), 0)
```

## Recebido

```dax
Recebido =
VAR Corte = [Data de corte] RETURN COALESCE(SUMX(FILTER(Faturamento, Faturamento[Data_Fatura] <= Corte && NOT ISBLANK(Faturamento[Data_Pagamento]) && Faturamento[Data_Pagamento] <= Corte), Faturamento[Valor_Fatura]), 0)
```

## Em aberto

```dax
Em aberto =
[Faturado] - [Recebido]
```

## Vencido

```dax
Vencido =
VAR Corte = [Data de corte] RETURN COALESCE(SUMX(FILTER(Faturamento, Faturamento[Data_Fatura] <= Corte && Faturamento[Data_Vencimento] < Corte && (ISBLANK(Faturamento[Data_Pagamento]) || Faturamento[Data_Pagamento] > Corte)), Faturamento[Valor_Fatura]), 0)
```

## Inadimplência

Saldo vencido dividido pelo faturamento emitido até a data de corte.

```dax
Inadimplência =
DIVIDE([Vencido], [Faturado])
```

## Faturas

```dax
Faturas =
VAR Corte = [Data de corte] RETURN COALESCE(COUNTROWS(FILTER(Faturamento, Faturamento[Data_Fatura] <= Corte)),0)
```

## Ticket médio

```dax
Ticket médio =
DIVIDE([Faturado], [Faturas])
```

## Faturamento mensal

```dax
Faturamento mensal =
IF(MIN('Calendario V2'[Date]) <= [Data de corte], CALCULATE([Faturado], TREATAS(VALUES('Calendario V2'[Date]), Faturamento[Data_Fatura])))
```

## Recebimento mensal

```dax
Recebimento mensal =
IF(MIN('Calendario V2'[Date]) <= [Data de corte], CALCULATE([Recebido], TREATAS(VALUES('Calendario V2'[Date]), Faturamento[Data_Pagamento])))
```

## Saldo por aging

```dax
Saldo por aging =
VAR Corte = [Data de corte] VAR FaixaMin = SELECTEDVALUE('Faixas Aging V2'[MinDias]) VAR FaixaMax = SELECTEDVALUE('Faixas Aging V2'[MaxDias]) RETURN IF(NOT HASONEVALUE('Faixas Aging V2'[Faixa]), [Em aberto], COALESCE(SUMX(FILTER(Faturamento, Faturamento[Data_Fatura] <= Corte && (ISBLANK(Faturamento[Data_Pagamento]) || Faturamento[Data_Pagamento] > Corte) && DATEDIFF(Faturamento[Data_Vencimento], Corte, DAY) >= FaixaMin && DATEDIFF(Faturamento[Data_Vencimento], Corte, DAY) <= FaixaMax), Faturamento[Valor_Fatura]), 0))
```

## Faturas em aberto

```dax
Faturas em aberto =
VAR Corte = [Data de corte] RETURN COALESCE(COUNTROWS(FILTER(Faturamento, Faturamento[Data_Fatura] <= Corte && (ISBLANK(Faturamento[Data_Pagamento]) || Faturamento[Data_Pagamento] > Corte))),0)
```

## Faturas vencidas

```dax
Faturas vencidas =
VAR Corte = [Data de corte] RETURN COALESCE(COUNTROWS(FILTER(Faturamento, Faturamento[Data_Fatura] <= Corte && (ISBLANK(Faturamento[Data_Pagamento]) || Faturamento[Data_Pagamento] > Corte) && Faturamento[Data_Vencimento] < Corte)),0)
```

## A vencer

```dax
A vencer =
[Em aberto] - [Vencido]
```

## Atraso médio (dias)

Média simples de dias de atraso das faturas vencidas.

```dax
Atraso médio (dias) =
VAR Corte = [Data de corte] RETURN AVERAGEX(FILTER(Faturamento, Faturamento[Data_Fatura] <= Corte && (ISBLANK(Faturamento[Data_Pagamento]) || Faturamento[Data_Pagamento] > Corte) && Faturamento[Data_Vencimento] < Corte), DATEDIFF(Faturamento[Data_Vencimento], Corte, DAY))
```

## Vencido acima de 90 dias

```dax
Vencido acima de 90 dias =
VAR Corte = [Data de corte] RETURN COALESCE(SUMX(FILTER(Faturamento, Faturamento[Data_Fatura] <= Corte && (ISBLANK(Faturamento[Data_Pagamento]) || Faturamento[Data_Pagamento] > Corte) && Faturamento[Data_Vencimento] < Corte && DATEDIFF(Faturamento[Data_Vencimento], Corte, DAY)>90),Faturamento[Valor_Fatura]),0)
```

## Dias em atraso

```dax
Dias em atraso =
VAR Corte = [Data de corte] VAR Venc = SELECTEDVALUE(Faturamento[Data_Vencimento]) RETURN IF(HASONEVALUE(Faturamento[ID interno]) && [Em aberto]>0 && NOT ISBLANK(Venc), MAX(0,DATEDIFF(Venc,Corte,DAY)))
```

## Prioridade de cobrança

Classificação ilustrativa: crítica >90 dias, alta 31–90, atenção 1–30, a vencer até 0.

```dax
Prioridade de cobrança =
VAR Dias = [Dias em atraso] RETURN IF(HASONEVALUE(Faturamento[ID interno]) && [Em aberto]>0, SWITCH(TRUE(), Dias>90,"Crítica", Dias>30,"Alta", Dias>0,"Atenção", "A vencer"))
```
