# Eventos e inscrições

> Status: Negócio fechado; UX pendente (implementação depois da fase 7, D-EVT-1). Slug: `eventos` · Paridade com o legado: não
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
_Seção do `ux-designer`. Ainda não escrita._

## Solução técnica
_Seção do `architect`. Ainda não escrita._

## Tarefas
_Seção do `architect`._

## Testes
_Seção do `qa`._
