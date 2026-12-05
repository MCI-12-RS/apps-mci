# Eventos e inscrições

> Status: Negócio e UX escritos (implementação depois da fase 7, D-EVT-1). Slug: `eventos` · Paridade com o legado: não
> Pendência: só a P-EVT-22 (taxa no dízimo e na oferta), que não afeta Eventos.

## Negócio
_Seção do `product-owner`. Escrita e fechada em 2026-12-05, com o pedido e as decisões do usuário._

### Contexto e objetivo
Inscrições com pagamento pelo app, começando pelos três eventos da Escada do Sucesso: **Universidade da Vida**, **Meu Encontro com Jesus** e **Capacitação Destino**. Quem tem a permissão cria outros eventos. O membro inscreve a si ou outra pessoa, paga por Pix ou cartão e recebe um comprovante com número único.

A página de pagamento é **comum** a inscrições, compras (Recursos G12, G12 Café), dízimos e ofertas. Aqui só o contrato comum (RN-21 a RN-23).

A inscrição é a porta de entrada das Escolas (D-EVT-2). Quem não é membro entra como **potencial membro** (D-EVT-4), o mínimo da Consolidação de que Eventos precisa (RN-14, RN-15). O spec de Escolas foi ajustado em 2026-12-05 (D-ESC-6, ESC-04, ESC-11, ESC-12, ESC-25, ESC-29, ESC-30, ESC-33, Fora de escopo).

### Termos
- **Evento**: o que aparece em Eventos. **Pré-definido** (os três acima, sempre presentes) ou **criado** por quem tem "Gerenciar eventos".
- **Edição**: uma ocasião do evento que recebe inscrições. Um pré-definido pode ter várias abertas ao mesmo tempo (ex.: Encontro de homens e de mulheres); o evento criado é uma edição só.
- **Inscrição**: liga o **inscrito** a uma edição; feita pelo **inscritor** (membro logado, talvez o próprio).
- **Potencial membro**: pessoa cadastrada em `members` com a marca de consolidado, sem conta de acesso.
- **Comprovante**: o voucher da inscrição ou da compra, com número único.

### Decisões
| # | Tema | Decisão | Origem |
|---|---|---|---|
| D-EVT-1 | Cronograma | Só o spec agora; a implementação entra na fila depois da fase 7 do `docs/migracao.md`, como Escolas. | usuário (2026-12-05) |
| D-EVT-2 | Escolas | O evento é a porta de entrada (inscrição e pagamento). Depois, o gestor transforma os inscritos em alunos da turma. Quem não é membro passa a existir como potencial membro, que pode ser aluno. | usuário (2026-12-05) |
| D-EVT-3 | Pagamento | **Mercado Pago**, com Pix e cartão. A taxa do provedor é **somada ao valor** pago pela pessoa (no dízimo e na oferta: P-EVT-22) e muda com o meio; os juros do parcelamento ficam com o comprador. Parcelamento em **até 3 vezes, só quando o valor (sem a taxa) passa de R$ 40,00**; dízimo e oferta nunca parcelam. Conta no **CNPJ da igreja**, com acesso só da tesouraria. O app nunca vê dados de cartão. A confirmação vem do aviso automático do provedor (*webhook*), e só então sai o comprovante. | usuário (2026-12-05) |
| D-EVT-4 | Terceiros | A pessoa inscrita por outra vira potencial membro em `members`, com a marca de consolidado, que entra em todas as contagens, listas, totais e políticas. | usuário (2026-12-05) |
| D-EVT-5 | Nome e rota | Na tela, "Eventos", na rota `/church-events`. A Auditoria fica em `/events` (e a tabela `events` é dela), e os textos dela trocam "evento(s)" por "registro(s)". | usuário (2026-12-05) |
| D-EVT-6 | Quem administra | Permissão nova "Gerenciar eventos", atribuída por função (E2.02, RN-16 e RN-18), sem nomes fixos. Nova função semeada **"Criador de eventos"** = todas as permissões da Líder (RN-16 do E2.02) mais "Gerenciar eventos", para as cinco pessoas indicadas; quem é Administrador já tem a permissão. | usuário (2026-12-05) |
| D-EVT-7 | Jovens | Público "Jovens" = de 14 a 35 anos, pela data de nascimento, na data de início do evento, com 14 e 35 incluídos (quem faz 36 até o início não entra). | usuário (2026-12-05) |
| D-EVT-8 | Recomendações do PO | Aprovadas as recomendações das antigas P-EVT-03, 04, 06 a 12 e 14 a 19, já escritas nas RNs (as que citam D-EVT-8). | usuário (2026-12-05) |
| D-EVT-9 | Inativo e Escolas | O membro inativo se inscreve, mas não é matriculado na turma até ser reativado (ESC-12). | usuário (2026-12-05) |
| D-EVT-10 | Pré-requisito | Na edição ligada a uma escola, os pré-requisitos dela (ESC-04) são conferidos também na inscrição. | usuário (2026-12-05) |

