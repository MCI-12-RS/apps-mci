# Eventos e inscrições

> Status: rascunho (só Negócio; implementação depois da fase 7, D-EVT-1). Slug: `eventos` · Paridade com o legado: não
> Pendências: as RNs com origem "a confirmar" dependem das Perguntas em aberto.

## Negócio
_Seção do `product-owner`. Escrita em 2026-12-05 a partir do pedido e das decisões do usuário da mesma data._

### Contexto e objetivo
Inscrições com pagamento pelo app, começando pelos três eventos da Escada do Sucesso: **Universidade da Vida**, **Meu Encontro com Jesus** e **Capacitação Destino**. Quem tem a permissão cria outros eventos. O membro inscreve a si ou outra pessoa, paga por Pix ou cartão e recebe um comprovante com número único.

A página de pagamento é **comum** a inscrições, compras (Recursos G12, G12 Café), dízimos e ofertas. Aqui só o contrato comum (RN-21 a RN-23).

A inscrição é a porta de entrada das Escolas (D-EVT-2). Quem não é membro entra como **potencial membro** (D-EVT-4), o mínimo da Consolidação de que Eventos precisa (RN-14, RN-15). Isso muda o spec de Escolas (ESC-11, D-ESC-6, Fora de escopo), numa revisão à parte.

### Termos
- **Evento**: o que aparece em Eventos. **Pré-definido** (os três acima, sempre presentes) ou **criado** por quem tem "Gerenciar eventos".
- **Edição**: uma ocasião do evento que recebe inscrições. O evento criado é a própria edição (P-EVT-03).
- **Inscrição**: liga o **inscrito** a uma edição; feita pelo **inscritor** (membro logado, talvez o próprio).
- **Potencial membro**: pessoa cadastrada em `members` com a marca de consolidado, sem conta de acesso.
- **Comprovante**: o voucher da inscrição ou da compra, com número único.

