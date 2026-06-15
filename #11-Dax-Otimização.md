# Boas Práticas de DAX

## Visão Geral

Este documento define as boas práticas para desenvolvimento de expressões DAX em Semantic Models do Power BI.

Os principais objetivos são:

- Melhorar performance de consultas
- Reduzir uso de CPU e memória
- Garantir consistência das regras de negócio
- Facilitar manutenção
- Simplificar debugging e profiling

DAX deve ser tratado como uma linguagem analítica orientada a contexto, executada sobre uma engine colunar altamente otimizada (VertiPaq).

---

# 1. Princípios Fundamentais

---

## 1.1 Modelagem Primeiro, DAX Depois

A primeira regra da otimização em DAX é:

> Uma modelagem ruim não é corrigida com um DAX bom.

Antes de otimizar uma medida, valide:

- Star Schema
- Cardinalidade
- Granularidade da fato
- Direção dos relacionamentos
- Tipagem das colunas
- Volume de dados

Problemas de modelagem que degradam performance:

- Relacionamentos muitos-para-muitos
- Filtros bidirecionais
- Relacionamentos fato ↔ fato
- Strings em joins
- Colunas de alta cardinalidade
- Grain incorreto

Prioridade de otimização:

1. Corrigir modelagem  
2. Corrigir ETL  
3. Otimizar DAX  

---

## 1.2 Preferir Measures em vez de Calculated Columns

Sempre que possível, regras de negócio devem ser implementadas em medidas.

Ordem recomendada:

1. Measure  
2. Power Query / Dataflow  
3. Calculated Column  

Colunas calculadas:

- aumentam memória
- pioram compressão
- aumentam tempo de refresh

Use Calculated Columns apenas quando necessário para:

- sorting
- classificação persistente
- relacionamento
- row logic estática

---

## 1.3 Use Measure Branching

Construa medidas complexas a partir de medidas base.

Exemplo:

```DAX
Total Revenue =
SUM ( fSales[RevenueAmount] )
```

```DAX
Revenue LY =
CALCULATE (
    [Total Revenue],
    SAMEPERIODLASTYEAR ( dCalendario[Date] )
)
```

```DAX
Revenue Growth % =
DIVIDE (
    [Total Revenue] - [Revenue LY],
    [Revenue LY]
)
```

Benefícios:

- reuso
- cache
- manutenção
- legibilidade

---

# 2. Entendendo a Engine do DAX

O Power BI executa DAX usando duas engines.

---

## 2.1 Storage Engine (SE)

Responsável por:

- scans
- joins
- agregações
- group by
- filtros

Exemplo eficiente:

```DAX
SUM ( fSales[Amount] )
```

A Storage Engine é altamente otimizada.

---

## 2.2 Formula Engine (FE)

Responsável por:

- iteradores
- lógica condicional
- context transition
- avaliações row-by-row
- manipulação de tabelas virtuais

Exemplo custoso:

```DAX
SUMX (
    FILTER ( fSales, fSales[Amount] > 0 ),
    fSales[Amount]
)
```

A Formula Engine é intensiva em CPU.

---

## 2.3 Objetivo da Otimização

Objetivo principal:

> Maximizar trabalho na Storage Engine e minimizar trabalho na Formula Engine.

---

# 3. Escrita de Measures

---

## 3.1 Utilizar VAR

Medidas com múltiplas etapas devem usar variáveis.

Ruim:

```DAX
Margin % =
DIVIDE (
    [Revenue] - [Cost],
    [Revenue]
)
```

Melhor:

```DAX
Margin % =
VAR Revenue = [Revenue]
VAR Cost = [Cost]
VAR Margin = Revenue - Cost
RETURN
    DIVIDE ( Margin, Revenue )
```

Benefícios:

- legibilidade
- reuso
- debug
- menos reavaliação

---

## 3.2 Sempre Preferir DIVIDE

Evitar:

```DAX
[A] / [B]
```

Preferir:

```DAX
DIVIDE ( [A], [B] )
```

