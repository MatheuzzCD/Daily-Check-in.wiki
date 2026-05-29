# Especificação de Requisitos: Requisitos Funcionais

Este documento detalha as funcionalidades que o sistema deve executar, estabelecendo seus respectivos critérios de aceitação automatizáveis para a validação dos testes de software.

---

## ⚙️ RF1 - Registro de Check-in Diário

### 📋 Metadados do Requisito
* **Identificador Único:** `RF1`
* **Classificação:** Funcional
* **Prioridade:** Alta (Essencial)
* **Referências:** HdU1 (História 1 - Respondente) / RN3 (Horário de Check-in)

### 📝 Descrição do Comportamento
O sistema deve permitir que o usuário Respondente (Idoso) confirme e registre o seu estado de bem-estar diário através de uma interação simplificada, exigindo apenas um único clique em um botão destacado na interface principal da aplicação.

### 🔍 Critério de Aceitação (Formato Gherkin)

```cucumber
Cenário: Respondente realiza o check-in regular com sucesso
  Dado que o usuário Respondente está autenticado e na tela principal do aplicativo
  E ele ainda não realizou a confirmação de status no dia atual
  Quando ele clicar no botão "Estou bem"
  Então o sistema deve registrar o check-in no banco de dados com a data e hora atuais
  E deve exibir uma mensagem de confirmação em tela: "Obrigado! Tenha um ótimo dia."mação "Obrigado! Tenha um ótimo dia."