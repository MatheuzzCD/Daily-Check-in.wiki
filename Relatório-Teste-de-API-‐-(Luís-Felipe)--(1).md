## Endpoint testado
POST /api/auth/register

## Ambiente de testes
 Item / Valor 
==============
 Ferramenta / Postman 
 Ambiente = Local |
 Base URL = http://localhost:3333 |
 Data de execução = 28/05/2026

## Casos de Teste e Evidências

### CT01 — Cadastro com role RESPONDENTE
- **Resultado esperado:** 201 + token + user
- **Resultado obtido:** 201 + token + user
- **Status:** Aprovado

<img width="1366" height="726" alt="CT01-cadastro-sucesso" src="https://github.com/user-attachments/assets/ddf0714c-befd-4aba-bf52-11f0576e4799" />

### CT02 — Cadastro com role CUIDADOR
- **Resultado esperado:** 201 + token + user
- **Resultado obtido:** 201 + token + user
- **Status:** Aprovado

<img width="1366" height="725" alt="CT02-cadastro-cuidador" src="https://github.com/user-attachments/assets/d4a06026-48fb-402e-a85c-c4eb8ca2edc5" />
### CT03 — Cadastro sem role (padrão RESPONDENTE)
- **Resultado esperado:** 201 + role padrão RESPONDENTE
- **Resultado obtido:** 201 + role padrão RESPONDENTE
- **Status:** Aprovado

<img width="1366" height="728" alt="CT03-cadastro-sem-role" src="https://github.com/user-attachments/assets/7b50d3c7-6a91-4fe7-84f3-a328526da7f5" />
Resumo dos Resultados
 Total de testes / Aprovados / Reprovados 
============================================
 3 / 3 / 0 
<img width="1366" height="729" alt="CT03-test-results" src="https://github.com/user-attachments/assets/48a6526c-63bb-4f44-9874-d92aaee9cfdb" />

Conclusão
Os testes executados apresentaram o comportamento esperado do endpoint, sem diferença entre resultado obtido e resultado esperado.