Benefícios:

- trata divisão por zero
- trata blanks
- evita erros

---

## 3.3 Uso de IF — Cuidados

A função `IF()` não é problemática por si só.

O problema surge quando:

- o teste lógico é complexo
- os branches são pesados
- está dentro de iteradores grandes
- há múltiplos IFs aninhados

---

### IF Simples

Aceitável:

```DAX
Commission Rate =
IF (
    [Revenue] > 1000,
    0.10,
    0.05
)
```

---

### IF com Branches Custosos

Cuidado:

```DAX
IF (
    [Revenue] > 1000,
    [Complex Measure A],
    [Complex Measure B]
)
```

Dependendo do plano de execução, ambos os branches podem gerar custo significativo.

---

### IF em Iteradores

Cenário crítico:

```DAX
SUMX (
    fSales,
    IF (
        fSales[Discount] > 0,
        fSales[Revenue]
    )
)
```

Aqui a lógica condicional é avaliada para cada linha da fato.

---

### Regra Prática

`IF` é adequado para:

- thresholds
- classificações
- tratamento de blanks

Princípio:

> O problema não é o IF em si, mas o custo computacional das expressões avaliadas dentro dele.

---

# 4. Iteradores

Iteradores não são ruins por definição.

Problema real:

> Iterar fatos grandes com lógica complexa.

---

## 4.1 Iteração Aceitável

```DAX
SUMX (
    VALUES ( dProduto[ProductKey] ),
    [Revenue]
)
```

Aceitável porque:
- dimensão pequena

---

## 4.2 Iteração Custosa

```DAX
SUMX (
    fSales,
    IF (
        fSales[Discount] > 0,
        fSales[Revenue]
    )
)
```

Custoso porque:
- percorre toda a fato

---

## 4.3 Preferir Aggregators

Evitar:

```DAX
SUMX ( fSales, fSales[Revenue] )
```

Usar:

```DAX
SUM ( fSales[Revenue] )
```

---

# 5. Otimização de Filtros

---

## 5.1 Evitar FILTER para Condições Simples

Ruim:

```DAX
CALCULATE (
    [Revenue],
    FILTER (
        dCountry,
        dCountry[Country] = "Brazil"
    )
)
```

Melhor:

```DAX
CALCULATE (
    [Revenue],
    dCountry[Country] = "Brazil"
)
```

---

## 5.2 Usar FILTER Quando Necessário

FILTER é indicado para:

- múltiplas condições
- comparações com measures
- lógica row-by-row

Exemplo:

```DAX
CALCULATE (
    [Revenue],
    FILTER (
        ALL ( dCustomer ),
        [Margin %] > 0.3
    )
)
```

---

## 5.3 Uso Correto de ALL e REMOVEFILTERS

As funções `ALL()` e `REMOVEFILTERS()` removem filtros.

Uso incorreto pode:

- remover filtros demais
- gerar totais incorretos
- aumentar cardinalidade
- degradar performance

---

### Regra Principal

> Remova filtros apenas das colunas necessárias.

---

### Evitar ALL em Tabela Inteira

Ruim:

```DAX
CALCULATE (
    [Revenue],
    ALL ( dProduct )
)
```

Isso remove filtros de:

- Product
- Category
- Brand
- Segment

---

### Preferir ALL em Colunas

Melhor:

```DAX
CALCULATE (
    [Revenue],
    ALL ( dProduct[Product] )
)
```

Remove apenas Product.

Mantém:

- Category
- Brand
- Segment

---

### Quando ALL(Tabela) é Adequado

Use quando quiser ignorar totalmente a dimensão.

Exemplo:

```DAX
CALCULATE (
    [Revenue],
    ALL ( dProduct ),
    ALL ( dCustomer )
)
```

---

### ALL vs REMOVEFILTERS

Exemplo:

```DAX
ALL ( dProduct[Product] )
```

Equivalente:

```DAX
REMOVEFILTERS ( dProduct[Product] )
```

