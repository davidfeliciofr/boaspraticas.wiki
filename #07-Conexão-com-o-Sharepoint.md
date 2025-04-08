Claro! Aqui está o conteúdo reestruturado em **Markdown**, com organização e formatação para facilitar a leitura e reutilização em documentações técnicas, Notion, Confluence, etc.:

---

# 🟢 SharePoint - Diretrizes de Conexão com Power BI

## 📚 Índice
- [[🔹 Diretrizes Gerais](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-diretrizes-gerais)](#-diretrizes-gerais)
- [[🚀 Melhoria de Performance com SharePoint.Contents()](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-melhoria-de-performance-com-sharepointcontents)](#-melhoria-de-performance-com-sharepointcontents)
- [[🚫 SharePoint Pessoal (OneDrive for Business)](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-sharepoint-pessoal-onedrive-for-business)](#-sharepoint-pessoal-onedrive-for-business)
- [[📋 Listas do SharePoint](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#-listas-do-sharepoint)](#-listas-do-sharepoint)

---

## 🔹 Diretrizes Gerais

- Utilizar a função `SharePoint.Contents()` em vez de `SharePoint.Files()` para **melhorar a performance**.  
  🔗 [[Documentação - Improve File Import from SharePoint in Power BI and Power Query](https://learn.microsoft.com/en-us/power-query/connectors/sharepointonline)](https://learn.microsoft.com/en-us/power-query/connectors/sharepointonline)

- **Evitar conexões a arquivos pessoais**, como os armazenados no OneDrive for Business (SharePoint pessoal).  
  ⚠️ Verifique se a URL da conexão **não contém "personal"** após o domínio da empresa.

- **Não expandir colunas de relacionamento diretamente** (ex.: colunas *Lookup* via API OData em listas do SharePoint).  
  Siga a técnica descrita na documentação oficial da Microsoft.  
  🔗 [[Otimizar o Power Query ao expandir colunas de tabela](https://learn.microsoft.com/en-us/power-query/optimize-expand-table-columns)](https://learn.microsoft.com/en-us/power-query/optimize-expand-table-columns)

---

## 🚀 Melhoria de Performance com `SharePoint.Contents()`

Por padrão, o conector SharePoint no Power BI utiliza funções como `SharePoint.Tables()` ou `SharePoint.Files()`. No entanto, essas funções leem muitos metadados, o que pode impactar a performance da importação.

### ✅ Alternativa Recomendável

- Utilize a função:  
  ```powerquery
  SharePoint.Contents("https://nomedasuaempresa.sharepoint.com/sites/exemplo")
  ```

- Essa função realiza menos chamadas de metadados, proporcionando maior velocidade, principalmente em ambientes com muitos arquivos e pastas.

⚠️ **Nota:** A experiência de navegação com `SharePoint.Contents()` é mais direta e pode exigir conhecimento prévio da estrutura de pastas.

---

## 🚫 SharePoint Pessoal (OneDrive for Business)

Evite utilizar **OneDrive pessoal** (vinculado a contas corporativas) para armazenar e conectar arquivos ao Power BI.

- Verifique o início da URL no conector:
  - Conexões inválidas contêm: `...-my.sharepoint.com/personal/...`
  - Conexões válidas geralmente são: `https://suaempresa.sharepoint.com/sites/algumsite`

📌 O uso de áreas pessoais para relatórios corporativos **não é recomendado nem suportado** em ambientes de produção.

---

## 📋 Listas do SharePoint

### Problema Comum:

Ao expandir colunas relacionadas (ex.: `Pessoa`, `Departamento`, etc.) em listas do SharePoint, você pode estar disparando múltiplas requisições no serviço — uma por linha — causando sérios impactos na performance.

### Recomendação:

- Evite expandir diretamente essas colunas no Power Query.
- Utilize as práticas recomendadas descritas na documentação da Microsoft para evitar loops de requisições.

🔗 [[Documentação oficial - Otimizar o Power Query ao expandir colunas de tabela](https://learn.microsoft.com/en-us/power-query/optimize-expand-table-columns)](https://learn.microsoft.com/en-us/power-query/optimize-expand-table-columns)

---

Se quiser, posso transformar esse conteúdo em um guia visual ou tutorial passo a passo com imagens para equipes menos técnicas. Deseja isso?