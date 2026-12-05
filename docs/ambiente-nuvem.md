# Sessões na nuvem (claude.ai/code): como montar o ambiente

Notas da sessão de 2026-11-25/26, que rodou o plano numa sessão na nuvem e não na máquina do usuário. Nada aqui é segredo: as credenciais ficam só no `local.config` (fora do git).

## O que a sessão precisa
- **Ambiente "apps-mci"** (pessoal) com estes hosts liberados: `api.supabase.com`, `gkhnjhmgeceoaqeynhrj.supabase.co`, `api.vercel.com`, `deno.land`, `esm.sh` (e os registros de pacotes, ligados por padrão). O MySQL do legado e o Postgres do Supabase **não** são alcançáveis: o proxy só passa HTTPS (o túnel `CONNECT` abre, mas o protocolo do banco não passa).
- **Repositórios:** o `apps-mci` vem anexado; o `mci-connect` precisa de `add_repo` com acesso de push (o Claude GitHub App está instalado nele). O `g12app-net` é lido sem anexar.
- **`local.config`** na raiz do `apps-mci`, com as chaves descritas no `CLAUDE.md` (o usuário cola na conversa; nunca vai para o git).

## Produção sem acesso direto ao banco
- **Leitura (e escrita, quando autorizada) no Postgres de produção:** Management API, `POST https://api.supabase.com/v1/projects/<ref>/database/query` com `Authorization: Bearer $SUPABASE_ACCESS_TOKEN` e corpo `{"query": "...", "read_only": true}`. Algumas funções `private.*` dão "permission denied" por esse caminho (ex.: `member_hierarchy_drift()`): consulte as tabelas direto.
- **Deploy:** só pelos workflows do `mci-connect` ("Deploy: banco" e "Deploy: promote"), disparados com o SHA **completo** no `ref` (o checkout não aceita SHA abreviado). O promote exige o build de produção da Vercel do commit (`GET https://api.vercel.com/v6/deployments?projectId=…&target=production`).
- **Smoke com contas temporárias:** criar a conta pela Admin API do Auth (chave secreta), a senha pelo cofre (`private.write_password`), o cadastro por SQL; no fim, apagar as **contas antes dos cadastros** (o cofre guarda quem redefiniu em `password_set_by`, uma FK sem cascata).
- **Legado (MySQL):** os scripts de `data-migration/` rodam **na máquina do usuário**.

## Stacks locais (as duas pistas do `CLAUDE.md`)
1. Docker: `sudo update-ca-certificates`; subir o `dockerd` com o proxy da sessão (`/root/.ccr/README.md` diz a porta; ex.: `sudo env HTTPS_PROXY=http://127.0.0.1:<porta> HTTP_PROXY=… NO_PROXY=localhost,127.0.0.1 nohup dockerd &`).
2. Supabase CLI **2.84.2**: baixar `supabase_linux_amd64.tar.gz` da release `v2.84.2` no GitHub e pôr em `/usr/local/bin`.
3. As imagens vêm do Docker Hub: `SUPABASE_INTERNAL_IMAGE_REGISTRY=docker.io` (o CloudFront do ECR é bloqueado).
   - Se o Docker Hub responder 429 (limite de *pulls* anônimos, visto em 2026-11-26), baixe pelo espelho do Google e marque com o nome que a CLI espera: `docker pull mirror.gcr.io/<imagem>:<tag> && docker tag mirror.gcr.io/<imagem>:<tag> <imagem>:<tag>`. Foi preciso para `library/kong:2.8.1` (marcar como `kong:2.8.1`), `postgrest/postgrest:v14.7`, `supabase/edge-runtime:v1.73.0` e `supabase/pg_prove:3.36`. A lista de imagens da versão da CLI sai de `strings $(which supabase) | grep -oE '^FROM [a-z/._-]+:[a-zA-Z0-9._-]+'`.
