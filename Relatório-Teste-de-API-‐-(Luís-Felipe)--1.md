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
- **Status:** ✅ Aprovado

![CT01](link-da-sua-imagem-ct01)

### CT02 — Cadastro com role CUIDADOR
- **Resultado esperado:** 201 + token + user
- **Resultado obtido:** 201 + token + user
- **Status:** ✅ Aprovado

![CT02](link-da-sua-imagem-ct02)

### CT03 — Cadastro sem role (padrão RESPONDENTE)
- **Resultado esperado:** 201 + role padrão RESPONDENTE
- **Resultado obtido:** 201 + role padrão RESPONDENTE
- **Status:** ✅ Aprovado

![CT03](link-da-sua-imagem-ct03)

Resumo dos Resultados
 Total de testes / Aprovados / Reprovados 
============================================
 3 / 3 / 0 

Conclusão
Os testes executados apresentaram o comportamento esperado do endpoint, sem diferença entre resultado obtido e resultado esperado.