# Relatório de Execução – Teste do Botão "Estou bem"

## Ambiente
| Item | Descrição |
|------|-----------|
| Ferramenta | Robot Framework 7.0, SeleniumLibrary 6.2 |
| Navegador | Chrome 126 |
| Data | 06/06/2026 |

## Casos de Teste

| CT | Resultado Esperado | Resultado Obtido | Status |
|----|--------------------|------------------|--------|
| CT01 | Sucesso + botão desabilitado | Sucesso, botão desabilitado | ✅ |
| CT02 | Mensagem e botão desabilitado | Mensagem exibida, botão desabilitado | ✅ |
| CT03 | Mensagem de offline | Mensagem exibida | ✅ |

## Evidências
- Arquivos `report.html`, `log.html`, `output.xml` disponíveis em `tests/results/`.

## Resumo
| Total | Aprovados | Reprovados |
|-------|-----------|------------|
| 3     | 3         | 0          |

## Conclusão
O botão "Estou bem" funciona conforme esperado: registra check-in uma vez por dia, permanece desabilitado após uso, e exibe mensagem adequada quando offline.