4. Sem IPv6: no `config.toml` da stack, `[realtime] enabled = false` e `[storage] enabled = false`, e `supabase start -x realtime,storage-api,imgproxy,mailpit,postgres-meta,studio,logflare,vector,supavisor`.
5. Edge runtime: os contêineres não alcançam o proxy da sessão. Um repassador TCP em `172.17.0.1:3128` → proxy e, no `config.toml` da stack, `[edge_runtime.secrets]` com `HTTPS_PROXY`/`HTTP_PROXY = "http://172.17.0.1:3128"` e `NO_PROXY` com os nomes dos contêineres. Depois de recriar a pasta de funções, `docker restart supabase_edge_runtime_<projeto>`.
6. Pista A: cópia de `mci-connect/supabase` em `.worktrees/lane-a` (portas 57321/57322); pista B: worktree `.worktrees/mci-connect-b` (58321/58322, `config.toml` com `skip-worktree`). Administrador do E2E recriado depois de cada `db reset` por um script que cria a conta (id = id do membro), grava a senha no cofre e insere o cadastro com a função Administrador.
7. Vite: o `vite.config.ts` usa `host: "::"`, que falha sem IPv6. Subir antes do Playwright com `npx vite --host 127.0.0.1 --port <8080|8180> --strictPort` (o Playwright reaproveita o servidor).
8. Playwright: o projeto pede o `chromium_headless_shell-1208`; a máquina tem o `-1243`. Um link simbólico resolve (`/opt/pw-browsers/chromium_headless_shell-1208` → `-1243`).

