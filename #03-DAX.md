```markdown
# Norma de Boas Práticas para DAX no Power BI

## 1. Objetivo
Esta norma estabelece diretrizes para garantir **clareza, eficiência e desempenho** na escrita de fórmulas DAX no Power BI.

## 2. Nomeação de Medidas
- [x] Nomear medidas de forma descritiva e intuitiva.
- [x] Utilizar o formato `Verbo_Objeto` para facilitar a compreensão. Exemplo:
  - `Total_Vendas`
  - `Media_Desconto`
  - `Qtd_ClientesAtivos`
- [x] Evitar abreviações excessivas que possam dificultar o entendimento.
- [x] Criar **pastas de medidas** para organizar o modelo e facilitar a navegação.

## 3. Boas Práticas na Escrita de Cálculos DAX
### 3.1. Estruturação do Código
- [x] Manter o código simples e direto, priorizando legibilidade.
- [x] Utilizar variáveis (`VAR`) para armazenar valores intermediários e evitar repetição de cálculos.
- [x] Nomear variáveis de forma clara e descritiva.
- [x] Exemplo de código bem estruturado:
  ```DAX
  Total_Vendas :=
      VAR Total = SUM( Sales[Valor] )
      RETURN Total
  ```

### 3.2. Uso de Funções
- [x] Priorizar funções **simples e diretas**, como `SUM` e `AVERAGE`, em vez de funções iteradoras (`SUMX`, `AVERAGEX`), sempre que possível.
- [x] Evitar `CALCULATE` desnecessário quando a medida não requer alteração de contexto.
- [x] Testar medidas no **DAX Studio** para identificar possíveis problemas de desempenho.
- [x] Usar `DIVIDE` em vez de divisão direta (`/`) para evitar erros de divisão por zero.

### 3.3. Contexto de Avaliação
- [x] Compreender a diferença entre **contexto de linha** e **contexto de filtro**.
- [x] Utilizar `HASONEVALUE` ou `SELECTEDVALUE` somente quando necessário para garantir robustez no código.
- [x] Sempre validar o comportamento da medida em diferentes cenários para evitar cálculos incorretos.

## 4. Otimização de Desempenho
- [x] Priorizar agregações simples (`SUM`, `COUNT`) em vez de funções iteradoras sempre que possível.
- [x] Evitar o uso de `FILTER` dentro de `CALCULATE` quando filtros diretos forem suficientes.
- [x] Reduzir o uso de `ALL` e `REMOVEFILTERS` para evitar perda de contexto desnecessária.
- [x] Testar sempre medidas no **Performance Analyzer** do Power BI para identificar gargalos.
- [x] Preferir colunas numéricas em filtros e comparações, pois textos podem impactar o desempenho.

## 5. Considerações Finais
- [x] A escrita clara e organizada de DAX melhora a colaboração entre analistas e facilita a manutenção do modelo.
- [x] Revisar periodicamente medidas complexas para garantir a eficiência.
- [x] Seguir um padrão de nomenclatura e organização facilita a escalabilidade do projeto.
```