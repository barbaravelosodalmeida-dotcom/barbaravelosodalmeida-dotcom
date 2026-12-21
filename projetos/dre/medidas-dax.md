# Medidas DAX — DRE Gerencial V2.0

**Barbara Veloso D'Almeida**

41 medidas do modelo semântico, agrupadas por finalidade. Todas estão na tabela `DRE_Financeiro`. A seleção padrão é jan–jun/2026; as medidas de ano anterior retornam vazio quando não existe período comparável.

## Seletores e valores-base

### Ano selecionado

```dax
Ano selecionado =
SELECTEDVALUE('Ano'[Ano], 2026)
```

### Mês inicial

```dax
Mês inicial =
IF(SELECTEDVALUE('Período'[Período], "Jan–Jun") = "Jul–Dez", 7, 1)
```

### Mês final

```dax
Mês final =
MIN(IF([Ano selecionado]=2026,6,12), IF(SELECTEDVALUE('Período'[Período], "Jan–Jun") = "Jan–Jun",6,12))
```

### Valor período

```dax
Valor período =
VAR AnoSel = [Ano selecionado] VAR Inicio = [Mês inicial] VAR Fim = [Mês final] RETURN CALCULATE(SUM(DRE_Financeiro[Valor]), DRE_Financeiro[Ano] = AnoSel, KEEPFILTERS(FILTER(VALUES(Meses[Número]), Meses[Número] >= Inicio && Meses[Número] <= Fim)))
```

### Valor anterior

```dax
Valor anterior =
VAR AnoSel = [Ano selecionado] VAR Inicio = [Mês inicial] VAR Fim = [Mês final] RETURN IF(AnoSel = 2026, CALCULATE(SUM(DRE_Financeiro[Valor]), DRE_Financeiro[Ano] = AnoSel - 1, KEEPFILTERS(FILTER(VALUES(Meses[Número]), Meses[Número] >= Inicio && Meses[Número] <= Fim))))
```

## Contas, resultados e margens

### Receita Bruta

```dax
Receita Bruta =
CALCULATE([Valor período], DRE_Financeiro[Conta] = "Receita Bruta")
```

### Deduções

```dax
Deduções =
CALCULATE([Valor período], DRE_Financeiro[Conta] = "Deduções")
```

### Custo Operacional

```dax
Custo Operacional =
CALCULATE([Valor período], DRE_Financeiro[Conta] = "Custo Operacional")
```

### Despesas Administrativas

```dax
Despesas Administrativas =
CALCULATE([Valor período], DRE_Financeiro[Conta] = "Despesas Administrativas")
```

### Despesas Comerciais

```dax
Despesas Comerciais =
CALCULATE([Valor período], DRE_Financeiro[Conta] = "Despesas Comerciais")
```

### Despesas Financeiras

```dax
Despesas Financeiras =
CALCULATE([Valor período], DRE_Financeiro[Conta] = "Despesas Financeiras")
```

### Receita Líquida

```dax
Receita Líquida =
[Receita Bruta] + [Deduções]
```

### Resultado Bruto

```dax
Resultado Bruto =
[Receita Líquida] + [Custo Operacional]
```

### Resultado Operacional

```dax
Resultado Operacional =
[Resultado Bruto] + [Despesas Administrativas] + [Despesas Comerciais]
```

### Resultado após financeiro

```dax
Resultado após financeiro =
[Resultado Operacional] + [Despesas Financeiras]
```

### Margem Operacional

```dax
Margem Operacional =
DIVIDE([Resultado Operacional], [Receita Líquida])
```

### Margem após financeiro

```dax
Margem após financeiro =
DIVIDE([Resultado após financeiro], [Receita Líquida])
```

## Mesmo período do ano anterior

### Receita Bruta AA

```dax
Receita Bruta AA =
CALCULATE([Valor anterior], DRE_Financeiro[Conta] = "Receita Bruta")
```

### Deduções AA

```dax
Deduções AA =
CALCULATE([Valor anterior], DRE_Financeiro[Conta] = "Deduções")
```

### Custo Operacional AA

```dax
Custo Operacional AA =
CALCULATE([Valor anterior], DRE_Financeiro[Conta] = "Custo Operacional")
```

### Despesas Administrativas AA

```dax
Despesas Administrativas AA =
CALCULATE([Valor anterior], DRE_Financeiro[Conta] = "Despesas Administrativas")
```

### Despesas Comerciais AA

```dax
Despesas Comerciais AA =
CALCULATE([Valor anterior], DRE_Financeiro[Conta] = "Despesas Comerciais")
```

### Despesas Financeiras AA

```dax
Despesas Financeiras AA =
CALCULATE([Valor anterior], DRE_Financeiro[Conta] = "Despesas Financeiras")
```

### Receita Líquida AA

```dax
Receita Líquida AA =
[Receita Bruta AA] + [Deduções AA]
```

### Resultado Bruto AA

```dax
Resultado Bruto AA =
[Receita Líquida AA] + [Custo Operacional AA]
```

### Resultado Operacional AA

```dax
Resultado Operacional AA =
[Resultado Bruto AA] + [Despesas Administrativas AA] + [Despesas Comerciais AA]
```

### Resultado após financeiro AA

```dax
Resultado após financeiro AA =
[Resultado Operacional AA] + [Despesas Financeiras AA]
```

