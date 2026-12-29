# Fluxo de contribuição

## Antes de começar
Abra uma issue, vincule ao projeto e milestone, registre critérios de aceitação e dependências. Aguarde aprovação do planejamento. Use a branch develop como base. Um ciclo recomendado é:

```bash
git switch develop
git pull --ff-only
git switch -c feature/issue-4-linux-x64-bootstrap
# primeiro teste, depois implementação Assembly manual e regressão
git add <arquivos>
git commit -m "feat(linux-x64): implementa bootstrap nativo" -m "Refs #4"
git push -u origin feature/issue-4-linux-x64-bootstrap
```

Abra PR para develop, com `Refs #4` no corpo. A issue só é concluída quando critérios, CI e revisão forem verificados. A referência de PR para branch não padrão não garante fechamento automático. Em release para main, relacione as issues efetivamente concluídas; não use fechamento automático para itens pendentes.

## Gates
- Entrada: issue pronta, dependências satisfeitas, teste esperado, abordagem nativa.
- Revisão: código legível, ABI correta, nenhuma geração/intermediação, limites e erros.
- CI: política do repositório, montagem, teste e validação por alvo implementado, sem falsos positivos. Regressões são obrigatórias. Novos alvos ganham job próprio.
- Aprovação explícita do titular para merge, tag e release. Nunca auto-merge.
- Logs, resultados, métricas e versão são vinculados ao SHA efetivamente testado. A política de assinatura de commits e licença do novo código aguardam definição do titular.

## Release
Consolidar develop, preparar PR para main, validar matriz declarada, changelog, checksums, licenças, instruções de reprodução e limitações. Após aprovação, merge e tag SemVer vX.Y.Z. A publicação de release não é automática.