### Decisões
| # | Tema | Decisão | Origem |
|---|---|---|---|
| D-EVT-1 | Cronograma | Só o spec agora; a implementação entra na fila depois da fase 7 do `docs/migracao.md`, como Escolas. | usuário (2026-12-05) |
| D-EVT-2 | Escolas | O evento é a porta de entrada (inscrição e pagamento). Depois, o gestor transforma os inscritos em alunos da turma. Quem não é membro passa a existir como potencial membro antes de virar aluno. | usuário (2026-12-05) |
| D-EVT-3 | Pagamento | **Mercado Pago**, com Pix e cartão. A taxa do provedor é **somada ao valor** pago pela pessoa. Parcelamento no cartão **só acima de R$ 40,00**. O app nunca vê dados de cartão. A confirmação vem do aviso automático do provedor (*webhook*), e só então sai o comprovante. A conta da igreja fica a definir (P-EVT-26). | usuário (2026-12-05) |
| D-EVT-4 | Terceiros | A pessoa inscrita por outra vira potencial membro em `members`, com a marca de consolidado, que entra em todas as contagens, listas, totais e políticas. | usuário (2026-12-05) |
| D-EVT-5 | Nome e rota | **Não decidida.** Na tela, "Eventos". `/events` e a tabela `events` são da Auditoria. (a) Eventos em `/church-events` e a Auditoria fica; (b) Auditoria em `/audit` e Eventos em `/events` (quebra favoritos). Nas duas, os textos da Auditoria trocam "evento(s)" por "registro(s)". | proposta do PO (P-EVT-01) |
| D-EVT-6 | Quem administra | Permissão nova "Gerenciar eventos", atribuída por função (E2.02, RN-16 e RN-18), sem nomes fixos. Nova função semeada **"Criador de eventos"**, com ela, para as cinco pessoas indicadas; quem é Administrador já tem a permissão. As demais permissões dela: P-EVT-20. | usuário (2026-12-05) |
| D-EVT-7 | Jovens | Público "Jovens" = de 14 a 35 anos, pela data de nascimento (data e limites: P-EVT-21). | usuário (2026-12-05) |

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
| RN-01 | **Menu e página.** Item "Eventos" logo abaixo de Dashboard, para todo usuário logado (sem permissão própria). A página mostra os três pré-definidos sempre, primeiro e nessa ordem, e depois os eventos criados com inscrições abertas, pela data. Pré-definido sem edição aberta aparece com "Inscrições em breve" e sem botão de inscrição. | usuário (2026-12-05); ordem e "em breve": a confirmar (P-EVT-19) |
| RN-02 | **"Gerenciar eventos".** Permissão nova, da igreja toda, configurável em Funções. Sem ela: o botão "Criar evento" não aparece, e criar, editar, cancelar ou excluir evento ou edição, ver ou cancelar inscrição de outros é recusado. | usuário (2026-12-05); D-EVT-6 |
| RN-03 | **Pré-definidos.** Os três existem sempre, não são excluídos nem renomeados e têm identidade visual própria (UX, depois). O gestor edita a descrição e abre edições, com data e hora, local, valor, vagas, prazo e público. | usuário (2026-12-05); campos da edição: a confirmar (P-EVT-03, P-EVT-04) |
| RN-04 | **Criar evento.** Título, data e hora (futuras), descrição e público obrigatórios; imagem opcional. Valor, vagas e prazo seguem a RN-03. O evento criado segue o mesmo fluxo de inscrição (RN-06 a RN-20). | usuário (2026-12-05); valor, vagas e prazo: a confirmar (P-EVT-04) |
| RN-05 | **Imagem.** Mesmo padrão de proporção, tamanho e qualidade das imagens dos pré-definidos (fixado na UX). Sem imagem, o evento usa uma imagem padrão. Arquivo fora do padrão é recusado com o motivo. | usuário (2026-12-05); imagem padrão: a confirmar (P-EVT-19) |
| RN-06 | **Público.** Uma opção: Homens (inscrito do sexo M), Mulheres (F), Jovens (14 a 35 anos, D-EVT-7, P-EVT-21), Igreja (inscrito precisa ser membro, não potencial membro) ou Igreja e Convidados (membro ou potencial membro). O público restringe **o inscrito**, não quem vê: todo logado vê todos os eventos (uma mulher inscreve o marido num evento de homens). Inscrito fora do público é recusado: "Esta inscrição é só para {público}." | usuário (2026-12-05); alcance e idade: a confirmar (P-EVT-06, P-EVT-21) |
| RN-07 | **Quando aceita inscrição.** Só em edição aberta, não cancelada nem excluída, antes do prazo (sem prazo: até o início) e com vaga. Sem vaga: "Vagas esgotadas.". Com duas pessoas disputando a última vaga, só uma entra. | usuário (2026-12-05); prazo e vagas: a confirmar (P-EVT-04) |
| RN-08 | **"Minha inscrição".** Mostra para revisão nome, sexo, nascimento, CPF, celular, telefone, e-mail e endereço do próprio cadastro; o ministério (G12), só para leitura. Ao continuar, o que mudou é salvo no cadastro como em "Editar meus dados" (regras do E2.04 e limite de `edit_own_data`: liderança, batismo, situação e função não aparecem). Recusa: erro no campo, com o texto do E2.04, e a inscrição não avança até corrigir ou desfazer. Sem `edit_own_data`, os dados ficam só para leitura e a inscrição segue com o cadastro como está. | usuário (2026-12-05); E2.02, E2.04 |
| RN-09 | **Dados exigidos do inscrito.** Todo inscrito precisa ter nome e sobrenome, sexo, data de nascimento e CPF válido. Em "Minha inscrição", quem não tem algum deles preenche ali (e fica salvo no cadastro, RN-08). | a confirmar (P-EVT-07) |
| RN-10 | **"Outra pessoa".** Obrigatórios: nome completo, data de nascimento, CPF e ministério (RN-11) [e sexo, P-EVT-07]. Opcionais: rua, número, bairro, cidade e telefone (celular). Formatos e mensagens do E2.04 (RN-02, RN-06, RN-07, RN-15). Depois vem a página de revisão e, por fim, o pagamento. | usuário (2026-12-05); sexo: a confirmar (P-EVT-07) |
| RN-11 | **Ministério do terceiro.** Escolhido numa lista (não digitado). Só informativo: fica na inscrição e não define o líder. | a confirmar (P-EVT-08) |
| RN-12 | **Célula do terceiro.** "É vinculado a uma célula?" (Não, por padrão). Com Sim, o inscritor informa o líder e o endereço da célula, e o sistema verifica se a célula existe entre as ativas e não excluídas. Resposta só "Célula confirmada" ou "Não encontramos esta célula", sem nenhum dado de célula fora do escopo de quem inscreve. Não encontrada não impede: a inscrição fica "Célula não confirmada" para o gestor. | usuário (2026-12-05); forma da busca e "não impede": a confirmar (P-EVT-09) |
| RN-13 | **CPF já cadastrado.** Comparação da RN-09 do E2.04. Cadastro não excluído (membro ou potencial): a inscrição vai para ele, os dados digitados não o alteram e nada dele aparece; aviso "Esta pessoa já tem cadastro na igreja. A inscrição será feita nele." O próprio CPF: "Para se inscrever, use Minha inscrição." Cadastro excluído: P-EVT-10. | usuário (2026-12-05: CPF obrigatório); tratamento: a confirmar (P-EVT-10, P-EVT-19) |
| RN-14 | **Potencial membro.** CPF sem cadastro: quando a inscrição é confirmada (RN-17), o sistema cria o cadastro com a marca de consolidado, os dados digitados, sem conta de acesso e na situação "sem liderança" do E2.04 (RN-11). Ele passa pelas regras do E2.04 (CPF único entre os não excluídos). É o único jeito de quem não tem "Criar Membro" gerar um cadastro, e só por esta inscrição. Antes da confirmação, os dados ficam só na inscrição. | D-EVT-4; momento e liderança: a confirmar (P-EVT-11) |
| RN-15 | **Potencial membro fora dos números.** Não aparece em Membros, nos seletores de pessoa, no Dashboard (inclusive "sem liderança" e "sem vínculo celular"), nos totais, na árvore de Ministérios, nos filtros nem na exportação, e não entra no escopo de ninguém. Aparece só nas inscrições (RN-25, RN-26) e, depois, nas Escolas (D-EVT-2). | CLAUDE.md (Consolidação); D-EVT-4 |
| RN-16 | **Uma inscrição por pessoa e edição.** No máximo uma inscrição "Aguardando pagamento" ou "Confirmada" do mesmo inscrito na mesma edição. Se é do mesmo inscritor e aguarda pagamento, o app retoma o pagamento; senão: "Esta pessoa já está inscrita neste evento." | a confirmar (P-EVT-19) |
| RN-17 | **Estados da inscrição.** Aguardando pagamento → Confirmada (RN-22), Expirada (prazo de pagamento) ou Cancelada (inscritor ou gestor) · Confirmada → Cancelada (só o gestor). Aguardando e Confirmada ocupam vaga; Expirada e Cancelada liberam. Evento gratuito vai direto para Confirmada. | usuário (2026-12-05); prazos, gratuito e cancelamento: a confirmar (P-EVT-04, P-EVT-14, P-EVT-15) |
| RN-18 | **Declaração do inscritor.** Em "Outra pessoa", o inscritor marca "Tenho autorização desta pessoa para informar os dados dela à igreja." para continuar. Os dados do terceiro servem só à inscrição e ao acompanhamento pela igreja. | a confirmar (P-EVT-12) |
| RN-19 | **Casal.** A inscrição é individual: cada cônjuge tem a sua, e o cônjuge é inscrito por "Outra pessoa" (o CPF leva ao cadastro dele, RN-13). | usuário (Visão: casal); a confirmar (P-EVT-19) |
| RN-20 | **Inativo e pastor.** Inativo se inscreve e é inscrito, sem mudar de situação. Pastor só gerencia com a permissão. | a confirmar (P-EVT-19) |
| RN-21 | **Pagamento comum.** Uma página para inscrição, compras (Recursos G12, G12 Café), dízimo e oferta, pelo Mercado Pago: Pix e cartão de crédito, à vista ou parcelado (só acima de R$ 40,00). A taxa do provedor é somada ao valor, e o total a pagar aparece antes da confirmação. Valor, taxa e total vêm do servidor, nunca do app; dízimo e oferta têm valor digitado (maior que zero). O pagador é o membro logado. | usuário (2026-12-05, D-EVT-3); cálculo e parcelas: a confirmar (P-EVT-16, P-EVT-22 a P-EVT-25) |
| RN-22 | **Confirmação.** Só o aviso do Mercado Pago, conferido pelo servidor (inclusive o total cobrado), confirma; o retorno da tela não basta. Até lá: "Aguardando confirmação do pagamento". Aviso repetido não gera outro comprovante. Recusado: a inscrição segue aguardando, com nova tentativa. | D-EVT-3 |
| RN-23 | **Conclusão e comprovante.** Confirmado o pagamento: "Concluído com sucesso". Inscrição e compra mostram o comprovante: número (RN-24), evento e edição (ou compra), inscrito, valor pago, forma de pagamento e data, reaberto em "Minhas inscrições". Dízimo e oferta: só a mensagem. | usuário (2026-12-05) |
| RN-24 | **Número único.** Cada inscrição e cada compra confirmada recebe um número que nunca se repete nem é reaproveitado, nem depois de cancelada. | usuário (2026-12-05); formato: a confirmar (P-EVT-17) |
| RN-25 | **Minhas inscrições.** O membro vê as inscrições que fez e as feitas para ele por outra pessoa, com estado, número e comprovante, e cancela as que aguardam pagamento. Não vê inscrições de outros. | a confirmar (P-EVT-19) |
| RN-26 | **Inscrições para o gestor.** Por edição, da igreja toda: inscrito, inscritor, estado, valor, número, ministério e célula informados ("Célula não confirmada"). CPF só com "Ver Dados Sensíveis" (E1.08). | a confirmar (P-EVT-19) |
| RN-27 | **Exclusão lógica.** Eventos criados, edições e inscrições seguem DEL-01 e DEL-02; os pré-definidos não são excluídos. Evento ou edição com inscrição Aguardando ou Confirmada não é excluído (mensagem: cancele as inscrições antes). Pagamentos e comprovantes não são excluídos. Inscrição confirmada de membro excluído continua ocupando a vaga e aparece ao gestor com "Cadastro excluído". | D1, DEL-01, DEL-02; pagamento e excluído: a confirmar (P-EVT-19) |
| RN-28 | **Auditoria** (E2.05). Evento e edição (criação, alteração, cancelamento, exclusão); inscrição e cada mudança de estado; pagamento confirmado, recusado e estornado; potencial membro criado (autor: o inscritor); cadastro alterado por "Minha inscrição" (autor: o próprio). CPF segue a máscara de dados sensíveis. | E2.05; D-EVT-3 |