### Personas e permissões
| Persona | Quem é | O que faz |
|---|---|---|
| G Gestor de eventos | função "Criador de eventos" (hoje: Matheus Colares, Letícia Colares, Rafael Alves, Samuel Colares e Magda Colares) ou outra com "Gerenciar eventos" | tudo de M; cria e mantém eventos e edições; vê e cancela as inscrições da igreja toda |
| A Administrador | função `is_system` | recebe a permissão no banco, como toda permissão nova (RN-16 do E2.02) |
| M Membro logado | qualquer função | vê os eventos, inscreve a si e outros, paga |
| T Terceiro | inscrito por M; membro existente ou potencial membro | não entra no app pela inscrição |

### Histórias
- Como membro, quero me inscrever revisando meus dados, ou inscrever outra pessoa, e pagar pelo app, para receber o comprovante sem ir à secretaria.
- Como gestor de eventos, quero abrir edições, criar eventos e ver quem pagou, para organizar o evento e a turma.

### Regras de negócio
"Agora" e "hoje" seguem o horário de Brasília. Recusas de permissão: 42501, sem gravar nada, também pela API.

| ID | Regra | Origem |
|---|---|---|
| RN-01 | **Menu e página.** Item "Eventos" logo abaixo de Dashboard, para todo usuário logado (sem permissão própria). A página mostra os três pré-definidos sempre, primeiro e nessa ordem, e depois os eventos criados com inscrições abertas, pela data. Pré-definido sem edição aberta aparece com "Inscrições em breve" e sem botão de inscrição. | usuário (2026-12-05); D-EVT-8 |
| RN-02 | **"Gerenciar eventos".** Permissão nova, da igreja toda, configurável em Funções. Sem ela: o botão "Criar evento" não aparece, e criar, editar, cancelar ou excluir evento ou edição, ver ou cancelar inscrição de outros é recusado. | usuário (2026-12-05); D-EVT-6 |
| RN-03 | **Pré-definidos.** Os três existem sempre, não são excluídos nem renomeados e têm identidade visual própria (UX, depois). O gestor edita a descrição e abre edições, várias ao mesmo tempo se quiser, com data e hora, local, público, valor (R$ 0,00 = gratuito), vagas (vazio = sem limite), prazo (vazio = até o início) e, na Universidade da Vida, no Encontro e na Capacitação Destino, a escola ligada (opcional). | usuário (2026-12-05); D-EVT-8 |
| RN-04 | **Criar evento.** Título, data e hora (futuras), descrição e público obrigatórios; imagem opcional. Valor, vagas e prazo como na RN-03. É uma edição só e segue o mesmo fluxo de inscrição (RN-06 a RN-20). | usuário (2026-12-05); D-EVT-8 |
| RN-05 | **Imagem.** Mesmo padrão de proporção, tamanho e qualidade das imagens dos pré-definidos (fixado na UX). Sem imagem, o evento usa uma imagem padrão. Arquivo fora do padrão é recusado com o motivo. | usuário (2026-12-05); D-EVT-8 |
| RN-06 | **Público.** Uma opção: Homens (inscrito do sexo M), Mulheres (F), Jovens (14 a 35 anos no início do evento, D-EVT-7), Igreja (inscrito precisa ser membro, não potencial membro) ou Igreja e Convidados (membro ou potencial membro). O público restringe **o inscrito**, não quem vê: todo logado vê todos os eventos (uma mulher inscreve o marido num evento de homens). Inscrito fora do público é recusado: "Esta inscrição é só para {público}." | usuário (2026-12-05); D-EVT-7, D-EVT-8 |
| RN-07 | **Quando aceita inscrição.** Só em edição aberta, não cancelada nem excluída, antes do prazo (sem prazo: até o início) e com vaga. Sem vaga: "Vagas esgotadas.". Com duas pessoas disputando a última vaga, só uma entra. Na edição ligada a uma escola, o inscrito precisa ter as certificações exigidas por ela (ESC-04); senão: "Para esta inscrição, é preciso ter concluído: {escolas}." | usuário (2026-12-05); D-EVT-8, D-EVT-10 |
| RN-08 | **"Minha inscrição".** Mostra para revisão nome, sexo, nascimento, CPF, celular, telefone, e-mail e endereço do próprio cadastro; o ministério (G12), só para leitura. Ao continuar, o que mudou é salvo no cadastro como em "Editar meus dados" (regras do E2.04 e limite de `edit_own_data`: liderança, batismo, situação e função não aparecem). Recusa: erro no campo, com o texto do E2.04, e a inscrição não avança até corrigir ou desfazer. Sem `edit_own_data`, os dados ficam só para leitura e a inscrição segue com o cadastro como está. | usuário (2026-12-05); E2.02, E2.04 |
| RN-09 | **Dados exigidos do inscrito.** Todo inscrito precisa ter nome e sobrenome, sexo, data de nascimento e CPF válido. Em "Minha inscrição", quem não tem algum deles preenche ali (e fica salvo no cadastro, RN-08). | usuário (2026-12-05); D-EVT-8 |
| RN-10 | **"Outra pessoa".** Obrigatórios: nome completo, data de nascimento, sexo, CPF e ministério (RN-11). Opcionais: rua, número, bairro, cidade e telefone (celular). Formatos e mensagens do E2.04 (RN-02, RN-06, RN-07, RN-15). Depois vem a página de revisão e, por fim, o pagamento. | usuário (2026-12-05); sexo: D-EVT-8 |
| RN-11 | **Ministério do terceiro.** Escolhido numa lista com os casais G12 (só nomes) e, em "Igreja e Convidados", a opção "Convidado (sem ministério)". Só informativo: fica na inscrição e não define o líder. | usuário (2026-12-05); D-EVT-8 |
| RN-12 | **Célula do terceiro.** "É vinculado a uma célula?" (Não, por padrão). Com Sim, o inscritor escolhe o líder numa lista só com os nomes dos líderes de células ativas e digita a rua e o bairro, comparados sem acento nem maiúsculas com as células ativas e não excluídas desse líder; com mais de uma, pede o número. Resposta só "Célula confirmada" ou "Não encontramos esta célula", sem nenhum dado de célula fora do escopo de quem inscreve. Não encontrada não impede: a inscrição fica "Célula não confirmada" para o gestor. | usuário (2026-12-05); D-EVT-8 |
| RN-13 | **CPF já cadastrado.** Comparação da RN-09 do E2.04. Cadastro não excluído (membro ou potencial): a inscrição vai para ele, os dados digitados não o alteram e nada dele aparece; aviso "Esta pessoa já tem cadastro na igreja. A inscrição será feita nele." O próprio CPF: "Para se inscrever, use Minha inscrição." CPF de cadastro excluído: "Não foi possível usar este CPF. Procure a secretaria da igreja."; quem restaura é a Administrador (DEL-09). | usuário (2026-12-05); D-EVT-8 |
| RN-14 | **Potencial membro.** CPF sem cadastro: quando a inscrição é confirmada (RN-17), o sistema cria o cadastro com a marca de consolidado, os dados digitados, sem conta de acesso e na situação "sem liderança" do E2.04 (RN-11). Ele passa pelas regras do E2.04 (CPF único entre os não excluídos). É o único jeito de quem não tem "Criar Membro" gerar um cadastro, e só por esta inscrição. Antes da confirmação, os dados ficam só na inscrição. Só o gestor de eventos, o gestor de escolas (ESC-29, ESC-30) e a Administrador o veem; ele pode ser aluno (D-EVT-2) e vira membro só pela futura Consolidação. | D-EVT-4, D-EVT-8 |
| RN-15 | **Potencial membro fora dos números.** Não aparece em Membros, nos seletores de pessoa, no Dashboard (inclusive "sem liderança" e "sem vínculo celular"), nos totais, na árvore de Ministérios, nos filtros nem na exportação, e não entra no escopo de ninguém. Aparece só nas inscrições (RN-25, RN-26) e, depois, nas Escolas (D-EVT-2). | CLAUDE.md (Consolidação); D-EVT-4 |
| RN-16 | **Uma inscrição por pessoa e edição.** No máximo uma inscrição "Aguardando pagamento" ou "Confirmada" do mesmo inscrito na mesma edição. Se é do mesmo inscritor e aguarda pagamento, o app retoma o pagamento; senão: "Esta pessoa já está inscrita neste evento." | usuário (2026-12-05); D-EVT-8 |
| RN-17 | **Estados da inscrição.** Aguardando pagamento → Confirmada (RN-22), Expirada (30 minutos no Pix, com a cobrança expirando junto) ou Cancelada (inscritor ou gestor) · Confirmada → Cancelada (só o gestor, com a devolução feita no painel do Mercado Pago e registrada no app). Aguardando e Confirmada ocupam vaga; Expirada e Cancelada liberam. Pagamento que chegar depois de expirada confirma se houver vaga; sem vaga, o gestor devolve. Gratuito vai direto para Confirmada. | usuário (2026-12-05); D-EVT-8 |
| RN-18 | **Declaração do inscritor.** Em "Outra pessoa", o inscritor marca "Tenho autorização desta pessoa para informar os dados dela à igreja." para continuar. Menor de 18 anos só é inscrito por quem marca também "Sou o responsável por esta pessoa." Os dados do terceiro servem só à inscrição e ao acompanhamento pela igreja. | usuário (2026-12-05); D-EVT-8 |
| RN-19 | **Casal.** A inscrição é individual: cada cônjuge tem a sua, e o cônjuge é inscrito por "Outra pessoa" (o CPF leva ao cadastro dele, RN-13). | usuário (2026-12-05); D-EVT-8 |
| RN-20 | **Inativo e pastor.** Inativo se inscreve e é inscrito, sem mudar de situação, mas não é matriculado na turma até ser reativado. Pastor só gerencia com a permissão. | usuário (2026-12-05); D-EVT-8, D-EVT-9 |
| RN-21 | **Pagamento comum.** Uma página para inscrição, compras (Recursos G12, G12 Café), dízimo e oferta, pelo Mercado Pago: Pix, crédito à vista ou crédito em até 3 parcelas. Parcela só inscrição ou compra de valor (sem a taxa) acima de R$ 40,00; R$ 40,00 exatos, dízimo e oferta, não. A taxa do meio é somada ao valor, e os juros do parcelamento ficam com o comprador: antes da escolha, a tela mostra o total de cada meio. Valor, taxa e total vêm do servidor, nunca do app; dízimo e oferta têm valor digitado (maior que zero). O pagador é o membro logado; sem CPF no cadastro, ele o informa no pagamento, e o CPF fica salvo no cadastro (RN-08). | usuário (2026-12-05); D-EVT-3, D-EVT-8; taxa no dízimo e na oferta: a confirmar (P-EVT-22) |
| RN-22 | **Confirmação.** Só o aviso do Mercado Pago, conferido pelo servidor (inclusive o total cobrado), confirma; o retorno da tela não basta. Até lá: "Aguardando confirmação do pagamento". Aviso repetido não gera outro comprovante. Recusado: a inscrição segue aguardando, com nova tentativa. | D-EVT-3 |
| RN-23 | **Conclusão e comprovante.** Confirmado o pagamento: "Concluído com sucesso". Inscrição e compra mostram o comprovante: número (RN-24), evento e edição (ou compra), inscrito, valor pago, forma de pagamento e data, reaberto em "Minhas inscrições". Dízimo e oferta: só a mensagem. | usuário (2026-12-05) |
| RN-24 | **Número único.** Cada inscrição e cada compra confirmada recebe um número que nunca se repete nem é reaproveitado, nem depois de cancelada, no formato prefixo do tipo, ano e sequência: `INS-2027-000123` (inscrição), `REC-` (Recursos G12), `CAF-` (G12 Café). | usuário (2026-12-05); D-EVT-8 |
| RN-25 | **Minhas inscrições.** O membro vê as inscrições que fez e as feitas para ele por outra pessoa, com estado, número e comprovante, e cancela as que aguardam pagamento. Não vê inscrições de outros. | usuário (2026-12-05); D-EVT-8 |
| RN-26 | **Inscrições para o gestor.** Por edição, da igreja toda: inscrito, inscritor, estado, valor, número, ministério e célula informados ("Célula não confirmada"). CPF só com "Ver Dados Sensíveis" (E1.08). | usuário (2026-12-05); D-EVT-8 |
| RN-27 | **Exclusão lógica.** Eventos criados, edições e inscrições seguem DEL-01 e DEL-02; os pré-definidos não são excluídos. Evento ou edição com inscrição Aguardando ou Confirmada não é excluído (mensagem: cancele as inscrições antes). Pagamentos e comprovantes não são excluídos. Inscrição confirmada de membro excluído continua ocupando a vaga e aparece ao gestor com "Cadastro excluído". | D1, DEL-01, DEL-02; D-EVT-8 |
| RN-28 | **Auditoria** (E2.05). Evento e edição (criação, alteração, cancelamento, exclusão); inscrição e cada mudança de estado; pagamento confirmado, recusado e estornado; potencial membro criado (autor: o inscritor); cadastro alterado por "Minha inscrição" (autor: o próprio). CPF segue a máscara de dados sensíveis. | E2.05; D-EVT-3 |

