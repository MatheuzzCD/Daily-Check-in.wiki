<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de API – Particionamento de Equivalência</h1><h2>Endpoint</h2><p>GET /api/checkin/today</p><h2>Tabela de Partições de Equivalência</h2>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Sem token | Requisição enviada sem Authorization | 401 Unauthorized

<h2>Casos de Teste</h2><h3>CT01 – Token ausente</h3><p><strong>Headers</strong></p><p>Nenhum</p><p><strong>Resultado esperado</strong></p><p>Status 401 Unauthorized</p><pre><code class="language-json">{
  "msg": "Token não fornecido"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>