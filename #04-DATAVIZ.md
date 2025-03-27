# Boas Práticas de Visualização no Power BI

## Estrutura e Nomenclatura

- [ ] **Nome das Páginas**
  - As páginas devem ter nomes iguais aos títulos dos relatórios. Isso ajuda na navegação e compreensão do conteúdo, permitindo que os usuários identifiquem rapidamente a informação que procuram.

- [ ] **Nome das Consultas**
  - As consultas devem ser nomeadas de forma descritiva, refletindo seu conteúdo e finalidade. Nomes claros facilitam a manutenção e o entendimento do modelo de dados, especialmente em equipes.

- [ ] **Nome das Medidas**
  - As medidas devem seguir um padrão consistente de nomenclatura, como `[Ação] - [Métrica]`. Exemplo: `Vendas - Total`. Uma nomenclatura clara ajuda os usuários a entenderem rapidamente o que cada medida representa.

- [ ] **Grupos de Medidas**
  - Organizar medidas em grupos lógicos. Nomear os grupos de acordo com o tipo de métrica, por exemplo, `Vendas`, `Custos`, `KPIs`. Isso permite uma melhor organização e facilita a localização de métricas específicas no modelo.

## Documentação e Regras de Negócio

- [ ] **Página de Informações**
  - Garantir que haja uma página dedicada às regras de negócio, explicando claramente como as medidas e cálculos são realizados. Essa transparência é crucial para a confiança dos usuários nos dados apresentados e para a tomada de decisões baseada em informações corretas.

## Estilo e Cores

- [ ] **JSON de Cores da Empresa**
  - Criar um arquivo JSON contendo as cores base da empresa cliente. Exemplo de estrutura do JSON:
    ```json
    {
      "cores": {
        "primaria": "#FF5733",
        "secundaria": "#33FF57",
        "terciaria": "#3357FF"
      }
    }
    ```
    Utilizar as cores corretas não apenas garante a identidade visual da empresa, mas também melhora a experiência do usuário ao criar visualizações que são agradáveis e consistentes.

## Considerações Finais

- [ ] **Consistência Visual**
  - Manter a consistência visual em todas as páginas, utilizando as mesmas paletas de cores e fontes. A consistência ajuda na familiarização do usuário com o relatório, tornando mais fácil a interpretação dos dados.

- [ ] **Acessibilidade**
  - Garantir que as visualizações sejam acessíveis a todos os usuários, considerando contrastes e tamanhos de fonte adequados. Isso é fundamental para que todos os stakeholders possam participar e entender as análises apresentadas.

- [ ] **Teste e Validação**
  - Realizar testes regulares nas visualizações para garantir que os dados apresentados sejam precisos e relevantes. A validação contínua dos dados ajuda a evitar erros que possam impactar decisões baseadas em informações incorretas.