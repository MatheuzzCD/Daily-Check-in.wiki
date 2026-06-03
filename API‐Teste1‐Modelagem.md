EndpointGET /api/checkin/today
<html>
<body>
<!--StartFragment-->
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Token válido | Usuário autenticado envia token JWT válido | 200 OK
P2 | Token ausente | Requisição sem Authorization | 401 Unauthorized
P3 | Token inválido | JWT inválido ou expirado | 403 Forbidden

<!--EndFragment-->
</body>
</html>