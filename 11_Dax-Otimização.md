# Boas Práticas de DAX

## Visão Geral

Este documento define as boas práticas para desenvolvimento de medidas DAX em Semantic Models do Power BI.

Os principais objetivos são:

- Melhorar a performance das consultas
- Reduzir uso de CPU e memória
- Aumentar legibilidade e manutenibilidade
- Garantir consistência das regras de negócio
- Facilitar debugging e otimização

---

# 1. Princípios Fundamentais

## 1.1 Modelagem Primeiro, DAX Depois

A primeira regra da otimização de DAX é:

> Uma modelagem ruim não é corrigida com um DAX bom.

Antes de otimizar qualquer medida, valide:

- Conformidade com Star Schema
- Direção dos relacionamentos
- Cardinalidade
- Granularidade da fato
- Tipagem das colunas

Problemas comuns de modelagem que causam lentidão:

- Relacionamentos muitos-para-muitos
- Filtros bidirecionais
- Colunas texto de alta cardinalidade
- Relacionamentos fato ↔ fato
- Grain incorreto

Ordem de prioridade para otimização:

1. Corrigir modelagem  
2. Corrigir ETL  
3. Otimizar DAX  

---

## 1.2 Preferir Medidas em vez de Colunas Calculadas

Regras de negócio devem, preferencialmente, ser implementadas como medidas.

Ordem recomendada:

1. Medida DAX (preferencial)
2. Transformação no Power Query / Dataflow
3. Coluna Calculada (somente quando necessário)

Colunas calculadas:

- Aumentam o tamanho do modelo
- Consomem memória
- Aumentam o tempo de refresh

Medidas são calculadas em tempo de consulta e geralmente são mais flexíveis.

---

## 1.3 Utilizar Measure Branching

Sempre construa medidas complexas sobre medidas base reutilizáveis.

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

- Reuso
- Melhor manutenção
- Debug facilitado
- Melhor aproveitamento de cache

---

# 2. Entendendo a Engine do DAX

Entender a engine do DAX é essencial para otimização.

O Power BI executa DAX usando duas engines:

---

## 2.1 Storage Engine (SE)

A Storage Engine é otimizada para:

- Scans
- Agregações
- Group By
- Joins
- Filtros em grandes volumes

Exemplo rápido:

```DAX
SUM ( fSales[Amount] )
```

Operações da Storage Engine são altamente otimizadas.

---

## 2.2 Formula Engine (FE)

A Formula Engine processa:

- Iteradores
- Lógicas complexas
- Context transition
- Condições aninhadas
- Avaliações linha a linha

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

O objetivo é:

- Empurrar o máximo de processamento para a Storage Engine
- Minimizar trabalho na Formula Engine

---

# 3. Escrita Eficiente de Medidas

---

## 3.1 Utilizar Variáveis (`VAR`)

Medidas com múltiplas etapas lógicas devem usar variáveis.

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
VAR Revenue =
    [Revenue]
VAR Cost =
    [Cost]
VAR Margin =
    Revenue - Cost
RETURN
    DIVIDE ( Margin, Revenue )
```

Benefícios:

- Legibilidade
- Reutilização
- Debug
- Menos reavaliações

---

## 3.2 Sempre Usar DIVIDE()

Evitar:

```DAX
[A] / [B]
```

Preferir:

```DAX
DIVIDE ( [A], [B] )
```

Benefícios:

- Trata divisão por zero
- Melhor tratamento de blanks
- Mais seguro

---

## 3.3 Minimizar IF Aninhado

Ruim:

```DAX
IF (
    Condition1,
    Result1,
    IF (
        Condition2,
        Result2,
        Result3
    )
)
```

Condições aninhadas podem aumentar custo da Formula Engine.

Preferir:

- Variáveis
- SWITCH
- Lógica simplificada

Exemplo:

```DAX
SWITCH (
    TRUE(),
    Condition1, Result1,
    Condition2, Result2,
    Result3
)
```

---

## 3.4 Evitar Repetição de Medidas

Ruim:

```DAX
IF (
    [Revenue] > 1000,
    [Revenue] * 0.1,
    [Revenue] * 0.05
)
```

Melhor:

```DAX
VAR Revenue =
    [Revenue]
RETURN
    IF (
        Revenue > 1000,
        Revenue * 0.1,
        Revenue * 0.05
    )