### Critérios de aceite
- **RN-02** Dado um membro sem "Gerenciar eventos", quando ele cria um evento pela API, então recebe 42501 e nada é gravado.
- **RN-06** Dado um evento "Homens", quando uma mulher inscreve o marido (M), então a inscrição segue; quando inscreve a si mesma, então é recusada com "Esta inscrição é só para homens.".
- **RN-07** Dada uma edição com 1 vaga, quando duas inscrições chegam ao mesmo tempo, então só uma fica "Aguardando pagamento" e a outra vê "Vagas esgotadas.".
- **RN-12** Dado um inscritor do ministério A, quando informa um líder e um endereço de célula do ministério B, então vê só "Célula confirmada" ou "Não encontramos esta célula", sem nenhum dado da célula.
- **RN-14** Dado um CPF sem cadastro, quando a inscrição expira sem pagamento, então nenhum potencial membro é criado; quando é confirmada, então o potencial membro existe, sem conta e "sem liderança".
- **RN-22** Dado um aviso de pagamento repetido pelo provedor, quando chega a segunda vez, então a inscrição continua com um só comprovante e um só número.

### Fora de escopo
- Identidade visual de cada pré-definido: UX, depois.
- Recursos G12, G12 Café, dízimos e ofertas como features (catálogo, estoque, relatórios financeiros, recibo). A oferta paga pelo app não entra na oferta do relatório de célula.
- Matrícula na turma: é das Escolas, depois da revisão do spec delas (D-EVT-2).
- Consolidação além do mínimo (RN-14, RN-15).
- Reembolso pelo app, lotes de preço, cupons, lista de espera, check-in, hospedagem e equipes do Encontro, notificações e inscrição sem login.

