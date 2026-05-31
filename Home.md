# 📱 Daily Check-in: Sistema de Monitoramento Passivo

Bem-vindo à documentação oficial do **Daily Check-in**. Este projeto consiste em uma solução tecnológica de monitoramento passivo projetada para idosos que residem sozinhos, permitindo-lhes reportar seu bem-estar diário com apenas um clique e garantindo a segurança de seus familiares por meio de alertas automatizados e protocolos inteligentes de resiliência.

---

## 🗺️ Central de Navegação (Índice da Wiki)

Utilize os links abaixo para navegar pelas seções da documentação. Cada página detalha uma etapa do ciclo de vida de desenvolvimento, qualidade e testes do produto.

### 🎯 Módulo 1: Conceituação e Visão de Negócio
* [Objetivo Geral da Aplicação](Objetivo-Geral-da-Aplica%C3%A7%C3%A3o) — A proposta de valor, público-alvo e impacto do sistema.
* [Objetivos Específicos](Objetivos-Espec%C3%ADficos) — As metas técnicas divididas entre Front-End, Back-End e Resiliência.
* [Histórias de Usuário](Hist%C3%B3rias-de-Usu%C3%A1rio) — As dores e necessidades sob a perspectiva do Respondente e do Cuidador.

### ⚙️ Módulo 2: Engenharia de Requisitos e Diretrizes
* [Regras de Negócio](Regras-de-Neg%C3%B3cio) — As restrições operacionais de acesso, tempo e os canais de comunicação (RN1 a RN6).
* [Requisitos Funcionais](Requisitos-Funcionais) — A especificação técnica do botão de check-in acompanhada do critério de aceitação Gherkin (RF1).

### 🛡️ Módulo 3: Gestão de Qualidade e Riscos (ISO/IEC 25010)
* [Plano de Qualidade](Plano-de-Qualidade) — Métricas quantitativas de Uptime e metas de disponibilidade para a API.
* [Análise e Controle de Risco de Produto](An%C3%A1lise-e-Controle-de-Risco-de-Produto) — Tabela e matriz gráfica FMEA mapeando riscos de infraestrutura (F1).
* [Controle de Risco](Controle-de-Risco) — Especificação técnica do teste de controle para quedas abruptas de rede (TF1).

### 📊 Módulo 4: Engenharia, Rastreabilidade e Validação de Testes
* [Monitoramento: Rastreabilidade](Monitoramento:-Rastreabilidade) — Matriz cruzando os cenários de teste com os requisitos e modos de falha.
* [Modelo de Caso de Teste (Template)](Modelo-de-Caso-de-Teste) — O padrão estrutural adotado para a escrita de testes de caixa-preta.
* [Modelagem de Casos de Teste](Modelagem) — Casos de teste práticos aplicando as técnicas de Partição de Equivalência (PE), Limite de Borda (BVA) e Tabela de Decisão (TD).
* [Validação Prática (API e Interface)](Testes-Pr%C3%A1ticos) — Scripts de execução automatizada simulando requisições no Postman e interações visuais no Cypress.

---

## 🛠️ Tecnologias Chave do Ecossistema
* **Client Principal:** Interface mobile responsiva focada em alta acessibilidade e persistência de dados em cache local (*Offline-First*).
* **Core Engine:** Backend centralizado responsável por processar rotinas de tempo agendadas (*Cron Jobs/Queues*) e disparar alertas via canais digitais integrados.