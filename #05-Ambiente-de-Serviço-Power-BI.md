# Instrução para Manutenção e Criação de Objetos no Ambiente de Serviço Power BI

## 1. Manutenção e Criação de Objetos
A manutenção adequada e a criação de objetos no ambiente de serviço Power BI são fundamentais para garantir um fluxo de trabalho organizado e eficiente. Siga as melhores práticas para manter a integridade do ambiente e facilitar a escalabilidade.

## 2. Padrão para Nomeclatura de Workspaces (WS)
É essencial ter um padrão para a nomeação de Workspaces (WS) para facilitar a identificação e a administração dos objetos. Recomenda-se o seguinte formato:
- [x] **Ambiente**: Identificar o ambiente (Desenvolvimento, Homologação, Produção) no nome do WS. Exemplo: `Dev_Vendas`, `Prod_Financeiro`.
- [x] **Projeto/Área**: Incluir o nome do projeto ou área de negócio. Exemplo: `HR_Analytics`, `Sales_Performance`.
- [x] **Dataflow**: Se o Workspace for dedicado apenas para Dataflows, utilizar o sufixo `-DF`. Exemplo: `HR_Analytics-DF`.

## 3. Criação de Workspaces para Dataflows
É altamente recomendado criar Workspaces dedicados exclusivamente para **Dataflows**, garantindo que esses objetos não sejam misturados com outros tipos de objetos como relatórios ou dashboards. Isso facilita o gerenciamento de dados e evita confusão na estrutura do Power BI.
- [x] Criar Workspaces dedicados a **Dataflows** e nomeá-los com sufixo `-DF`.
- [x] Definir permissões de acesso restritas apenas a usuários responsáveis pela manutenção dos Dataflows, garantindo maior controle e segurança.
- [x] Utilize **Dataflows** para centralizar e transformar dados que serão consumidos por outros relatórios, assegurando a consistência e a governança dos dados.

## 4. Criação de Pipelines de Publicação
Se possível, adote o uso de **pipelines de publicação** para automatizar a atualização e publicação de relatórios em ambientes de produção. Isso traz benefícios como:
- [x] Maior controle sobre o fluxo de alterações no Power BI.
- [x] Garantia de que os objetos são publicados em ambientes adequados (Desenvolvimento, Homologação, Produção).
- [x] A redução do risco de erros manuais ao mover objetos entre os ambientes.
  
### 4.1. Vantagens do Pipeline de Publicação
- [x] Controle de versões: Facilita a rastreabilidade das versões publicadas.
- [x] Automação do processo de migração de objetos.
- [x] Adoção de boas práticas de CI/CD (Integração Contínua e Entrega Contínua) no Power BI.

## 5. Considerações Finais
- [x] Manter uma estrutura de Workspaces clara e padronizada facilita a gestão e manutenção do ambiente de serviço.
- [x] A criação de Workspaces dedicados e a adoção de pipelines de publicação garantem maior organização e controle do ciclo de vida dos objetos.
- [x] Estabelecer boas práticas no gerenciamento de ambientes contribui para a escalabilidade e performance do Power BI na organização.
