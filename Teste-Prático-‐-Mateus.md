# Daily Check-in Sênior — Testes Completos (P1–P14)

## Índice

### Testes de API

**Teste de API 1 — POST /api/auth/login (credenciais corretas)**

- [P1 — Modelagem](#pergunta-1--modelagem-do-teste-de-api-1)
- [P2 — Documentação do Endpoint](#pergunta-2--documentação-do-endpoint-1)
- [P3 — Implementação no Postman](#pergunta-3--implementação-no-postman-1)
- [P4 — Relatório de Execução](#pergunta-4--relatório-de-execução-1)

**Teste de API 2 — POST /api/auth/login (senha errada)**

- [P5 — Modelagem](#pergunta-5--modelagem-do-teste-de-api-2)
- [P6 — Documentação do Endpoint](#pergunta-6--documentação-do-endpoint-2)
- [P7 — Implementação no Postman](#pergunta-7--implementação-no-postman-2)
- [P8 — Relatório de Execução](#pergunta-8--relatório-de-execução-2)

### Testes de Interface

**Teste de Interface 1 — Login com Senha Errada**

- [P9 — Modelagem](#pergunta-9--modelagem-do-teste-de-interface-1)
- [P10 — Implementação Robot Framework](#pergunta-10--implementação-robot-framework-1)
- [P11 — Relatório de Execução](#pergunta-11--relatório-de-execução-1)

**Teste de Interface 2 — Login com Campos Vazios**

- [P12 — Modelagem](#pergunta-12--modelagem-do-teste-de-interface-2)
- [P13 — Implementação Robot Framework](#pergunta-13--implementação-robot-framework-2)
- [P14 — Relatório de Execução](#pergunta-14--relatório-de-execução-2)

---

# Pergunta 1 — Modelagem do Teste de API (1)

## Endpoint: POST /api/auth/login — Credenciais Corretas

### Técnica: Particionamento de Equivalência

**Campo analisado:** `password`

### Partições de Equivalência

| Índice | Partição           | Descrição                       | Resultado Esperado                         |
| ------- | -------------------- | --------------------------------- | ------------------------------------------ |
| P1      | Credenciais válidas | E-mail e senha corretos           | HTTP 200 com token JWT e dados do usuário |
| P2      | E-mail inexistente   | E-mail não cadastrado no sistema | HTTP 401 — Credenciais inválidas         |
| P3      | Senha incorreta      | E-mail válido mas senha errada   | HTTP 401 — Credenciais inválidas         |

### Casos de Teste

**CT01 — Partição P1: Credenciais válidas**

```json
{
  "email": "idoso@teste.com",
  "password": "123456"
}
```

Resultado esperado: `200 OK` com token JWT e dados do usuário.

---

# Pergunta 2 — Documentação do Endpoint (1)

## Endpoint: POST /api/auth/login

**Descrição:** Autentica um usuário cadastrado verificando e-mail e senha (hash bcrypt), retornando um token JWT válido por 7 dias e os dados básicos do usuário.

### Requisição

**Headers**

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

**Body**

```json
{
  "email": "string",
  "password": "string"
}
```

### Respostas

**200 — Login realizado com sucesso**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "cmpynfkvx000010r6xqe0n2xv",
    "name": "Idoso Teste",
    "email": "idoso@teste.com",
    "role": "RESPONDENTE"
  }
}
```

**401 — Credenciais inválidas**

```json
{
  "msg": "Credenciais inválidas"
}
```

**500 — Erro interno do servidor**

```json
{
  "error": "mensagem do erro interno"
}
```

---

# Pergunta 3 — Implementação no Postman (1)

## Endpoint: POST http://localhost:3333/api/auth/login

### Configuração padrão da requisição

**Headers**

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

**Autenticação:** Não aplicável (este endpoint gera o token).

### Caso de Teste CT01 — Credenciais válidas

**Body (Request)**

```json
{
  "email": "idoso@teste.com",
  "password": "123456"
}
```

**Testes (Postman — aba Tests)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta deve conter token JWT", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property("token");
});

pm.test("Resposta deve conter dados do usuário", function () {
    var json = pm.response.json();
    pm.expect(json.user.email).to.eql("idoso@teste.com");
    pm.expect(json.user.role).to.eql("RESPONDENTE");
});
```

---

# Pergunta 4 — Relatório de Execução (1)

## Endpoint testado

`POST /api/auth/login`

## Ambiente de testes

| Item               | Valor                 |
| ------------------ | --------------------- |
| Ferramenta         | Postman               |
| Ambiente           | Local (localhost)     |
| Base URL           | http://localhost:3333 |
| Data de execução | 03/06/2026            |

## Casos de Teste e Evidências

**CT01 — Login com credenciais corretas**
Resultado esperado: `200 OK` com token JWT
Resultado obtido: `200 OK` com token JWT
Status: Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImNtcHluZmt2eDAwMDAxMHI2eHFlMG4yeHYiLCJlbWFpbCI6Imlkb3NvQHRlc3RlLmNvbSIsInJvbGUiOiJSRVNQT05ERU5URSIsImlhdCI6MTc4MDUyNzA5NCwiZXhwIjoxNzgxMTMxODk0fQ.ygqipY3QiUwv__CLU3sMD8figSZawi5JXXqj6rrPVtA",
  "user": {
    "id": "cmpynfkvx000010r6xqe0n2xv",
    "name": "Idoso Teste",
    "email": "idoso@teste.com",
    "role": "RESPONDENTE"
  }
}
```

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 1               | 1         | 0          |

## Conclusão

O teste executado apresentou conformidade com o comportamento esperado do endpoint, retornando status `200` e token JWT válido ao autenticar com credenciais corretas.

---

# Pergunta 5 — Modelagem do Teste de API (2)

## Endpoint: POST /api/auth/login — Senha Errada

### Técnica: Particionamento de Equivalência

**Campo analisado:** `password`

### Partições de Equivalência

| Índice | Partição           | Descrição                       | Resultado Esperado                         |
| ------- | -------------------- | --------------------------------- | ------------------------------------------ |
| P1      | Credenciais válidas | E-mail e senha corretos           | HTTP 200 com token JWT e dados do usuário |
| P2      | E-mail inexistente   | E-mail não cadastrado no sistema | HTTP 401 — Credenciais inválidas         |
| P3      | Senha incorreta      | E-mail válido mas senha errada   | HTTP 401 — Credenciais inválidas         |

### Casos de Teste

**CT02 — Partição P3: Senha incorreta**

```json
{
  "email": "idoso@teste.com",
  "password": "senhaerrada"
}
```

Resultado esperado: `401 Unauthorized` com mensagem `"Credenciais inválidas"`.

---

# Pergunta 6 — Documentação do Endpoint (2)

## Endpoint: POST /api/auth/login

**Descrição:** Autentica um usuário cadastrado verificando e-mail e senha (hash bcrypt). Quando a senha informada não corresponde ao cadastro, o sistema rejeita a requisição com status `401` sem revelar se o erro está no e-mail ou na senha.

### Requisição

**Headers**

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

**Body**

```json
{
  "email": "string",
  "password": "string"
}
```

### Respostas

**200 — Login realizado com sucesso**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "cmpynfkvx000010r6xqe0n2xv",
    "name": "Idoso Teste",
    "email": "idoso@teste.com",
    "role": "RESPONDENTE"
  }
}
```

**401 — Credenciais inválidas**

```json
{
  "msg": "Credenciais inválidas"
}
```

**500 — Erro interno do servidor**

```json
{
  "error": "mensagem do erro interno"
}
```

---

# Pergunta 7 — Implementação no Postman (2)

## Endpoint: POST http://localhost:3333/api/auth/login

### Configuração padrão da requisição

**Headers**

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

**Autenticação:** Não aplicável.

### Caso de Teste CT02 — Senha errada

**Body (Request)**

```json
{
  "email": "idoso@teste.com",
  "password": "senhaerrada"
}
```

**Testes (Postman — aba Tests)**

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de credenciais inválidas", function () {
    var json = pm.response.json();
    pm.expect(json.msg).to.eql("Credenciais inválidas");
});
```

---

# Pergunta 8 — Relatório de Execução (2)

## Endpoint testado

`POST /api/auth/login`

## Ambiente de testes

| Item               | Valor                 |
| ------------------ | --------------------- |
| Ferramenta         | Postman               |
| Ambiente           | Local (localhost)     |
| Base URL           | http://localhost:3333 |
| Data de execução | 03/06/2026            |

## Casos de Teste e Evidências

**CT02 — Login com senha errada**
Resultado esperado: `401` com `"Credenciais inválidas"`
Resultado obtido: `401` com `"Credenciais inválidas"`
Status: Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "msg": "Credenciais inválidas"
}
```

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 1               | 1         | 0          |

## Conclusão

O teste executado apresentou conformidade com o comportamento esperado do endpoint, retornando status `401` e a mensagem `"Credenciais inválidas"` ao tentar autenticar com senha incorreta.

---

# Pergunta 9 — Modelagem do Teste de Interface (1)

## Interface: Tela de Login — http://localhost:5173

### Técnica: Tabela de Decisão

**Cenário:** Login com senha errada deve exibir mensagem de erro.

| Condição / Regra          | CT01                     |
| --------------------------- | ------------------------ |
| E-mail preenchido           | S                        |
| E-mail válido e cadastrado | S                        |
| Senha preenchida            | S                        |
| Senha correta               | N                        |
| Resultado esperado          | Mensagem de erro exibida |

### Casos de Teste Derivados

**CT01 — Login com senha errada**

| Campo  | Valor           |
| ------ | --------------- |
| E-mail | idoso@teste.com |
| Senha  | senhaerrada     |

Resultado esperado: sistema exibe a mensagem de erro `"Falha no login"` (toast de erro).

---

# Pergunta 10 — Implementação Robot Framework (1)

## Arquivo: `login_senha_errada.robot`

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Teardown    Close Browser

*** Variables ***
${URL}          http://localhost:5173
${BROWSER}      chrome

*** Test Cases ***
CT01 - Login com senha errada deve exibir mensagem de erro
    Dado que o usuario acessa a tela de login
    E preenche o email com    idoso@teste.com
    E preenche a senha com    senhaerrada
    Quando clicar em entrar
    Entao deve exibir mensagem de erro

*** Keywords ***
Dado que o usuario acessa a tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Page Contains Element    xpath=//input[@type='email']

E preenche o email com
    [Arguments]    ${email}
    Input Text    xpath=//input[@type='email']    ${email}

E preenche a senha com
    [Arguments]    ${senha}
    Input Text    xpath=//input[@type='password']    ${senha}

Quando clicar em entrar
    Click Button    xpath=//button[@type='submit']

Entao deve exibir mensagem de erro
    Wait Until Page Contains    Falha no login    timeout=5s
```

### Comando de execução

```bash
python -m robot login_senha_errada.robot
```

---

# Pergunta 11 — Relatório de Execução (1)

## Ambiente de testes

| Item               | Valor                             |
| ------------------ | --------------------------------- |
| Ferramenta         | Robot Framework + SeleniumLibrary |
| Navegador          | Google Chrome                     |
| Ambiente           | Local (localhost)                 |
| URL                | http://localhost:5173             |
| Data de execução | 03/06/2026                        |

## Casos de Teste e Evidências

| Caso de Teste                  | Resultado Esperado                | Resultado Obtido                  | Status   |
| ------------------------------ | --------------------------------- | --------------------------------- | -------- |
| CT01 — Login com senha errada | Mensagem "Falha no login" exibida | Mensagem "Falha no login" exibida | Aprovado |

## Arquivos de Evidência

| Arquivo     | Descrição                    |
| ----------- | ------------------------------ |
| report.html | Resumo executivo da execução |
| log.html    | Log detalhado da execução    |
| output.xml  | Resultado bruto da execução  |

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 1               | 1         | 0          |

## Conclusão

O teste automatizado verificou que a tela de login exibe corretamente a mensagem de erro ao tentar autenticar com senha incorreta, sem redirecionar o usuário para a tela principal.

---

# Pergunta 12 — Modelagem do Teste de Interface (2)

## Interface: Tela de Login — http://localhost:5173

### Técnica: Tabela de Decisão

**Cenário:** Login com campos vazios deve impedir o envio do formulário.

| Condição / Regra | CT01                  | CT02                  | CT03                  |
| ------------------ | --------------------- | --------------------- | --------------------- |
| E-mail preenchido  | N                     | S                     | N                     |
| Senha preenchida   | N                     | N                     | S                     |
| Resultado esperado | Formulário bloqueado | Formulário bloqueado | Formulário bloqueado |

### Casos de Teste Derivados

**CT01 — Ambos os campos vazios**

| Campo  | Valor   |
| ------ | ------- |
| E-mail | (vazio) |
| Senha  | (vazio) |

Resultado esperado: formulário não enviado, campo obrigatório destacado pelo navegador.

**CT02 — Apenas e-mail preenchido**

| Campo  | Valor           |
| ------ | --------------- |
| E-mail | idoso@teste.com |
| Senha  | (vazio)         |

Resultado esperado: formulário não enviado, campo senha destacado como obrigatório.

**CT03 — Apenas senha preenchida**

| Campo  | Valor   |
| ------ | ------- |
| E-mail | (vazio) |
| Senha  | 123456  |

Resultado esperado: formulário não enviado, campo e-mail destacado como obrigatório.

---

# Pergunta 13 — Implementação Robot Framework (2)

## Arquivo: `login_campos_vazios.robot`

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir navegador na tela de login
Suite Teardown    Close Browser

*** Variables ***
${URL}          http://localhost:5173
${BROWSER}      chrome

*** Test Cases ***
CT01 - Login com ambos os campos vazios nao deve submeter o formulario
    Dado que os campos estao vazios
    Quando clicar em entrar
    Entao o formulario nao deve ser submetido

CT02 - Login apenas com email preenchido nao deve submeter o formulario
    Dado que os campos estao vazios
    E preenche o email com    idoso@teste.com
    Quando clicar em entrar
    Entao o formulario nao deve ser submetido

CT03 - Login apenas com senha preenchida nao deve submeter o formulario
    Dado que os campos estao vazios
    E preenche a senha com    123456
    Quando clicar em entrar
    Entao o formulario nao deve ser submetido

*** Keywords ***
Abrir navegador na tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Page Contains Element    xpath=//input[@type='email']

Dado que os campos estao vazios
    Reload Page
    Wait Until Page Contains Element    xpath=//input[@type='email']
    Clear Element Text    xpath=//input[@type='email']
    Clear Element Text    xpath=//input[@type='password']

E preenche o email com
    [Arguments]    ${email}
    Input Text    xpath=//input[@type='email']    ${email}

E preenche a senha com
    [Arguments]    ${senha}
    Input Text    xpath=//input[@type='password']    ${senha}

Quando clicar em entrar
    Click Button    xpath=//button[@type='submit']

Entao o formulario nao deve ser submetido
    Page Should Contain Element    xpath=//input[@type='email']
    Location Should Be    ${URL}/
```

### Comando de execução

```bash
python -m robot login_campos_vazios.robot
```

---

# Pergunta 14 — Relatório de Execução (2)

## Ambiente de testes

| Item               | Valor                             |
| ------------------ | --------------------------------- |
| Ferramenta         | Robot Framework + SeleniumLibrary |
| Navegador          | Google Chrome                     |
| Ambiente           | Local (localhost)                 |
| URL                | http://localhost:5173             |
| Data de execução | 03/06/2026                        |

## Casos de Teste e Evidências

| Caso de Teste                    | Resultado Esperado         | Resultado Obtido           | Status   |
| -------------------------------- | -------------------------- | -------------------------- | -------- |
| CT01 — Ambos os campos vazios   | Formulário não submetido | Formulário não submetido | Aprovado |
| CT02 — Apenas e-mail preenchido | Formulário não submetido | Formulário não submetido | Aprovado |
| CT03 — Apenas senha preenchida  | Formulário não submetido | Formulário não submetido | Aprovado |

## Arquivos de Evidência

| Arquivo     | Descrição                    |
| ----------- | ------------------------------ |
| report.html | Resumo executivo da execução |
| log.html    | Log detalhado da execução    |
| output.xml  | Resultado bruto da execução  |

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3               | 3         | 0          |

## Conclusão

Os testes automatizados verificaram que o formulário de login bloqueia corretamente o envio quando os campos obrigatórios estão vazios, em todas as combinações testadas (ambos vazios, apenas e-mail, apenas senha).
