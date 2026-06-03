<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de API – Particionamento de Equivalência</h1><h2>Endpoint</h2><p>GET /api/checkin/today</p><h2>Tabela de Partições de Equivalência</h2>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Token válido | Usuário autenticado envia token JWT válido | 200 OK
P2 | Token ausente | Requisição sem Authorization | 401 Unauthorized
P3 | Token inválido | JWT inválido ou expirado | 403 Forbidden

<h2>Casos de Teste</h2><h3>CT01 – Token válido</h3><p><strong>Headers</strong></p><p>Authorization: Bearer {{token}}</p><p><strong>Resultado esperado</strong></p><p>Status 200 OK</p><pre><code class="language-json">{
  "confirmed": true
}
</code></pre><h3>CT02 – Token ausente</h3><p><strong>Headers</strong></p><p>Nenhum</p><p><strong>Resultado esperado</strong></p><p>Status 401 Unauthorized</p><pre><code class="language-json">{
  "msg": "Token não fornecido"
}
</code></pre><h3>CT03 – Token inválido</h3><p><strong>Headers</strong></p><p>Authorization: Bearer token_invalido</p><p><strong>Resultado esperado</strong></p><p>Status 403 Forbidden</p><pre><code class="language-json">{
  "msg": "Token inválido"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>