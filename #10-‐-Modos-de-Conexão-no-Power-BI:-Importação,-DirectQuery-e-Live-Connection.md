# 📊 Modos de Conexão no Power BI: Importação, DirectQuery e Live Connection

## 🎯 Objetivo
Entender os diferentes modos de conexão de dados no Power BI, suas características, quando são aplicáveis e suas vantagens e limitações.

---

## 🔌 Tipos de Conexão

### 1. 📥 **Importação (Import)**
- **O que é:** Os dados são copiados para dentro do Power BI (.pbix).
- **Transformações:** Totalmente suportadas via Power Query.
- **DAX:** Suporte total.
- **Desempenho:** Excelente (dados em memória).
- **Atualização:** Requer agendamento ou atualização manual.

**🟢 Quando usar:**
- Precisa de performance.
- Deseja liberdade de modelagem e transformação.
- Dados não mudam com frequência ou têm atualização agendada.

---

### 2. 🔗 **DirectQuery**
- **O que é:** Os dados ficam na fonte. O Power BI envia consultas em tempo real.
- **Transformações:** Limitadas (executadas na fonte).
- **DAX:** Suporte parcial.
- **Desempenho:** Depende da fonte de dados.
- **Atualização:** Em tempo real.

**🟡 Quando usar:**
- Dados atualizados frequentemente.
- A fonte é muito grande para importar.
- Há necessidade de acesso em tempo real.

---

### 3. 🌐 **Live Connection**
- **O que é:** Conexão direta com um modelo existente (ex: SSAS, dataset do Power BI).
- **Transformações:** **Não permitidas** (sem Power Query).
- **DAX:** Permitido, mas apenas no modelo original.
- **Desempenho:** Muito boa se o modelo for bem estruturado.
- **Atualização:** Em tempo real.

**🔵 Quando usar:**
- Modelo corporativo centralizado.
- Governança e padronização são prioridade.
- O modelo é mantido por outra equipe.

---

## 🗂️ Compatibilidade com Fontes

| Fonte de Dados                 | Importação | DirectQuery | Live Connection |
|--------------------------------|------------|-------------|-----------------|
| Excel, CSV, JSON, Web, API     | ✅ Sim     | ❌ Não      | ❌ Não          |
| SQL Server, Oracle, MySQL      | ✅ Sim     | ✅ Sim      | ❌ Não          |
| Azure SQL, Synapse, Snowflake  | ✅ Sim     | ✅ Sim      | ❌ Não          |
| SSAS Tabular/Multidimensional  | ❌ Não     | ❌ Não      | ✅ Sim          |
| Power BI Dataset (Service)     | ❌ Não     | ❌ Não      | ✅ Sim          |
| Power BI Datamart              | ✅ Parcial | ✅ Parcial  | ✅ Sim*         |

---

## 📌 Resumo Comparativo

| Característica                 | Importação      | DirectQuery       | Live Connection       |
|-------------------------------|------------------|--------------------|------------------------|
| Dados no PBIX                 | ✅ Sim           | ❌ Não             | ❌ Não                 |
| Atualização em tempo real     | ❌ Não (via agendamento) | ✅ Sim     | ✅ Sim                |
| Suporte ao Power Query        | ✅ Completo      | ⚠️ Parcial         | ❌ Nenhum              |
| Suporte ao DAX                | ✅ Completo      | ⚠️ Parcial         | ⚠️ No modelo original  |
| Performance                   | ✅ Excelente     | ⚠️ Variável        | ✅ Boa (se bem feito)  |
| Modelagem local               | ✅ Sim           | ✅ Limitada        | ❌ Não                 |

---

## 👨‍🏫 Recomendações Práticas

- Prefira **Importação** para dashboards com **performance crítica** e dados não muito grandes.
- Use **DirectQuery** quando os dados forem **muito grandes ou em tempo real for essencial**.
- Use **Live Connection** para consumir modelos corporativos **padronizados e gerenciados**.

---

## 🧪 Sugestão de Exercício
1. Conecte-se a um banco SQL local usando **Importação**.
2. Repita a conexão usando **DirectQuery** e observe a diferença.
3. Conecte-se a um **dataset publicado no Power BI Service** via Live Connection.

---

> 💡 Dica: Sempre valide o **custo de performance vs. governança** antes de escolher o modo de conexão.

