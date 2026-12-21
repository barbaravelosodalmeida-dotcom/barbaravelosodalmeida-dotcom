# Medidas DAX | Checking V2.0

Tabela: `Tabela_BASE_NF`. As medidas usam o contexto dos filtros e contam PIs distintos, evitando dupla contagem. As medidas de detalhe apresentam o valor apenas quando um PI está selecionado.

## Total de PIs

```dax
Total de PIs = COALESCE(DISTINCTCOUNT(Tabela_BASE_NF[Pedido]),0)
```

## PIs Concluídos

```dax
PIs Concluídos = CALCULATE([Total de PIs], KEEPFILTERS(Tabela_BASE_NF[Status de Verificação] = "Concluído"))
```

## PIs Não Veiculados

```dax
PIs Não Veiculados = CALCULATE([Total de PIs], KEEPFILTERS(Tabela_BASE_NF[Status de Verificação] = "Não veiculado"))
```

## PIs com Nota Não Lançada

```dax
PIs com Nota Não Lançada = CALCULATE([Total de PIs], KEEPFILTERS(Tabela_BASE_NF[Status de Verificação] = "NF não lançada"))
```

## PIs com NF para Conferir

```dax
PIs com NF para Conferir = CALCULATE([Total de PIs], KEEPFILTERS(Tabela_BASE_NF[Status de Verificação] = "NF a conferir"))
```

## PIs com Divergência

```dax
PIs com Divergência = CALCULATE([Total de PIs], KEEPFILTERS(Tabela_BASE_NF[Status de Verificação] = "Divergência"))
```

## Pedido Selecionado

```dax
Pedido Selecionado = SELECTEDVALUE(Tabela_BASE_NF[Pedido],"Selecione um PI")
```

## Detalhe Registro do controle manual

```dax
Detalhe Registro do controle manual = IF(HASONEVALUE(Tabela_BASE_NF[Pedido]),IF(ISBLANK(SELECTEDVALUE(Tabela_BASE_NF[Controle])),"—",SELECTEDVALUE(Tabela_BASE_NF[Controle])),"—")
```

## Detalhe Status de verificação

```dax
Detalhe Status de verificação = IF(HASONEVALUE(Tabela_BASE_NF[Pedido]),IF(ISBLANK(SELECTEDVALUE(Tabela_BASE_NF[Status de Verificação])),"—",SELECTEDVALUE(Tabela_BASE_NF[Status de Verificação])),"—")
```

## Detalhe Veiculação

```dax
Detalhe Veiculação = IF(HASONEVALUE(Tabela_BASE_NF[Pedido]),IF(ISBLANK(SELECTEDVALUE(Tabela_BASE_NF[Veiculação])),"—",FORMAT(SELECTEDVALUE(Tabela_BASE_NF[Veiculação]),"MMM/yyyy","pt-BR")),"—")
```

## Detalhe Veículo

```dax
Detalhe Veículo = IF(HASONEVALUE(Tabela_BASE_NF[Pedido]),IF(ISBLANK(SELECTEDVALUE(Tabela_BASE_NF[Veículo])),"—",SELECTEDVALUE(Tabela_BASE_NF[Veículo])),"—")
```

## Detalhe NF ajustada

```dax
Detalhe NF ajustada = IF(HASONEVALUE(Tabela_BASE_NF[Pedido]),IF(ISBLANK(SELECTEDVALUE(Tabela_BASE_NF[NF Ajustada])),"—",SELECTEDVALUE(Tabela_BASE_NF[NF Ajustada])),"—")
```

## Detalhe Cliente

```dax
Detalhe Cliente = IF(HASONEVALUE(Tabela_BASE_NF[Pedido]),IF(ISBLANK(SELECTEDVALUE(Tabela_BASE_NF[Grupo Cliente])),"—",SELECTEDVALUE(Tabela_BASE_NF[Grupo Cliente])),"—")
```

## Detalhe NF do veículo

```dax
Detalhe NF do veículo = IF(HASONEVALUE(Tabela_BASE_NF[Pedido]),IF(ISBLANK(SELECTEDVALUE(Tabela_BASE_NF[NF. Veiculo])),"—",SELECTEDVALUE(Tabela_BASE_NF[NF. Veiculo])),"—")
```

## Detalhe NF final

```dax
Detalhe NF final = IF(HASONEVALUE(Tabela_BASE_NF[Pedido]),IF(ISBLANK(SELECTEDVALUE(Tabela_BASE_NF[NF Final])),"—",SELECTEDVALUE(Tabela_BASE_NF[NF Final])),"—")
```

## Detalhe Negociação

```dax
Detalhe Negociação = IF(HASONEVALUE(Tabela_BASE_NF[Pedido]),IF(ISBLANK(SELECTEDVALUE(Tabela_BASE_NF[Negociação])),"—",SELECTEDVALUE(Tabela_BASE_NF[Negociação])),"—")
```

## Detalhe Vencimento

```dax
Detalhe Vencimento = IF(HASONEVALUE(Tabela_BASE_NF[Pedido]),IF(ISBLANK(SELECTEDVALUE(Tabela_BASE_NF[Vencimento NF Veiculo])),"—",FORMAT(SELECTEDVALUE(Tabela_BASE_NF[Vencimento NF Veiculo]),"dd/MM/yyyy","pt-BR")),"—")
```

## Regras do modelo

- A data-base simulada é 30/11/2026.
- Vencimento da NF: data de recebimento + 30 dias, se houver recebimento.
- Dias em atraso e prioridade estão materializados na base fictícia para fins de demonstração.
- A tabela de verificação mostra NF não lançada e divergência; a carteira concluída mostra apenas PIs concluídos.
- O filtro de drillthrough utiliza o campo Pedido (texto).
