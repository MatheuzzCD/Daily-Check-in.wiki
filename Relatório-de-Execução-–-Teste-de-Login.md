# Relatório de Execução – Teste de Login

## Ambiente
| Item | Descrição |
|------|-----------|
| Ferramenta | Robot Framework 7.0, SeleniumLibrary 6.2 |
| Navegador | Chrome 126 |
| Data | 06/06/2026 |

## Casos de Teste

| CT | Resultado Esperado | Resultado Obtido | Status |
|----|--------------------|------------------|--------|
| CT01 | Redirecionar para página principal | Redirecionou | ✅ |
| CT02 | Mensagem "Falha no login" | Mensagem exibida | ✅ |
| CT03 | Mensagem "Falha no login" | Mensagem exibida | ✅ |

## Evidências
- `report.html`, `log.html`, `output.xml` gerados na pasta `results/`.

## Resumo
| Total | Aprovados | Reprovados |
|-------|-----------|------------|
| 3     | 3         | 0          |

## Conclusão
A tela de login comporta-se conforme esperado: autentica corretamente, rejeita credenciais inválidas e exibe mensagens de erro.