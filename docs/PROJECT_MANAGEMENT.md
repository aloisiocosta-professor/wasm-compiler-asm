# Gestão iterativa, Kanban e rastreabilidade

O Project #12 usa o template Iterative development, com Current iteration, Next iteration, Prioritized backlog, Roadmap, In review e My items. A gestão é um processo híbrido, inspirado em Scrum e Kanban; não se presume uma equipe Scrum formal.

## Fluxo
Backlog -> Ready -> In progress -> In review -> Done. Bloqueios são registrados em issue, label/status apropriado e comentário com dependência. Done exige critérios completos e evidências: código revisado, CI, teste real do alvo ou limitação explícita, documentação e decisão de merge.

- Refinamento: prioridades P0 (bloqueante), P1 (importante), P2 (adiável); estimativa apenas após entender escopo.
- Iteração sugerida de duas semanas, sem assumir datas/velocidade reais. Planejamento seleciona pequenas issues prontas; revisão compara previsto e entregue; retrospectiva registra ação de melhoria como nova issue.
- WIP: manter limites do quadro e evitar trabalho concorrente além da capacidade real. Para projeto individual, preferir uma issue de implementação em andamento.
- Milestone representa entrega de versão, não sprint. Iterações refletem capacidade de curto prazo e devem ser atualizadas quando definidas.
- Uma issue rastreia branches, commits, PR, checks, artefatos e release. Não duplicar dados manualmente; vincular evidência.

## Medição
Acompanhar contagens de abertas/fechadas, throughput por período, progressão de milestones, WIP, PRs abertas/merged, lead time (criação à conclusão), tempo de revisão (PR aberta à integração, não confundir com tempo de revisão efetiva), cycle time (início real à conclusão quando histórico disponível), taxa de falha CI e flakiness, regressões e bugs. Não calcular tempo de ciclo sem eventos de status confiáveis. Diferenciar métricas de fluxo de métricas de desempenho do software.
