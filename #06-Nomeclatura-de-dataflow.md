<html>
<body>
<!--StartFragment--><html><head></head><body><p>Claro! Abaixo está um modelo genérico em Markdown para padronização da nomenclatura de <strong>dataflows</strong>, inspirado no exemplo que você mostrou, mas com estrutura própria e sem reaproveitar o conteúdo original. Ele é flexível para ser adaptado a diferentes contextos e tecnologias.</p>
<hr>
<h1>📌 Padrão de Nomenclatura para Dataflows</h1>
<p>Este documento define o padrão de nomenclatura para criação de <strong>dataflows</strong>, com o objetivo de garantir clareza, padronização e fácil rastreabilidade.</p>
<h2>🧱 Estrutura do Nome</h2>
<pre><code>[DOMÍNIO]-[FONTE]-[CAMADA]-[TIPO_CARGA]-[PARÂMETROS]-[RETENÇÃO]-[DESCRIÇÃO]
</code></pre>
<blockquote>
<p>Todos os campos são separados por <strong>hífens</strong> (<code inline="">-</code>). Campos opcionais devem ser omitidos quando não aplicáveis.</p>
</blockquote>
<hr>
<h2>🔹 Descrição dos Componentes</h2>
<h3>1. <code inline="">DOMÍNIO</code></h3>
<p>Identifica a área funcional ou responsável pelos dados.</p>

Código | Descrição
-- | --
FIN | Financeiro
RH | Recursos Humanos
OPR | Operações
VEN | Vendas
MKT | Marketing


<hr>
<h3>7. <code inline="">DESCRIÇÃO</code></h3>
<p>Campo livre para complementar o nome com uma breve descrição do propósito do dataflow. Utilize palavras-chave que facilitem a identificação.</p>
<hr>
<h2>✅ Exemplo de Nome Montado</h2>
<pre><code>FIN-SQL-STG-INC-PAR-RT30-Dados_Folha_Pagamento
</code></pre>
<ul>
<li>
<p><strong>FIN</strong> = Financeiro</p>
</li>
<li>
<p><strong>SQL</strong> = SQL Server</p>
</li>
<li>
<p><strong>STG</strong> = Camada de Stage</p>
</li>
<li>
<p><strong>INC</strong> = Carga Incremental</p>
</li>
<li>
<p><strong>PAR</strong> = Utiliza parâmetros</p>
</li>
<li>
<p><strong>RT30</strong> = Retenção de 30 dias</p>
</li>
<li>
<p><strong>Dados_Folha_Pagamento</strong> = Descrição livre</p>
</li>
</ul>
<hr>
<h2>📎 Regras Gerais</h2>
<ul>
<li>
<p>Evite espaços ou caracteres especiais (exceto <code inline="">_</code> para separar palavras na descrição).</p>
</li>
<li>
<p>O padrão deve ser seguido por todos os desenvolvedores que criam dataflows no ambiente corporativo.</p>
</li>
<li>
<p>A descrição deve ser objetiva e curta.</p>
</li>
</ul>
<hr>
<p>Se quiser, posso gerar esse conteúdo em PDF, ou transformar num template para Notion, Confluence ou outro sistema que vocês usem.</p></body></html><!--EndFragment-->
</body>
</html>