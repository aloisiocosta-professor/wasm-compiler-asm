# Regras obrigatórias de engenharia do projeto

## Planejamento — antes de implementar
1. Registrar toda mudança em GitHub Issue, com problema, objetivo, escopo, dependências, critérios verificáveis, prioridade, risco, alvo OS/ISA/ABI e evidências esperadas.
2. Vincular a issue ao [GitHub Projects #12](https://github.com/users/aloisiocosta-professor/projects/12), milestone e backlog. Usar sub-issues quando houver trabalho decomponível. Manter status, estimativa, prioridade, iteração e responsáveis atualizados quando definidos.
3. Definir um contrato verificável antes de codificar. A aprovação do planejamento pelo titular precede o início da implementação. Não inventar resultados, datas ou estimativas; marcar o que está a confirmar.
4. Acompanhar tarefas no quadro Kanban; planejar ciclos iterativos e revisar por milestone. A fonte de verdade é GitHub Issues, Projects, PRs, Actions e evidências versionadas.
5. Não encerrar issue nem publicar release com critérios pendentes. Identificar bloqueios e registrar as decisões.

## Implementação — regra de 100% Assembly nativo manual
- Cada combinação SO/ISA/ABI possui implementação independente escrita diretamente em Assembly nativo. Proibidos geradores de Assembly, transpilers, pseudo-Assembly compartilhado, código produzido por compiladores de outras linguagens ou implementação do compilador fora de Assembly.
- Ferramentas externas de montagem/ligação, scripts de CI e testes independentes podem usar outras linguagens, desde que não gerem nem implementem o compilador e não sejam dependência de execução do compilador. Linux: syscalls sem libc para a implementação. Windows: API nativa e ABI específica. Android: NDK/ABI e interface do SO documentadas.
- A saída é WebAssembly. Não confundir CPU que hospeda o compilador com ISA do módulo emitido.
- Documentar contratos de registradores, stack alignment, endianness, limites, chamadas de SO, erros e formato de artefato. Não compartilhar executáveis entre alvos.
- Teste primeiro (TDD): caso de falha reproduzível; menor correção; regressão; refatoração comprovada. Cobrir unidade, integração, E2E, entradas inválidas e limites.
- Nunca declarar alvo suportado apenas porque montou, nem tratar emulação como execução nativa. Guardar logs por commit, plataforma, toolchain e ambiente.

## Git e GitHub
- GitFlow: main (estável), develop (integração), feature/issue-N-descricao, fix/issue-N-descricao, docs/issue-N-descricao, release/vX.Y.Z, hotfix/issue-N-descricao.
- Conventional Commits: tipo(escopo): mensagem; referenciar issue e evitar commits grandes que misturam requisitos.
- PR obrigatório para develop/main após bootstrap; vincular issue, milestone, evidências e critérios. CI obrigatória e revisão do titular; não contornar proteção, desabilitar checks ou forçar push.
- Solicitar aprovação do titular antes de merge, tag, release ou publicação. Merge de develop/release para main após validações. Usar SemVer; changelog e artefatos por alvo validado.
- Preferir ações gratuitas e transparentes; não instalar serviços pagos, expor secrets, usar credenciais de terceiros ou publicar dados sensíveis. Usar permissões mínimas de Actions.
- Registrar alterações de requisito por issue/PR/ADR. Não automatizar fechamento de pendências com labels ou indicadores fictícios.
- A inicialização única do repositório constitui baseline de planejamento, não implementação do compilador. Não repetir commits diretos em main/develop após esse bootstrap.

## Protocolo de engenharia verificável — v1.0 (2027-01-01)

Aplicar em toda alteração, inclusive documentação, dados, firmware, CAD, infraestrutura e software, com testes proporcionais ao risco. Inspirado no ciclo Analyze → Bridge → Record → Build → Diff/Fuzz → Gate → Report do [BloodPort](https://github.com/KnightShadows/BloodPort/blob/b900a65033ab251343fac626aa549789e2c2e45f/skills/bloodport/SKILL.md) (MIT). O método é independente de linguagem; BloodPort é uma ferramenta opcional para portes em Blood, não dependência geral. Estas regras complementam as restrições específicas do repositório; nunca as revogam.

1. **Analyze — problema e planejamento:** recuperar estado real de código, branches, issues, PRs, CI, versões, dependências e ambientes. Identificar lacunas ou falhas por evidência, separar hipótese de fato. Registrar issue, objetivo, escopo, critérios verificáveis, risco, dependências, responsável e prioridades; vincular Projects/sub-issues quando disponíveis.
2. **Bridge — especificação e harness:** definir contrato, entradas/saídas, invariantes, limites, erros e dados de teste; decidir antecipadamente qual oráculo independente e métricas demonstrarão o resultado. Mapear requisitos → testes → artefatos → issues/PRs; usar Spec-Driven, Harness, Loop e Graph Engineering. Fixar versões e procedência das dependências; preparar ambiente isolado.
3. **Record — baseline:** reproduzir comportamento anterior com código/commit e input identificados; registrar comandos, ambiente/ISA/SO, resultados, códigos de saída, hashes, tempos/memória quando relevantes. Se não existir implementação anterior, usar especificação/modelo independente e casos esperados, nunca inventar baseline. TDD: executar teste de regressão RED antes de alterar produção; registrar se a falha não pode ser reproduzida.
4. **Build — implementação mínima:** trabalhar em branch por issue (GitFlow quando aplicável), preservar contratos não alterados, escrever menor mudança para GREEN, refatorar sem modificar comportamento indevido. Usar Conventional Commits e registrar autoria real. Executar testes locais antes de enviar; jamais declarar executado o que não rodou.
5. **Diff/Fuzz — validação:** comparar original/oráculo e candidato em entradas iguais, incluindo limites, inválidas, regressões e casos reproduzíveis/seed. Aplicar unitário, integração, E2E, análise estática, segurança, sanitizadores, fuzz/property-based e benchmarks conforme domínio; registrar PASS, FAIL, BLOCKED ou N/A com justificativa. Não confundir ausência de divergência amostrada com equivalência formal.
6. **Gate — qualidade e segurança:** exigir critérios aceitos, CI do SHA atual, revisão de código (independente quando disponível) e resolução de achados; se falhar, reproduzir → corrigir → retestar; preservar evidências também nas falhas. Não reduzir cobertura, ocultar erros, alterar testes para mascarar defeito, usar bypass, force push ou declarar gate aprovado sem evidência. Proteja branches de integração/estável; não faça merge, tag, release, deploy ou ação física que exija aprovação sem autorização aplicável do proprietário.
7. **Report — rastreabilidade e entrega:** atualizar issue/PR/Projects, logs, métricas, versões, hash, limitações e próximas ações. Distinguir documentado, compilado, testes aprovados, simulado, validado no ambiente-alvo e uso real. Fechar issue somente após todos os critérios correspondentes; SemVer e release com evidência, changelog e artefato validado quando aplicável. Verificar CI pós-merge e observabilidade operacional; usar falhas reais para novas regressões.

### Registro mínimo de evidência
Cada execução registra identificador de requisito/issue, SHA do candidato e baseline/oráculo, versão de ferramenta, SO/ISA/ambiente, entrada ou fixture e seed, comando, timestamp, duração/recursos quando relevantes, código de saída, resultado esperado/observado, status, hash/URL do artefato e limitações. Preservar registros e corpus de replay em caminhos distintos por execução (inclusive quando um passo posterior falha); publicar artefatos da CI proporcionalmente ao risco, mantendo logs de falha e evitando dados sensíveis. Nunca promover um estado só por mudança administrativa. Para hardware ou dinheiro, observar permissões específicas e segurança.

Não presumir publicação ou visibilidade compartilhada: dados privados, segredos e autoria não devem migrar para repositórios públicos. Qualquer alteração em regras de projeto deve ser proposta por PR, revisão e autorização; manter os critérios mais restritivos aplicáveis.