### Critérios de aceite
- **RN-02** Dado um membro sem "Gerenciar eventos", quando ele cria um evento pela API, então recebe 42501 e nada é gravado.
- **RN-06** Dado um evento "Homens", quando uma mulher inscreve o marido (M), então a inscrição segue; quando inscreve a si mesma, então é recusada com "Esta inscrição é só para homens.".
- **RN-06** Dado um evento "Jovens" que começa em 10/03/2027, quando o inscrito faz 36 anos em 10/03/2027, então é recusado; quando faz 14 anos nesse dia, então segue.
- **RN-21** Dada uma inscrição de R$ 40,00, quando a pessoa escolhe o meio, então o parcelamento não é oferecido; de R$ 40,01, então são oferecidas até 3 parcelas, com o total de cada opção (taxa e juros) antes da escolha.
- **RN-07** Dada uma edição com 1 vaga, quando duas inscrições chegam ao mesmo tempo, então só uma fica "Aguardando pagamento" e a outra vê "Vagas esgotadas.".
- **RN-07** Dada uma edição ligada à Capacitação Destino, que exige a Universidade da Vida, quando o inscrito (membro ou potencial membro) não tem essa certificação, então a inscrição é recusada antes do pagamento.
- **RN-12** Dado um inscritor do ministério A, quando informa um líder e um endereço de célula do ministério B, então vê só "Célula confirmada" ou "Não encontramos esta célula", sem nenhum dado da célula.
- **RN-14** Dado um CPF sem cadastro, quando a inscrição expira sem pagamento, então nenhum potencial membro é criado; quando é confirmada, então o potencial membro existe, sem conta e "sem liderança".
- **RN-22** Dado um aviso de pagamento repetido pelo provedor, quando chega a segunda vez, então a inscrição continua com um só comprovante e um só número.

