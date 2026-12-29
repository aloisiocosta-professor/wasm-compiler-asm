# Arquitetura e restrições

O compilador hospeda em uma CPU/OS específicos e transforma a linguagem didática em um módulo WebAssembly binário. A referência conceitual é o artigo de 17/05/2019 sobre Chasm; a gramática exata e o contrato são entregas da issue #2, não resultados estabelecidos.

Pipeline planejado: leitura -> lexer -> parser -> representação sintática ou emissão direta (decisão registrada) -> validação de tipos/símbolos -> emissor binário -> gravação. Cada fase é implementada manualmente na ISA do alvo, com limites e tratamento de erros.

| Alvo | ISA/ABI preliminar | Binário esperado | Interface |
|---|---|---|---|
| Linux x86-64 | System V AMD64 | ELF64 | Syscalls |
| Linux AArch64 | AAPCS64 | ELF64 | Syscalls |
| Linux ARMv7 | AAPCS32 (a confirmar) | ELF32 | Syscalls |
| Linux RV64 | RV64GC/LP64D (a confirmar) | ELF64 | Syscalls |
| Windows x86-64 | Microsoft x64 | PE32+ | Win32 |
| Windows ARM64 | Windows ARM64 | PE32+ | Win32 |
| Android arm64-v8a | NDK AArch64 | ELF64 | NDK/ABI, interfaces autorizadas |
| Android armeabi-v7a | NDK ARMv7 | ELF32 | NDK/ABI, interfaces autorizadas |
| Android x86_64 | NDK AMD64 | ELF64 | NDK/ABI, interfaces autorizadas |

Alvos adicionais de RISC-V no Windows/Android dependem de confirmação de suporte oficial e não integram a matriz comprometida.

Diretórios por alvo devem conter fonte Assembly nativa escrita manualmente, build específico, documentação de ABI e decisões. Especificações, fixtures e resultados podem ser compartilhados; nunca o gerador de código nem binário de outra arquitetura. Nenhuma AST, alocação de registradores ou esquema de memória foi implementado nesta fase.
