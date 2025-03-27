## Norma de Boas Práticas para Importação e Nomenclatura de Consultas no Power BI 

## 1. Objetivo
Esta norma visa estabelecer diretrizes para padronização da importação de dados e nomenclatura de consultas no Power BI, garantindo organização, legibilidade e eficiência no desenvolvimento de relatórios e dashboards.

## 2. Importação de Dados
### 2.1. Fontes de Dados
- [x] Priorizar conexões diretas a bancos de dados sempre que possível, evitando importação manual de arquivos.
- [x] Utilizar Dataflows quando necessário para otimizar a performance e reutilização de dados.
- [x] Sempre validar a conexão antes de começar a modelagem para evitar erros futuros.

### 2.2. Estruturação dos Dados
- [x] Remover colunas desnecessárias para otimizar a performance do modelo.
- [x] Certificar-se de que os tipos de dados estão corretamente definidos.
- [x] Aplicar normalização de dados para evitar redundâncias.
- [x] Evitar importação de dados com linhas ou colunas em branco.
- [x] Preferir formato tabular estruturado para facilitar análises.

### 2.3. Atualização de Dados
- [x] Configurar agendamentos de atualização conforme a necessidade do negócio.
- [x] Evitar consultas que retornem um volume excessivo de dados sem necessidade.
- [x] Revisar periodicamente as consultas para garantir que não estejam sobrecarregando o ambiente.

## 3. Nomenclatura de Consultas
### 3.1. Diretrizes Gerais
- [x] Utilizar nomes descritivos e sem espaços para facilitar referência em DAX e outras consultas.
- [x] Adotar o formato `CamelCase` ou `snake_case`, evitando nomes longos e confusos.
- [x] Sempre nomear etapas no Power Query de forma significativa.

### 3.2. Padrão para Nomeação de Consultas

| Tipo de Consulta        | Padrão de Nomeclatura  | Exemplo |
|-------------------------|-----------------------|---------|
| Tabelas Fato           | `Fato_<Nome>`         | `Fato_Vendas` |
| Tabelas Dimensão       | `Dim_<Nome>`          | `Dim_Cliente` |
| Parâmetros            | `Par_<Nome>`          | `Par_DataInicial` |
| Funções Personalizadas | `fx_<Nome>`           | `fx_ConverterMoeda` |

### 3.3. Nomeação de Etapas no Power Query
- [x] Evitar nomes genéricos como `Etapa1`, `Renomeado`, `Filtrado`.
- [x] Utilizar nomes descritivos, como `FiltrarVendas2024`, `RemoverColunasInuteis`.
- [x] Sempre revisar os nomes antes de finalizar a consulta.

## 4. Considerações Finais
- [x] Seguir essas diretrizes melhora a organização, a legibilidade e a eficiência dos modelos no Power BI.
- [x] A padronização facilita a colaboração entre equipes e a manutenção do projeto ao longo do tempo.
- [x] Deve-se revisar periodicamente essa norma para adaptação a novas necessidades e melhores práticas do mercado.