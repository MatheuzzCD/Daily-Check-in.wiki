<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Implementação no Postman</h1><h2>URL</h2><p><a href="http://localhost:3333/api/checkin/today">http://localhost:3333/api/checkin/today</a></p><h2>Método</h2><p>GET</p><h2>Headers</h2>
Key | Value
-- | --
Authorization | Bearer {{token}}

<h2>Configuração</h2><p>O token JWT deve ser obtido previamente através do endpoint de login.</p><h2>Script de Teste</h2><pre><code class="language-javascript">pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta deve conter campo confirmed", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("confirmed");
});
</code></pre></body></html><!--EndFragment-->
</body>
</html>