Preferência:

- REMOVEFILTERS → semântica mais clara
- ALL → padrão clássico

---

### Regra de Ouro

Antes de usar `ALL`, pergunte:

1. Preciso remover a tabela inteira?
2. Ou apenas a coluna usada?

Princípio:

> Prefira ALL(Coluna) em vez de ALL(Tabela) sempre que possível.

---

# 6. Filter Context

Entender Filter Context é obrigatório.

---

## 6.1 Respeitar Contexto Atual

Exemplo:

```DAX
Total Revenue =
SUM ( fSales[RevenueAmount] )
```

O contexto do visual já aplica filtros.

---

## 6.2 Alterar Contexto com CALCULATE

Exemplo:

```DAX
Revenue LY =
CALCULATE (
    [Revenue],
    SAMEPERIODLASTYEAR ( dCalendario[Date] )
)
```

---

# 7. Context Transition

Context Transition ocorre quando:

- existe Row Context
- CALCULATE converte Row Context em Filter Context

Exemplo:

```DAX
SUMX (
    dCustomer,
    CALCULATE ( [Revenue] )
)
```

Uso incorreto pode gerar:

- resultados errados
- lentidão
- debugging difícil

---

# 8. Inteligência Temporal

Toda measure temporal deve usar a tabela calendário oficial.

Requisitos:

- datas contínuas
- datas únicas
- Date Table
- relacionamento ativo

Exemplo:

```DAX
Revenue YTD =
TOTALYTD (
    [Revenue],
    dCalendario[Date]
)
```

---

# 9. Funções Avançadas

---

## 9.1 ALLSELECTED

Usar com extremo cuidado.

Indicado para:

- visual totals
- percentuais relativos ao contexto selecionado
- rankings dinâmicos

Uso incorreto pode gerar:

- totais inconsistentes
- contexto inesperado

---

## 9.2 VALUES vs DISTINCT

Preferir:

```DAX
VALUES ( dCustomer[CustomerKey] )
```

VALUES preserva blank row.

---

## 9.3 TREATAS

Usar somente quando relacionamento físico não for viável.

Prioridade:

1. Relacionamento físico  
2. Bridge table  
3. TREATAS  

---

# 10. Tratamento de Blanks

Evite forçar zero sem necessidade.

Ruim:

```DAX
COALESCE ( [Revenue], 0 )
```

Prefira preservar BLANK quando possível.

---

# 11. Nomenclatura

Measures devem ter nomes claros.

Bom:

- Total Revenue
- Gross Margin %
- Revenue LY
- Revenue YTD

Ruim:

- Measure1
- Calc
- Test

---

# 12. Debugging e Profiling

Antes de PRD, analisar performance.

---

## DAX Studio

Usar para:

- Server Timings
- Query Plan
- xmSQL
- FE vs SE

---

## Performance Analyzer

Usar para:

- identificar visuais lentos
- medir query time

---

## Tabular Editor

Usar para:

- BPA
- scripting
- metadata
- calculation groups

---

## Bravo

Usar para:

- memory analysis
- model inspection
- DAX formatting

---

# 13. Anti-Patterns

Evitar:

- Fact ↔ Fact
- Many-to-many desnecessário
- Bidirectional filters
- ALL em excesso
- IF complexo em fatos grandes
- CALCULATE desnecessário
- Iteradores pesados
- Joins por string

---

# 14. Checklist de Validação

Antes de publicar:

## Lógica
- regra correta?
- contexto correto?

## Performance
- há iteração desnecessária?
- SE pode fazer mais?

## Manutenção
- nome claro?
- usa VAR?

## Modelagem
- DAX compensa modelagem ruim?

---

# 15. Regra de Ouro

Antes de otimizar DAX, pergunte:

1. O modelo está correto?
2. Os relacionamentos estão corretos?
3. O grain está correto?
4. Esse cálculo precisa estar em DAX?

Princípio final:

> A melhor otimização de DAX geralmente acontece fora do DAX.