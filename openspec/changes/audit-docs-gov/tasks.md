# Tasks — audit-docs-gov

## P0 (instrução quebrada)

- [x] Corrigir `Dockerfile.ci` → `Dockerfile` em CONTRIBUTING e RUNBOOK
  (ERRO::GOVERNANCA::001).
  - **Verificação:** `grep -rn "Dockerfile.ci" docs/` → 0 hits; tabela de
    Commands executável em host com Docker. As 2 menções restantes em `doc/`
    (ADR 0027 e a nota de adaptação do `doc/gitops/README.md`) são registro
    histórico e ficam — `doc/` é upstream e não instrui comando.
  - **Validação:** nenhum arquivo de código/build no diff; GitOps Guard verde.

## P1 (mapa vivo)

- [x] Refresh dos 5 codemaps contra o tree atual (GAP::GOVERNANCA::002,
  parte 1).
  - **Verificação:** headers `base <sha atual>`; cross-check de 1 seção por
    arquivo contra o real (ex.: `architecture.md` lista as mesmas classes que
    `android/app/src/main/java/net/basov/omngo/`).
  - **Validação:** nenhum conteúdo de código mudou; diff só em `docs/CODEMAPS/`.
- [x] Documentar a rotina de refresh no RUNBOOK (GAP::GOVERNANCA::002,
  parte 2).
  - **Verificação:** RUNBOOK tem seção "Codemaps" com o comando npx exato e o
    momento (pós-tag de release).
  - **Validação:** link bidirecional com a issue no `proposal.md` desta
    change atualizado.

## P2 (cinto opcional)

- [x] Meta-teste anti-`Dockerfile.ci` no repocheck — avaliado; NÃO entra
  nesta release (fica para decisão do mantenedor; seria o único item Go,
  com bump de versão).
  - **Verificação:** criar arquivo com a literal → Gate vermelho.
  - **Validação:** `TestCommentShare`/meta-testes existentes verdes; se este
    item entrar, commit com bump nos 3 arquivos (toca Go).
