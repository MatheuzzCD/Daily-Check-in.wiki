# Modelagem de Casos de Teste (Caixa-Preta)

Esta página documenta a modelagem dos cenários de testes de aceite e de controle do sistema, aplicando as técnicas de Partição de Equivalência (PE), Análise de Valor de Borda (BVA) e Tabela de Decisão (TD).

---

### 1. Técnica: Análise de Valor de Borda (BVA)
*Foco: Testar os limites estritos da Regra de Negócio 1 (Horário limite de check-in às 10:00h).*

#### [CT01] Validação do Horário Limite Exato (Borda Válida)
* **Técnica de Teste:** Análise de Valor de Borda (BVA)
* **Referência:** R1 (Registro de Check-in Diário)
* **Persona/Ator:** Respondente (Idoso)
* **Pré-condições:** O aplicativo está aberto na tela principal e o relógio interno do sistema marca exatamente **10:00h**. O check-in do dia ainda está pendente.
* **Passo a Passo:**
  1. Visualizar o botão "Estou bem" na tela principal.
  2. Clicar no botão "Estou bem".
* **Resultado Esperado:** O sistema deve processar o check-in com sucesso, salvar o registro no banco de dados e exibir a mensagem de confirmação: "Obrigado! Tenha um ótimo dia."

#### [CT02] Validação de Limite Excedido por 1 Minuto (Borda Inválida)
* **Técnica de Teste:** Análise de Valor de Borda (BVA)
* **Referência:** R1 (Registro de Check-in Diário) e F1 (Ausência de resposta no horário)
* **Persona/Ator:** Respondente (Idoso)
* **Pré-condições:** O aplicativo está aberto na tela principal e o relógio interno do sistema marca exatamente **10:01h**. O check-in do dia não foi realizado.
* **Passo a Passo:**
  1. Visualizar o estado do botão "Estou bem" na tela principal.
  2. Tentar clicar no botão "Estou bem".
* **Resultado Esperado:** O sistema não deve permitir o check-in comum. Deve registrar o status do dia como "Atrasado" e ativar automaticamente a Regra de Negócio de Janela de Tolerância (iniciando a contagem de 20 minutos para a 2ª chamada).

---

### 2. Técnica: Partição de Equivalência (PE)
*Foco: Agrupar horários em classes onde o comportamento do sistema é idêntico.*

#### [CT03] Check-in Realizado Bem Antes do Prazo (Classe Válida)
* **Técnica de Teste:** Partição de Equivalência (PE)
* **Referência:** R1 (Registro de Check-in Diário)
* **Persona/Ator:** Respondente (Idoso)
* **Pré-condições:** O relógio do sistema marca **08:00h** (Horário contido na classe válida de 00:00h às 10:00h).
* **Passo a Passo:**
  1. Clicar no botão "Estou bem".
* **Resultado Esperado:** O sistema realiza o check-in normalmente e atualiza o painel do Cuidador para o status "Seguro".

#### [CT04] Check-in Tentado no Período da Tarde (Classe Inválida)
* **Técnica de Teste:** Partição de Equivalência (PE)
* **Referência:** R1 (Registro de Check-in Diário)
* **Persona/Ator:** Respondente (Idoso)
* **Pré-condições:** O relógio do sistema marca **15:30h** (Horário contido na classe inválida de 10:01h às 23:59h).
* **Passo a Passo:**
  1. Abrir o aplicativo.
* **Resultado Esperado:** O botão de check-in regular deve estar desabilitado, exibindo uma mensagem informando que o horário limite diário já expirou e que os cuidadores já foram notificados.

---

### 3. Técnica: Tabela de Decisão (TD)
*Foco: Testar o comportamento do produto combinando o clique do usuário com a conectividade de rede (RN6).*

#### [CT05] Execução de Teste Baseado na Matriz de Decisão
* **Técnica de Teste:** Tabela de Decisão (TD)
* **Referência:** R1 (Registro de Check-in) e F1 (Falha de conectividade local do app)
* **Persona/Ator:** Respondente (Idoso)

| Condições (Entradas) | Cenário Aplicado (Regra Sem Internet) |
| :--- | :---: |
| O idoso clicou no botão "Estou bem"? | **Sim** |
| O dispositivo possui conexão com a internet? | **Não** |

* **Passo a Passo:**
  1. Desativar o Wi-Fi e os dados móveis do dispositivo (simular Modo Avião).
  2. Abrir o aplicativo na tela principal.
  3. Clicar no botão "Estou bem".
* **Resultado Esperado (Ações da Tabela):** O sistema não deve travar nem perder a informação. Deve salvar o registro de check-in localmente (em cache/banco local), exibir um aviso amigável ao idoso dizendo: "Registrado! Enviaremos assim que sua internet voltar", e agendar uma tentativa de reenvio automático em segundo plano.