### Fora de escopo
- Identidade visual de cada pré-definido: UX, depois.
- Recursos G12, G12 Café, dízimos e ofertas como features (catálogo, estoque, relatórios financeiros, recibo). A oferta paga pelo app não entra na oferta do relatório de célula.
- Matrícula na turma: regras no spec de Escolas (ESC-11).
- Consolidação além do mínimo (RN-14, RN-15).
- Reembolso pelo app, lotes de preço, cupons, lista de espera, check-in, hospedagem e equipes do Encontro, notificações e inscrição sem login.

### Perguntas em aberto
Eventos não depende de nenhuma. A pergunta abaixo vale só para dízimo e oferta.

- **P-EVT-22, taxa no dízimo e na oferta.** A taxa do Mercado Pago é somada ao que a pessoa paga ou descontada do que a igreja recebe? O usuário vai verificar. **Recomendo** descontar do que a igreja recebe, para a pessoa pagar exatamente o que escolheu dar.

## Experiência (UX)
_Seção do `ux-designer`, 2026-12-05. Mobile-first (360 px). Padrões por ID: P1, P3, P6 (Escolas); P20, P22, P44, P50 a P54, P81, P92 (E2.x). Rotas sugeridas: `/church-events`, `/:eventId`, `/:eventId/register?edition=&who=me|other`, `/pay/:paymentId`, `/mine`._

