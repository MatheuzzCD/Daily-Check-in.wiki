<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Implementação Postman API – 1 (1)</h1><h2>Endpoint</h2><p>GET /api/checkin/today</p><h2>URL</h2><p><a href="http://localhost:3333/api/checkin/today">http://localhost:3333/api/checkin/today</a></p><h2>Método</h2><p>GET</p><h2>Configuração dos Headers</h2>
Key | Value
-- | --
Authorization | Bearer {{token}}

<h3>Resultado Esperado</h3><p>Status Code: 200 OK</p><p>Exemplo de resposta:</p><pre><code class="language-json">{
  "confirmed": true
}
</code></pre><h2>Script de Teste (Postman — Tests)</h2><pre><code class="language-javascript">pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta deve conter campo confirmed", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("confirmed");
});
</code></pre></body></html><!--EndFragment-->
</body>
</html>