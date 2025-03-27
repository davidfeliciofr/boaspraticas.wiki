# Home - Wiki de Padronização no Power BI

Bem-vindo à **Wiki de Padronização no Power BI**! Este espaço foi criado para documentar e estabelecer boas práticas para a construção de consultas, importação de dados e nomenclatura no Power BI. O objetivo é garantir **organização, eficiência e legibilidade**, facilitando o trabalho em equipe e a manutenção de projetos ao longo do tempo.

## 📌 O que você encontrará aqui?
- **Norma de Boas Práticas para Importação e Nomenclatura de Consultas**: Regras detalhadas sobre como nomear consultas, estruturar dados e otimizar importações no Power BI.
- **Diretrizes para Melhor Desempenho**: Dicas para evitar sobrecarga no modelo e melhorar o tempo de atualização.
- **Exemplos Práticos**: Modelos de nomenclatura, configurações recomendadas e cenários reais para facilitar a aplicação.

## 🎯 Para quem é esta Wiki?
- Analistas de Dados que trabalham com Power BI.
- Equipes que desejam estabelecer um padrão de governança em seus relatórios.
- Qualquer pessoa que queira aprimorar suas habilidades em **modelagem de dados e organização de consultas**.

## 📖 Guia de Normas
Abaixo está o documento principal desta Wiki:

---

# Norma de Boas Práticas para Importação e Nomenclatura de Consultas no Power BI

## 1. Objetivo
Esta norma visa estabelecer diretrizes para padronização da importação de dados e nomenclatura de consultas no Power BI, garantindo organização, legibilidade e eficiência no desenvolvimento de relatórios e dashboards.

## 2. Importação de Dados
### 2.1. Fontes de Dados
- Priorizar conexões diretas a bancos de dados sempre que possível, evitando importação manual de arquivos.
- Utilizar Dataflows quando necessário para otimizar a performance e reutilização de dados.
- Sempre validar a conexão antes de começar a modelagem para evitar erros futuros.

### 2.2. Estruturação dos Dados
- Remover colunas desnecessárias para otimizar a performance do modelo.
- Certificar-se de que os tipos de dados estão corretamente definidos.
- Aplicar normalização de dados para evitar redundâncias.
- Evitar importação de dados com linhas ou colunas em branco.
- Preferir formato tabular estruturado para facilitar análises.

### 2.3. Atualização de Dados
- Configurar agendamentos de atualização conforme a necessidade do negócio.
- Evitar consultas que retornem um volume excessivo de dados sem necessidade.
- Revisar periodicamente as consultas para garantir que não estejam sobrecarregando o ambiente.

## 3. Nomenclatura de Consultas
### 3.1. Diretrizes Gerais
- Utilizar nomes descritivos e sem espaços para facilitar referência em DAX e outras consultas.
- Adotar o formato `CamelCase` ou `snake_case`, evitando nomes longos e confusos.
- Sempre nomear etapas no Power Query de forma significativa.

### 3.2. Padrão para Nomeação de Consultas

| Tipo de Consulta        | Padrão de Nomeclatura  | Exemplo |
|-------------------------|-----------------------|---------|
| Tabelas Fato           | `Fato_<Nome>`         | `Fato_Vendas` |
| Tabelas Dimensão       | `Dim_<Nome>`          | `Dim_Cliente` |
| Parâmetros            | `Par_<Nome>`          | `Par_DataInicial` |
| Funções Personalizadas | `fx_<Nome>`           | `fx_ConverterMoeda` |

### 3.3. Nomeação de Etapas no Power Query
- Evitar nomes genéricos como `Etapa1`, `Renomeado`, `Filtrado`.
- Utilizar nomes descritivos, como `FiltrarVendas2024`, `RemoverColunasInuteis`.
- Sempre revisar os nomes antes de finalizar a consulta.

## 4. Considerações Finais
- Seguir essas diretrizes melhora a organização, a legibilidade e a eficiência dos modelos no Power BI.
- A padronização facilita a colaboração entre equipes e a manutenção do projeto ao longo do tempo.
- Deve-se revisar periodicamente essa norma para adaptação a novas necessidades e melhores práticas do mercado.