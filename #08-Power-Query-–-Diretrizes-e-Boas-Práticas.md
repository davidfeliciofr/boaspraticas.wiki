Claro! Aqui está a versão em **Markdown** do conteúdo sobre diretrizes de uso do **Power Query** — organizada, clara e pronta para ser usada em repositórios, Notion, Confluence, etc.

---

# 🟢 Power Query – Diretrizes e Boas Práticas

## 📚 Índice
- [[🔹 Diretrizes Gerais](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-diretrizes-gerais)](#-diretrizes-gerais)
- [[🔁 Dobragem de Consulta (Query Folding)](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-dobragem-de-consulta-query-folding)](#-dobragem-de-consulta-query-folding)
- [[🔗 Joins de Fatos](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-joins-de-fatos)](#-joins-de-fatos)
- [[✏️ Substituição de Valores](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-substitui%C3%A7%C3%A3o-de-valores)](#-substituição-de-valores)
- [[📦 Extração de Dimensões de Tabelas Fato](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-extra%C3%A7%C3%A3o-de-dimens%C3%B5es-de-tabelas-fato)](#-extração-de-dimensões-de-tabelas-fato)
- [[📋 Tabelas Inseridas Manualmente](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-tabelas-inseridas-manualmente)](#-tabelas-inseridas-manualmente)
- [[💡 Sugestões de Melhoria](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-sugest%C3%B5es-de-melhoria)](#-sugestões-de-melhoria)
  - [[⏱️ Data e Hora da Última Atualização](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#%EF%B8%8F-data-e-hora-da-%C3%BAltima-atualiza%C3%A7%C3%A3o)](#️-data-e-hora-da-última-atualização)
  - [[🗂 Organização das Tabelas](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-organiza%C3%A7%C3%A3o-das-tabelas)](#-organização-das-tabelas)
  - [[🚫 Evitar Etapas Desnecessárias](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-evitar-etapas-desnecess%C3%A1rias)](#-evitar-etapas-desnecessárias)
  - [[💬 Comentários nas Etapas Aplicadas](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-coment%C3%A1rios-nas-etapas-aplicadas)](#-comentários-nas-etapas-aplicadas)

---

## 🔹 Diretrizes Gerais

- Utilize **Query Folding** sempre que possível.  
  🔗 [[Documentação - Dobragem de Consultas](https://learn.microsoft.com/en-us/power-query/query-folding-overview)](https://learn.microsoft.com/en-us/power-query/query-folding-overview)

- **Evite joins entre tabelas** no Power Query (especialmente em fontes NoSQL, APIs e arquivos).

- **Não utilize substituição de valores** para correções de erros ou agrupamentos de texto. Essas correções devem ser feitas na origem.

- Evite criar **dimensões a partir de colunas distintas** de tabelas fato. Isso pode causar múltiplos reprocessamentos na origem.

- **Não insira dados manualmente** para fatos ou dimensões variáveis. Use esse recurso apenas para filtros, seletores ou valores fixos de apoio.

---

## 🔁 Dobragem de Consulta (Query Folding)

A linguagem M permite o uso de dobragem de consulta, o que reduz a quantidade de dados processados localmente.

- Dobragem é suportada em fontes como SQL, HANA, OData, entre outras.
- Aplique filtros e selecione apenas colunas necessárias **o mais cedo possível na consulta**.

🔗 [[Saiba mais sobre Query Folding](https://learn.microsoft.com/en-us/power-query/query-folding-overview)](https://learn.microsoft.com/en-us/power-query/query-folding-overview)

---

## 🔗 Joins de Fatos

Evite realizar joins no Power Query, especialmente em:

- Tabelas grandes
- Relações muitos-para-muitos
- Fontes como arquivos, APIs, dataflows

**Recomendações:**
- Realizar o join na origem dos dados
- Ou utilizar relacionamentos no Power BI (DAX)

🔗 [[Série de artigos sobre otimização de joins no Power Query (Chris Webb)](https://blog.crossjoin.co.uk/tag/power-query-merges/)](https://blog.crossjoin.co.uk/tag/power-query-merges/)

---

## ✏️ Substituição de Valores

Não utilize o recurso de substituição de valores para:

- Corrigir erros de digitação
- Agrupar/clusterizar textos

Essas alterações dificultam a rastreabilidade e devem ser feitas na **fonte de dados**.

---

## 📦 Extração de Dimensões de Tabelas Fato

Evite extrair colunas distintas de tabelas fato para gerar dimensões duplicando ou referenciando consultas.

**Problemas:**
- Cada referência pode disparar uma nova consulta à fonte
- O carregamento paralelo agrava esse comportamento
- O ajuste local no PBIX **não é refletido no serviço**

**Boa prática:**  
Tenha as **dimensões modeladas na origem**, ou extraia via DAX se necessário.

---

## 📋 Tabelas Inseridas Manualmente

Evite inserir dados manualmente quando:

- Forem fatos ou dimensões com possibilidade de novos valores no futuro
- A informação precisa ser rastreável e confiável

📌 Use esse recurso apenas para eixos personalizados ou listas fixas de apoio (ex.: opções de filtro estáticas).

---

## 💡 Sugestões de Melhoria

### ⏱️ Data e Hora da Última Atualização

Crie uma consulta no Power Query que registre a data e hora da última atualização dos dados:

```m
// UltAtualizacao
let
    Fonte = DateTimeZone.RemoveZone( DateTimeZone.SwitchZone( DateTimeZone.UtcNow(), -3 ) ) 
in
    Fonte
```

✔️ Útil para exibir nos relatórios e evitar o uso de funções voláteis como `NOW()` ou `TODAY()` no DAX.

---

### 🗂 Organização das Tabelas

Organize o ambiente no Power Query em pastas como:

1. `ROOT` – Parâmetros e consultas gerais do modelo
2. `Fatos` – Tabelas de fato
3. `Dimensoes` – Tabelas dimensionais
   - Subpasta `JSON` para dados manuais (quando inevitável)

📌 Nomenclaturas não precisam seguir padrão rígido, mas devem prezar pela clareza e organização.

---

### 🚫 Evitar Etapas Desnecessárias

- Reduza o número de etapas nas consultas
- Nomeie cada etapa de forma clara e direta
- Evite transformações repetidas

🔗 [[Artigo - Watch Your Steps! Power Query Performance Caution](https://www.thebiccountant.com/2021/01/31/watch-your-steps-power-query-performance-caution/)](https://www.thebiccountant.com/2021/01/31/watch-your-steps-power-query-performance-caution/)

---

### 💬 Comentários nas Etapas Aplicadas

Adicione comentários nas etapas para documentar regras de negócio ou justificativas de transformação.

**Como adicionar:**
- Clique com o botão direito na etapa → **Propriedades**
- Adicione uma descrição no campo indicado
- Ou utilize `// comentário` diretamente no **Editor Avançado**

📌 Um ícone de informação `(!)` aparecerá na etapa com comentário.