### Margem Operacional AA

```dax
Margem Operacional AA =
DIVIDE([Resultado Operacional AA], [Receita Líquida AA])
```

### Margem após financeiro AA

```dax
Margem após financeiro AA =
DIVIDE([Resultado após financeiro AA], [Receita Líquida AA])
```

## Variações anuais

### AH Receita Líquida

```dax
AH Receita Líquida =
IF(NOT ISBLANK([Receita Líquida AA]),DIVIDE([Receita Líquida]-[Receita Líquida AA],ABS([Receita Líquida AA])))
```

### AH Resultado Operacional

```dax
AH Resultado Operacional =
IF(NOT ISBLANK([Resultado Operacional AA]),DIVIDE([Resultado Operacional]-[Resultado Operacional AA],ABS([Resultado Operacional AA])))
```

### AH Resultado após financeiro

```dax
AH Resultado após financeiro =
IF(NOT ISBLANK([Resultado após financeiro AA]),DIVIDE([Resultado após financeiro]-[Resultado após financeiro AA],ABS([Resultado após financeiro AA])))
```

### Margem variação p.p.

```dax
Margem variação p.p. =
IF(NOT ISBLANK([Margem Operacional AA]),([Margem Operacional]-[Margem Operacional AA])*100)
```

## DRE e análises vertical e horizontal

### Valor DRE

```dax
Valor DRE =
IF(NOT ISBLANK([Valor período]), SWITCH(SELECTEDVALUE('Linhas DRE'[Ordem]), 1, [Receita Bruta], 2, [Deduções], 3, [Receita Líquida], 4, [Custo Operacional], 5, [Resultado Bruto], 6, [Despesas Administrativas], 7, [Despesas Comerciais], 8, [Resultado Operacional], 9, [Margem Operacional], 10, [Despesas Financeiras], 11, [Resultado após financeiro], 12, [Margem após financeiro]))
```

Formato dinâmico:

```dax
IF(SELECTEDVALUE('Linhas DRE'[Ordem]) IN {9,12}, "0.0%", """R$"" #,##0;(""R$"" #,##0);""-""")
```

### Valor DRE AA

```dax
Valor DRE AA =
IF(NOT ISBLANK([Valor anterior]), SWITCH(SELECTEDVALUE('Linhas DRE'[Ordem]), 1, [Receita Bruta AA], 2, [Deduções AA], 3, [Receita Líquida AA], 4, [Custo Operacional AA], 5, [Resultado Bruto AA], 6, [Despesas Administrativas AA], 7, [Despesas Comerciais AA], 8, [Resultado Operacional AA], 9, [Margem Operacional AA], 10, [Despesas Financeiras AA], 11, [Resultado após financeiro AA], 12, [Margem após financeiro AA]))
```

Formato dinâmico:

```dax
IF(SELECTEDVALUE('Linhas DRE'[Ordem]) IN {9,12}, "0.0%", """R$"" #,##0;(""R$"" #,##0);""-""")
```

### AV %

```dax
AV % =
IF(NOT (SELECTEDVALUE('Linhas DRE'[Ordem]) IN {9,12}),DIVIDE([Valor DRE],[Receita Líquida]))
```

### AH % / p.p.

```dax
AH % / p.p. =
VAR Ant = [Valor DRE AA] VAR Atual = [Valor DRE] RETURN IF(NOT ISBLANK(Ant) && NOT ISBLANK(Atual),IF(SELECTEDVALUE('Linhas DRE'[Ordem]) IN {9,12},(Atual-Ant)*100,DIVIDE(Atual-Ant,ABS(Ant))))
```

Formato dinâmico:

```dax
IF(SELECTEDVALUE('Linhas DRE'[Ordem]) IN {9,12}, "0.0 ""p.p.""", "0.0%")
```

## Medidas dos gráficos

### Movimento resultado

```dax
Movimento resultado =
SWITCH(SELECTEDVALUE('Ponte DRE'[Ordem]),1,[Receita Bruta],2,[Deduções],3,[Custo Operacional],4,[Despesas Administrativas],5,[Despesas Comerciais],6,[Despesas Financeiras])
```

### Composição

```dax
Composição =
SWITCH(SELECTEDVALUE('Composição'[Ordem]),1,ABS([Custo Operacional]),2,ABS([Despesas Administrativas]),3,ABS([Despesas Comerciais]),4,ABS([Despesas Financeiras]),5,ABS([Resultado após financeiro]))
```

### Comparativo atual

```dax
Comparativo atual =
SWITCH(SELECTEDVALUE('Comparativo'[Ordem]),1,[Receita Líquida],2,[Resultado Operacional],3,[Resultado após financeiro])
```

### Comparativo anterior

```dax
Comparativo anterior =
SWITCH(SELECTEDVALUE('Comparativo'[Ordem]),1,[Receita Líquida AA],2,[Resultado Operacional AA],3,[Resultado após financeiro AA])
```

## Observações

- AV usa a receita líquida como denominador. Para margens, a AV não se aplica.
- AH usa o valor absoluto do período anterior no denominador, preservando o sentido econômico das despesas negativas. Para margens, a variação é apresentada em pontos percentuais.
- As expressões SWITCH selecionam a conta ou o indicador correspondente à linha ou etapa do visual.
- O modelo usa uma tabela de meses relacionada à base e seletores desconectados.
