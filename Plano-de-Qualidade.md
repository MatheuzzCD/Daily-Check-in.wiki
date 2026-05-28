Plano de Qualidade (Baseado na ISO/IEC 25010)
1. Identificação e Justificativa dos Atributos Relevantes
Atributo Selecionado: Confiabilidade / Disponibilidade (Subcaracterística da ISO/IEC 25010).
Justificativa: Como o sistema é voltado para a segurança e monitoramento passivo de idosos, a Disponibilidade é o atributo mais crítico. Se o servidor estiver fora do ar no momento do check-in ou do disparo dos alertas, o sistema falhará em sua proposta de valor, gerando falsos alarmes ou deixando de notificar emergências reais.

2. Definição de Metas Quantitativas e Critérios Mensuráveis
Meta de Disponibilidade (Uptime): Alcançar 99,5% de disponibilidade mensal nos servidores da API durante a janela crítica de checagem (das 06:00 às 12:00).
Critério de Aceitação: O tempo total de inatividade (downtime) não deve ultrapassar 54 minutos acumulados ao longo do mês dentro do horário estabelecido.

3. Descrição das Métricas Utilizadas
Métrica de Uptime ($A$): Calculada através da fórmula: Tempo Total Disponível - Tempo de Inatividade / Tempo Total Disponível, tudo isso multiplicado por 100
Métrica de Sucesso de Requisições (RSR): Percentual de requisições enviadas pelo aplicativo de check-in que retornam com sucesso (HTTP 200 OK) sobre o total de requisições enviadas.

4. Metodologia de Validação, Ferramentas e Procedimentos (No Âmbito da Disciplina)
Procedimento: Simulação de requisições de check-in para validar a resiliência do endpoint.
Ferramenta: Postman (ou scripts automatizados). Será executada uma coleção de testes automatizados (Collection Runner) disparando chamadas repetidas para a API de check-in, avaliando se a taxa de erro de resposta do servidor é igual a 0%.

5. Cenário Real / Profissional (Não Viável na Disciplina)
Como seria aplicado em Produção: Em um cenário de mercado real, a validação não seria feita apenas de forma manual ou simulada no Postman. Utilizaríamos ferramentas profissionais de monitoramento sintético e APM (como New Relic, Datadog ou UptimeRobot).
Procedimento Real: Essas ferramentas realizam disparos geodistribuídos a cada 1 minuto em direção ao servidor de check-in, 24 horas por dia, 7 dias por semana. Caso o servidor fique fora do ar por mais de 30 segundos, o sistema profissional dispara alertas automáticos via PagerDuty ou Slack para a equipe de engenharia de plantão para correção imediata do ambiente antes que os usuários idosos sejam afetados.