## Lições da sessão
- **Política de testes (decisão do usuário, 2026-11-28): até o fim da fase 2, nenhuma rodada de testes.** Nada de Vitest, Playwright, pgTAP, concorrência, volume, `test:local`/`test:qa` nem agentes `qa`. Também sem `code-reviewer` nem revisão de UI (decisão do usuário, 2026-11-28). Os desenvolvedores implementam (podem rodar `tsc`/`build`/`lint`, que não são testes) e a sessão principal faz o merge e o deploy. No fim da fase 2 (antes do E2.16), uma rodada única: revisão de código e de UI sobre o diff acumulado desde o E2.12 PR 4, e os testes inteiros (Playwright, pgTAP, Vitest, concorrência, volume e os do `data-migration`), com o QA. Até lá, todo merge e deploy vai sem teste, e o relatório de cada passo diz isso. **Encerrada em 2026-12-04** com a rodada do E2.16: daqui em diante vale de novo o fluxo do `CLAUDE.md` (revisão e testes por PR).
- Trabalho interrompido nessa decisão (2026-11-28): E2.12 PR 4 (`claude/e212-pr4` do mci-connect, commit `aa51460`, sem PR; a suíte inteira e a revisão final não terminaram) e a rodada de correções do E4 PR 5 (`npm run reconcile`), commitada como `wip` (`dab31cb`) no apps-mci, sem teste e incompleta (faltou o runner).
- Agentes acionados em segundo plano pela sessão principal **não** recebem a ferramenta `Agent`: o `architect` implementa e testa sozinho. A sessão principal aciona depois o `code-reviewer`, o `ux-designer` e o `qa` sobre o diff.
- Com duas pistas rodando, o pgTAP `e203_02_policy` pode estourar o teto de 5 s do login; rode-o sozinho antes de concluir que falhou.
- O teste de catálogo do portão (`e203_06_gate`) quebra quando um passo cria função com EXECUTE para `authenticated` que não passa pelo portão: funções puras (listas, relógio) entram na lista fechada, com a justificativa no spec do E2.03.
- PRs empilhados: depois do *squash* do PR de baixo, `git rebase --onto origin/main <head antigo do PR de baixo>` e repontar o PR de cima para a `main`.
- Sessão de 2026-11-26 (tarde): mesmo com `run_in_background: false`, os `architect` rodaram sem a ferramenta `Agent`. O fluxo que funcionou: `architect` implementa e testa sozinho → a sessão principal aciona o `code-reviewer` e, nos PRs de front, o `qa` sobre o diff (pelo `git diff origin/main...origin/<branch>`, sem checkout na pasta da pista).
- Com as duas pistas ao mesmo tempo, o repassador do edge runtime da pista B ficou em `172.17.0.1:3128` e o da pista A em `3129`. O repassador morre com a sessão que o abriu: numa sessão nova, suba de novo.
- Deploy pela sessão (quando o usuário pede): merge pelo MCP do GitHub (`merge_pull_request`, squash, `expectedHeadSha` com os 40 caracteres) e os workflows por `actions_run_trigger` com `ref: main` e o input `ref` com o SHA completo. "Deploy: banco" primeiro com `somente_plano: "true"` e conferir no log ("Would push these migrations"). O promote exige o build da Vercel em READY (uns 4 min depois do merge); se não estiver, ele falha sem mudar nada e é só rodar de novo.
- O contêiner da sessão pode ser reciclado no meio do trabalho: o `dockerd` e os repassadores morrem (os contêineres das stacks ficam parados). Para voltar: subir o `dockerd` como no passo 1, `docker start` nos `supabase_*` (o banco volta com os dados), subir de novo os repassadores (`node fwd-b.js 172.17.0.1 <3128|3129> 127.0.0.1 <porta do HTTPS_PROXY>`; o script é uma linha com `net.createServer` que encadeia os dois sockets) e `docker start supabase_edge_runtime_<projeto>`.
- O `webServer` do Playwright não sobe aqui (o Vite escuta em `::`, EAFNOSUPPORT): suba o Vite à mão antes (passo 7), com as `VITE_*` do `lane-<a|b>.env`.
- Testes que dependem da hora do dia: rodar a suíte de madrugada (horário de Brasília) já pegou um pgTAP com horário fixo (`e205_03_write`, corrigido no #57). O `e211_03_submit` ainda falha só no primeiro minuto de domingo.
- Dois agentes que usam o mesmo banco local ao mesmo tempo (ex.: capturas do `ux-designer` e a suíte do `qa`) bagunçam a massa um do outro: rode o `qa` depois da revisão de UI, ou em pistas diferentes.

## Próxima sessão (handover de 2026-12-05)
- **Em produção** (promote `ff519a0`, banco com a migration do E2.14 PR 4): a fase 2 inteira (16 de 16, aceite do PO em 2026-12-04; decisões do usuário em 2026-12-05 no E2.16 do `docs/migracao.md`) e o E3 PR 1 (mci-connect#60).
- **Fase 3 iniciada (2026-12-05):**
  - E3 PR 2 (front: tarefas 8 a 10 do spec E3, textos da Auditoria e o card "Primeiro acesso" na casca do Dashboard do E2.14), pista B. PO-UX-1 a PO-UX-4 seguem a escolha do spec (sem resposta, vale a RN-14 f).
  - Com o usuário: o login de uma conta comum em produção (fecha o E3.01 a E3.03). Com a liderança: Q-6 (Administradores, E3.04) e Q-2 (comunicação, E3.05).
- **Fase 4 em paralelo:** o E4 PR 5 (`npm run reconcile`) espera os testes da rodada de correções (`test:unit`, `test:local`, `test:qa`), pista A; o PR 6 (`create-member-account`) pode ir depois do cutover.
- **Antes do E5.01:** a dívida de testes do E2.16 (E2E e componentes da exportação, download em aparelho real, pgTAP `e214_01`/`e214_02` e `dashboard-links.spec.ts`) e os itens do `architect` no E2.16 (rótulo da busca da exportação, scripts `*_migrations.sh`, linhas órfãs de `cell_active_periods`).
- **Na máquina do usuário:** `npm run copy`/`npm run report` em `data-migration/` (E4.03/E4.04).
- **Falhas conhecidas na suíte:** UX-19 de `excluidos-membros` (massa), axe de `sign-in` (contraste), intermitentes do `relatorio-celula-excluida` e dos filtros de Membros em rodada longa, `e211_03_submit` no primeiro minuto de domingo.