### Perguntas em aberto
- **P-EVT-01, rota.** Qual alternativa da D-EVT-5? **Recomendo** a (a). O usuário vai ver depois.
- **P-EVT-03, edições dos pré-definidos.** Várias edições abertas ao mesmo tempo (ex.: Encontro de homens e de mulheres)? **Recomendo** sim, cada uma com seu público. O evento criado é uma edição só?
- **P-EVT-04, valor, vagas e prazo.** "Criar evento" não tem valor. **Recomendo** valor (R$ 0,00 = gratuito, sem pagamento), vagas opcional (sem limite) e prazo opcional (padrão: até o início), iguais nos pré-definidos.
- **P-EVT-06, quem vê.** Todo logado vê todos os eventos, e o público restringe só o inscrito (RN-06)? **Recomendo** sim.
- **P-EVT-07, dados exigidos.** O cadastro exige sexo (RN-03 do E2.04), e o público usa sexo e idade. **Recomendo** sexo obrigatório em "Outra pessoa" e a RN-09 em "Minha inscrição".
- **P-EVT-08, "Ministério" do terceiro.** O que é para um não membro? **Recomendo** lista dos casais G12 (só nomes) mais "Convidado (sem ministério)" em "Igreja e Convidados"; sem definir líder.
- **P-EVT-09, verificar a célula.** **Recomendo**: líder numa lista só com nomes de líderes de células ativas; rua e bairro comparados sem acento com as células dele; com várias, pede o número; não encontrada não impede.
- **P-EVT-10, CPF de cadastro excluído.** **Recomendo** recusar com "Não foi possível usar este CPF. Procure a secretaria da igreja."; a Administrador restaura (DEL-09).
- **P-EVT-11, potencial membro.** **Recomendo**: criado só na confirmação; "sem liderança" até a Consolidação; visto só pelo gestor e pela Administrador; vira membro só pela Consolidação. Pode ser aluno nas Escolas?
- **P-EVT-12, LGPD.** Confirma a declaração da RN-18? Menor de 18 só inscrito por quem se declara responsável? **Recomendo** sim às duas.
- **P-EVT-14, prazo para pagar.** **Recomendo** 30 minutos no Pix (a cobrança expira junto); pagamento tardio confirma se houver vaga, senão o gestor devolve.
- **P-EVT-15, cancelamento e reembolso.** **Recomendo**: o inscritor cancela só o que aguarda pagamento; a confirmada, só o gestor, com a devolução no painel do Mercado Pago, registrada no app.
- **P-EVT-16, pagador.** O provedor pode exigir o CPF de quem paga. **Recomendo**: o pagador é o membro logado; sem CPF, ele o informa no pagamento e fica salvo no cadastro (RN-08).
- **P-EVT-17, número do comprovante.** **Recomendo** prefixo por tipo + ano + sequência: `INS-2027-000123` (inscrição), `REC-` (Recursos G12), `CAF-` (G12 Café).
- **P-EVT-18, Escolas.** A edição de UV e CD aponta para uma escola (e turma)? E o Encontro (escola de 1 aula, P-01 de Escolas)? **Recomendo** a edição indicar a escola e o gestor matricular os confirmados.
- **P-EVT-20 (nova), permissões da "Criador de eventos".** Ela substitui a função atual de quem a recebe: só com "Gerenciar eventos", quem é Líder perde o que tinha. **Recomendo** as permissões da Líder (RN-16 do E2.02) mais "Gerenciar eventos"; quem é Membro hoje, caso a caso.
- **P-EVT-21 (nova), idade dos Jovens.** **Recomendo** a idade na data de início do evento, com 14 e 35 inclusive (quem faz 36 até o início não entra).
- **P-EVT-22 (nova), taxa por meio.** A taxa muda entre Pix, crédito à vista e parcelado. **Recomendo**: o total muda com o meio, e a tela mostra o de cada meio antes da escolha. Vale para dízimo e oferta?
- **P-EVT-23 (nova), juros do parcelamento.** **Recomendo** que fiquem com o comprador, como a taxa.
- **P-EVT-24 (nova), máximo de parcelas.** **Recomendo** até 3 parcelas.
- **P-EVT-25 (nova), base dos R$ 40,00.** **Recomendo**: sobre o valor do evento ou da compra, sem a taxa; R$ 40,00 exatos não parcelam; dízimo e oferta nunca parcelam.
- **P-EVT-26 (nova), conta no Mercado Pago.** Ainda a definir. **Recomendo** conta no CNPJ da igreja, com acesso só da tesouraria.
- **P-EVT-19, propostas do PO.** Aprova em bloco o texto das RN-01, RN-05, RN-13, RN-16, RN-19, RN-20, RN-25, RN-26 e RN-27 (as partes marcadas com esta pergunta)?

## Experiência (UX)
_Seção do `ux-designer`. Ainda não escrita._

## Solução técnica
_Seção do `architect`. Ainda não escrita._

## Tarefas
_Seção do `architect`._

## Testes
_Seção do `qa`._