### Decisões de desenho
- **Inscrição e pagamento são páginas**, não diálogos (retorno do Mercado Pago, Voltar e recarga pedem URL). Mobile: tela cheia, "Passo N de M" + `Progress`, rodapé fixo com a ação primária (`pb-[calc(1rem+env(safe-area-inset-bottom))]`); desktop: coluna `max-w-2xl`. Só criar evento e abrir edição usam `FormDialog` (P1).
- **Pagamento por `paymentId` na URL**: recarregar ou voltar do checkout retoma a tela; "Concluído" só com a confirmação do servidor (RN-22).
- **Elegibilidade na tela é dica, a regra é do banco** (RN-06, RN-07): desabilita com o motivo escrito, nunca esconde.

### Padrões novos
- **P-EVT-A. Imagem de evento** (todos): **16:9**, mínimo 1280×720, máximo **2 MB**, JPEG, PNG ou WebP, tolerância de 1% na proporção. Fora disso é recusada, antes do envio e no servidor, com o motivo e as medidas ("A imagem precisa ter proporção 16:9. A sua tem 1000×1000."). Sem corte automático; prévia no mesmo `aspect-video`. Exibição `object-cover`, `loading="lazy"`, `alt` = título. **Imagem padrão**: arte neutra 16:9 do app (`bg-muted`, `CalendarDays`).
- **P-EVT-B. Identidade do pré-definido**: espaço mínimo comum = capa (P-EVT-A), logotipo opcional (quadrado, 96 px), cor de destaque por token escopado (`[data-event-theme="uvida|encontro|destino"]` define `--event-accent` e `-foreground`, 4,5:1 nos dois temas) e título em `font-display`. O resto é igual para todos.
- **P-EVT-C. `FlowStepper`**: `h1` do passo, "Passo N de M", `Progress` com `aria-valuetext`; a troca de passo põe o foco no `h1`. **P-EVT-D. Meio de pagamento**: `RadioGroup` em cartões de no mínimo 64 px (nome, total grande, taxa em texto), nenhum pré-selecionado. **P-EVT-E. Comprovante** (`ReceiptView`): número em `font-mono`, dados e ações; abre em `RecordSheet` (P92).
- Badges (P6), ícone e texto: Aberta `CircleDot`, Em breve `Clock`, Esgotado `Ban`, Encerrado `Lock`, Aguardando `Clock` (warning), Confirmada `CheckCircle2`, Expirada `TimerOff`, Cancelada `XCircle`, Célula confirmada `Check`, não confirmada `CircleAlert`, Cadastro excluído `Trash2`.
- **Shadcn novo: nenhum.** Reaproveitar `FormDialog`, `RecordSheet`, filtros, `PaginatedSelect`, `CepField`, `DiscardChangesDialog`, `BlockedActionDialog`, `RowActionsMenu`.

