# WASM Compiler ASM

Projeto de pesquisa e engenharia: criar compiladores que emitem WebAssembly (`.wasm`) a partir de uma linguagem fonte didática inspirada no Chasm, **escritos diretamente em 100% Assembly nativo**, com implementações independentes por sistema operacional, ISA e ABI. Não se trata de um compilador de Assembly nativo para cada CPU: o código de saída é WebAssembly.

**Estado:** planejamento e infraestrutura. Nenhuma implementação do compilador foi publicada ou validada neste repositório.

## Metas por alvo

| SO | x86-64 | AArch64 | ARMv7 | RV64 |
|---|---|---|---|---|
| Linux | Planejado | Planejado | Planejado | Planejado |
| Windows | Planejado | Planejado | Não planejado | A confirmar |
| Android NDK | Planejado | Planejado | Planejado | A confirmar |

Cada alvo terá código Assembly escrito manualmente, interfaces do SO, ABI, formato executável e testes próprios. São permitidos montador, linker, bibliotecas/APIs do SO autorizadas e ferramentas externas de testes; não são permitidos geradores, tradutores, pseudolinguagens nem implementações do compilador em C/C++/Rust/Python/TypeScript.

## Acompanhamento

- [GitHub Projects #12 — Engenharia e Roadmap](https://github.com/users/aloisiocosta-professor/projects/12)
- [Issues e backlog](https://github.com/aloisiocosta-professor/wasm-compiler-asm/issues)
- [Milestones](https://github.com/aloisiocosta-professor/wasm-compiler-asm/milestones)
- [Pull requests](https://github.com/aloisiocosta-professor/wasm-compiler-asm/pulls)
- [Actions/CI e logs](https://github.com/aloisiocosta-professor/wasm-compiler-asm/actions)
- [Insights do repositório](https://github.com/aloisiocosta-professor/wasm-compiler-asm/pulse)
- [Dashboard e métricas](docs/DASHBOARD.md)

## Governança e documentação

- [AGENTS.md](AGENTS.md): regras obrigatórias de planejamento e implementação.
- [CONTRIBUTING.md](CONTRIBUTING.md): GitFlow, TDD, commits, PRs, CI e release.
- [Arquitetura](docs/ARCHITECTURE.md) e [roadmap](docs/ROADMAP.md).
- [Gestão ágil](docs/PROJECT_MANAGEMENT.md).
- [Testes](tests/README.md) e [benchmarks](benchmarks/README.md).

## Referências

- Colin Eberhardt. [Build your own WebAssembly Compiler](https://blog.scottlogic.com/2019/05/17/webassembly-compiler.html), 2019.
- [Chasm original](https://github.com/ColinEberhardt/chasm), licença MIT. Referência conceitual; implementação independente.
- [Especificação WebAssembly](https://webassembly.github.io/spec/).
- [ABIs Android NDK](https://developer.android.com/ndk/guides/abis).

A licença do código novo será decidida pelo titular antes da primeira release. Repositório público não significa permissão irrestrita para reutilização.
