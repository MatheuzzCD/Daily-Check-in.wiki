<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de Interface – Login</h1><h2>Técnica</h2><p>Particionamento de Equivalência</p><h2>Interface</h2><p>Tela de Login</p><h2>Tabela de Partições</h2>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Credenciais válidas | Email e senha corretos | Login realizado
P2 | Email inválido | Email inexistente | Falha no login
P3 | Senha inválida | Senha incorreta | Falha no login

<h2>Casos de Teste</h2><h3>CT01 – Credenciais válidas</h3><p>Email: <a href="mailto:idoso@teste.com">idoso@teste.com</a></p><p>Senha: 123456</p><p>Resultado esperado: Login realizado e redirecionamento para a página inicial.</p><h3>CT02 – Email inválido</h3><p>Email: <a href="mailto:invalido@teste.com">invalido@teste.com</a></p><p>Senha: 123456</p><p>Resultado esperado: Falha no login.</p><h3>CT03 – Senha inválida</h3><p>Email: <a href="mailto:idoso@teste.com">idoso@teste.com</a></p><p>Senha: 999999</p><p>Resultado esperado: Falha no login.</p></body></html><!--EndFragment-->
</body>
</html># Modelagem de Teste de Interface – Login

## Técnica

Particionamento de Equivalência

## Interface

Tela de Login

## Tabela de Partições

| Índice | Partição            | Descrição              | Resultado Esperado |
| ------ | ------------------- | ---------------------- | ------------------ |
| P1     | Credenciais válidas | Email e senha corretos | Login realizado    |
| P2     | Email inválido      | Email inexistente      | Falha no login     |
| P3     | Senha inválida      | Senha incorreta        | Falha no login     |

## Casos de Teste

### CT01 – Credenciais válidas

Email: [[idoso@teste.com](mailto:idoso@teste.com)](mailto:idoso@teste.com)

Senha: 123456

Resultado esperado: Login realizado e redirecionamento para a página inicial.

### CT02 – Email inválido

Email: [[invalido@teste.com](mailto:invalido@teste.com)](mailto:invalido@teste.com)

Senha: 123456

Resultado esperado: Falha no login.

### CT03 – Senha inválida

Email: [[idoso@teste.com](mailto:idoso@teste.com)](mailto:idoso@teste.com)

Senha: 999999

Resultado esperado: Falha no login.