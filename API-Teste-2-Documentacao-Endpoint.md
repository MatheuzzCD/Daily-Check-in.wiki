<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação da API</h1><h2>Endpoint</h2><p>GET /api/checkin/today</p><h2>Descrição</h2><p>Valida a autenticação do usuário antes de retornar informações de check-in.</p><h2>Requisição</h2><h3>Headers</h3>
Key | Valor | Obrigatório
-- | -- | --
Authorization | Bearer JWT | Sim

<h3>Body</h3><p>Não utiliza corpo de requisição.</p><h2>Respostas</h2><h3>401 - Token não fornecido</h3><pre><code class="language-json">{
  "msg": "Token não fornecido"
}
</code></pre><h3>403 - Token inválido</h3><pre><code class="language-json">{
  "msg": "Token inválido"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>