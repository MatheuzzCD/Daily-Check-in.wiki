# Relatório de Execução — Teste de API 2

## Endpoint testado
POST /api/auth/login

## Ambiente de testes
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | http://localhost:3333 |
| Data de execução | 01/06/2026 |

## Casos de Teste e Evidências

### CT01 — Login com credenciais válidas
- **Resultado esperado:** 200 + token + nome do usuário
- **Resultado obtido:** 200 + token + nome do usuário
- **Status:** Aprovado

<img width="1366" height="728" alt="CT01-login-sucesso" src="https://github.com/user-attachments/assets/cf66e8b4-a7bd-43c7-828f-15726c20089c" />


### CT02 — Email não cadastrado
- **Resultado esperado:** 401 + Credenciais inválidas
- **Resultado obtido:** 401 + Credenciais inválidas
- **Status:** Aprovado

<img width="1366" height="730" alt="CT02-email-nao-cadastrado" src="https://github.com/user-attachments/assets/65a1d478-866a-4db3-951d-1a0ebecae208" />


### CT03 — Senha incorreta
- **Resultado esperado:** 401 + Credenciais inválidas
- **Resultado obtido:** 401 + Credenciais inválidas
- **Status:** Aprovado

<img width="1366" height="732" alt="CT03-senha-incorreta" src="https://github.com/user-attachments/assets/cd182081-4a40-4585-a8ea-e6d57765d61f" />


## Resumo dos Resultados
 Total de testes / Aprovados / Reprovados 
==========================================
 3 / 3 / 0 

## Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint de login, retornando corretamente o nome do usuário na resposta autenticada e rejeitando credenciais inválidas com status 401.