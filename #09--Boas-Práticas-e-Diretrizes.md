
# 🟢 DAX – Boas Práticas e Diretrizes

**Autor:** Pacheco, Leandro Costa  
**Última edição:** 18 de dezembro de 2022

---

## 📚 Conteúdo

- [[DIRETRIZES](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#diretrizes)](#diretrizes)
- [[FORMAÇÃO DE MEDIDAS](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#forma%C3%A7%C3%A3o-de-medidas)](#formação-de-medidas)
- [[HARDCODE TEMPORAIS](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#hardcode-temporais)](#hardcode-temporais)
- [[IF() & SWITCH()](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#if--switch)](#if--switch)
- [[KEEPFILTERS() & FILTER()](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#keepfilters--filter)](#keepfilters--filter)
- [[SUGESTÕES](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#sugest%C3%B5es)](#sugestões)
  - [[DISTINCT() & VALUES()](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#distinct--values)](#distinct--values)
  - [[ISBLANK() & BLANK()](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7#isblank--blank)](#isblank--blank)
  - [[DIVIDE() & "/"](https://chatgpt.com/c/67f51965-2d08-8008-9a7f-0ab217f40ba7##divide--)](##divide--)

---

## 🧭 DIRETRIZES

✅ Formatar as medidas para fácil compreensão, de preferência com o estilo do [[DAX Formatter](https://www.daxformatter.com/)](https://www.daxformatter.com/)  
❌ Não utilizar hardcode (valores fixos) nas métricas temporais  
❌ Evitar IF() aninhados — prefira SWITCH()  
✅ Usar `FILTER()` para tabelas resumidas ou `KEEPFILTERS()` para manter o contexto original

---

## ✍️ FORMAÇÃO DE MEDIDAS

- Utilize o [[DAX Formatter](https://www.daxformatter.com/)](https://www.daxformatter.com/) como padrão.
- Ele torna o código mais fácil de ler, manter e revisar.
- Ferramentas como **Tabular Editor**, **BRAVO**, **DAX Studio** e **Power BI Helper** possuem integração com o DAX Formatter.

📌 *Exemplo visual de uso da ferramenta:*
> `https://www.google.com/url?sa=i&url=https%3A%2F%2Fpbivisuals.com%2F2021%2F03%2F22%2Fpower-bi-dax-formatter-tool-by-sqlbi%2F&psig=AOvVaw03vOK9LEY-UqTmraWQm2cm&ust=1744204428465000&source=images&cd=vfe&opi=89978449&ved=0CBQQjRxqFwoTCPDjrP3ByIwDFQAAAAAdAAAAABAY` (inserir imagem no repositório, se houver)

---

## ⛔ HARDCODE TEMPORAIS

- Evite usar períodos de tempo fixos nas medidas (ex: `YEAR(Data) = 2022`)
- Isso gera **dívida técnica** e aumenta a necessidade de **manutenção futura**.

> ![Hardcode exemplo](image.png)

---

## 🔄 IF() & SWITCH()

- Evite múltiplos `IF()` aninhados.
- Prefira a função `SWITCH()` para clareza e performance.

> ![Exemplo IF vs SWITCH](image.png)

---

## 🧠 KEEPFILTERS() & FILTER()

- `FILTER()` substitui os filtros existentes.
- `KEEPFILTERS()` mantém a intersecção com os filtros aplicados no relatório.

🔗 [[Artigo recomendado – DAX 101: Using KEEPFILTERS in DAX](https://www.sqlbi.com/articles/dax-101-using-keepfilters-in-dax/)](https://www.sqlbi.com/articles/dax-101-using-keepfilters-in-dax/)

---

## 💡 SUGESTÕES

### DISTINCT() & VALUES()

- `DISTINCT()` **ignora** espaços em branco adicionados por violações de integridade referencial.
- `VALUES()` **inclui** esses espaços em branco, garantindo consistência.

🔗 [[Artigo – Difference between DISTINCT and VALUES in DAX](https://www.sqlbi.com/articles/difference-between-distinct-and-values-in-dax/)](https://www.sqlbi.com/articles/difference-between-distinct-and-values-in-dax/)

---

### ISBLANK() & BLANK()

- Prefira `ISBLANK()` ou `== BLANK()` para checar valores nulos.
- Evite `= BLANK()` pois ele considera também strings vazias e zeros.

🔗 [[Artigo – Handling BLANK in DAX](https://www.sqlbi.com/articles/handling-blank-in-dax/)](https://www.sqlbi.com/articles/handling-blank-in-dax/)  
📹 [[Vídeo – ISBLANK - DAX Guide](https://www.youtube.com/watch?v=JXvJq1TIXz8)](https://www.youtube.com/watch?v=JXvJq1TIXz8)

---

### DIVIDE() & "/"

- Use `DIVIDE(numerador, denominador, valor_se_erro)` para evitar erros de divisão por zero.
- O operador `/` **não é seguro** se o denominador puder ser 0.

🔗 [[Artigo – DIVIDE Performance](https://www.sqlbi.com/articles/divide-performance-in-dax/)](https://www.sqlbi.com/articles/divide-performance-in-dax/)

---

Se quiser, posso criar um `.md` real para você baixar ou subir num repositório. Também posso gerar versões em PDF ou converter em um template para Confluence. Quer que eu faça isso?