### Fluxos
- **Minha inscrição, paga**: Eventos → card → "Minha inscrição" → revisar → "Continuar" → meio → pagar → aguardando → concluído (5 telas; 4 toques até o pagamento). Gratuita: 4 telas, "Confirmar inscrição" na revisão.
- **Outra pessoa**: evento → "Outra pessoa" → dados → declaração → revisão → pagamento → concluído (6 telas).
- **Criar evento ou abrir edição**: um `FormDialog`. **Reabrir comprovante**: Eventos → "Minhas inscrições" → card → "Ver comprovante".
- "Minhas inscrições" fica no cabeçalho de Eventos; com inscrição aguardando, `Alert` no topo "Você tem uma inscrição aguardando pagamento." + "Continuar pagamento" (RN-16). "Minha inscrição" (primária) e "Outra pessoa" (`outline`): `h-11`, empilhados no celular.

### Telas
**1. Eventos** (`/church-events`). `h1` "Eventos", subtítulo "Inscreva-se e acompanhe os eventos da igreja"; "Minhas inscrições" (`outline`) e "Criar evento" (`default`, só `manage_events`). Os três pré-definidos primeiro, depois os criados por data (12 por página, no servidor). Card (link esticado, P81): capa 16:9, título, badge, "Próxima: 10/03/2027 19:00", "A partir de R$ 50,00" ou "Gratuito"; grade de 3 colunas no desktop (`md`: 2). Situação: **Inscrições abertas**; **Inscrições em breve** (pré-definido sem edição aberta: abre a página, sem inscrição); **Esgotado**; **Encerrado** (os dois com a capa em `opacity-70`).

**2. Página do evento.** "Voltar para Eventos"; capa 16:9, logotipo, `h1` em `font-display`, descrição ("Ler mais" acima de 5 linhas). Cada edição aberta é um card (rótulo, data e hora, local, público, valor, vagas, prazo) com "Minha inscrição" e "Outra pessoa". Inelegível: botão desabilitado e o motivo em texto ("Esta inscrição é só para homens."). Já inscrito: badge + "Ver comprovante" ou "Continuar pagamento". Sem edição aberta: "As inscrições ainda não abriram." O gestor vê `Tabs` "Evento" e "Inscritos".

**3. Minha inscrição.** Campos do cadastro editáveis (nome, sexo, nascimento, CPF, celular, telefone, e-mail, endereço com `CepField`) e "Seu ministério: {G12}" só texto. Dado faltando (RN-09): campo destacado, "Preencha para continuar". Aviso: "O que você alterar aqui também é salvo no seu cadastro." "Continuar" grava só o que mudou; recusa no campo (P22), sem avanço. Sem `edit_own_data`: leitura, "Você não pode editar seus dados aqui. A inscrição usará o cadastro como está." (dado faltando: "Seu cadastro está incompleto. Procure a secretaria.", sem avanço).

**4. Outra pessoa** (Dados → Declaração → Revisão → Pagamento). Um campo por linha; `md:` agrupa nascimento/sexo e cidade/bairro.
- Dados: Nome completo*, Data de nascimento* (`type="date"`), Sexo* (`RadioGroup`), CPF* (`inputMode="numeric"`, `Alert` da RN-13), Ministério* (`Select`; em "Igreja e Convidados", + "Convidado (sem ministério)"), "É vinculado a uma célula?" (`Switch`, Não) e, recolhido no celular em "Mais dados (opcional)", celular, rua, número, bairro e cidade. `autoComplete="off"` (dado de terceiro).
- Célula "Sim": `PaginatedSelect` de líderes (só nomes), rua, bairro, "Verificar célula" (com várias iguais, pede o número). Resposta em `Alert` com ícone: "Célula confirmada" ou "Não encontramos esta célula. Você pode continuar; a organização vai conferir." Nunca mostra dado da célula. Desligar o `Switch` com dados avisa antes (P20).
- CPF próprio: "Para se inscrever, use Minha inscrição." CPF de excluído: "Não foi possível usar este CPF. Procure a secretaria da igreja."
- Declaração: `Checkbox` "Tenho autorização desta pessoa para informar os dados dela à igreja." (obrigatório) e, se a data indica menos de 18 anos (Brasília), "Sou o responsável por esta pessoa." Nota: "Os dados servem só à inscrição e ao acompanhamento pela igreja."
- Revisão: lista chave-valor; "Editar dados" volta sem perder nada; "Continuar para o pagamento" (ou "Confirmar inscrição").

**5. Pagamento** (comum a inscrição, Recursos G12, G12 Café, dízimo e oferta; recebe contexto, resumo, valor e se parcela). Dízimo e oferta: campo "Valor" (`inputMode="decimal"`, BRL, maior que zero), sem parcelas. Sem CPF no cadastro: "CPF do pagador", salvo no cadastro (RN-21).
Cartões (P-EVT-D): "Pix R$ 51,10, inclui taxa de R$ 1,10", "Crédito à vista R$ 52,40", "Crédito 2x de R$ 26,70, total R$ 53,40 (com juros)". Crédito 2x/3x só se o valor (sem taxa) passa de R$ 40,00 e não for dízimo ou oferta. Botão com o meio: "Pagar com Pix" ou "Continuar para o cartão".

