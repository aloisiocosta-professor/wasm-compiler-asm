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
