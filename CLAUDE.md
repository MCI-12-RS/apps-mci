# CLAUDE.md — apps-mci

Repositório guarda-chuva com as duas versões do sistema de gestão da igreja MCI (visão G12): cadastro de membros, hierarquia de discipulado (ministérios), células (reuniões caseiras semanais), relatórios de célula (controle da expansão da igreja) e, no futuro, consolidação e escolas.

## Objetivo atual (em ordem)

1. **Paridade**: replicar no `mci-connect` todas as features e regras do legado `g12app-net` (ver [Matriz de paridade](#matriz-de-paridade)).
2. **Migração de dados** do banco do legado para o Supabase (ver [Migração de dados](#migração-de-dados-legado--supabase)).
3. **Descomissionar** o legado.
4. Depois disso: features novas (Consolidação, Escolas).

Regras de trabalho:
- O legado é a **referência de comportamento e é somente leitura**. Não evolua o legado; mexa nele só se for necessário para a migração ou para resolver um incidente.
- Ao portar uma regra, replique a **intenção** descrita aqui, não os detalhes de implementação do legado.
- No novo, o front acessa o Supabase direto. **Toda regra que o legado impunha na API precisa ser imposta no banco** (RLS, constraints, triggers ou funções RPC `SECURITY DEFINER`), porque validação só na UI pode ser contornada.
- Toda entidade de negócio usa **exclusão lógica** (`deleted_at`, `deleted_by`). A API não faz exclusão física, e registros excluídos não aparecem em nenhuma tela, contagem ou total. Ver as regras `DEL-` em `docs/migracao.md`.
- Textos de UI em pt-BR. Identificadores de código em inglês; colunas em `snake_case`.

## Estrutura

| Caminho | O quê | Branch |
|---|---|---|
| `mci-connect/` | **Novo** (submódulo), criado originalmente no Lovable. Vite + React 18 + TypeScript + shadcn/ui + Tailwind + TanStack Query + react-hook-form/zod. Backend: Supabase (Postgres, Auth, RLS, Edge Functions em Deno). Deploy na Vercel (rewrite de SPA). | `main` |
| `g12app-net/` | **Legado, em produção** (submódulo). .NET 8, ASP.NET Core API + EF Core. Em produção usa **MySQL 8.4**, num banco gerenciado (DigitalOcean); o provider do EF está configurado para a versão 5.7. Front em CRA (React 18 + react-bootstrap) em `G12App.API/ClientApp`, servido pela própria API via SpaProxy. | `master` |

- **Configs e segredos locais** ficam em `local.config`, na raiz, que é ignorado pelo git (ver `.gitignore`). Leia de lá quando precisar de credenciais (ex.: MySQL, chave secreta do Supabase), mas nunca copie esses valores para arquivos versionados, specs, logs ou respostas.
  - A única exceção é a chave pública (`SUPABASE_PUBLISHABLE_KEY`, `sb_publishable_…`): ela é pública por natureza e fica no `.env` do `mci-connect`.
  - Ao rodar a Supabase CLI, **não exporte** as variáveis do `local.config` para o ambiente. A CLI lê qualquer `SUPABASE_*` como configuração dela, e o `SUPABASE_DB`, por exemplo, quebra a seção `[db]`. Monte a URL do banco num subshell e passe por `--db-url`.
- Submódulos: faça o commit dentro do submódulo (no repositório dele) e depois atualize o ponteiro na raiz (`git add mci-connect && git commit`). Para clonar: `git clone --recurse-submodules`, ou `git submodule update --init` depois de um clone normal.
- **O Lovable foi abandonado em 2026-11-14.** O desenvolvimento do `mci-connect` segue com o Claude Code. A antiga branch `ai`, onde o Lovable trabalhava, foi incorporada à `main` (PR #4) e não é mais usada.
- **Banco do novo:** projeto Supabase **`gkhnjhmgeceoaqeynhrj`**, criado para receber o sistema e a migração. As credenciais estão no `local.config`.
  - O `clfgjnwtzasdsrgcxmmd` é o banco do Lovable, que está sendo abandonado. Não use, e não é preciso nada dele.
  - **Vercel:** as variáveis `VITE_SUPABASE_*`, `SUPABASE_*`, `NEXT_PUBLIC_SUPABASE_*` e `POSTGRES_*` da Vercel são gerenciadas pela integração Supabase ↔ Vercel e apontam para o `gkhn…`. Não edite à mão. Elas valem só para produção; os previews usam o `.env`. As credenciais da API da Vercel estão no `local.config` (`VERCEL_PROJECT_ID`, `VERCEL_API_KEY`).
  - **Deploy de produção** (Actions do `mci-connect`; nada vai ao ar sozinho):
    1. **"Deploy: banco (Supabase)"** mostra o plano no resumo da execução e aplica as migrations (`supabase db push`). Depois publica as Edge Functions da lista `EDGE_FUNCTIONS` do workflow e apaga do projeto as da lista `EDGE_FUNCTIONS_REMOVED` (hoje a `get-user-email`; função já ausente não é erro). A opção "somente plano" só faz o *dry run*.
       - Antes de tudo, inclusive no "somente plano", ele confere pela Management API que o provedor de e-mail do Auth está desligado (`external_email_enabled = false`, RN-14 do E1.04) e **falha** se não estiver. Num rollback que religue o provedor, o deploy de banco fica barrado até ele ser desligado de novo.
       - A configuração do Auth de produção é feita só pela Management API (`PATCH /v1/projects/{ref}/config/auth`), nunca por `supabase config push`: o `config.toml` vale só para a stack local (DT-13 do E1.04).
    2. **"Deploy: promote (Vercel)"** recusa se o banco tiver migrations pendentes. Se estiver em dia, promove para `connect.mci12rs.com.br` o deploy de produção da Vercel do commit escolhido.
    - O *auto-assign* de domínios está **desligado** na Vercel: o merge na `main` gera o build, mas o domínio só muda pelo promote.
    - Uma Edge Function nova só vai para produção se for adicionada à lista do workflow. Tirar uma função da lista não a apaga: ela precisa ir para `EDGE_FUNCTIONS_REMOVED`. A `change-member-password` saiu no E2.03 e está em `EDGE_FUNCTIONS_REMOVED`.
    - O plano gratuito do GitHub não permite aprovação manual (revisor obrigatório) nos environments; por isso são dois workflows.
    - O plano Hobby da Vercel não faz deploy de repositório privado de organização. Se o `mci-connect` virar privado, os deploys param.
  - **Visibilidade:** o `mci-connect` é **público**, e o `apps-mci` e o `g12app-net` são privados. Nos PRs e commits do `mci-connect`, descreva o que foi corrigido sem detalhar falhas ainda abertas; esses detalhes ficam aqui, no `apps-mci`.
- **Git:** nunca faça commit direto na `main` (raiz e `mci-connect`) nem na `master` (legado), e não reescreva o histórico delas. Cada passo vai numa branch própria, com PR. O merge é sempre do usuário.

## Comandos

### Novo (`mci-connect/`)
```bash
npm install
npm run dev        # Vite em http://localhost:8080
npm run build
npm run lint
npm test           # Vitest (src/**/*.test.ts)
npm run test:e2e   # Playwright (e2e/)
```
- **Acesso ao banco:** as credenciais ficam no `local.config` (`SUPABASE_PROJECT_REF`, `SUPABASE_HOST`, `SUPABASE_PORT`, `SUPABASE_DB`, `SUPABASE_USER`, `SUPABASE_PASS`). Use o **Session pooler** (`aws-…pooler.supabase.com`, usuário `postgres.<ref>`): a conexão direta `db.<ref>.supabase.co` só tem IPv6 e não funciona nesta máquina. Antes de qualquer comando, confira que o `SUPABASE_PROJECT_REF` é o `gkhnjhmgeceoaqeynhrj`.
- O project ref do Supabase fica em `supabase/config.toml`. O front lê do `.env`: `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` e `VITE_SUPABASE_PROJECT_ID`.
- Depois de mudar o schema, regenere os tipos com a CLI do Homebrew (2.84.2), não com `npx supabase` (3.3.0, outro formato): `supabase gen types typescript --project-id <ref> > src/integrations/supabase/types.ts`, ou `--db-url <banco local> --schema public` antes de a migration ir para produção. Mantenha o bloco `__InternalSupabase`.
- As Edge Functions ficam em `supabase/functions/*` (Deno).

#### Pistas locais (dois PRs em paralelo)
Duas pastas e duas stacks locais independentes, para que um passo de banco rode ao lado de um passo de front sem que um apague o banco do outro.

| Pista | Pasta | Stack (`project_id`) | API / DB | Vite | Ambiente do E2E |
|---|---|---|---|---|---|
| A | `mci-connect/` (o submódulo) | `mci-e104-be` | 57321 / 57322 | 8080 | `.worktrees/env/lane-a.env` |
| B | `.worktrees/mci-connect-b/` (worktree do submódulo) | `mci-b` | 58321 / 58322 | 8180 | `.worktrees/env/lane-b.env` |

- `.worktrees/` fica fora do git (`.git/info/exclude` da raiz). Os arquivos `.env` das pistas têm só chaves locais.
- Na pista B, o `supabase/config.toml` tem `project_id` e portas próprios e está marcado com `git update-index --skip-worktree`, para nunca ir para um commit. Se uma branch mudar esse arquivo, tire a marca, resolva e marque de novo.
- A stack da pista A roda a partir de uma cópia do `supabase/` com `project_id = "mci-e104-be"`. A da pista B roda dentro do próprio worktree: `supabase start -x realtime,storage-api,imgproxy,mailpit,postgres-meta,studio,logflare,vector,supavisor`.
- Para rodar o E2E: `source .worktrees/env/lane-<a|b>.env` e depois `npx playwright test … --workers=1`. A `E2E_PORT` escolhe a porta do Vite (mci-connect#38). Depois de um `db reset`, recrie o administrador do E2E com `.worktrees/env/seed-admin.sh .worktrees/env/lane-<a|b>.env` (a conta usa o `E2E_ADMIN_EMAIL`, que as specs procuram em `auth.users`).
- Na pista B, crie a branch a partir da `origin/main` (`git switch -c <branch> origin/main`). Não faça checkout da `main`, que pode estar em uso na pista A.
- **Conflitos entre pistas:** as duas só se encontram na `main`.
  - Migrations: a que for mergeada depois precisa ter o timestamp maior. Se não tiver, renomeie antes do merge; isso só vale para migration que ainda não foi aplicada em produção.
  - `types.ts`: rebase na `main` e regere os tipos antes do merge.
  - Nunca rode dois passos que mexem nas mesmas views, funções ou telas ao mesmo tempo. Por exemplo, os passos que recriam a `cells_view` não rodam em paralelo.

### Legado (`g12app-net/`)
```bash
dotnet build G12App.sln
dotnet test                       # testes de Domain, Application, Infrastructure e API
dotnet run --project G12App.API   # API em https://localhost:7231 ou http://localhost:5208; sobe o CRA via SpaProxy em https://localhost:44436
docker compose up mysql           # MySQL 5.7 local (perfis opcionais: mssql, postgres)
```
O comando das migrations EF está em `migration-command.txt`. A configuração sensível fica em `appsettings*.json` (`ConnectionStrings:*`, `JWTSettings:SecretKey`, `AdminUser`). Não copie esses valores para lugar nenhum.

## Time de agentes (`.claude/agents/`)

O Claude Code encontra os agentes subindo a partir do diretório atual, então abrir dentro de um submódulo também funciona. Mesmo assim, prefira abrir na **raiz** (`apps-mci/`), porque os agentes trabalham nos dois projetos.

| Agente | Papel |
|---|---|
| `product-owner` | Negócio e Visão G12: requisitos, regras (RN) com critérios de aceite, paridade com o legado, terminologia |
| `ux-designer` | Experiência mobile-first: fluxos, wireframes responsivos, estados, textos e acessibilidade (seção Experiência (UX) do spec, critérios `UX-`) e revisão da UI implementada |
| `architect` | Revisa as RNs, desenha a solução, quebra em tarefas e faz a revisão final (padrões, escala, segurança, race conditions) |
| `backend-developer` | Migrations, RLS, RPC, triggers, Edge Functions e scripts de migração de dados MySQL → Supabase |
| `frontend-developer` | Telas, formulários, listagens e integração do `mci-connect` com o Supabase |
| `code-reviewer` | Revisão rápida do diff, devolvendo os achados ao desenvolvedor responsável |
| `qa` | Testes unitários (Vitest), de banco (pgTAP) e de comportamento (Playwright) amarrados às RNs |

**Quem aciona quem.** Um subagente pode acionar outros, até 3 níveis abaixo da sessão principal. Esse é o padrão do Claude Code, controlado pela variável `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`. Não a defina como `1`, senão o fluxo abaixo para de funcionar.

| Agente | Pode acionar |
|---|---|
| Sessão principal | `product-owner`, `ux-designer` e `architect` (e qualquer agente, para tarefas avulsas) |
| `architect` | `backend-developer`, `frontend-developer`, `qa` e `ux-designer` (revisão da UI) |
| `backend-developer`, `frontend-developer` | só o `code-reviewer` |
| `product-owner`, `ux-designer`, `code-reviewer`, `qa` | ninguém; devolvem o resultado para quem chamou |

Para `product-owner`, `ux-designer`, `code-reviewer` e `qa`, a restrição está na configuração: eles não têm a ferramenta `Agent`. Para os desenvolvedores, ela está nas instruções.

**Fluxo de uma feature.**

1. Sessão principal → `product-owner`: cria ou atualiza `docs/specs/<slug>.md` (modelo em `docs/specs/_template.md`), seção Negócio. As perguntas em aberto vão para o usuário; RN "a confirmar" não segue adiante.
2. Sessão principal → `ux-designer`, quando a feature tem tela nova ou muda uma tela: escreve a seção Experiência (UX) do spec (fluxos, wireframes do celular ao desktop, estados, textos e critérios `UX-`). Dúvidas de negócio voltam para a sessão principal, que leva ao PO ou ao usuário.
3. Sessão principal → `architect`: revisa as RNs. Se houver dúvida de negócio, devolve para a sessão principal, que leva ao PO ou ao usuário. Se não houver, escreve "Solução técnica" e "Tarefas".
4. Sessão principal → `architect`, **uma execução por PR**: coordena a implementação daquele PR. O prompt diz em qual [pista local](#pistas-locais-dois-prs-em-paralelo) trabalhar.
   - **PRs de front seguidos do mesmo passo vão juntos num PR só.** Isso vale quando não há PR de banco entre eles e a Implantação não manda publicar um antes do outro. PRs de banco e PRs com momento próprio de publicação continuam separados.
   1. Aciona o `backend-developer` (primeiro, se houver schema ou RPC) e o `frontend-developer`. Tarefas independentes rodam em paralelo.
   2. Cada desenvolvedor, ao terminar, aciona o `code-reviewer`, corrige os próprios achados e repete até o veredito APROVADO (no máximo 3 rodadas). Da 2ª rodada em diante, o reviewer confere só as correções. Achados de outro papel voltam no relatório do desenvolvedor.
   3. Aciona o `qa`. **Quanto testar:**
      - **suíte inteira do Playwright, pgTAP inteiro, concorrência e volume:** só nos PRs com migration e no último PR do passo;
      - **nos outros PRs:** Vitest, tsc, build, lint e, do Playwright, só as specs afetadas pelo diff, mais o smoke de login (`e2e/login.spec.ts`).

      O `ux-designer` revisa a UI **uma vez por passo**, em paralelo com o QA, só no PR que traz tela nova ou padrão novo de UI. Não há revisão de UI nos outros PRs. Bugs e achados voltam ao desenvolvedor responsável, para uma nova rodada.
   4. Devolve um relatório consolidado. A revisão final completa é **uma por passo**, no último PR, sobre o diff acumulado. Num PR intermediário com migration, o `architect` confere só as migrations.
5. Sessão principal → `product-owner`: dá o aceite e atualiza três coisas:
   - a matriz de paridade deste arquivo;
   - o status das regras na seção 3 de `docs/migracao.md`;
   - o passo correspondente (`E2.xx`) na seção Progresso do mesmo documento.

Para uma mudança pequena (bug pontual, texto, estilo): sessão principal → desenvolvedor (que aciona o `code-reviewer`) → `qa`.

Cada agente começa sem o histórico da conversa e só sabe o que quem o chamou passou no prompt. Por isso:
- passe sempre o caminho do spec, os números das tarefas e **as seções e os IDs (RN, UX, DT) que o agente deve ler**;
- os specs em `docs/specs/` funcionam como a memória compartilhada entre os agentes;
- a sessão principal só vê o relatório final de cada agente que ela acionou, então esse relatório precisa trazer arquivos alterados, achados pendentes e resultados de testes.

**Economia de tokens** (medida em 2026-11-24: de 55% a 60% do que o `architect`, o `product-owner` e o `ux-designer` leem é spec).
- Este arquivo já vai no contexto de todo agente. Nenhum prompt ou instrução pede para relê-lo.
- **Specs são lidos por seção, nunca inteiros.** Cada um tem de 50 a 100 mil tokens: o agente lista os títulos (`grep -n '^#'`), lê só as seções da tarefa e acha regras e decisões pelo ID. As instruções de cada agente detalham isso.
- **Teto de 60 KB por spec novo**: Negócio até 20 KB, UX até 15 KB, Solução técnica e Tarefas até 20 KB, Testes até 5 KB (ver `docs/specs/_template.md`). Padrões e decisões de outros specs são citados pelo ID, não copiados. Os specs já escritos ficam como estão.
- Comandos de teste, lint e build rodam com a saída filtrada (`| tail`). O trecho do erro só é aberto se algo falhar.
- **Modelo e esforço por agente** (campos `model` e `effort` no frontmatter):

  | Agente | Modelo | Esforço |
  |---|---|---|
  | `architect`, `backend-developer`, `product-owner` | o da sessão (`inherit`) | `high` |
  | `frontend-developer` | o da sessão (`inherit`) | `medium` |
  | `qa`, `ux-designer` | `sonnet` (em teste desde 2026-11-24) | `medium` |
  | `code-reviewer` | `sonnet` | o da sessão |

  Se a qualidade do `qa` ou do `ux-designer` cair no Sonnet (testes que não pegam bug, revisão rasa), volte o `model` deles para `inherit`.

## Glossário do domínio

- **Membro / Pessoa**: qualquer pessoa cadastrada. Tem no máximo um **líder** (`LeadershipId` / `leader_id`) e um **cônjuge**.
- **Discípulo**: membro liderado por alguém. As relações líder → discípulo formam a **árvore G12**.
- **Pastores**: topo da árvore (sem líder). **G12**: os discípulos diretos dos pastores. O **ministério** de alguém é a subárvore do seu G12.
- **Nível ministerial**: profundidade na árvore.
  - Legado: `MinistryLevel = 12^profundidade` (1 = Pastores, 12 = G12, depois 144, 1728, 20736). `9999999` significa "sem liderança".
  - Novo: `g12_level = profundidade` (0 = pastor, 1 = G12, 2 = 144…).
  - Conversão: `MinistryLevel = 12^g12_level`.
- **Casal**: o sistema exibe casais como uma unidade (árvore de Ministérios, contagens do dashboard). Na prática o discipulado é por gênero, então marido e esposa costumam estar em subárvores diferentes. Por isso o legado inclui o cônjuge no escopo de visibilidade.
- **Célula**: reunião caseira semanal, com dia e horário fixos.
  - Papéis: **Líder**, **Timóteo** (auxiliar / líder em formação) e **Anfitrião** (dono da casa).
  - Tipos: **Evangelística**, **Discipuladora** (no novo, "Discipulado") e **Macrocélula**.
- **Relatório de célula**: registro semanal de cada célula, com tema, data e hora, participantes (membros), visitantes (nomes livres), oferta e observações, ou então "não houve célula" com justificativa. É a base do controle de expansão.
- **Vínculo celular**: se o membro é líder, timóteo ou anfitrião de alguma célula, ou se participou de um relatório recente.
- **Consolidação**: feature futura (ver [Features futuras](#features-futuras-não-existem-em-nenhum-dos-dois)). ⚠️ No código do legado, "consolidation" (`MemberDataConsolidationRequested`, `ChildrenMembersComputed`, `/api/operation/member-consolidation`) quer dizer **recalcular campos computados** e não tem relação com o ministério de consolidação.
- **Escola**: um curso da Escada do Sucesso (ex.: Universidade da Vida, Capacitação Destino), com uma lista de aulas e, opcionalmente, outras escolas como pré-requisito. Feature futura, ver [`docs/specs/escolas.md`](docs/specs/escolas.md).
- **Turma**: uma edição de uma escola, com período, professores, material e alunos (membros, ou potenciais membros vindos de uma inscrição em Eventos). A situação de cada aluno é Em andamento, Aprovado ou Reprovado.
- **Aula**: cada encontro de uma turma. A turma copia a lista de aulas da escola quando é criada, e cada aula pode ter uma data.
- **Chamada**: a presença dos alunos numa aula: Presente, Ausente (com ou sem justificativa) ou Reposição, que conta como presença. É informativa, porque a aprovação é manual.
- **Certificação**: o registro de que o membro concluiu uma escola, exibido como "Escolas concluídas" no cadastro. Há no máximo uma por membro e escola. Ela nasce da aprovação numa turma ou é concedida manualmente (carga histórica).

## Legado (`g12app-net`): funcionalidades e regras

Camadas:
- `G12App.Domain`: modelos, DTOs, validadores FluentValidation, filtros e escopo em `Extensions/QueryingExtensions.cs`.
- `G12App.Application`: serviços e handlers de eventos.
- `G12App.Infrastructure.Data`: EF Core e repositórios.
- `G12App.Infrastructure.Events`: fila em memória (`Channel`) + `EventWorker`.
- `G12App.API`: controllers + `ClientApp`.

### Autenticação e papéis
- Login por **e-mail ou celular** e senha (`AuthService.cs`). A senha é **MD5 sem salt, calculado no browser**, e é comparada com `Member.Password`.
- O JWT é HS256, vale 1 dia e leva as claims `MemberId`, `LeadershipId`, `SpouseId`, `G12LeadershipId`, `G12LeadershipSpouseId`, `MinistryLevel` e `Role`.
- Existe um superusuário fixo, configurado em `AdminUser` (Id `-1`, papel `AppSuperAdmin`).
- Papéis (`Member.Role`):
  - `AppUser` (padrão): vê os dados do seu escopo, edita só o próprio cadastro (sem mexer em liderança, batismo ou "inativo") e registra relatórios. Menu: Pessoas, Células e Registrar relatório.
  - `AppAdmin`: tudo do `AppUser`, mais criar e excluir membros; criar, editar e excluir células; editar e excluir relatórios.
  - `AppSuperAdmin`: tudo, **sem filtro de escopo**. É o único que altera `Role` e o único que pode salvar um membro sem liderança definida.
  - A senha só pode ser trocada pelo próprio membro ou por Admin/SuperAdmin. A UI não deixa ninguém alterar o próprio papel.
- **Escopo de visibilidade** (o "ministry filter"): vale para toda consulta de membros, células e relatórios, exceto para o SuperAdmin.
  - Membros: o usuário vê as subárvores de **si mesmo, do cônjuge, do seu G12 e do cônjuge do seu G12**, além dessas próprias pessoas.
  - Células e relatórios: entram no escopo se o líder, o timóteo ou o anfitrião estiver no escopo.
  - A implementação usa `LeadershipIdTree LIKE '%|id|%'`.

### Membros
- Campos: nome, nascimento, celular/WhatsApp, telefone, e-mail, CPF, gênero (M/F), endereço (tabela `Address`), líder, cônjuge, observações, batizado + data do batismo, "não tem liderança" (`HasNoLeadership`), inativo (`Idle`), senha e papel.
- Validações (na API, em `MemberDtoValidator`, e na UI, em `pages/Members/details.js`):
  - Nome obrigatório. A UI exige nome **e** sobrenome; a API exige no mínimo 2 caracteres.
  - **E-mail ou celular é obrigatório**, porque é o login. Os dois são **únicos** entre os membros (e-mail sem diferenciar maiúsculas).
  - CPF é opcional, mas se for informado precisa ser válido (dígitos verificadores).
  - Senha obrigatória na criação, com confirmação.
  - Líder obrigatório, a não ser que "não tem liderança" esteja marcado. O SuperAdmin pode deixar os dois em branco.
  - Data de nascimento maior que hoje − 100 anos.
  - Ciclos são proibidos: "Membro não pode ser discípulo de um discípulo." A cadeia é verificada até cerca de 6 níveis.
- O vínculo de cônjuge é **simétrico**: ao definir, trocar ou remover, o outro lado é atualizado (`MemberService.UpdateSpouse`).
- A exclusão é **soft delete** (`IsDeleted`), e o mesmo vale para células e relatórios.
- Auditoria: `CreatedBy`, `CreationDate`, `LastModifiedBy` e `LastModifiedDate` (nome do usuário e horário de Brasília).
- Filtros da listagem: nome, liderança (busca na árvore de nomes), bairro, cidade, situação (ativo/inativo), possui liderança, batizado, nível ministerial, vínculo celular e data de cadastro (de/até).
- **Vínculo celular** (`CellLink`):
  - `Leader`, `Timothy`, `Host`: tem célula nesse papel.
  - `Attendee`: participou de algum relatório nos últimos 30 dias.
  - `None`: nenhum dos anteriores e `TotalCells` igual a 0.

### Campos computados da hierarquia (`MemberService.UpdateComputedValues`)
São recalculados quando o membro é salvo e propagados por eventos (`MemberChangedHandler`, `CellChangedHandler`), então a consistência é eventual.
- `LeadershipTree`: nomes da cadeia ("Pastor / G12 / … / líder direto").
- `LeadershipIdTree`: ids da cadeia (`|1|5|9|`).
- `ComputedLeadershipName`: o líder direto.
- `ComputedG12Leader`, `ComputedG12LeaderId`, `ComputedG12LeaderSpouseId`: o 2º nível da cadeia.
- `MinistryLevel`: 12^n.
- `TotalDisciples`: total de descendentes, em todos os níveis.
- `TotalCells`: células lideradas por qualquer pessoa da subárvore, incluindo a própria pessoa.
- Os totais são atualizados para até 5 ancestrais. Mudar o nome ou o líder de alguém recalcula a subárvore inteira.

### Células
- Campos: líder, timóteo e anfitrião (os três obrigatórios), dia da semana, horário (`HH:mm`), endereço (`Place`), tipo e `ReportMandatory` (existe no modelo, mas não é usado).
- O CRUD é só para Admin/SuperAdmin.
- Filtros: líder, G12, logradouro, bairro, cidade, tipo, dia da semana, situação do relatório e data de cadastro.
- **Situação do relatório** (`CellReportStatus`, em `QueryingExtensions.cs`). A semana vai de domingo a sábado, no horário de Brasília:
  - `Current`: já tem relatório nesta semana, ou a reunião ainda não aconteceu.
  - `NotDoneYet`: não tem relatório e a reunião desta semana ainda não aconteceu.
  - `OverDueThisWeek`: não tem relatório e o horário da reunião (mais ~1h de tolerância) já passou. É o card "Células com relatórios pendentes".
  - `OverDue1Week` a `OverDue4Week`: o último relatório é de 1, 2, 3 ou 4+ semanas atrás.
  - `Cancelled*` existe no enum, mas não foi implementado.

### Relatórios de célula (`ReportApp.LogReport`, `ReportService.Add`)
- Qualquer usuário autenticado registra relatório de uma célula **visível no seu escopo**. Editar e excluir é só para Admin/SuperAdmin.
- Regras de lançamento:
  1. A data **não pode ser futura**.
  2. A data precisa estar **na semana atual** (domingo 00:00 a sábado 23:59:59, horário de Brasília).
  3. **Um relatório por célula por semana**. Mensagem: "O relatório para esta semana já foi enviado (#id)".
  4. O dia da semana da data não pode ser anterior ao dia da célula. No mesmo dia, o horário não pode ser anterior ao horário da célula.
  5. Com "Não houve célula" (`WeekCellSkipped`): tema e data deixam de ser obrigatórios, a **justificativa (observações) passa a ser obrigatória** (na UI) e a data gravada é o dia e horário previstos da célula na semana.
  6. Sem "Não houve célula": data, horário e tema são obrigatórios.
- Participantes:
  - São os membros selecionados, **mais líder, timóteo e anfitrião, incluídos automaticamente**, sem duplicatas.
  - `NumMembers` é o total de participantes; `NumVisitors` é o número de visitantes com nome preenchido.
  - Os visitantes são gravados numa única string, separados por barra vertical.
- O relatório guarda um **snapshot** de `LeadershipId`, `HostId`, `TimothyId` e `CellType` no momento do lançamento. O histórico não muda quando a célula muda.
- A oferta é em BRL (`decimal`).
- Listagem: filtros por líder, G12 e período; atalhos no menu para a semana atual, a passada e a retrasada. A tela da célula mostra os 3 últimos relatórios.
- **Exportação para Excel** (`/api/export/cell-reports`, `ColumnFormatter.cs`): uma linha por célula no período, ordenada por G12.
  - Colunas: Célula #, G12, Líder, Endereço, Bairro, Situação, Data/Hora, Oferta, Nº de participantes, Nº de visitantes e Observações.
  - Valores de Situação: "Relatório não entregue.", "Não houve célula." ou "Célula realizada.".

### Dashboard (`DashboardService.cs`, `pages/Home`)
Todos os números respeitam o escopo do usuário, e cada card abre a listagem já filtrada.
- **Esta semana**: relatórios enviados, células com relatório pendente (`OverDueThisWeek`), visitantes (soma de `NumVisitors`), novos membros e novas células.
- **Geral**: membros ativos, células evangelísticas, células discipuladoras, inativos, não batizados, sem liderança e sem vínculo celular.
- Gráfico da semana: células realizadas × canceladas × sem relatório.

### Ministérios (`MinistryService`, `pages/Ministries`)
- Árvore de **casais** (marido e esposa ordenados por gênero), carregada sob demanda, com o total de discípulos e de células em cada nó.
- A raiz é o menor nível visível no escopo do usuário.
- A rota `/ministries` existe, mas o link está comentado no menu.

### Outros
- `/last-changes`: lista os commits do GitHub como um changelog público.
- Fuso fixo UTC−3 (`SystemConstants.BrazilTime`) e cultura pt-BR.
- `OperationController`: recalcula os campos computados de todos os membros e permite inspecionar a fila de eventos.

## Novo (`mci-connect`): estado atual

### Schema efetivo (Supabase, schema `public`)
- `members` (chave UUID):
  - Dados pessoais: `name`, `email`, `cpf`, `gender` ('M'/'F', `NOT NULL` desde o E2.04), `birth_date`, `mobile_whatsapp`, `phone`, `instagram`, `avatar_url`, `notes`.
  - Endereço inline: `street`, `number`, `complement`, `neighborhood`, `city`, `state`, `zip_code`.
  - Ministério: `is_pastor`, `has_leadership` (sem default desde o E2.04: omitida no cadastro, o banco resolve), `leader_id`, `spouse_id`, `is_baptized`, `baptism_date`, `is_active`.
  - Acesso: `auth_user_id` (→ `auth.users`), `role_id`.
  - Nível e totais **não** ficam em `members` desde o E2.06 (saíram `g12_level`, `total_disciples`, `total_cells`, `male_cells` e `female_cells`): ver `private.member_hierarchy`, abaixo.
  - **Regras do cadastro (E2.04):** `CHECK`s `members_email_check`, `members_email_not_placeholder_check`, `members_cpf_check`, `members_leadership_check` (as três situações: pastor sem líder, com líder, sem liderança), `members_leader_not_self_check`, `members_spouse_not_self_check`, `members_baptism_check`; índices únicos parciais entre os não excluídos `members_email_key` (`normalize_email`), `members_mobile_key` (`mobile_match_key`, o 9º dígito conta como igual) e `members_cpf_key` (`normalize_digits`). Os `CHECK`s e os índices valem também em `replica` e para os excluídos. `members.email` guarda só e-mail real (nunca o fictício); vazio ou só espaços vira nulo em todo texto opcional (DT-24).
- `cells`:
  - `leader_id`, `timothy_id`, `host_id`, `meeting_day` e `meeting_time` obrigatórios (`NOT NULL`, E2.08).
  - `type` só com os valores de `cell_types()` ('Evangelística', 'Discipulado', 'Macrocélula'), padrão `cell_default_type()`; `meeting_day` só com `cell_weekdays()` ('Domingo', 'Segunda', …, 'Sábado'), sem padrão; `meeting_time` sem segundos e abaixo de 24:00, sem padrão (`CHECK`s `cells_type_check`, `cells_meeting_day_check`, `cells_meeting_time_check`, que valem também em `replica` e nas excluídas).
  - endereço inline e `is_active`.
  - Enum `cell_filter_person` (`leader`, `g12`): a pessoa dos seletores de filtro de Células (E2.10).
  - **Número da célula (E2.13):** `code` (`GENERATED ALWAYS AS (coalesce(legacy_id, issued_code)) STORED`, `UNIQUE`), o "Célula #" da planilha; `issued_code` (≥ 10001, `UNIQUE`) vem de `private.cell_code_seq`, gravado só pelo trigger `zx_keep_cell_code` (*definer*: no INSERT a sequência, ignorando o enviado; no UPDATE, o antigo). Fora das views e em `not_data` da Auditoria; o front não as lê.
- `cell_reports`: `cell_id`, `date`, `time`, `was_held`, `reason_not_held`, `theme`, `observations`, `visitors` (lista de nomes) e `offering` (sem padrão desde o E2.11, com `cell_reports_offering_check`: 0 a 999.999,99). `authenticated` e `service_role` não têm INSERT, UPDATE nem TRUNCATE nela nem em `cell_report_participants` (E2.11 PR 2), e as políticas de escrita saíram: a gravação é só pelas RPCs de relatório.
  - **Colunas da lista (E2.12 PR 1):** a `cell_reports_view` ganhou no fim `cell_city`, `cell_state`, `cell_zip_code` (a célula atual) e `cell_visible` (quem consulta vê a célula: só "Ver célula" usa).
  - **Retrato (E2.11 PR 1):** `snapshot_leader_id`, `snapshot_timothy_id`, `snapshot_host_id` e `snapshot_cell_type`, `NOT NULL`, preenchidos pelo trigger `ad_cell_report_snapshot` (*definer*, `ENABLE ALWAYS`: em `replica` só completa pela célula as colunas nulas no INSERT). A célula do relatório não pode ser trocada (`report_cell_immutable`). A visibilidade do relatório (views, view de excluídos e políticas de SELECT) segue as pessoas do retrato, por `viewer_sees_report_people`; a `cell_in_viewer_ministry` saiu. Divergências do desenho na Solução técnica do spec E2.11.
- `cell_report_participants`: `report_id`, `member_id`. Os registrados no retrato não saem dos participantes do relatório realizado (`ac_keep_snapshot_participants`, *definer*, E2.11).
- `roles` (`is_system`, no máximo uma, por `roles_single_system_idx`; `is_default`, **exatamente uma** padrão, conferida no *commit* pelo constraint trigger `zz_roles_exactly_one_default`) e `role_permissions`, com permissões do enum `permission_action` (25 valores):
  - Originais: `view_dashboard`, `view_members`, `create_member`, `edit_member`, `delete_member`, `create_cell`, `edit_cell`, `delete_cell`, `manage_roles`, `view_roles`, `view_all_church`, `view_own_ministry`, `edit_own_data`.
  - Vindas do merge da `ai`: `view_own_reports`, `view_all_reports`, `submit_own_cell_report`, `submit_any_visible_report`, `assign_role`, `view_sensitive_data`, `change_member_password`, `view_own_ministry_dashboard`, `edit_cell_report`, `delete_cell_report`, `view_audit_log`.
  - Do E2.13: `export_cell_reports` ("Exportar Relatórios de Células"; a Líder tem, a Membro não).
  - **Aposentadas (E2.02, RN-22):** `view_members` e `view_own_ministry_dashboard` ficam no enum, mas não liberam nada, não aparecem na tela e são recusadas pela `save_role` (`permission_retired`). A lista das que valem é `active_permissions()`.
  - Funções semeadas (E2.02, RN-16): **Administrador** (`is_system`: todas as permissões ativas, inclusive as criadas depois, por `role_effective_permissions`; não pode ser editada, excluída nem ser a padrão), **Líder** (o ministério: `view_own_ministry`, criar, editar e excluir membros e células, editar e excluir relatórios, `change_member_password` (E2.03) e `export_cell_reports` (E2.13), 14 permissões; sem `view_roles`, `assign_role` e `view_sensitive_data`) e **Membro** (padrão: `view_own_ministry`, `edit_own_data`, `submit_own_cell_report`). A tabela completa está na RN-16 do spec E2.02.
- `events` (auditoria): `occurred_at`, `actor_user_id`, `actor_label`, `action`, `entity`, `entity_id`, `entity_label`, `description`, `changed_fields`, `metadata`, `success`, `error_reason`. Tem só política de SELECT (`view_audit_log`). `event_action` tem `export` desde o E2.13 (sem `entity_id`, fora do "Ver histórico").
- Confirmar no banco real (E1.01): `cells.name` foi removida? Qual definição de `cell_reports` / `cell_report_participants` valeu?
- **Exclusão lógica (E2.01):**
  - `deleted_at` e `deleted_by` (→ `members`) em `members`, `cells` e `cell_reports`. As FKs entre essas tabelas e os participantes são `NO ACTION`: nada é apagado em cascata nem zerado. `role_id` e `auth_user_id` continuam `SET NULL`.
  - Índices parciais `WHERE deleted_at IS NULL` nas listas e o índice único `cell_reports_cell_week_key` (`cell_id`, `week_start(date)`) entre os não excluídos.
  - Views de excluídos (`members_deleted_view`, `cells_deleted_view`, `cell_reports_deleted_view`), só para `manage_roles`; `cell_reports_view.cell_deleted` e `cell_report_participants_view.member_deleted`.
  - Schema `private` (fora da API, sem privilégios) com `member_access_suspensions`: o hash da senha de quem foi excluído, para a restauração.
  - `normalize_email` e `normalize_digits`: a única normalização de e-mail, celular e CPF.
- **Login (E1.04):** `private.sign_in_throttle` (uma linha por chave HMAC de identificação ou de origem, sem valor em claro; chave no Vault; limpeza pelo job `e104-sign-in-purge` do `pg_cron`, a cada 10 min). Normalização do login: `normalize_mobile`, `mobile_match_key`, `is_valid_cpf`, `is_placeholder_email`, com os índices `members_login_{email,cpf,mobile}_idx`. `event_action` ganhou `login_blocked`.
- **Hierarquia (E2.06):** `private.member_hierarchy`, uma linha por membro (inclusive os excluídos, congelados), fora da API (sem privilégio para `anon`, `authenticated` e `service_role`; RLS sem políticas): `ancestor_ids uuid[]` (do topo ao líder direto, GIN), `g12_level` (0 no topo pastor, o tamanho da cadeia com líder, **nulo** no topo sem liderança e em quem está "sem topo"), `g12_id` (gerado: o nível 1 da cadeia, indexado) e os totais `total_disciples`, `total_cells`, `male_cells`, `female_cells`, com `CHECK`s de nível coerente, membro fora da própria cadeia e total não negativo. As views e a `ministry_tree_nodes` leem dela.

### Lógica no banco
- **Hierarquia e totais (E2.06)**, na mesma transação da gravação (saíram `compute_g12_level` e `refresh_member_stats_v2` e os triggers deles):
  - `ac_lock_member_tree` (BEFORE em `members`): a trava consultiva `members:leader-tree` (a mesma do E2.04), **exclusiva** na troca de líder ou de sexo e **compartilhada** no cadastro, na exclusão, na restauração e na troca de situação ou de pastor; o `trg_cell_hierarchy` pega a compartilhada. Depois dela, as linhas da tabela são travadas uma vez, em ordem de id.
  - `trg_member_hierarchy` (AFTER em `members`, colunas `leader_id`, `is_pastor`, `is_active`, `gender`, `deleted_at`) e `trg_cell_hierarchy` (AFTER em `cells`, `leader_id`, `is_active`, `deleted_at`): o "pacote" do membro sai dos de cima antigos e entra nos novos, em O(profundidade); só a troca de líder (e a restauração) recalcula a subárvore do zero. Cadeia calculada subindo por `members` (DT-08): troca que fecharia ciclo dá `leader_cycle`, e para debaixo de alguém "sem topo", `hierarchy_update_failed` (`reason`: `missing_row`, `negative_total` ou `no_top`). O excluído fica congelado e não soma. O inativo não conta como discípulo, mas os discípulos ativos dele e as células ativas que ele lidera contam para cima (P-HIE-06).
  - Funções internas (`private`, sem EXECUTE pela API): `hierarchy_*` (caminho, nível, diferenças, recálculo da subárvore), `rebuild_member_hierarchy()` (recálculo do zero sob a trava exclusiva, grava só o que mudou), `member_hierarchy_expected()` (a fórmula única), `member_hierarchy_drift()` (`missing_row`, `value_mismatch`, `deleted_with_totals`; precisa voltar vazia) e `member_hierarchy_problems()` (`no_top`, `cell_leader_deleted`, `no_leadership_with_disciples`, para o E4.04 e o E4.09).
  - Tempo medido (20 mil membros, profundidade 10): gravação comum 1 a 2 ms; troca de líder com 2 mil abaixo 25 ms; com a igreja inteira abaixo cerca de 300 ms; recálculo do zero cerca de 300 ms.
- Cônjuge: o `sync_spouse_relationship_trigger` mantém o vínculo simétrico e recusa casar consigo (`spouse_self`, E2.04). O antigo `sync_spouse_trigger` saiu no E1.01.
- **Validações de membro (E2.04)**, para todo papel (inclusive `postgres` e *service role*; só a carga em `replica` passa por fora, e ali valem os `CHECK`s e os índices):
  - `a0_normalize_member` (INVOKER, nunca recusa): normaliza nome, e-mail, celular (forma lida da RN-06) e CPF (dígitos); "mudou" é decidido pelo valor lido pela regra e o que não mudou volta ao gravado (RN-17, DT-05); vazio vira nulo; resolve `has_leadership` omitida; desligar o batismo apaga a data.
  - `ad_enforce_member_rules` (*definer*, depois de permissão, excluído e escopo): recusa na ordem da DA-11 com `app_error` e `field`/`fields`: `name_invalid`, `gender_required`, `birth_date_future`/`birth_date_too_old` (pelo `sp_today()`), `mobile_invalid`, `email_placeholder`, `email_invalid`, `cpf_invalid`, `identifier_required`, `spouse_self`, `pastor_with_leader`, `leader_required`, `leader_self`, `leader_cycle`, `baptism_date_without_baptism`, `value_in_use` (cita todos os campos, nada do outro cadastro) e, por último, `deleted_account_email`. Confere só o que mudou.
  - Ciclo de liderança: subida sem limite de profundidade sob a trava consultiva única `members:leader-tree` (toda troca de líder fica em fila); uma troca cruzada simultânea pode dar 40P01 (DT-25), que a tela trata como "tente de novo". Unicidade: `_member_values_in_use` (interna) sob trava consultiva por valor, com o índice como garantia.
  - Funções de regra (imutáveis, `authenticated` e `service_role`): `placeholder_email_domains()` (a lista única dos domínios fictícios), `placeholder_email_domain()`, `is_valid_email`, `normalize_person_name`, `is_valid_person_name` (`[[:alpha:]]`), `member_has_login_identifier`, `birth_date_problem`; `member_account_email(id)` só para `service_role`.
  - `member_descendants_among(_member_id, _candidate_ids)` (*definer*, `edit_member`, até 100 ids, só pessoas visíveis): os discípulos entre os candidatos, para o seletor de líder. `private.member_rule_violations()` lista quem viola as regras (a reconciliação exige zero).
  - `check_member_insert(jsonb)` recebe o `id` e não preenche `has_leadership` (o ensaio igual ao INSERT). O `aa_` recusa com 42501 o INSERT sem `create_member` antes de qualquer regra (DT-13).
- **Células (E2.08):** `a0_normalize_cell` (INVOKER, nunca recusa: tira os segundos, nulo vira ativa e o tipo padrão no cadastro) e `ad_enforce_cell_rules` (*definer*, sem exceção de papel, depois de permissão, excluído e escopo): `leader_required`, `timothy_required`, `host_required`, `cell_type_invalid`, `meeting_day_required`/`_invalid`, `meeting_time_required`/`_invalid`, `cell_new_inactive`, com `field`. `ac_enforce_cell_report_active` (*definer*, `FOR SHARE` na célula, INSERT e troca de célula): célula inativa não recebe relatório novo (`cell_inactive`, sem `field`); editar, excluir e restaurar relatório dela continuam. `cells_view.can_submit_report` = `is_active AND can_submit_report(id)` (o botão, o seletor e o `my_access().can_submit_some_report`). `private.cell_rule_violations()` lista as células fora das regras (a reconciliação exige zero).
- **Senhas (E2.03):** a senha mora só no cofre `private.account_passwords` (bcrypt `$2a$`), gravado só por `private.write_password`; `auth.users` não guarda senha (a guarda `e203_guard_password_write` descarta a que chega, e o "Deploy: banco" confere que nenhuma conta tem senha no Auth). A `sign_in_attempt` confere a senha no cofre, a temporária vencida e a marca (`must_change`). `reset_member_password(_member_id)` (Administrador e Líder: `change_member_password`; alvo visível, não excluído, com conta, função coberta, nunca o próprio; limite de redefinições) gera uma temporária de 8 caracteres e 7 dias e encerra as sessões do alvo. `change_own_password` (só pela Edge Function), `set_initial_password` e `my_password_status()` (fora do portão). A marca nas contas com `123456` foi posta na publicação (`private.mark_initial_passwords()`).
- **Portão (E2.03 PR 4):** `private.assert_gate()` dentro de `viewer_member_id()`, `viewer_has()` e `default_role_id()`: a sessão do token tem de existir em `auth.sessions` (`session_ended`) e a conta não pode ter a marca (`password_change_required`), com 42501 + `app_error`. Toda view, política, trigger e RPC que usa essas portas fica coberta. Fora do portão, a lista fechada do pgTAP `e203_06_gate` (`my_password_status`, `log_auth_event`, as utilitárias puras). `public.is_admin(uuid)` foi removida.
- **Situação do relatório (E2.09):** `trg_cell_active_period` (`track_cell_active_period`, definer) mantém `private.cell_active_periods` (uma linha por célula, com os períodos `tstzmultirange` em que esteve ativa e não excluída); `private.backfill_cell_active_periods()` e `private.cell_active_period_problems()` (precisa voltar vazia). A regra pura fica em `private.report_deadline` (reunião + 1 hora), `report_week_counts` e `report_situation_rule` (sem `SET search_path`, por desempenho; DT-14: *invoker*, tudo qualificado, o `@>` como `OPERATOR(pg_catalog.@>)`); `private.cell_report_situation` (definer, só pela view e pela RPC) lê até 5 semanas de relatórios. `cells_view.report_status` (enum `cell_report_status`: `sent_held`, `sent_not_held`, `not_yet`, `pending`, `next_week`, `no_meeting_day`; nulo na inativa) e `report_missing_weeks` (0 a 4, 4 = "4 ou mais"). `cells_report_situation(_at)`; `dashboard_summary.cells_pending` conta as `pending`. `sp_local(timestamptz)` e `sp_instant(timestamp)` concentram o fuso; `sp_now` e `sp_today` passam por elas.
- **Relatórios (E2.11 PR 2)**, só pelas RPCs *definer* (EXECUTE para `authenticated` e `service_role`), cada uma numa transação, com o portão (`viewer_member_id()`) antes de tudo:
  - `submit_cell_report(_report_id, _report jsonb, _participant_ids)`: o lançamento, idempotente pelo id gerado ao abrir o formulário (`created` ou `replayed` + `same_content`); quem lança (D3), semana atual, não antes da reunião da semana, sem data futura, um por semana (índice `cell_reports_cell_week_key` e trava da RPC), campos da célula realizada ou do "Não houve célula" (data e horário trocados pelos da reunião), participantes escolhidos visíveis mais líder, timóteo e anfitrião automáticos, retrato e Auditoria juntos.
  - `save_cell_report(_report_id, _report, _participant_ids)`: a edição (mesmo contrato do E2.05; só o que mudou, participantes pelo conjunto final ou `null`); célula e retrato fixos, data só dentro da semana do relatório. Só edita desde o E2.12: sem `_report_id`, recusa com `report_id_required` (o lançamento é só pela `submit_cell_report`).
  - `cell_report_launch_check(_cell_id)` (conferência antes de preencher: já enviado, ainda não ocorreu ou pode enviar, com a reunião, as datas aceitas e a sugestão, pelo relógio do servidor) e `cell_report_edit_context(_report_id)` (datas da edição, para quem vê o relatório).
  - Regras puras e mensagens em `private.report_*` (`report_limits`, `report_launch_rule`, `report_edit_rule`, `report_launch_status`, `report_input`, `report_message`…), conferidas pela tabela de casos `report-rules-cases.json`. Entrada da API só em data `AAAA-MM-DD` e horário `HH:MM[:SS]`. Recusas no formato `app_error` com `field` (ordem da RN-20 do E2.11).
  - Guarda `a0_guard_cell_report_write` (BEFORE nas duas tabelas, todos os papéis): só passa com a marca `mci.cell_report_write = 'on'` na transação (posta e devolvida pelas RPCs) ou num UPDATE que não muda o conteúdo (excluir, restaurar, carimbo); em `replica` não dispara. Saíram `enforce_unique_weekly_cell_report`, `enforce_cell_report_current_week`, a `set_cell_report_participants`, os `ab_enforce_*_scope` e o `a0_check_insert_permission` de relatório e participantes.
- **Exportação (E2.13):** `cell_reports_export(_search, _search_label, _cell_id, _leader_ids, _g12_ids, _date_from, _date_to, _types, _held) → jsonb` (*definer*, VOLATILE, só `authenticated`, portão antes de tudo): exige `export_cell_reports` e a lista de Relatórios (`private.viewer_sees_reports_list()`, a regra do menu), senão 42501; semanas completas até a atual, no máximo 13 (`export_period_required`, `export_period_too_long`, `export_period_not_started`); linhas das views de quem chama (relatórios visíveis e células visíveis sem relatório nas semanas que contam, pela regra do E2.09), com o filtro do E2.12 aplicado depois; textos dos filtros no servidor (a Busca do evento é o texto digitado só quando `private.cell_report_export_search_patterns`, espelho de `toSearchPatterns`, dá os padrões aplicados; senão sai dos padrões, E2.16); grava o evento `export` na mesma transação, e sem linhas devolve `empty`, sem evento. Internas em `private.cell_report_export_*`; `private.cell_code_problems()` precisa voltar vazia na reconciliação.
- Auditoria:
  - Desde o E2.05: autoria (`created_*`, `updated_*`, `deleted_*` com `_by_kind` e `_by_legacy`) carimbada pelo `zz_stamp_authorship`, que ignora o que o cliente manda; um evento por transação e registro, com as mudanças legíveis, **sem engolir erro** (falhou a Auditoria, a gravação é desfeita); participantes dentro do evento do relatório; lista única de campos em `private.audit_fields`; `events` sem escrita pela API e limpeza diária por categoria (job `e205-audit-retention`, RN-17 do E2.05). Leitura pela `events_view`, paginada.
  - A exclusão, a restauração (ação `restore`) e o cônjuge desfeito são gravados sem engolir erro (E2.01).
  - `log_auth_event`: só `authenticated` executa (E1.13), **só `logout`** (E1.04 PR 3; `login` dá 22023), com o autor tirado da sessão; não grava para membro excluído (DA-9 do E2.01).
  - Login, falha e bloqueio são gravados só pelo servidor (E1.04): `login_failed` e `login_blocked` pela `sign_in_attempt`, `login` pela `sign_in_record_login`. O cadastro vai em `entity_id`/`entity_label`; `metadata` tem `identifier_type`, `identifier_masked` (sobre a forma normalizada; a identificação inválida vira só `***`), `reason`, `block_scope` e `block_minutes`. A senha, a identificação completa e a origem nunca vão para `events`.
- Login (E1.04), RPCs `SECURITY DEFINER` só para `service_role`, chamadas pela `sign-in`:
  - `sign_in_attempt(_identifier, _password, _origin)`: busca pelo **cadastro** (e-mail, CPF ou celular; nunca pelo e-mail da conta; excluídos só para o motivo), contagem e bloqueio, um bcrypt contra `auth.users` e Auditoria das falhas, numa transação. Devolve `empty_fields`, `invalid`, `locked` ou `ok` (com `password_action`, o ponto do E3.02 ao lado de `private.sign_in_check_legacy`).
  - Limites: 5 falhas da mesma identificação em 15 min bloqueiam ela por 15 min; 50 falhas da mesma origem (IPv4, ou IPv6 por `/64`) em 15 min bloqueiam a origem por 15 min. O sucesso zera só a identificação. Não há desbloqueio manual. `lock_timeout` de 3 s e teto de 5 s no comando (DT-19): passou disso, 500 sem contar.
  - `sign_in_record_login` e `sign_in_discard_link` (apaga o código de uso único se a emissão da sessão falhar).
- Exclusão e restauração (E2.01), só por RPC `SECURITY DEFINER`: `check_member_deletion`, `delete_member`, `restore_member`, `delete_cell`, `restore_cell`, `delete_cell_report`, `restore_cell_report`. Os participantes são gravados pela diferença dentro da `save_cell_report` (E2.11; a `set_cell_report_participants` saiu).
  - Membro com discípulos ou células (mesmo inativos) não é excluído até reatribuir (D10). A exclusão suspende a conta no Auth na mesma transação; a restauração devolve.
  - Triggers `BEFORE` (`ab_enforce_member_links`, `aa_enforce_cell_links`, `aa_enforce_cell_report_rules`, `aa_enforce_participant_rules`) impedem apontar para um excluído e alterar registro excluído, valendo também para a service role.
  - Os helpers de permissão e escopo ignoram quem consulta se o cadastro estiver excluído; `roles` e `role_permissions` exigem cadastro não excluído.
  - Erros de regra: 22023 com `HINT = 'app_error'` e `DETAIL` em JSON (`{ code, … }`); 42501 só para falta de permissão.
- **Escopo (E2.02)**, pela árvore real de `leader_id`, nunca por `g12_level`. Detalhes em "Solução técnica" do spec `docs/specs/e2-02-perfis-escopo.md`.
  - Âncoras (`_viewer_scope_anchors`, interna): quem consulta, o cônjuge, o G12 (logo abaixo do topo da cadeia) e o cônjuge do G12. O escopo é as âncoras e toda a descendência delas; pastores e quem está sem liderança são o próprio topo (sem G12).
  - Duas formas, com teste de equivalência: a descida em conjunto `viewer_ministry_member_ids()` (views) e a subida por id `viewer_scope_contains_any(ids)` (políticas e triggers). Funções de linha: `viewer_sees_member`, `viewer_sees_cell`, `viewer_sees_cell_people`, `viewer_is_cell_person`, `can_submit_report(cell_id)` e, desde o E2.11, `viewer_sees_report_people` (relatório pelo retrato; a `cell_in_viewer_ministry` saiu). Todas respondem só sobre quem está logado e voltam vazias ou falsas sem permissão de escopo (DT-28).
  - Permissões: `viewer_has(perm)` e `viewer_permissions()` aplicam o atalho da Administrador (`is_system`) e ignoram cadastro excluído; `viewer_covers_role(role)` e `can_assign_role(role)` (RN-18: atribui funções e tem todas as permissões da função); `default_role_id()`.
  - `user_has_permission`, `is_admin`, `role_effective_permissions`, `viewer_permissions` e `_viewer_scope_anchors` não têm EXECUTE para `authenticated` (só `service_role`); com usuário logado, as duas primeiras respondem só sobre ele. `is_in_same_ministry`, `get_ministry_root`, `is_leader_of_visible_member` e `can_manage_own_cell` foram **removidas** (E2.02 PR 1).
- Escrita com escopo (E2.02): `enforce_member_write_rules` (função: RN-18, RN-19, RN-21 com `_assert_admin_remains`), `ac_enforce_member_scope` (pessoas escolhidas visíveis; pastor e sem liderança só para quem vê a igreja toda), `zz_enforce_member_visible_after` (AFTER: o cadastro continua visível; roda depois do `sync_spouse_relationship_trigger` pela ordem alfabética), e os triggers de escopo de célula (os de relatório e participantes saíram no E2.11: as RPCs conferem o escopo). `check_member_insert(jsonb)` ensaia o cadastro sem gravar (usada pela `create-user-admin`). Funções só por `save_role` e `delete_role` (*definer*, `manage_roles`; a troca da padrão é atômica; só se acrescenta permissão que quem salva tem, DA-3), com os triggers `aa_protect_roles` e `aa_protect_role_permissions`.
- Leitura pelo front (E1.08), sempre por views ou RPCs:
  - Views *security definer* cujo `WHERE` espelha a política de SELECT da tabela: `members_view` (com a máscara de dados sensíveis), `cells_view`, `cell_reports_view` e `cell_report_participants_view`. Têm colunas calculadas (nomes, G12 da célula, último relatório, contagens) e `search_text` sem acento. Desde o E2.06, o nível e os totais vêm de `private.member_hierarchy` (`members_view.g12_level` e `cells_view.leader_g12_level` nulos para quem está sem liderança), com `g12_id` e `g12_name` (nome de referência, mesmo fora do escopo) no fim da `members_view`; o G12 da `cells_view` é o do líder, por junção de chave. Desde o E2.07 PR 1, a `members_view` tem no fim `leadership_status` e `cell_links` (`member_cell_link[]`: líder, timóteo e anfitrião de célula **ativa**, participante de relatório **realizado** nos últimos 30 dias, ou `none`, que exclui pastor e quem tem célula ativa na subárvore; RN-10 do spec E2.07), no lugar das quatro colunas antigas de vínculo; `members_list`/`members_list_count` (*definer*, leem só a `members_view`, SQL dinâmico só com trechos fixos e valores por `USING`) fazem a lista de Membros com os nove filtros, já na ordem por nível e nome (tela no E2.07 PRs 2 a 4). O `WHERE` fica num lugar só, `private.member_filter_sql` (com `member_filter_normalize`).
  - **Lista e detalhe de Células (E2.10):** `cells_list`/`cells_list_count` (*definer*, leem só a `cells_view`, `SETOF cells_view` já na ordem da RN-13: `created_at DESC NULLS LAST`, id; SQL dinâmico só com os fragmentos fixos de `private.cell_filter_sql` e os valores por `USING`, normalizados em `private.cell_filter_normalize`, tipo `private.cell_filter`) com os 10 filtros; `cell_filter_options(_person, _search)` e `cell_filter_names(_person, _ids)` (*invoker*, Líder e G12 entre as células visíveis; nomes só dos ids resolvidos); `cell_recent_reports(_cell_id, _limit)` (*invoker*, porta pela célula visível na `cells_view`, até 10 relatórios visíveis da `cell_reports_view`, só números, com as setas `participants_trend`/`visitors_trend` contra o relatório visível de célula realizada anterior); `cell_identity(_cell_id)` (*invoker*, o chip do filtro Célula: a célula visível ou um relatório não excluído dela, com os valores atuais); `first_distinct_ids` (pura, na lista fechada do `e203_06_gate`). Todas chamam o portão (`viewer_member_id()`) antes de tudo e só têm EXECUTE para `authenticated`.
  - **Lista de Relatórios (E2.12):** `cell_reports_list`/`cell_reports_list_count` (*definer*, leem só a `cell_reports_view`, `SETOF cell_reports_view` já na ordem da RN-13: `date DESC`, `time DESC`, id; em duas etapas, os ids da página e depois as linhas por `id = ANY`; SQL dinâmico só com os fragmentos fixos de `private.cell_report_filter_sql` e os valores por `USING`, normalizados em `private.cell_report_filter_normalize`, tipo `private.cell_report_filter`) com busca, Célula, Líder e G12 (pelo retrato: `snapshot_leader_id`/`snapshot_g12_leader_id`, até 10 ids, excluído nunca), Período, Tipo (o registrado) e Reunião; `cell_report_filter_options(_person, _search)` e `cell_report_filter_names(_person, _ids)` (*definer*, Líder e G12 entre os relatórios visíveis; nomes só de quem a pessoa vê como membro ou como líder/G12 registrado de um relatório visível, na ordem dos ids); `server_weeks(_at)` (*invoker*, só relógio: hoje e as três semanas de domingo a sábado em Brasília; na lista fechada do `e203_06_gate`). Todas chamam o portão antes de tudo e só têm EXECUTE para `authenticated`.
  - RPCs do dashboard (`dashboard_summary(_at)` e `dashboard_g12_ranking`; a `dashboard_cells_by_type` saiu no E2.14): `SECURITY INVOKER`, leem só das views e herdam o escopo. Desde o E2.14, o resumo traz também `reports_held`, `members_new`, `cells_new` e as células **ativas** por tipo (`cells_evangelistic`, `cells_discipleship`, `cells_macrocell`), com os visitantes só de célula realizada, e o ranking conta pela `cells_view` e devolve `g12_ids` (os integrantes do casal, para o link). `_dashboard_assert_access` devolve 42501 sem `view_dashboard`.
  - `ministry_tree_nodes(_parent_ids)`: *definer* desde o E2.06 (lê a cadeia em `private.member_hierarchy`), mas os candidatos e os cônjuges vêm só da `members_view` de quem chama; devolve um nível da árvore de casais numa chamada só, com os totais do casal sem dupla contagem (RN-09), `g12_level` da **posição** e, no fim, `kind` (`node` ou `spouse_above`, a referência do cônjuge que está abaixo do outro, sem totais), `level_member_id`, `level_gender`, `level_is_pastor` e `spouse_is_pastor`. As raízes são os pastores para quem tem `view_all_church` e, para os demais, `viewer_tree_roots()`: o casal G12 de quem consulta ou, sem G12, o próprio casal (DA-6 do E2.02).
  - Acesso de quem está logado (E2.02): `my_access()` (uma linha: função, permissões efetivas, alcance, `can_create_member`, `can_assign_roles`, `can_submit_some_report`), `role_options(_member_id)` (as funções que quem chama pode atribuir e a atual, só para quem atribui; RN-23) e a `roles_view` (*security definer*, para a tela de Funções, com `members_count`).
  - Funções de escopo sobre a sessão atual: `viewer_member_id`, `viewer_has`, `viewer_ministry_member_ids`; utilitários `sp_today`, `week_start`, `weekday_index`, `search_normalize`; nomes de referência por `member_names`.
- O que cada permissão libera (E2.02):
  - `view_all_church`: a igreja inteira. `view_own_ministry`: o escopo do ministério. Sem as duas: só o próprio cadastro, as células em que a pessoa é líder, timóteo ou anfitrião e os relatórios delas.
  - `view_all_reports` / `view_own_reports`: só relatórios (da igreja ou do escopo); não liberam Membros nem Células.
  - `edit_own_data`: só os dados pessoais do próprio cadastro. Não dá mais direito de editar célula nem de lançar relatório.
  - Toda escrita exige ver o registro antes e depois e ver as pessoas escolhidas (RN-09); quem vê só o ministério não marca pastor nem sem liderança.
  - Relatórios: lançar com `can_submit_report` (`submit_own_cell_report` para líder, timóteo ou anfitrião da célula; `edit_cell` ou `submit_any_visible_report` nas células visíveis); editar com `edit_cell_report` e excluir com `delete_cell_report`, só nos visíveis. Lançar e editar só pelas RPCs do E2.11; quem só lança não edita, nem o que acabou de enviar.
  - Função de alguém: `assign_role` ou `manage_roles`, cobrindo a atual e a nova; ninguém muda a própria. Quem não atribui cadastra com a padrão, se a cobrir.
  - `view_sensitive_data`: imposta na `members_view` e travada na tabela. `authenticated` só tem SELECT por coluna nas colunas não sensíveis de `members`, e `anon` não lê a tabela (E1.08 PR 5).
  - `view_roles` ou `manage_roles`: leem `roles` e `role_permissions` (E2.02 PR 6, DA-9). A `role_id` de outra pessoa sai na `members_view` só para quem tem `assign_role` ou `manage_roles`; a própria, sempre.
- O atalho da Administrador está **no banco** (`is_system` recebe todas as permissões ativas). O front não tem mais `isSystem`: `hasPermission` lê as permissões efetivas que vêm da `my_access()`.

### Edge Functions
- `create-user-admin` (contrato do E2.04): corpo `{ attemptId, password, memberData, confirmDeletedMatches? }`, com o e-mail só em `memberData` (nulo para quem não tem). Ordem (DT-11): JWT e `create_member` → entrada → tentativa repetida → ensaio no banco com a sessão de quem chama (`check_member_insert`, as mesmas regras do INSERT, nada gravado) → aviso de excluído → conta no Auth com `id` = `attemptId` e o e-mail técnico `member_account_email(id)` (`<id>@mci12fakemail.com`) → INSERT do membro com a sessão de quem chama (`id` e `auth_user_id` = `attemptId`; o RLS e os triggers valem e a auditoria registra o autor) → desfazimento só da conta criada na chamada.
  - Idempotente pelo `attemptId` (gerado ao abrir o formulário): repetido, devolve o mesmo cadastro com `replayed: true`, ou 409 `attempt_already_used`. Recusas: 403 no 42501; 400 com `{ error, code, field, fields }` nas regras; 409 `deleted_account_email` (nunca cria) ou `deleted_matches` (cria só com `confirmDeletedMatches: true`), sempre depois da unicidade. Devolve só o `id`.
- `sign-in` (E1.04): o **único** caminho de login. `verify_jwt = false` (a tela chama só com a chave pública). Corpo `{ identifier, password }`; respostas 200 `{ result: 'ok', session }` (só os tokens), 400 `empty_fields`, 401 `invalid_credentials` (corpo único para toda falha, piso de 700 ms), 429 `locked` com `retry_after_minutes` e `Retry-After`, 500 `server_error`.
  - A origem vem só do `CF-Connecting-IP`; sem ele, fora da stack local, 500 (falha fechada).
  - Emite a sessão com `generateLink(magiclink)` + `POST /auth/v1/verify`, com a chave secreta nova (`SUPABASE_SECRET_KEYS`, obrigatória em produção) e `Sb-Forwarded-For` (o limite de `/verify` é por pessoa: `security_sb_forwarded_for_enabled = true`, `rate_limit_verify = 150`).
  - Logs só com o resultado, o tempo e um código interno.
- A `get-user-email` foi removida no E1.04 PR 3 e é apagada do projeto a cada "Deploy: banco" (`EDGE_FUNCTIONS_REMOVED`).
- `change-own-password` (E2.03): troca da própria senha, obrigatória (com a marca) ou voluntária (com a senha atual). `verify_jwt = false`; o JWT e o `session_id` são conferidos dentro dela; a origem só pelo `CF-Connecting-IP`; chama a RPC `change_own_password` (só `service_role`) com a chave secreta nova. Corpo `{ mode, current_password?, new_password, confirmation, request_id }`; respostas 200 `ok` (reenvio: `replayed`), 400 `empty_fields`/`invalid` com `code` e `field`, 401 `session_ended`, 403 `not_flagged`/`forbidden`, 422 `current_password_invalid`, 429 `change_blocked` com `Retry-After`. Logs sem senha nem token. A `change-member-password` foi apagada (a redefinição de outro membro é a RPC `reset_member_password`).
- A `sign-in` devolve também `must_change_password` (E2.03), e a `create-user-admin` aceita a senha inicial vazia (vale a `123456`, D11) e recusa a fora da política com `code` e `field: password`.

### Front
- Rotas: `/login`, `/` (Dashboard), `/members`, `/cells`, `/cells/:id` (detalhe da célula, E2.10; quem abre é decidido pela `cells_view`), `/cell-reports` (com os filtros na URL, E2.12: `cell`, `leaders`, `g12`, `from`, `to`, `type`, `held`, mais `q`, `page`, `size` e `report`, a consulta "Ver relatório"; o `?report=<id>` também em `/cells/:id`), `/ministries`, `/roles`, `/events` (Auditoria, só com `view_audit_log`) e as listas de excluídos `/members/deleted`, `/cells/deleted` e `/cell-reports/deleted` (só com `manage_roles`). Cadastro e edição acontecem em diálogos (`MemberForm`, `CellForm`, `CellReportDialog`).
- **Acesso (E2.02):** o `AuthContext` lê a `my_access()` (`use-access`) e a relê ao voltar para a aba, ao navegar e depois de um 42501, com o aviso "Seu acesso foi atualizado." uma vez. Regras puras em `src/lib/access/` (`permissions.ts` com o catálogo e os grupos, `access.ts` com menu, rotas e subtítulos, `codes.ts` com os códigos `app_error`, `member-form.ts`, `cell-form.ts`, `texts.ts`). O menu (`AppSidebar`) mostra a própria função embaixo do nome e "Editar meus dados" ou "Ver meus dados"; rota sem permissão mostra `NoAccess` sem pedir dados.
- Funções (`Roles.tsx`, `RoleForm`, `RoleDeleteFlow`, `use-roles`): lê a `roles_view` e grava só pela `save_role` e `delete_role`.
- `MemberForm` (a regra vale no banco; a tela replica). Desde o E2.04 PR 3: react-hook-form com *resolver* sobre `validateMemberForm`, seções em `src/components/members/` (`MemberFormDialog`, `MemberPersonalSection`, `MemberIdentificationFieldset`, `MemberMinistrySection`, `FieldMessages`, `FormErrorSummary`…) e a gravação no hook `use-member-save`:
  - campos sensíveis escondidos sem `view_sensitive_data`;
  - Função por `role_options` (nunca pela `role_id` da linha), editável só para quem atribui; "Novo membro" bloqueado se quem cadastra não cobre a padrão (RN-19); "Criar membro" mostra "Carregando…" enquanto as funções carregam;
  - bloco ministerial com `edit_member`/`create_member`; pastor e sem liderança só para quem vê a igreja toda; "Tem Liderança?" ligado no cadastro novo; os interruptores que apagam outro campo avisam antes (P20); o seletor de líder marca os discípulos como desabilitados, com o motivo (`member_descendants_among`); no cadastro novo, o Líder já vem com quem cadastra (E2.07, `initialLeader` em `src/lib/access/member-form.ts`), e para quem vê a igreja toda aparece o aviso `PrefilledLeaderNotice` com "Ir para o líder" (P55);
  - erros todos de uma vez ao salvar, no campo, com resumo no rodapé e foco no primeiro (P22); formato conferido ao sair do campo, nunca a unicidade; dado antigo fora da regra vira aviso que não impede salvar (P24); máscaras de celular e CPF sem cortar dígitos (P23);
  - cadastro novo pela `create-user-admin` com o `attemptId` da abertura (tempo-limite de 20 s; a nova tentativa repete o mesmo); edição com PATCH só do que mudou (`changedMemberFields`), e sem mudança nada é enviado; recusas do servidor no campo, e só a sem campo no `Alert` do topo; 40P01 e queda de conexão como "tente de novo" no rodapé;
  - regra pura em `src/lib/members/` (`identifiers`, `name`, `birth-date`, `validation`, `changes`, `leadership`, `codes`, `texts`), `src/lib/dates/sao-paulo.ts` e `src/lib/masks.ts`; o `src/lib/auth/identifier.ts` importa de `identifiers.ts`;
  - seção Acesso (E2.03): linha "Senha" com "Redefinir senha" (`password_reset_status` da `members_view`), "Alterar minha senha" no próprio cadastro e a senha inicial com a política.
- Células e Relatórios: "Novo relatório" por `can_submit_report` (na célula) e `can_submit_some_report` (da `my_access`); "Editar" célula só com `edit_cell`. Os seletores mostram pelo nome salvo quem já está no registro e saiu do escopo (DT-23).
- **`CellReportDialog` (E2.11 PRs 3 e 4)**, o único formulário de relatório (lançamento com célula fixa ou livre, e edição), aberto em Relatórios, Células e Dashboard, em tela cheia no celular (P1), numa casca só (`ReportFormDialog` + `useReportShell`). Confere a célula antes dos campos (`cell_report_launch_check`, aviso de já enviado, ainda não ocorreu, inativa ou excluída); datas e sugestão pelo relógio do servidor em Brasília (`src/lib/cell-reports/dates.ts`); lançamento pela `submit_cell_report` com o `attemptId` da abertura (a nova tentativa repete o mesmo; tempo-limite de 20 s, `networkMode: "always"`); líder, timóteo e anfitrião mostrados e contados como automáticos; "Não houve célula" com motivo e aviso do que sai (P20); edição pela `save_cell_report` (`use-cell-report-save`) só com o que mudou (`src/lib/cell-reports/changes.ts`), e sem mudança nada é enviado. Conferência e edição em chaves `["cell_report_form", …]`, sem cache. Recusas por `src/lib/cell-reports/codes.ts`, textos em `src/lib/cell-reports/texts.ts`. O formulário mostra as pessoas registradas (`CellSnapshotBlock`, `src/lib/cell-reports/snapshot.ts`); a lista e o "Ver relatório", desde o E2.12, mostram-nas pela linha e por "Pessoas da célula". Saíram `CellReportForm` e `calculateCellDate`. Membro e célula pedem `updated_at` de volta e mostram "Nenhuma alteração para salvar." quando o servidor não mudou nada (`src/lib/audit/save.ts`); erro não reconhecido (inclusive o 23514 de `CHECK` de tabela, que é a falha da Auditoria) vira a mensagem de conexão junto da ação. Textos em `src/lib/audit/texts.ts`.
- Exclusão e restauração (E2.01): "Excluir" no menu da linha (`RowActionsMenu`) com `ConfirmDeleteDialog`, bloqueio da exclusão de membro com vínculos (`BlockedActionDialog`), selos (`StatusBadge`), listas de excluídos com restauração (o relatório de célula excluída abre na consulta "Ver relatório" do E2.12, com o badge e o aviso) e `DeletedMatchesDialog` no cadastro com dados de excluído. Textos em `src/lib/deletion/texts.ts`, erros `app_error` por `parseAppError` (`src/lib/errors.ts`), regras puras em `src/lib/deletion/*`.
- **Fim forçado da sessão (E2.01 PR 6):** toda recusa 42501 (`QueryCache`/`MutationCache` em `App.tsx` e os hooks de escrita que devolvem o erro classificado) e todo "0 linhas" numa escrita pedem a releitura do próprio cadastro na `members_view` (`src/lib/auth/session-check.ts`, uma por vez); a volta do foco também, no máximo a cada 10 s. Sem linha e sem erro (`shouldEndSession`), o `AuthContext` sai só localmente e o `ProtectedRoute` leva a `/login` com `state: { reason: 'session_ended' }`. O `SIGNED_OUT` não pedido (renovação recusada, outra aba) mostra o mesmo aviso; rede, 5xx e 401 nunca encerram.
- Login por e-mail, CPF ou celular, só pela `sign-in` (`src/services/auth/sign-in.ts`, `fetch` com tempo-limite de 20 s). O `AuthContext.signIn` devolve um resultado tipado e passa a sessão ao cliente com `setSession`. A regra de identificação da tela fica em `src/lib/auth/identifier.ts` e os textos em `src/lib/auth/session.ts`; a tabela de casos `supabase/tests/fixtures/login-identifier-cases.json` é a mesma do pgTAP, e um teste quebra se as duas regras divergirem.
- Auditoria (`Events.tsx`, E2.05): lê a `events_view` paginada no servidor (`use-events-list`), com filtros, período e histórico de um registro na URL; cartões até 1023 px e tabela a partir de 1024 px; componentes em `src/components/audit/`; regra pura em `src/lib/audit/{authorship,fields,events,url-params,texts}.ts` (login e senha por *type guard* em `auth-events.ts`).
- **Autoria no registro (E2.05):** `RecordAuthorship` (lida por id em `use-record-authorship`; no "Ver relatório", junto com o relatório) nos formulários de membro, célula e relatório, com "Ver histórico" → `/events?record_type=&record_id=`. Com alterações não salvas, o `DiscardChangesDialog` pergunta antes (textos em `DISCARD_CHANGES_TEXTS`, `src/lib/form/texts.ts`).
- Toda conta nova usa o e-mail técnico `<id>@<domínio fictício>` (`member_account_email`), e o cadastro guarda só o e-mail real (E2.04, DA-1). As contas antigas ficam com o e-mail de criação; o login e a recuperação leem sempre o cadastro.
- Se a senha não for informada no cadastro, a inicial é `123456`. Isso é uma decisão (D11 em `docs/migracao.md`), não um problema.
- **CEP comum (E2.08):** `src/lib/address/cep.ts`, `use-cep-lookup` (8 s, só a última busca) e `CepField`, nos formulários de membro e de célula: preenche rua, bairro, cidade e estado (nunca número e complemento), só quando a pessoa digita ou cola o 8º dígito; não encontrado e falha são avisos que não bloqueiam.
- **Formulário de célula (E2.08, T1 a T6):** `CellForm` sobre a casca comum `src/components/form/FormDialog.tsx` (a mesma do membro, com `FormErrorSummary`), grupos `src/components/cells/*`, `react-hook-form` com `cellFormResolver`; três seletores obrigatórios sem "Limpar" (P64) e com "(inativo)/(inativa)" (P63, `src/lib/members/labels.ts`, `use-member-statuses`); dia por extenso (`WEEKDAY_OPTIONS`); horário digitado `TimeInput` (P62, `src/lib/time/hhmm.ts`); "Célula ativa" só na edição, com o aviso do P60; o endereço do anfitrião substitui o da célula a cada escolha, só a última resposta vale (`use-host-address`, `applyHostAddress`), e durante o envio o anfitrião e o CEP ficam bloqueados. Gravação por `use-cell-save`: cadastro idempotente pelo id gerado ao abrir (na nova tentativa, a célula achada na `cells_view` é comparada com o envio: igual vale como criada, diferente recebe o PATCH só do que mudou; DT-09), PATCH só do que mudou (`src/lib/cells/changes.ts`), tempo-limite de 20 s; recusas no campo ou no `Alert` do topo por `src/lib/cells/codes.ts`. `refreshAfterCellWrite` também relê o acesso.
- Lista de Células: "Novo relatório" pela `cells_view.can_submit_report` (some na inativa), "Inativa" com `PauseCircle`, ações alinhadas pelo fim (P65). `CellReportDialog`: `cell_inactive` no `Alert` do topo, com a orientação conforme "Editar Célula".
- **Dashboard (E2.14):** os números vêm das duas RPCs `dashboard_*`, sem agregação no cliente (`use-dashboard`). Seções "Esta semana" (com o gráfico "Relatórios de células" em barras, P113), "Geral" e "Células por G12"; catálogo, visibilidade dos cards com zero e tons em `src/lib/dashboard/cards.ts`, textos em `texts.ts`, estado por seção em `section-state.ts`, componentes em `src/components/dashboard/`. Cada número, parte do gráfico e linha do ranking abre a lista pelos módulos das listas (`src/lib/dashboard/links.ts`: `numberHref`, `chartPartHref`, `rankingRowHref`; `null` com zero ou sem acesso à lista); a volta devolve a posição e o foco (`src/lib/navigation/return-position.ts`, `use-return-position`), e uma navegação nova abre no topo (`ScrollToTopOnPush`). Depois de uma gravação, as funções de `src/lib/query-refresh.ts` recarregam o Dashboard (`refreshAfterAccessChange` no `use-access`).
- **Exportação (E2.13):** "Exportar para Excel" na linha do total de Relatórios (`src/components/cell-reports/export/`, `use-cell-reports-export`: 30 s, `AbortController`), por `canExportReports` em `access.ts` (a mesma regra do menu, `REPORTS_LIST_PERMISSIONS`); a planilha é montada no aparelho por `src/lib/xlsx/` (SpreadsheetML com *inline strings*, `fflate` por `import()`), com a regra pura em `src/lib/cell-reports/export.ts` e os textos em `export-texts.ts`; a tabela de casos `supabase/tests/fixtures/report-export-cases.json` confere tela e banco. Funções avisa quando a permissão está sem uma de ver Relatórios; a Auditoria mostra semanas, filtros e linhas do evento (`src/lib/audit/export-events.ts`).
- **Primeiro acesso (E3 PR 2):** a seção "Primeiro acesso" do Dashboard, entre "Esta semana" e "Geral", só com `view_all_church` e só com pendentes; números da `dashboard_first_access` (`use-first-access`, chave `["dashboard","first_access"]`), regra em `src/lib/dashboard/first-access.ts`, componente `FirstAccessCard`; recarrega pela raiz `["dashboard"]` e na redefinição de senha; na primeira carga, "Geral" espera o card (PR2-1). Auditoria: "Sem senha definida" (`no_password`), "Senha fora das regras" (`legacy_weak`) e o campo "Senha usada: Senha do sistema antigo" (`metadata.credential = 'legacy'`, `src/lib/audit/auth-events.ts`).
- Dashboard: o cabeçalho diz "Visão geral da igreja" ou "Meu Ministério" conforme o que a pessoa vê (`dashboardHeader`); os números já vêm no escopo.
- Ministérios: árvore de casais pela `ministry_tree_nodes`, com uma chamada por expansão, a partir dos pastores (igreja toda) ou do topo do escopo (DA-6). Quem não vê ninguém vê o estado vazio. Desde o E2.06, cada nó mostra o nível da posição e os totais do casal (sempre, inclusive zero); o cônjuge que está abaixo do outro aparece sob o próprio líder como referência (`SpouseReferenceRow`), com "Ir para o casal". Regra pura em `src/lib/ministries/tree.ts` (união por `kind`, nome acessível, busca do nó do casal).
- **Senha nas telas (E2.03):** troca obrigatória em `/change-password` (sem menu; o `AuthContext` lê a marca da `sign-in` e da `my_password_status`, e o `RouteGuards` espera a leitura); "Alterar minha senha" (`ChangeOwnPasswordDialog`) no menu e no próprio cadastro; "Redefinir senha" (`ResetPasswordDialog`, a temporária mostrada uma vez) no cadastro e na lista de Membros. O código do portão (`gateCode` em `src/lib/errors.ts`) é tratado antes das recusas 42501 no `QueryCache`/`MutationCache` e nos hooks que devolvem o erro (`{ kind: "gate" }`), e a leitura recusada pelo portão não é repetida (`retryUnlessGate`). Regras e textos em `src/lib/auth/password-*.ts`.
- **Situação do relatório nas telas (E2.09):** Células mostra "Relatório:" com o badge do P70 e as semanas anteriores (P72), por `src/lib/cells/report-status.ts` (o único lugar dos textos; só traduz o código) e `ReportStatus`/`ReportStatusLegend`. Cartões até 1279 px (duas colunas de 1024 a 1279) e tabela a partir de 1280 px (`CELLS_TABLE_MIN_WIDTH`), com a coluna "Reunião". Dashboard: card "Células com relatório pendente". Lançar, editar, excluir e restaurar relatório chamam `refreshAfterReportWrite`.
- **Hierarquia nas telas (E2.06):** nível, liderança e totais só por `src/lib/hierarchy/` (`level.ts` P40, `leadership.ts` P41, `totals.ts` P42, `texts.ts` com todos os textos) e pelos componentes de `src/components/hierarchy/` (`LevelBadge`, `LevelSuffix`, `LeadershipText`, `TotalsText`). Membros: Nome, Nível, Liderança (G12 / líder), Ministério, Situação; Células: o líder com o nível e o G12 com um nome só (`cellG12`/`formatG12Label` em `src/lib/cells/labels.ts`). Membros vira cartões até 1023 px e Células até 1279 px (E2.09), decididos no primeiro render por `useMinWidth` (`src/hooks/use-min-width.ts`).
- **Gravação que recalcula (E2.06, P44):** `MemberForm` e `CellForm` não fecham durante o envio (✕, `Esc`, toque fora e "Cancelar"), avisam "Ainda salvando…" aos 3 s (`use-slow-pending`) e mostram a falha do recálculo (`isRecalcFailure`: `hierarchy_update_failed` e os SQLSTATEs transitórios 40P01, 40001, 55P03, 57014, 53xxx e XX000) no rodapé do formulário (membro e célula), com os dados mantidos. As listas ficam em `opacity-60` e `aria-busy` enquanto recarregam.
- **Células com filtros (E2.10 PRs 2 a 4):** a lista pela `cells_list`/`cells_list_count` (`use-cells-list`, sem `.order()`), com os 10 filtros na URL (`src/lib/cells/filters.ts`, `use-cell-filters`; textos em `src/lib/cells/filter-texts.ts`; a Situação do relatório em subgrupos, P85, com as opções em `report-status.ts`), Líder e G12 por `use-cell-filter-options` (nomes só pela `cell_filter_names`, "Pessoa indisponível" para quem não volta), chips, "Limpar filtros", total com `role="status"`; painel a partir de 1024 px e tabela a partir de 1280 px (DA-5). `cellListHref` monta os links prontos para o Dashboard (E2.14). Relatórios ganhou o filtro Célula (`?cell=<id>`, `RecordFilterChip` P84, `use-cell-identity`; desde o E2.12, dentro de `src/lib/cell-reports/filters.ts`). Componentes novos em `src/components/filters/`: `GroupedMultiChoiceFilter`, `RecordFilterChip`, `TextFilter`; `PersonMultiFilter` recebe a fonte das opções por prop.
- **Detalhe da célula (E2.10 PR 5, P80 a P83):** `CellDetail.tsx` e `src/components/cells/detail/*`; a célula pela `cells_view` por id (`useCell`, `CELL_DETAIL_SELECT`: as colunas da lista, a situação do relatório e a autoria), os relatórios pela `cell_recent_reports` (`use-cell-recent-reports`, chave `["cells", "detail", id, "reports"]`) e, vindo da lista, o topo na hora com a linha do cache (`use-cell-list-preview`, descartada se a leitura disser "não encontrada"). "Célula não encontrada" única (id sem formato não consulta); ações no cabeçalho a partir de 768 px e "Novo relatório" num rodapé fixo abaixo disso; `ReportStatus` com a variante `detail`; últimos 3 relatórios (cartões até 1023 px, tabela a partir de 1024 px) com as setas neutras (`src/lib/cells/report-comparison.ts`), o badge `ReportMeetingBadge` e, desde o E2.12 PR 4 (T14), o cabeçalho de cada um como o botão da consulta "Ver relatório" (P91), aberta sobre o detalhe com `?report=<id>`, sem "Ver célula"; "Ver todos os relatórios" pelo `cellReportListHref`; Evolução com as abas Gráfico e Tabela (`src/lib/cells/evolution.ts`; o gráfico em `CellEvolutionChart`, por `React.lazy`). Regras puras em `src/lib/cells/detail.ts`, textos em `detail-texts.ts`, `formatOffering` em `src/lib/cell-reports/labels.ts`. Na lista, o cartão inteiro é o link (link esticado, P81) e, na tabela, o nome do líder (a linha é um atalho do mouse); o link leva `state.fromList`, e "Voltar para Células" usa o histórico. A volta põe o foco no link da célula aberta (`use-list-return-focus`, `sessionStorage`) ou no `h1` da lista. Excluir pelo detalhe: `removeQueries(["cells", "list"])`, volta para a lista e só então `refreshAfterCellWrite` (`useDeleteCell({ onDeleted })`).
- **Relatórios com filtros (E2.12 PRs 2 a 4):** a lista pela `cell_reports_list`/`cell_reports_list_count` (`use-cell-reports-list`, sem `.order()`), com os filtros na URL (`src/lib/cell-reports/filters.ts`, o módulo único do filtro: URL, contagem, chips, argumentos e links; `use-cell-report-filters`; textos em `filter-texts.ts`), Líder e G12 por `use-cell-report-filter-options` (nomes só pela `cell_report_filter_names`), os atalhos "Esta semana", "Semana passada" e "Semana retrasada" (`WeekShortcuts`, P90; `src/lib/cell-reports/weeks.ts`) só com as datas da `server_weeks` (`use-server-weeks`; desabilitados sem elas), a linha por `src/lib/cell-reports/report-row.ts` em `ReportCard` (até 1279 px) e `ReportsTable` (a partir de 1280 px), painel a partir de 1024 px. `cellReportListHref` monta os links prontos (detalhe da célula, Dashboard no E2.14).
- **Consulta "Ver relatório" (E2.12 PRs 3 e 4, T10 a T14):** `CellReportSheet` (`src/components/cell-reports/`) sobre `RecordSheet` (P92) e `NameList` (P94), para todos que veem o relatório, em toda linha de Relatórios e nos "Últimos relatórios" do detalhe da célula (`context="cell"`, sem "Ver célula"). O relatório por id (`use-cell-report`, `CELL_REPORT_DETAIL_SELECT`) e os participantes em paralelo (`use-cell-report-participants`, todas as páginas); o topo na hora com a linha da lista no cache (`use-cell-report-list-preview`). "Relatório não encontrado" único para o invisível, o excluído e o inexistente. URL e histórico em `use-cell-report-sheet`: aberta pela linha, `report=<id>` com uma entrada nova e o voltar fecha; por link, fechar tira o parâmetro com `replace`; o `report` sem formato sai da URL (no detalhe, por `cleanInvalid`). O botão que abriu é achado por `data-report-id` (`src/components/cell-reports/report-open.ts`) para a volta do foco. "Editar relatório" abre o `CellReportDialog` por cima da consulta, com uma entrada própria no histórico (`use-report-edit-entry`, DA-11): o voltar fecha só o formulário, pela casca (`FormDialog` aceita `closeRequest`/`onCloseRequestDeclined`, com o "Descartar as alterações?"), e "Continuar editando" recria a entrada. Excluir pela consulta fecha, tira o relatório do cache da lista (`removeReportFromListCache`) ou dos últimos do detalhe (`removeReportFromRecentCache`) e só então recarrega. Regras puras em `src/lib/cell-reports/report-sheet.ts`, textos em `texts.ts`.
- Membros, Células e Relatórios são paginadas no servidor (busca sem acento, total exato, estado na URL, via `useListSearchParams`); Relatórios desde o E2.12 pela `cell_reports_list`. Membros, desde o E2.07, pela `members_list`/`members_list_count` (`use-members-list`), com os nove filtros na URL (`src/lib/members/filters.ts`, `use-member-filters`; textos em `src/lib/members/filter-texts.ts`) e a ordem por nível e nome. Componentes de filtro reutilizáveis em `src/components/filters/` (`FiltersSheet` abaixo de 1024 px, `FiltersPanel` a partir dela, `SingleChoiceFilter`, `MultiChoiceFilter`, `PersonMultiFilter`, `DateRangeFilter`, `FilterChips`; P50 a P54), com os textos comuns em `src/lib/filters/texts.ts`; a Auditoria também os usa. Os seletores de membro e de célula usam o `PaginatedSelect`: 20 opções por vez, busca no servidor e "Carregar mais". Ver `docs/specs/e1-08-paginacao-servidor.md`.

### Armadilhas do novo
- **As migrations e o `types.ts` divergem.**
  - `cell_reports` e `cell_report_participants` são criadas duas vezes, com definições diferentes:
    - `20260326193800`: `visitors jsonb` e PK composta.
    - `20260327024528`: `text[]` e coluna `id`.
  - O `types.ts` segue a segunda definição.
  - O `types.ts` ainda tem `cells.name`, que foi removida em `20260326040000`, e os triggers de auditoria também usam essa coluna. Se ela não existir no banco, a auditoria de células, relatórios e participantes falha sem avisar.
  - A migration `20260426202511` repete a `20260326050000`, sinal de que o banco do Lovable não rodou as migrations manuais.
  - Antes de escrever uma migration, **confira o schema real no Supabase** e regenere os tipos.
- Algumas migrations têm nome em UUID (geradas pelo Lovable) e outras têm nome legível (manuais). Nunca edite uma migration já aplicada; crie uma nova.
- **As quatro views de leitura são *security definer* de propósito** (`members_view`, `cells_view`, `cell_reports_view`, `cell_report_participants_view`). O advisor do Supabase acusa `security_definer_view`; não troque para `security_invoker`, que desliga a máscara e o escopo. O `WHERE` de cada uma espelha a política de SELECT da tabela: mudou uma, mude a outra (os testes de paridade do E1.08 conferem). As colunas sensíveis estão listadas em quatro lugares: a `members_view`, a regra 6 de `enforce_member_write_rules`, `src/lib/members/fields.ts` e o GRANT por coluna (migration `e108_members_column_lock` e o pgTAP dela, que amarra as listas).
- **`members` tem SELECT só por coluna** (E1.08 PR 5):
  - no front, nada de `select('*')` em `members`, e nada de `.select()` sem colunas depois de insert, update ou delete: o RETURNING de coluna sensível dá 42501 e a escrita é desfeita. Escreva sem `.select()` ou com `.select('id')`, e leia pela `members_view`;
  - toda coluna nova em `members` precisa, na mesma migration, de `GRANT SELECT (coluna) ON public.members TO authenticated` se não for sensível. Uma coluna sensível nunca recebe o GRANT e entra na máscara. O pgTAP `e108_pr5_members_column_lock` falha se uma coluna ficar sem essa decisão;
  - não siga a dica "GRANT SELECT ON public.members TO authenticated" da mensagem de erro 42501: ela desfaz a trava.
- As funções chamadas por uma view rodam com os privilégios de quem consulta: as funções usadas pelas views precisam de `GRANT EXECUTE ... TO authenticated`.
- O PostgREST devolve no máximo 1000 linhas por padrão. Listagens e contagens feitas no cliente **cortam os dados sem avisar** acima disso. As listas, o dashboard, a árvore e os seletores já buscam no servidor (E1.08); em código novo, prefira `count`, paginação, views ou RPC.
- As políticas da `20260326193800` nunca foram removidas. Se essa migration rodou, elas se somam às novas, por exemplo `edit_cell` com `FOR ALL` em participantes. Confira em `pg_policies` (E1.01). As de escrita em relatórios e participantes saíram todas no E2.11 PR 2.
- O índice único da semana (`cell_reports_cell_week_key`) vale mesmo com `session_replication_role = replica`: relatórios do legado duplicados por célula e semana precisam ser tratados antes da carga.
- Excluir é só pelas RPCs. Um `DELETE` físico falha pelas FKs `NO ACTION`, e um `UPDATE deleted_at` direto (service role) não suspende a conta no Auth.
- **Exclusão lógica (E2.01):**
  - toda consulta, view, contagem, trigger de totais e helper novo filtra `deleted_at IS NULL`; as listas de excluídos usam o **mesmo predicado de escopo** da view principal (mudou uma, mude as três: view, view de excluídos e política);
  - escrita com `.update(…).eq('id', id).select('id')`: sem linha de volta, o registro não existe ou foi excluído ("0 linhas", DT-19); trate como `gone`, nunca como sucesso;
  - um hook de escrita que **devolve** o erro em vez de lançar não passa pelo `MutationCache`: chame `requestSessionCheck()` no 42501 e no "0 linhas", como `use-dialog-write.ts`, senão a sessão de um excluído não termina por ali;
  - a `_del_suspend_access`/`_del_resume_access` escrevem em `auth.users`, `auth.sessions` e `auth.refresh_tokens` (DT-13, risco 1 do spec). Se o Supabase mudar essas tabelas, a exclusão de membro com conta falha inteira; o plano B está no spec;
  - entidade nova com exclusão lógica segue o molde de "Pontos de extensão" do spec E2.01 (colunas e `CHECK`, índices parciais, `delete_*`/`restore_*` com `_del_raise`, view de excluídos só para `manage_roles`);
  - participantes de relatório **não** têm exclusão lógica: a `save_cell_report` apaga e insere pela diferença, dentro da RPC (E2.11). Não há política de DELETE de participantes (nem de INSERT ou UPDATE).
- `gender` é 'M'/'F' e obrigatório no cadastro (E2.04). A divisão das células (E2.06) só reconhece 'M' e 'F'.
- **Toda gravação em `members` passa pelas regras do E2.04**, inclusive a *service role*, os pgTAP, os seeds e o gerador de volume: as massas precisam de nome com sobrenome, sexo, um identificador (e-mail, celular ou CPF) válido e único entre os não excluídos e a situação de liderança coerente. Em `replica` os triggers não rodam, mas os `CHECK`s e os índices únicos valem.
- **Regras do cadastro em três lugares** (E2.04, DT-17/DT-18): o banco (funções de regra), `src/lib/members/*` (a mesma regra na tela) e a tabela de casos `supabase/tests/fixtures/member-validation-cases.json`, de onde sai o SQL do pgTAP; o `member-validation-cases-sync.test.ts` quebra se divergirem. Mudou uma regra ou a lista de domínios fictícios, mude os três e confira os dados antes com `private.member_rule_violations()` (um `CHECK` com função não revalida linhas antigas).
- `meeting_day` só aceita os sete valores 'Domingo', 'Segunda', …, 'Sábado' (`cell_weekdays()`). A lista do front fica só em `src/lib/cells/weekdays.ts` (valores e `WEEKDAY_OPTIONS`), e a do tipo só em `src/lib/cells/cell-types.ts`; a tabela de casos `supabase/tests/fixtures/cell-rules-cases.json` confere banco e front (`cell-rules-cases-sync.test.ts`). Mudou uma lista, mude os três e confira os dados antes com `private.cell_rule_violations()` (um `CHECK` com função não revalida linhas antigas).
- Toda gravação em `cells` precisa das três pessoas, do dia e do horário, inclusive com a *service role*, nos pgTAP, nos seeds e nos E2E (E2.08).
- Horário ilegível pela API ('25:00', '19:60') é recusado pelo tipo `time` (22007/22008), antes dos triggers e sem `field`; a tela mapeia para o Horário (`src/lib/cells/codes.ts`).
- **Lista de campos da Auditoria em quatro lugares** (E2.05): a migration (`private.audit_fields`), `supabase/tests/fixtures/audit-fields.json`, o pgTAP gerado dela e `src/lib/audit/fields.ts`; o `fields.test.ts` quebra se divergirem. Toda coluna nova em `members`, `cells`, `cell_reports`, `cell_report_participants`, `roles` ou `role_permissions` precisa entrar na lista, como dado ou em `not_data` (o pgTAP `e205_02_audit_fields` confere).
- Nos testes de componente dos formulários, o `RecordAuthorship` é trocado por `src/test/record-authorship-stub.tsx`, senão ele consome a fila do `fake-supabase`.
- O `PaginatedSelect` tem contornos para funcionar dentro do Dialog do Radix (Esc, blur, toque, `onOptionHover`), cobertos por testes. Rode esses testes ao atualizar o react-select ou o Radix.
- Gere os tipos com a CLI do Homebrew (2.84.2). O `npx supabase` resolve para a 3.3.0, que muda o formato do `types.ts` inteiro.
- **Login (E1.04):**
  - **O provedor de e-mail do Auth está desligado em produção** (`external_email_enabled = false`). `signInWithPassword` e `resetPasswordForEmail` respondem `email_provider_disabled`; não os use. A renovação, a saída, o `generateLink` e o `admin.createUser` continuam funcionando. A recuperação de senha (E1.07) precisa de Edge Function própria. Na stack local, o equivalente é `[auth.email] enable_signup = false` no `config.toml`.
  - **Senha em parâmetro SQL** (risco 11 e DT-19 do E1.04): o `auto_explain` de produção registra o plano **com os parâmetros** de todo comando que termine em 10 s ou mais. Nunca suba o `statement_timeout` do `authenticator` ou do `service_role` para 10 s ou mais, nem baixe o `auto_explain.log_min_duration`, nem ligue `log_statement = all`, nem faça `RAISE`/log com a senha. O teto de 5 s dentro da `sign_in_attempt` não pode sair.
  - **Origem só pelo `CF-Connecting-IP`** (DT-06). `X-Forwarded-For`, `X-Real-IP` e afins são forjáveis ou são saltos internos; não os use em limite nenhum. Se o Supabase mudar o *gateway* ou a CDN, refaça a sonda da tarefa 1 do E1.04.
  - Na rede da igreja todos saem pelo mesmo IP: 50 senhas erradas de pessoas diferentes em 15 min bloqueiam todos os logins dali por 15 min (risco 16).
  - **Playwright com `--workers=1`** na stack local: em paralelo, as specs do E2.01 e do E1.04 dividem a massa e a `sign_in_throttle` (todas as chamadas locais vêm de `127.0.0.1`) e falham. A `sign-in` precisa estar servida (`supabase functions serve` ou o *edge runtime* do `supabase start`).
- `has_leadership` no novo quer dizer "tem líder", o inverso de `HasNoLeadership` no legado.
- Um membro sem líder que não é pastor tem `g12_level` **nulo** ("Sem liderança"), e quem está logo abaixo dele conta como G12 (P-HIE-02 do E2.06). O escopo não usa `g12_level` nem `ancestor_ids` (segue a árvore real por `leader_id`, DT-17 do E2.06); não os use em regra de visibilidade.
- **Credencial do legado (E3):** `private.legacy_credentials` guarda `bcrypt(md5)`, nunca a senha; a `sign_in_attempt` confere a credencial quando não há senha no cofre e grava a senha no primeiro acesso (motivos novos `no_password` e `legacy_weak`). Ordem das travas: cofre → credencial (`private.write_password` → `discard_legacy_credential`); toda gravação de senha apaga a credencial; carga refeita não recria (`has_password`, `kept_used`); `legacy_credential_problems()` precisa voltar vazia. E2E que mexem em credenciais deixam a tabela vazia no fim (o `primeiro-acesso.spec` exige banco sem outras credenciais).
- **Senhas e portão (E2.03):**
  - senha só por `private.write_password` (seeds, pgTAP, E2E e a carga do E3/E4 inclusive); o `admin.createUser` com senha não grava nada no Auth;
  - toda função ou view nova com privilégio para `authenticated` que leia dados de alguém passa pelas portas (`viewer_has`, `viewer_member_id`, `default_role_id` ou as views); uma função pura (lista, relógio, texto) entra na lista fechada do `e203_06_gate`, com a justificativa no spec do E2.03. O teste quebra se esquecer;
  - na `members_view`, nada de função de permissão por linha (`password_reset_status` lê as funções cobertas num *InitPlan*);
  - um token de sessão apagada ou de conta com a marca recebe 42501 em qualquer leitura: os testes que encerram sessão ou marcam conta esperam o código do portão.
- **Situação do relatório (E2.09):**
  - toda célula tem uma linha em `private.cell_active_periods`; carga em `replica` termina com `private.backfill_cell_active_periods()`, e `private.cell_active_period_problems()` precisa voltar vazia;
  - célula inserida agora conta para a situação só a partir de agora: massas de teste com datas passadas ajustam `private.cell_active_periods` como `postgres` (`'{(,)}'` = desde sempre);
  - limpeza de teste que apaga células fisicamente em `replica` apaga também as linhas sem célula de `private.cell_active_periods` (como faz com `member_hierarchy`), senão um id reaproveitado herda o período antigo;
  - `report_status` e `report_missing_weeks` custam uma chamada por linha: só a lista (`CELL_LIST_SELECT`, pela `cells_list`) e o detalhe (`CELL_DETAIL_SELECT`, uma linha; o `useCell` também serve ao "Editar célula" do bloqueio do E2.01) as pedem;
  - função de `private` chamada por uma view precisa de EXECUTE para `authenticated`, mas nunca de USAGE no schema: a falta de USAGE é o que a mantém fora da API.
- **Hierarquia (E2.06):**
  - os campos calculados estão em `private.member_hierarchy`; só as funções `_hierarchy_*` e `hierarchy_*` escrevem nela. Não recrie essas colunas em `members` nem as cite em corpo de função (a migration 3 do E2.06 confere por `pg_proc.prosrc`);
  - toda carga em `replica` termina com `SELECT private.rebuild_member_hierarchy();`, e `private.member_hierarchy_drift()` precisa voltar vazia. Sem o recálculo, os carregados não têm linha e aparecem como "Sem liderança" com totais zero;
  - toda gravação que muda a árvore ou os totais pega a trava `members:leader-tree`: exclusiva para líder e sexo (as outras gravações de árvore esperam; uma troca de pastor com a igreja abaixo leva cerca de 300 ms), compartilhada para o resto. Edição de nome, telefone e endereço não pega a trava. a chave aparece em cinco funções (o pgTAP `e206_01_structure_grants` confere que é a mesma): não a mude num lado só;
  - um `INSERT` de várias linhas em `members` com os triggers ligados precisa vir com o líder antes do discípulo, senão falha com `hierarchy_update_failed`/`missing_row`. A carga roda em `replica`;
  - em `replica`, uma exclusão física deixa linha órfã na tabela (a FK em cascata não dispara), e a `member_hierarchy_drift()` não a lista;
  - depois de gravar membro ou célula, o front usa `refreshAfterMemberWrite`/`refreshAfterCellWrite` (`src/lib/query-refresh.ts`): descarta o cache das telas fechadas e recarrega a aberta, para nenhuma tela mostrar total ou G12 antigo.
- **Perfis e escopo (E2.02):**
  - **Três formas de cada escopo** (view, política e função de linha) mais as views de excluídos: mudou uma, mude todas. O cabeçalho da migration `e202_03_read` tem a tabela de predicados canônicos, e o pgTAP de paridade por persona (`e202_01_scope`) compara as três. A descida e a subida do escopo têm teste de equivalência.
  - `roles` e `role_permissions` não são lidas nem gravadas direto pelo front: a própria função vem de `my_access()`, as opções do cadastro de `role_options()`, a tela de Funções da `roles_view`, e a escrita é só por `save_role`/`delete_role`. A partir do E2.02 PR 6, `authenticated` só lê as duas tabelas com `view_roles` ou `manage_roles` e não tem nenhum privilégio de escrita nelas; e `members.role_id` **não tem SELECT por coluna** (o UPDATE e o INSERT continuam, sem RETURNING da coluna). Nunca leia `role_id` em `select` de `members`/`members_view` para outra pessoa.
  - Toda transação que mexe em `roles` precisa terminar com **exatamente uma** função padrão (constraint trigger adiado), inclusive a massa dos testes e a carga do E4.
  - Função nova `SECURITY INVOKER` chamada por trigger de `members` não pode ler `roles`, `role_permissions` nem `members.role_id` com o papel de quem grava: use os helpers *definer* (`default_role_id`, `can_assign_role`, `viewer_covers_role`). E `_del_raise` só tem EXECUTE para `postgres` e `service_role`: trigger INVOKER que recusa precisa levantar o erro direto ou ser *definer*.
  - A ordem dos triggers de `members` é alfabética e importa: o `zz_enforce_member_visible_after` precisa rodar depois do `sync_spouse_relationship_trigger` (caso André e Beatriz). Não renomeie esses triggers.
  - Permissão nova no enum: a Administrador a recebe sozinha; se for aposentar uma, tire-a de `active_permissions()` e do catálogo de `src/lib/access/permissions.ts`.
- **Relatórios (E2.11):**
  - `cell_reports` e `cell_report_participants` são gravados só pela `submit_cell_report` e pela `save_cell_report`. Fora delas (pgTAP, massas, SQL Editor, manutenção), a gravação exige `SET LOCAL mci.cell_report_write = 'on'` na transação, que dispensa as regras de lançamento e de edição (inclusive as de data), mas não o retrato, os `CHECK`s, o índice da semana e os triggers do E2.01 e do E2.08. A carga do legado roda em `replica`, onde a guarda não dispara, sem a marca.
  - Massas que lançam pela RPC ou pela tela precisam de célula cuja reunião da semana já passou (RN-06): nos E2E, `CellsWorld.meetingAlreadyHappened` põe a reunião hoje à 00:00. Relatórios de semanas passadas só com a marca.
  - "Agora" é `sp_local(now())`, o início da transação: uma chamada que começa às 20:59:59,9 vale como 20:59:59.
  - Na `cell_reports_view`, as colunas `cell_*` são os dados **atuais** da célula e as `snapshot_*` são o **retrato** do lançamento. Líder, G12 e escopo do relatório seguem o retrato; endereço, dia e horário, a célula atual.
  - Regras do relatório em três lugares: as funções `private.report_*`, `src/lib/cell-reports/*` e a tabela de casos `supabase/tests/fixtures/report-rules-cases.json`, de onde sai o pgTAP `e211_02_cases`; o Vitest `report-rules-cases-sync` quebra se divergirem. Mudou uma regra ou um limite, mude os três.
  - Relatório realizado do legado com tema ou oferta nulos não é salvo numa edição sem preencher o campo (`theme_required`/`offering_required`, mesmo sem tocá-lo): a decisão (corrigir no legado, preencher na carga ou aceitar) fica para o E4.06, com o PO.
- **Filtros de Membros (E2.07):**
  - Filtro novo da lista de Membros entra só como fragmento fixo em `private.member_filter_sql` (e na `member_filter_normalize`), com o valor por `USING`; nunca concatene valor no SQL dinâmico.
  - Nunca use `.order()` sobre a `members_list`: a ordem (nível, nome, id) é da RPC, e reordenar no PostgREST quebra a paginação estável.
  - Nomes no filtro de pessoa (Liderança) só pela `members_view` por id (`use-visible-member-names`); quem não volta é "Pessoa indisponível", sem nome nem id na tela, e nunca pela `member_names`.
  - E2E que interceptam a lista de Membros precisam casar também `rpc/members_list` (e `rpc/members_list_count`), e não só a `members_view`.
- **Lista e detalhe de Células (E2.10):**
  - Filtro novo de Células entra em `private.cell_filter_normalize` e `private.cell_filter_sql`, e só como fragmento fixo; o valor vai por `USING`, nunca concatenado.
  - A `cells_view` é o tipo de retorno da `cells_list`: um `DROP VIEW` exige recriar as duas RPCs, e todo `CREATE` ou `CREATE OR REPLACE` da view repete `WITH (security_barrier = true, security_invoker = false)`.
  - A `cells_list` devolve as linhas já na ordem da RN-13 do E2.10; o front não usa `.order()` nela. E2E que interceptam a lista de Células casam `rpc/cells_list` e `rpc/cells_list_count`.
  - Os relatórios do detalhe vêm só da `cell_recent_reports`; a visibilidade de relatório muda na `cell_reports_view` (e na view de excluídos e na política), nunca só na política.
  - Os `RETURNS TABLE` das RPCs do E2.10 aparecem no `types.ts` como não nulos, mas `offering`, as setas, `g12_level`, `is_pastor` e `gender` podem vir nulos: o front tipa pelo que trata (`CellRecentReport` em `src/lib/cells/detail.ts`), sem `as`.
  - O `chart.tsx` importa o Recharts inteiro: só por `React.lazy` (hoje, só o `CellEvolutionChart`). O `npm run build` deixa o Recharts num pedaço à parte.
  - `/cells/deleted` vem antes de `/cells/:id` no `App.tsx`, e o `canSeeRoute` deixa passar o detalhe para quem está logado (a lista `/cells` continua com a regra do menu).
  - Cartão de lista com link esticado (P81): as ações ficam em `AboveCardLink` (`relative z-10`), fora do link; um botão novo no cartão sem ele fica coberto pelo link.
- **Lista e consulta de Relatórios (E2.12):**
  - Filtro novo de Relatórios entra em `private.cell_report_filter_normalize` e `private.cell_report_filter_sql`, e só como fragmento fixo; o valor vai por `USING`, nunca concatenado. O E2.13 reusa o par sobre a `cell_reports_view` com o alias `v`.
  - A `cell_reports_view` é o tipo de retorno da `cell_reports_list`: um `DROP VIEW` exige recriar as duas RPCs, e todo `CREATE` ou `CREATE OR REPLACE` da view repete `WITH (security_barrier = true, security_invoker = false)` e põe colunas novas só no fim.
  - A `cell_reports_list` devolve as linhas já na ordem da RN-13 do E2.12; o front não usa `.order()` nela. E2E que interceptam a lista de Relatórios casam `rpc/cell_reports_list` e `rpc/cell_reports_list_count`.
  - `cell_visible`, `participants_count` e `search_text` da `cell_reports_view` só por id ou pela `cell_reports_list`: numa leitura sem filtro, são calculadas para todos os relatórios visíveis.
  - "Hoje" e as semanas na tela de Relatórios vêm da `server_weeks()`, nunca do relógio do aparelho.
  - Formulário aberto por cima de uma consulta com entrada no histórico: o `onClose` passa pelo `useReportEditEntry().closed()` (que tira a entrada), e o `closeRequest`/`onCloseRequestDeclined` vão no `CellReportDialog`; sem isso, o voltar fecha a consulta por baixo do formulário. Uma entrada que sobra sem o formulário (recarregar, avançar) é tirada na hora.
  - Com a consulta (um `Sheet` modal) aberta, o resto da página sai da árvore de acessibilidade: nos E2E, confira a lista ou o detalhe atrás depois de fechar a consulta.
- **Exportação e número da célula (E2.13):**
  - Os textos dos filtros da exportação estão em três lugares: `private.cell_report_export_labels`, `src/lib/cell-reports/filter-texts.ts` e `report-export-cases.json`. Mudou um chip de Relatórios, mude os três.
  - A carga em `replica` não roda o `zx_keep_cell_code`: a célula do legado fica com o `legacy_id` como número. Antes do cutover, confira `max(Cells.Id) < 10001` no legado; `private.cell_code_problems()` (`no_code`, `legacy_in_issued_range`) entra na reconciliação.
  - O `zx_keep_cell_code` está na ordem dos triggers BEFORE de `cells`: os pgTAP que conferem essa ordem (`e208_02`, `e4_*`) citam o nome.
  - Mudou `toSearchPatterns` (`src/lib/search.ts`), mude também `private.cell_report_export_search_patterns` e os casos `search_patterns` de `report-export-cases.json`: o Vitest e o `e213_02` quebram se divergirem.

## Matriz de paridade

Legenda: ✅ feito · 🟡 parcial · ❌ falta

| Feature ou regra do legado | No novo | Status |
|---|---|---|
| Login por e-mail ou celular | e-mail, CPF ou celular, pela função `sign-in` (limite de tentativas e Auditoria no servidor, E1.04) | ✅ |
| Papéis e escopo por ministério | funções configuráveis e três semeadas (Administrador, Líder e Membro); escopo do legado (si, cônjuge, G12 e cônjuge do G12, com as descendências; pastores; célula pelo líder, timóteo ou anfitrião atuais, relatório pelos registrados nele, E2.11 PR 1) na leitura e na escrita, no banco (E2.02, aceito em 2026-11-25) | ✅ |
| CRUD de membros | sim; com as validações do legado no banco (E2.04) e quem cadastrou e quem alterou, com o momento, no próprio registro (membros, células e relatórios), gravados pelo banco em todo caminho e mostrados no registro aberto com "Ver histórico"; Auditoria imutável, com prazo de guarda e paginada no servidor (E2.05, aceito em 2026-11-27) | ✅ |
| Troca de senha de outro membro | redefinição assistida no banco (E2.03, aceito em 2026-11-26): quem tem "Redefinir Senha de Membros" (a Líder passa a ter) gera uma senha temporária de 7 dias para um membro visível, não excluído, com conta e de função coberta, nunca para si mesmo; o membro troca a senha no próximo login (troca obrigatória, sem ler nem gravar nada antes, nem pela API) e qualquer um troca a própria com a senha atual; política de senha, limites e Auditoria no servidor; as contas com a senha inicial `123456` foram marcadas para a troca. A `change-member-password` saiu | ✅ (a mais que o legado: senha gerada pelo sistema, troca obrigatória e política; não há recuperação por e-mail, E1.07) |
| Exclusão lógica de membros, células e relatórios | banco e telas (E2.01, aceito em 2026-11-25): exclusão por RPC, listas de excluídos, restauração, consulta do relatório de célula excluída, aviso no cadastro com dados de excluído e encerramento da sessão do excluído; unicidade de e-mail, celular e CPF só entre não excluídos (DEL-04, índices do E2.04) | ✅ |
| Validações de membro: nome e sobrenome, e-mail ou celular obrigatório, e-mail e celular únicos, CPF válido, líder obrigatório, sem ciclos | no banco, para todo caminho de gravação (E2.04, aceito em 2026-11-25): nome e sobrenome, sexo, e-mail, celular ou CPF como identificador, unicidade dos três entre não excluídos, CPF e e-mail válidos, situação de liderança e líder obrigatório, sem ciclos em qualquer profundidade, nascimento e batismo; formulário com os erros no campo | ✅ |
| Cônjuge simétrico | trigger | ✅ |
| Campos computados: árvore de liderança, G12, líder direto | cadeia, nível e G12 no banco (`private.member_hierarchy`), na mesma transação da gravação e sem limite de profundidade; Membros mostra nível, liderança (G12 / líder) e totais, e Células o líder com o nível e o G12 (E2.06, aceito em 2026-11-25). O caminho em texto não aparece em tela, como no legado | ✅ (o filtro por liderança e por nível é do E2.07) |
| Recalcular o nível dos descendentes quando o líder muda | a troca de líder, da marca de pastor ou de "sem liderança" recalcula a descendência inteira na mesma operação, com trava da árvore contra gravações simultâneas (E2.06) | ✅ |
| Totais de discípulos e de células | na mesma operação, para todos os de cima em qualquer profundidade; células divididas pelo sexo do líder (E2.06) | ✅ (conta só ativos, D2; a contagem passa pelo inativo) |
| Filtros de membros: liderança, bairro, cidade, situação, possui liderança, batizado, nível, vínculo celular, data de cadastro | os nove filtros na lista de Membros, no banco e dentro do escopo (`members_list`), com múltipla escolha em Liderança (qualquer nível), Situação de liderança, Nível e Vínculo celular, estado na URL e ordem por nível e nome; vínculo celular só por célula ativa e relatório realizado nos últimos 30 dias, a mesma regra do card "Sem Vínculo Celular"; no "Novo membro", o Líder já vem com quem cadastra (E2.07, aceito em 2026-11-27) | ✅ |
| CRUD de células | sim; só com as permissões de célula e no escopo (E2.02). Regras do legado no banco, para todo caminho de gravação (E2.08, aceito em 2026-11-26): líder, timóteo e anfitrião obrigatórios (D4), dia e horário obrigatórios e sem padrão, tipo só Evangelística, Discipulado ou Macrocélula. A mais que o legado: situação ativa ou inativa (a célula nova sempre ativa; a inativa fica fora dos totais e não recebe relatório novo, mas mantém os que tem) e o endereço do anfitrião com a máscara de dados sensíveis. Formulário com os erros no campo, CEP e endereço a partir do anfitrião | ✅ |
| Filtros de células: G12, endereço, tipo, dia, situação do relatório, data de cadastro | os filtros na lista de Células, no banco e dentro do escopo (`cells_list`): Líder e G12 (por pessoa, com múltipla escolha, inclusive a célula do próprio G12), rua, bairro e cidade sem acento, tipo, dia da semana, situação ativa ou inativa, situação do relatório (as opções do E2.09) e data de cadastro, com estado na URL; cada card de células do Dashboard tem o equivalente na lista (o clique é do E2.14). Detalhe da célula com endereço próprio: pessoas, reunião, endereço, situação do relatório, os 3 últimos relatórios com a comparação com o anterior, a evolução dos 10 últimos (gráfico e tabela) e "Ver todos os relatórios", que abre Relatórios com o filtro Célula (E2.10, aceito em 2026-11-27) | ✅ (o detalhe mostra 3 relatórios, e o legado até 10) |
| Situação do relatório por célula (em dia, pendente, atrasado de 1 a 4+ semanas) | calculada no banco a cada consulta (E2.09, aceito em 2026-11-26): Enviado (Célula realizada ou Não houve célula), Ainda não ocorreu, Pendente (1 hora depois do horário da célula, horário de Brasília) e as semanas anteriores sem relatório (1, 2, 3 e 4 ou mais); célula inativa ou excluída sem situação. Na lista de Células (cartões e tabela), com a legenda | ✅ (a mais que o legado: a semana em que a célula não estava cadastrada, ativa e não excluída no prazo não conta, "Conta a partir da próxima semana"; desde o E2.10, também no filtro e no detalhe da célula) |
| Lançamento de relatório | lançamento e edição numa chamada só, no banco (`submit_cell_report`, `save_cell_report`): relatório, retrato, participantes e Auditoria juntos, envio repetível sem gravar outro relatório e escrita direta fechada; quem lança, edita e exclui, com escopo (D3, E2.02). Formulário único em Relatórios, Células e Dashboard, em tela cheia no celular, que confere a célula antes de preencher (E2.11, aceito em 2026-11-27) | ✅ (a lista com filtros e atalhos é do E2.12, e a exportação, do E2.13) |
| Regras do relatório: semana atual, sem data futura, um por semana, depois do horário da célula, justificativa quando não houve | no banco, para todo caminho (E2.11): sem data e horário futuros, semana atual só no lançamento (a edição muda a data só dentro da semana do relatório), um por semana, não antes do dia e do horário da reunião da semana, tema e oferta obrigatórios na célula realizada, motivo obrigatório e a reunião da semana como data em "Não houve célula"; oferta de R$ 0,00 a R$ 999.999,99 | ✅ |
| Líder, timóteo e anfitrião como participantes automáticos | entram sozinhos no lançamento de célula realizada, sem duplicar, mostrados e contados no formulário antes do envio, e não saem na edição (E2.11) | ✅ |
| Snapshot de líder, anfitrião, timóteo e tipo no relatório | retrato gravado pelo banco em todo lançamento, preenchido nos relatórios existentes, imutável (a célula do relatório não muda) e usado no escopo; a lista de Relatórios e o "Ver relatório" mostram as pessoas registradas (E2.11, aceito em 2026-11-27) | ✅ |
| Relatórios por período e atalhos para a semana atual, passada e retrasada | lista de Relatórios filtrada no banco e dentro do escopo (`cell_reports_list`): Líder e G12 pelo retrato (até 10 pessoas cada, o G12 inclui os relatórios do próprio G12), Período, Tipo registrado, Reunião (realizada ou não), Célula e busca pelo líder registrado e pelo tema, com estado na URL; atalhos "Esta semana", "Semana passada" e "Semana retrasada" na própria tela, pelas datas do servidor; consulta "Ver relatório" em toda linha e nos últimos relatórios do detalhe da célula, com participantes e visitantes pelo nome, para todos que veem o relatório; o equivalente de cada número de relatórios do Dashboard (E2.12, aceito em 2026-12-04) | ✅ |
| Exportação dos relatórios para Excel | "Exportar para Excel" na lista de Relatórios, com os filtros aplicados e período obrigatório em semanas completas (até 13, até a semana atual): uma linha por célula em cada semana (relatório visível, ou célula visível sem relatório nas semanas que contam, com "Relatório não enviado" ou "Ainda não ocorreu"), ordenada por semana, G12 e líder; "Célula #" (o Id do legado ou um número dado pelo servidor), colunas "Semana" e "Célula excluída" e a aba "Informações"; só o que a pessoa vê, sem dado sensível; permissão própria "Exportar Relatórios de Células" (Administrador e Líder) e um evento "Exportação" na Auditoria a cada planilha entregue (E2.13, aceito em 2026-12-04) | ✅ (textos da Situação novos, sem o ponto final do legado: diferença esperada na homologação) |
| Dashboard semanal com cards clicáveis (novos membros e células da semana, visitantes, pendentes) | números calculados no banco, no escopo de cada um: esta semana (relatórios enviados, células com relatório pendente pela situação do E2.09, visitantes só de célula realizada, células não realizadas, novos membros e novas células, inativos inclusive), gráfico realizadas × não houve × pendentes, geral (membros, situação, batismo, sem liderança, sem vínculo celular e células ativas por tipo, com Macrocélulas) e o ranking dos casais G12; cada número maior que zero, parte do gráfico e linha do ranking abre a lista com o mesmo total, para quem tem a lista; cards com zero escondidos, salvo os cinco principais; pendentes em amarelo de aviso (E2.14, aceito em 2026-12-04) | ✅ (a mais que o legado: Macrocélulas, células não realizadas e o clique no gráfico e no ranking; pendentes em amarelo, e não em vermelho) |
| Árvore de ministérios (casais) | sim, calculada no banco (E1.08); começa no topo do escopo (MIN-02, E2.15 no E2.02); cada nó mostra o nível da posição e os totais do casal sem dupla contagem, e o cônjuge que está abaixo do outro aparece como referência (E2.06) | ✅ |
| Changelog (`/last-changes`) | não existe | — não será replicado (3.9 do `docs/migracao.md`) |

Ao fechar um item, atualize esta tabela. As regras detalhadas de cada item estão na seção 3 de `docs/migracao.md`.

## Features futuras (não existem em nenhum dos dois)

### Consolidação
Quando alguém visita uma reunião **na igreja** (não numa célula), os dados da pessoa são cadastrados como **potencial membro**, e não como membro. A ideia é usar **a mesma tabela `members`**, com uma flag que identifica o consolidado. Ao implementar:
- A flag precisa entrar em **todas** as contagens, listagens, triggers de stats e políticas RLS que já existem (dashboard, ministérios, total de discípulos, sem vínculo celular etc.), senão os números de membros ficam inflados.
- Preveja a conversão de consolidado para membro: só a flag muda e o histórico é preservado.
- Hoje os visitantes de célula são só nomes livres em `cell_reports.visitors`. Avalie se eles devem virar registros consolidados.
- Quem consolida, quais são as etapas e como é o acompanhamento ainda não está definido. Pergunte antes de modelar.

### Eventos
Spec em [`docs/specs/eventos.md`](docs/specs/eventos.md) (Negócio e UX fechados em 2026-12-05; solução técnica e tarefas escritas, com 15 dúvidas do architect para o usuário), com as regras e as decisões `D-EVT-`. A implementação só começa depois da fase 7. Em resumo: item "Eventos" abaixo de Dashboard (rota `/church-events`; a Auditoria continua em `/events`); três eventos pré-definidos (Universidade da Vida, Meu Encontro com Jesus, Capacitação Destino) e eventos criados por quem tem `manage_events` (função semeada "Criador de eventos" = Líder + essa permissão); inscrição própria (revisa e salva o cadastro) ou de outra pessoa (vira potencial membro, com a marca de consolidado); pagamento comum pelo Mercado Pago (Pix e cartão, taxa somada, até 3 parcelas acima de R$ 40,00) com comprovante de número único; a inscrição alimenta as turmas das Escolas (D-EVT-2).

### Escolas
Spec fechado em [`docs/specs/escolas.md`](docs/specs/escolas.md), com as regras `ESC-` e as decisões `D-ESC-`. A implementação só começa depois da fase 7 do `docs/migracao.md`. Em resumo:
- A escola tem uma lista de aulas e pode exigir outras escolas como pré-requisito. A turma copia as aulas da escola e tem período, professores (membros), material em texto e alunos: membros ou, desde a D-EVT-2, potenciais membros vindos de uma inscrição confirmada em Eventos.
- A chamada de cada aula é lançada pelo gestor ou pelo professor da turma e é só informativa. A aprovação é manual e gera **uma única certificação por membro e escola**, exibida em "Escolas concluídas" no cadastro, no mesmo escopo de Membros.
- Permissão nova `manage_schools` ("Gerenciar escolas"), que vale para a igreja toda. As escritas são só por RPC, e a exclusão é lógica.

## Migração de dados (legado → Supabase)

O plano completo está em **[`docs/migracao.md`](docs/migracao.md)**:
- pré-requisitos no novo;
- regras a replicar, com IDs (`AUT-`, `MEM-`, `HIE-`, `CEL-`, `REL-`, `DSH-`, `MIN-`, `DEL-`);
- decisões (`D1`…`D10`);
- mapeamento campo a campo;
- contas, perfis e senhas;
- roteiro de cutover.

Use esses IDs nos specs e nos testes. Em resumo:
- A origem é o **MySQL de produção** do legado (`Members`, `Addresses`, `Cells`, `Reports`, `ReportMembers`).
- Carga ELT: cópia bruta para o schema `legacy` (fora da API) → SQL de transformação idempotente com `legacy_id` → backfill → validação.
- **Senhas:** o legado guarda MD5 sem salt, que o Supabase Auth não importa. O plano é a migração transparente no primeiro login: uma Edge Function confere o MD5 guardado em `private.legacy_credentials` e grava a senha no Auth. Não há prazo (D6): a senha antiga vale até o primeiro login de cada usuário.

## Problemas conhecidos

Problemas do `mci-connect`. Corrija quando estiver mexendo no código em volta.

- A `reset_member_password` grava uma linha "Sem permissão" na Auditoria a cada tentativa de quem não tem a permissão, sem limite (decisão do usuário no E2.03, 2026-11-25).
- O INSERT direto em `members` por quem tem "Criar Membro" aceita qualquer `auth_user_id` que não seja o próprio (backlog 8 do E2.02; o E2.04 não fechou). Só uma conta sem cadastro poderia ser vinculada. Correção proposta: no INSERT, `auth_user_id IS NULL OR auth_user_id = id` (a `create-user-admin` e a carga do E4.08 já usam o id do membro na conta).
- Trocas de líder e de sexo pegam a trava exclusiva `members:leader-tree` até o *commit* (E2.06): as outras gravações que mexem na árvore esperam. Com 20 mil membros, a troca de quem tem 120 abaixo leva 5,5 ms; a de um G12 com 2 mil abaixo, 25 ms; a de um pastor com a igreja abaixo, cerca de 300 ms.
- Contraste dos tokens globais de tema (`src/index.css`, axe no E1.04 e no E2.02): no escuro, o `--primary` com o texto do botão (2,97:1), que desde o E2.06 também atinge o crachá "Pastor"/"Pastora" (`LevelBadge`), e o `--destructive` (texto de erro) sobre o fundo (cerca de 1,9:1, revisão de UI do E2.07); no claro, o `--accent` em *hover* (2,97:1), o `--secondary` (2,97:1) e o `--muted-foreground` sobre `--muted` (4,34:1).
- Na lista de Relatórios, a região de resultado da exportação ocupa espaço mesmo vazia (sugestão 7 da revisão de UI do E2.16).
- O pgTAP `e211_03_submit` (asserções 47, 48, 66 e 67) falha só no primeiro minuto da semana (domingo, de 00:00:00 a 00:00:59, horário de Brasília), porque a célula C6 da massa se reúne no domingo às 00:01. Fora desse minuto, passa.