| Estado | Tela |
|---|---|
| Pix gerado | QR 240 px com `alt`, "Copiar código Pix" ("Código copiado", anunciado), código em texto, "Pague até 14:35" e contagem visual (leitor de tela só aos 5 min, 1 min e na expiração) |
| Cartão | "Continuar para o cartão" abre o Checkout do Mercado Pago na mesma aba; "O app não vê os dados do seu cartão." |
| Aguardando | `role="status"` "Aguardando confirmação do pagamento."; confere a cada 5 s por 2 min, depois a cada 15 s; "Atualizar agora" |
| Recusado | `Alert` "O pagamento não foi aprovado. Sua inscrição continua reservada até {hora}." + "Tentar de novo", "Escolher outro meio" |
| Expirado ou pago sem vaga | "O prazo do Pix acabou e a vaga foi liberada." + "Fazer nova inscrição"; pago depois sem vaga: "Recebemos seu pagamento, mas as vagas acabaram. A organização vai devolver o valor." |
| Falha ou sem conexão | "Não foi possível gerar o pagamento. Nada foi cobrado." / "Sem conexão. Seus dados foram mantidos." + "Tentar de novo", sem cobrança duplicada |

**6. Conclusão.** `h1` "Concluído com sucesso" (`CheckCircle2`, foco, `role="status"`). Inscrição e compra: comprovante com número (`INS-2027-000123`), evento e edição, inscrito, valor pago (taxa em texto), forma, data e hora; "Baixar PDF", "Compartilhar" (Web Share API; sem suporte, só o PDF) e "Copiar número"; primária "Ver minhas inscrições". Dízimo e oferta: "Obrigado! Recebemos sua oferta." (ou dízimo), sem número.

**7. Minhas inscrições.** Cartões até 1023 px, tabela a partir de 1024 px; `SingleChoiceFilter` de situação (P50 a P54). Cartão: evento e edição, inscrito ("Você" ou nome; "Feita por {nome}"), data, badge, número. Ações: "Ver comprovante"; "Continuar pagamento" (primária); "Cancelar inscrição" no "⋯" só em aguardando, com `AlertDialog` "Cancelar a inscrição de {nome} em {evento}? A vaga será liberada." ("Cancelar inscrição" / "Manter inscrição"). Confirmada: "Para cancelar, procure a secretaria da igreja."

**8. Gestão** (só `manage_events`; rota direta sem permissão: `NoAccess`).
- **Evento** (`FormDialog`, "Salvar evento"): Título*, Data e hora*, Local, Descrição* (`Textarea` `text-base md:text-sm`), Público* (`RadioGroup`: Homens, Mulheres, Jovens (14 a 35 anos), Igreja, Igreja e Convidados), Valor ("R$ 0,00 = gratuito"), Vagas e Prazo (ajuda "vazio = sem limite" / "até o início"), Imagem (prévia 16:9, "Remover imagem", ajuda do P-EVT-A). Pré-definido: só a descrição.
- **Abrir edição** (`FormDialog`): Rótulo (obrigatório se já há outra aberta), data e hora, local, público, valor, vagas, prazo, Escola ligada (opcional). Edições na aba Evento com "⋯" (Editar, Cancelar, Excluir; `AlertDialog`; com inscrição Aguardando ou Confirmada, `BlockedActionDialog` P3).
- **Inscritos**: seletor de edição, filtros (situação, célula confirmada/não/não informada, busca) em chips e URL, total em `role="status"`. Cartões até 1023 px; tabela a partir de 1024 px (Inscrito, Inscritor, Ministério, Célula, Situação, Valor, Número; CPF só com `view_sensitive_data`); 25 por página. "Cancelar inscrição" no "⋯"; em confirmada, `Checkbox` obrigatório "Já devolvi o valor no painel do Mercado Pago."

### Estados
- **Carregando**: `Skeleton` no formato; troca de página com `opacity-60`. **Erro**: `Alert` "Não foi possível carregar os eventos." + "Tentar de novo".
- **Vazio**: "Ainda não há eventos com inscrição aberta." · "Você ainda não tem inscrições." + "Ver eventos" · "Esta edição ainda não tem inscrições." · com filtro: "Nenhuma inscrição para estes filtros." + "Limpar filtros".
- **Sem permissão**: 42501: toast "Você não tem permissão para esta ação."; invisível: "Não encontramos este evento ou você não tem acesso a ele." + "Voltar para Eventos".
- **Envio sem conexão**: "Não foi possível enviar. Nada foi gravado. Verifique a conexão e tente de novo." + "Tentar de novo", dados mantidos e o mesmo identificador de tentativa (sem inscrição duplicada); P44; sair com dados pede confirmação (`DiscardChangesDialog`).

