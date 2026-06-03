<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação da API</h1><h2>Endpoint</h2><p>GET /api/checkin/today</p><h2>Descrição</h2><p>Retorna o status do check-in do dia para o usuário autenticado.</p><h2>Requisição</h2><h3>Headers</h3>
Key | Valor | Obrigatório
-- | -- | --
Authorization | Bearer JWT | Sim

<h3>Body</h3><p>Este endpoint não utiliza corpo de requisição.</p><h2>Respostas</h2><h3>200 - Sucesso</h3><pre><code class="language-json">{
  "confirmed": true
}
</code></pre><h3>401 - Token não fornecido</h3><pre><code class="language-json">{
  "msg": "Token não fornecido"
}
</code></pre><h3>403 - Token inválido</h3><pre><code class="language-json">{
  "msg": "Token inválido"
}
</code></pre><h3>500 - Erro interno</h3><pre><code class="language-json">{
  "error": "mensagem do erro"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>