<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de Interface – Check-in Diário</h1><h2>Técnica</h2><p>Particionamento de Equivalência</p><h2>Interface</h2><p>Tela Principal de Check-in</p><h2>Tabela de Partições</h2>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Primeiro check-in do dia | Usuário ainda não realizou check-in | Check-in registrado
P2 | Check-in já realizado | Usuário já confirmou presença no dia | Mensagem de bloqueio

<h2>Casos de Teste</h2><h3>CT01 – Primeiro check-in do dia</h3><p>Ação: Clicar no botão "Estou bem"</p><p>Resultado esperado:</p><p>Obrigado! Tenha um ótimo dia.</p><h3>CT02 – Segundo check-in no mesmo dia</h3><p>Ação: Clicar novamente após confirmação</p><p>Resultado esperado:</p><p>Você já confirmou hoje. Obrigado!</p></body></html><!--EndFragment-->
</body>
</html>