### Acessibilidade
Foco no `h1` ao entrar no passo e no botão que abriu ao fechar `Sheet` ou diálogo; erros juntos com foco no primeiro (P22). Cartões de pagamento são `RadioGroup` real. Estados e "Código copiado" em `aria-live="polite"`. Ícone sem texto leva `aria-label`; `motion-reduce:` no `Progress`.

### Critérios de UX
- **UX-EVT-01** Em 360×800 e 320 px, Eventos lista os três pré-definidos primeiro, nessa ordem, sem rolagem horizontal; "Eventos" fica logo abaixo de Dashboard.
- **UX-EVT-02** Cada card mostra a situação por badge com ícone e texto; "Criar evento", a aba "Inscritos" e as ações de gestão não existem sem `manage_events` (rota direta: `NoAccess`).
- **UX-EVT-03** De Eventos ao pagamento de "Minha inscrição" com cadastro completo: no máximo 4 toques; os dois botões de inscrição têm `h-11`; edição inelegível mostra o motivo escrito; pré-definido sem edição aberta não oferece inscrição.
- **UX-EVT-04** Cada passo tem `h1` com foco, "Passo N de M" e a ação primária fixa no rodapé, visível com o teclado fechado, respeitando a `safe-area`.
- **UX-EVT-05** Em "Minha inscrição", dado recusado mostra o erro no campo com o texto do E2.04 e não avança; sem `edit_own_data`, só leitura com o aviso.
- **UX-EVT-06** Em "Outra pessoa", os opcionais ficam recolhidos no celular; "Célula confirmada"/"Não encontramos esta célula" têm ícone e texto, não impedem continuar e não mostram dado da célula; "Sou o responsável…" só aparece para menor de 18 anos.
- **UX-EVT-07** O total de cada meio (taxa e juros em texto) aparece antes de qualquer escolha, sem meio pré-selecionado; com R$ 40,00 ou menos, dízimo ou oferta, não há parcelas.
- **UX-EVT-08** O Pix tem QR com `alt`, "Copiar código Pix" com confirmação anunciada, código em texto e horário limite; a contagem não é anunciada por segundo.
- **UX-EVT-09** Ao voltar do cartão ou recarregar, a tela mostra "Aguardando confirmação do pagamento." e só vira "Concluído com sucesso" pelo estado do servidor; recusado, expirado e falha têm texto e ação próprios.
- **UX-EVT-10** A conclusão mostra número, evento, inscrito, valor, forma e data, com "Baixar PDF", "Compartilhar" e "Copiar número" de 44 px (dízimo e oferta: só a mensagem); Minhas inscrições reabre o mesmo comprovante.
- **UX-EVT-11** Cancelar só existe em "Aguardando pagamento", com `AlertDialog` nomeando a inscrição; cancelar confirmada (gestor) exige marcar a devolução; excluir edição com inscrição Aguardando ou Confirmada abre o bloqueio.
- **UX-EVT-12** Imagem fora do padrão é recusada com motivo e medidas; sem imagem aparece a padrão em `aspect-video`, sem salto de layout.
- **UX-EVT-13** Inscritos tem cartões até 1023 px, tabela a partir de 1024 px, filtros em chips e URL; a coluna CPF só existe com `view_sensitive_data`.
- **UX-EVT-14** Toda tela tem `Skeleton`, vazio com próxima ação, erro com "Tentar de novo" e queda de conexão sem perder dados nem duplicar inscrição ou cobrança.
- **UX-EVT-15** Contraste de 4,5:1 (texto) e 3:1 (bordas e ícones) nos dois temas, inclusive a cor de destaque; nenhum estado só por cor.

### Decisões de negócio da UX (aprovadas pelo usuário em 2026-12-05)
1. **Esgotado e encerrado:** os criados esgotados aparecem; os encerrados ficam numa seção recolhida por 30 dias depois do evento. Os pré-definidos aparecem sempre.
2. **Contato:** cancelar inscrição confirmada e CPF de cadastro excluído mostram "procure a secretaria da igreja", sem telefone.
3. **Inscrição gratuita:** comprovante `INS-` com "Gratuito (R$ 0,00)", sem a tela de pagamento.
4. **Cancelar "Aguardando" com Pix gerado:** a cobrança no Mercado Pago é cancelada junto.
5. **Dízimo e oferta:** a entrada no menu fica para a feature própria; aqui só o componente de pagamento comum (a taxa segue na P-EVT-22).
6. **Descrição dos pré-definidos:** obrigatória antes da primeira edição.

**Ao `architect`:** PDF no servidor; Checkout em redirecionamento com `back_urls` em `/church-events/pay/:paymentId`; elegibilidade e motivo por edição vindos do servidor; validação e armazenamento da imagem; idempotência pelo id gerado ao abrir o fluxo.

## Solução técnica
_Seção do `architect`. Ainda não escrita._

## Tarefas
_Seção do `architect`._

## Testes
_Seção do `qa`._
