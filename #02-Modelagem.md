# Norma de Boas Práticas para Modelagem de Dados no Power BI

## 1. Objetivo
Esta norma tem como finalidade estabelecer diretrizes para modelagem de dados no Power BI, garantindo **eficiência, escalabilidade e melhor desempenho** nas análises e dashboards.

## 2. Estrutura do Modelo de Dados
- [x] Utilizar a abordagem **estrela** sempre que possível (tabelas fato e dimensões separadas).
- [x] Evitar **modelo snowflake**, pois pode impactar a performance.
- [x] Criar tabelas de dimensões com colunas **sem duplicação de informações desnecessárias**.
- [x] Evitar **tabelas únicas (flat tables)**, pois aumentam o tamanho do modelo e dificultam o desempenho.

## 3. Relacionamentos
- [x] Priorizar relacionamentos **1:* (um para muitos)**.
- [x] Evitar relacionamentos muitos-para-muitos (`*:*`), a menos que seja estritamente necessário.
- [x] Sempre verificar e definir a **direcionalidade do filtro** (single ou bidirecional) de acordo com a necessidade do modelo.
- [x] Utilizar colunas numéricas ou chaves substitutas (`ID`) para criar relacionamentos em vez de strings.

## 4. Otimização do Modelo
### 4.1. Redução do Tamanho do Modelo
- [x] Remover colunas desnecessárias antes de carregar os dados.
- [x] Preferir armazenar datas e valores em **formato numérico**, evitando strings sempre que possível.
- [x] Evitar colunas calculadas no Power BI quando for possível calcular na fonte de dados.
- [x] Utilizar **medidas DAX** em vez de colunas calculadas sempre que possível.

### 4.2. Índices e Performance
- [x] Se possível, indexar chaves primárias e estrangeiras na fonte de dados para melhorar performance.
- [x] Evitar carregamento de dados desnecessários, aplicando filtros na fonte.
- [x] Se usar DirectQuery, garantir que as consultas estejam otimizadas no banco.

## 5. Nomeação e Organização
### 5.1. Nomeação de Tabelas e Campos
- [x] Nomear tabelas de forma clara, usando `Fato_` para tabelas fato e `Dim_` para dimensões.
- [x] Evitar nomes genéricos como `Tabela1`, `Query1`.
- [x] Usar nomes descritivos para colunas, evitando abreviações excessivas.

### 5.2. Organização no Modelo
- [x] Agrupar tabelas no **modo diagrama** para facilitar a visualização.
- [x] Utilizar **pastas para medidas** no Power BI para facilitar a navegação.
- [x] Separar medidas de diferentes áreas em grupos nomeados no modelo.

## 6. Considerações Finais
- [x] Seguir essas diretrizes melhora **a organização, a legibilidade e a eficiência** dos modelos no Power BI.
- [x] Revisar periodicamente o modelo para ajustes e melhorias.
- [x] Utilizar **Dataflows** para centralizar e reutilizar dados de forma otimizada.