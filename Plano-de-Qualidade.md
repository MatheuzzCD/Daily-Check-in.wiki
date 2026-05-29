# Plano de Qualidade (Baseado na ISO/IEC 25010)

Este documento estabelece as metas, métricas e metodologias para a garantia da qualidade do produto, utilizando como referência a norma internacional ISO/IEC 25010.

---

## 1. Identificação e Justificativa do Atributo
* **Atributo Selecionado:** Confiabilidade / **Disponibilidade** (Subcaracterística da ISO/IEC 25010).
* **Justificativa:** Como o sistema é voltado para a segurança e monitoramento passivo de idosos, a Disponibilidade é o fator mais crítico do produto. Se o servidor estiver fora do ar no momento do check-in ou durante o processamento das rotinas agendadas, o ecossistema falhará em sua proposta de valor principal, gerando alarmes falsos ou deixando de reportar emergências reais.

---

## 2. Metas Quantitativas e Critérios Mensuráveis
* **Meta de Disponibilidade (Uptime):** Alcançar **99,5%** de disponibilidade mensal nos servidores da API durante a janela crítica de checagem (especificamente das 06:00 às 12:00).
* **Critério de Aceitação:** O tempo total de inatividade (*downtime*) não deve ultrapassar o limite máximo de **54 minutos acumulados** ao longo do mês dentro do intervalo horário estabelecido.

---

## 3. Descrição das Métricas Utilizadas

### 📐 Métrica de Uptime ($A$)
Mede a fração de tempo que o sistema permanece operacional. Calculada através da equação matemática:

$$A = \left( \frac{\text{Tempo Total Disponível} - \text{Tempo de Inatividade}}{\text{Tempo Total Disponível}} \right) \times 100$$

### 📊 Métrica de Sucesso de Requisições (RSR)
Percentual de requisições enviadas pelo aplicativo de check-in que retornam com status de sucesso (`HTTP 200 OK`) em relação ao total absoluto de requisições disparadas pelo cliente.

---

## 4. Validação e Ferramentas (Âmbito da Disciplina)
* **Procedimento:** Execução de simulações de requisições de check-in para validar a resiliência e estabilidade do endpoint da API.
* **Ferramenta Utilizada:** `Postman` (via *Collection Runner*).
* **Execução:** Será configurada e disparada uma coleção de testes automatizados realizando chamadas repetidas e simultâneas para o servidor, avaliando se a taxa de erro de resposta sob estresse é estritamente igual a **0%**.

---

## 🏢 Cenário Profissional (Não viável no âmbito acadêmico)

> 🚀 **Abordagem de Mercado (Ambiente de Produção)**
> 
> Em um cenário corporativo real, a validação de disponibilidade não dependeria de testes manuais ou locais via Postman. A engenharia de operações adotaria soluções de **Monitoramento Sintético** e ferramentas de **APM** (*Application Performance Monitoring*), tais como **New Relic**, **Datadog** ou **UptimeRobot**.
> 
> **Procedimento Automatizado:** Essas plataformas realizam pings e requisições geodistribuídas automatizadas a cada 1 minuto (24/7) contra a API do produto. Caso ocorra uma queda de conectividade superior a 30 segundos, o monitor integrado aciona automaticamente plataformas de incidentes (como o **PagerDuty** ou alertas críticos no **Slack**) notificando a equipe de infraestrutura em regime de plantão para a rápida mitigação do problema.