```

---

# 4. Iteradores

Iteradores não são necessariamente ruins.

O problema é:

> Iterar grandes tabelas fato com expressões complexas.

---

## 4.1 Iteração Aceitável

Bom:

```DAX
SUMX (
    VALUES ( dProduto[ProductKey] ),
    [Revenue]
)
```

Motivo:
- Poucas linhas (dimensão)

---

## 4.2 Iteração Custosa

Ruim:

```DAX
SUMX (
    fSales,
    IF (
        fSales[Discount] > 0,
        fSales[Revenue]
    )
)
```

Motivo:
- Itera toda a fato

---

## 4.3 Preferir Agregadores Simples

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

Filtros diretos costumam ser mais rápidos.

---

## 5.2 Usar FILTER Apenas Quando Necessário

FILTER é indicado para:

- múltiplas condições
- comparações com measures
- lógica linha a linha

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

# 6. Contexto de Filtro

Entender Filter Context é obrigatório.

---

## 6.1 Respeitar Contexto Existente

Exemplo:

```DAX
Total Revenue =
SUM ( fSales[RevenueAmount] )
```

O visual já aplica contexto automaticamente.

---

## 6.2 Usar CALCULATE para Alterar Contexto

Exemplo:

```DAX
Revenue LY =
CALCULATE (
    [Total Revenue],
    SAMEPERIODLASTYEAR ( dCalendario[Date] )
)
```

Use CALCULATE apenas quando precisar alterar contexto.

---

# 7. Inteligência Temporal

Toda medida temporal deve usar a tabela calendário oficial.

Requisitos:

- Intervalo contínuo de datas
- Tabela marcada como Date Table
- Datas únicas
- Relacionamento ativo com a fato

Exemplo:

```DAX
Revenue YTD =
TOTALYTD (
    [Revenue],
    dCalendario[Date]
)
```

Nunca usar diretamente datas da fato nos visuais.

---

# 8. Funções Avançadas

---

## 8.1 ALLSELECTED

Usar com cautela.

Indicado para:

- totais visuais
- percentual do total filtrado
- ranking dentro de slicers

Uso incorreto pode gerar totais inesperados.

---

## 8.2 VALUES vs DISTINCT

Preferir:

```DAX
VALUES ( dCustomer[CustomerKey] )
```

Em vez de:

```DAX
DISTINCT ( dCustomer[CustomerKey] )
```

VALUES preserva blank rows e reflete melhor o comportamento do modelo.

---

## 8.3 TREATAS

Usar somente quando relacionamento físico não for viável.

Ordem preferencial:

1. Relacionamento físico  
2. Bridge table  
3. TREATAS  

Exemplo:

```DAX
TREATAS (
    VALUES ( TableA[CustomerID] ),
    TableB[CustomerID]
)
```

---

# 9. Tratamento de Blanks

Evite forçar zero em todo lugar.

Ruim:

```DAX
COALESCE ( [Revenue], 0 )
```

Use apenas quando o negócio exigir exibição de zero.

Preferir preservar BLANK quando possível.

---

# 10. Padrão de Nomenclatura

As medidas devem ter nomes claros e em inglês.

Bom:

- Total Revenue
- Gross Margin %
- Revenue LY
- Revenue YTD
- Revenue vs Target %

Ruim:

- Measure1
- Calc
- Test
- Total

---

# 11. Debugging e Profiling

Medidas críticas devem ser analisadas antes de produção.

Ferramentas recomendadas:

## DAX Studio

Usar para:

- Server Timings
- Query Plan
- FE vs SE
- xmSQL

---

## Performance Analyzer

Usar para:

- identificar visuais lentos
- medir tempo de query

---

## Tabular Editor

Usar para:

- Best Practice Analyzer
- metadados
- scripting
- Calculation Groups

---

## Bravo

Usar para:

- análise do modelo
- formatação DAX
- análise de memória

---

# 12. Anti-Patterns Comuns

Evitar:

- Relacionamentos fato ↔ fato
- Muitas colunas calculadas
- Filtros bidirecionais
- Iteração sobre fatos grandes
- Uso excessivo de ALLSELECTED
- IF aninhado complexo
- CALCULATE desnecessário
- Joins com string
- Measures sem padrão de nomenclatura

---

# 13. Checklist de Validação

Antes de publicar uma medida, validar:

## Lógica
- A regra de negócio está correta?
- O contexto está correto?

## Performance
- Existe iteração desnecessária?
- A Storage Engine pode fazer mais trabalho?

## Manutenção
- O nome está claro?
- Foram usadas variáveis?

## Modelagem
- O DAX está compensando modelagem ruim?

---

# 14. Regra de Ouro

Antes de otimizar DAX, sempre pergunte:

1. O modelo está correto?
2. Os relacionamentos estão corretos?
3. O grain está correto?
4. Esse cálculo realmente precisa estar em DAX?

Princípio final:

> A melhor otimização de DAX geralmente acontece fora do DAX.