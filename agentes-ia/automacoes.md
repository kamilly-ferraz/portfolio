<img src="../assets/vitrines/automacoes.png" alt="Automações: origens, conferência e destinos">

# Automações: 79 rotinas que trabalham sem conversa

Um lead preenche um formulário na Austrália e, em minutos, está no sistema da empresa e no WhatsApp de quem atende. Uma reunião termina e as tarefas aparecem no CRM. Um acesso vence de madrugada e a equipe sabe às 8h.

Esta página reúne as automações por finalidade. Clientes sem autorização de nome aparecem pelo setor.

| Grupo | Automações | Para quê |
|---|:---:|---|
| [Leads](#leads) | 23 | Atender enquanto o interesse é recente |
| [Conversas](#conversas) | 16 | Não perder quem parou de responder |
| [Agenda e reuniões](#agenda-e-reuniões) | 11 | Evitar falta, conflito e combinado esquecido |
| [Relatórios e campanhas](#relatórios-e-campanhas) | 14 | Decidir com números atualizados |
| [Operação interna](#operação-interna) | 8 | Tirar da equipe o trabalho repetido |
| [Vigilância](#vigilância) | 7 | Descobrir a falha antes do cliente |

| Item | Descrição |
|---|---|
| Orquestração | n8n |
| Gatilhos | Agendamento, webhook, e-mail e arquivo novo no Drive |
| Integrações | GoHighLevel, Gymdesk, Kicksite, ClickUp, Meta, Google Workspace, Microsoft Outlook, WhatsApp, Z-API e Supabase |

## Três exemplos do início ao fim

**Um lead que não pode esperar.** A pessoa preenche o anúncio. O fluxo padroniza o telefone, confere se ela já existe, cria a ficha no sistema da academia e avisa o responsável em inglês. Se o sistema recusar um campo, o lead entra com a informação no comentário, em vez de se perder.

**Um imóvel que encontra o comprador.** Alguém procurou três quartos, e não havia opção. O pedido ficou guardado. Quando um imóvel compatível entra na carteira, a Fernanda retoma a conversa citando o que a pessoa buscava.

**Uma reunião que vira trabalho.** O cliente recebe lembretes no fuso dele. Depois da conversa, a ata é montada, alguém da equipe aprova, o texto vai ao grupo e as ações viram tarefas com responsável.

## Leads

<img src="../assets/vitrines/auto-leads.png" alt="Leads: exemplos de origem, regra e destino">

O cadastro sai do anúncio, do site ou do e-mail e chega ao sistema de quem vai atender. O telefone é padronizado, o repetido é descartado e o responsável é avisado.

| Automação | Quando | O que faz |
|---|---|---|
| **Leads da Meta para o CRM da agência** | A cada 2 min | Cria o lead e aciona a primeira mensagem da Flávia |
| **Página de captação da agência** | No envio | Primeiro contato pelo WhatsApp |
| **Aviso de novo lead da agência** | No cadastro | A equipe comercial recebe nome e origem |
| **Formulários de lançamentos imobiliários** | A cada 5 min | Leva o cadastro ao CRM da Patrimóvel |
| **Portais imobiliários por e-mail** | A cada 2 min | Lê a mensagem do portal e extrai nome, telefone e imóvel |
| **Primeiro contato de portal** | Das 8h às 20h | A Fernanda chama citando o imóvel procurado |
| **Aviso de lead sem WhatsApp** | Na detecção | Orienta a equipe a usar telefone ou e-mail |
| **Empresa de cercas, planilha** | A cada 5 min | Cria ou atualiza no GoHighLevel, com até cinco tentativas |
| **Empresa de cercas, portal de serviços** | Na chegada do e-mail | Transforma o aviso do portal em contato |
| **Segunda empresa de cercas** | Na chegada do e-mail | Envia o pedido ao GoHighLevel |
| **Academia nos EUA, Google Ads** | A cada 2 min | Cria o lead no Gymdesk e ignora testes |
| **Academia nos EUA, Meta** | A cada 2 min | Mesmo destino, com origem separada |
| **Academia nos EUA, turmas infantil e iniciante** | A cada minuto | Grava no Kicksite por API e avisa a equipe |
| **Academia nos EUA, formulários e site** | A cada minuto | Grava no Gymdesk e avisa o responsável |
| **Academia nos EUA, CRM próprio** | A cada minuto | Cria a ficha e envia o alerta em inglês |
| **Academia nos EUA, site para GoHighLevel** | Na leitura da planilha | Leva o lead do Google Ads ao funil |
| **Academia na Austrália, três origens** | No envio e por leitura | Une Google Ads, página e planilhas no sistema da rede |
| **Reenvio de falhas da academia** | Com espera crescente | Tenta de novo o que o sistema recusou |
| **Academia na Austrália, alerta** | A cada minuto | Informa se o lead veio do Google ou da Meta |
| **Unidades de uma rede nos EUA** | A cada minuto | Alerta em inglês com a unidade correta |
| **Empresa de limpeza** | A cada minuto | Nome e telefone chegam aos responsáveis |
| **Motos aquáticas, planilha e Messenger** | A cada minuto | Reúne formulário e conversa no mesmo CRM |
| **Empresa do setor imobiliário** | A cada minuto | Cria o card no ClickUp e avisa a equipe |

## Conversas

<img src="../assets/vitrines/auto-conversas.png" alt="Conversas: exemplos de origem, regra e destino">

Agentes respondem a quem escreve. Estas rotinas cuidam do que vem depois: o silêncio, o retorno combinado e a volta de uma pausa.

| Automação | Quando | O que faz |
|---|---|---|
| **Acompanhamento da Fernanda** | De 1 hora a 90 dias | Retoma conforme o tempo sem resposta |
| **Imóvel que combina** | Quando há imóvel compatível | Chama quem procurava aquele perfil |
| **Leads sem responsável** | Dias úteis, 10h20 | Reabre contatos que ficaram sem dono |
| **Pesquisa de mercado** | A pedido do lead | Procura opções fora da carteira e anota no CRM |
| **Indicação da equipe** | Por mensagem | A Fernanda procura a pessoa indicada |
| **Pós-ligação da Fernanda** | Depois da chamada | Continua o assunto por escrito |
| **Retomada depois da pausa** | Quando a pausa termina | O agente volta com o contexto do que a equipe disse |
| **Follow-up da Lara** | A cada 30 min | Escolhe modelo aprovado ou mensagem de contexto |
| **Retorno combinado da Lara** | A cada 20 min | Cumpre o dia prometido ao candidato |
| **Primeiro contato da Lara** | Na entrada do lead | Chama com modelo aprovado e recupera os pendentes |
| **Follow-up do Estagiário Sr.** | Das 9h às 20h | Até três mensagens, com um dia entre elas |
| **Ligação autorizada** | A cada minuto | Liga quando o lead aceita, no horário local dele |
| **Ligação ruim** | Durante a chamada | Oferece continuar por texto |
| **Resumo pós-ligação** | No fim da chamada | Leva o que foi dito para a memória do texto |
| **Envio humano** | No clique da equipe | A resposta escrita no CRM ou no painel sai pelo número oficial |
| **Lead excluído** | Na exclusão | Limpa a memória para nenhuma rotina voltar a chamar |

## Agenda e reuniões

<img src="../assets/vitrines/auto-agenda.png" alt="Agenda e reuniões: exemplos de origem, regra e destino">

A reunião existe em vários lugares: agenda, CRM, grupo e memória de quem participou. Estas automações mantêm todos com a mesma informação.

| Automação | Quando | O que faz |
|---|---|---|
| **Outlook para o CRM** | A cada 10 min | Traz compromissos criados pela equipe |
| **CRM para o Outlook** | Em cada mudança | Cria, move, confirma, edita e cancela |
| **Agenda pela conversa** | Na mensagem da equipe | Registra visita ou ligação combinada com o cliente |
| **Confirmação de visita** | Na confirmação | O cliente recebe os dados da visita |
| **Lembrete nos grupos de clientes** | 1 dia, 1 hora e 15 min antes | Avisa no fuso do cliente, inclusive na remarcação |
| **Lembrete da Lara** | Véspera, manhã e 1 hora antes | Só envia se o evento existir |
| **Remarcação proposta pela diretoria** | A cada minuto | Leva os horários ao candidato, uma vez |
| **Reunião com sala aberta** | No agendamento | Cria o Google Meet com entrada liberada |
| **Agenda pela Flávia** | Por mensagem da equipe | Marca, altera e cancela |
| **Ata pós-reunião** | Depois da reunião | Monta, pede aprovação e envia |
| **Reunião para tarefas** | Documento novo no Drive | Cria no CRM o que foi ditado |

## Relatórios e campanhas

<img src="../assets/vitrines/auto-relatorios.png" alt="Relatórios e campanhas: exemplos de origem, regra e destino">

Números de anúncios, vendas e planilhas são coletados, conferidos e entregues no formato que cada pessoa usa.

| Automação | Quando | O que faz |
|---|---|---|
| **Campanhas no CRM** | De hora em hora | Grava investimento e resultado por cliente |
| **Relatórios mensais** | Quando os PDFs ficam prontos | Envia por e-mail e alerta se o envio falhar |
| **Google Ads em PDF** | Sexta-feira | Resumo da semana pronto para leitura |
| **Plano de ação da Meta** | Toda semana | Entrega o plano e confere se o e-mail saiu |
| **Tráfego e expansão da APTK** | Segunda-feira | Une anúncio e funil de franquias |
| **Criativos campeões** | Dias 1 a 5 | Separa os três melhores anúncios de cada conta |
| **Desempenho sob consulta** | A pedido | Consolida conta, campanha e anúncio de um período |
| **Preenchimento diário** | Todo dia | Completa somente as células vazias |
| **Base semanal de clientes** | Segunda-feira | Atualiza as planilhas com os dados da Meta |
| **Observações e colocação semanais** | Segunda-feira | Escreve o resumo sem apagar o que é manual |
| **Verificação de planilhas** | Terça-feira | Aponta a linha que ficou sem preencher |
| **Cobrança de planilhas** | Toda semana | Lista ao cliente só o que falta, no idioma dele |
| **Pedidos de restaurante** | Toda semana | Reúne canais de venda, receita e investimento |
| **Seguidores de restaurante** | Toda semana | Registra a evolução do perfil |

## Operação interna

Tarefas pequenas e repetidas que, somadas, tomavam horas da equipe.

| Automação | Quando | O que faz |
|---|---|---|
| **Mensagens dos grupos** | Em cada mensagem | Classifica pedidos e identifica respostas |
| **Prazos dos grupos** | Dias úteis, 12h e 18h | Um resumo do que passou do prazo |
| **Comentário em tarefa** | No comentário | E-mail para quem participa, menos o autor |
| **Tarefas por um bot externo** | A pedido do cliente | Lê e cria tarefas no CRM, sem duplicar |
| **Ações no lead pela equipe** | Por mensagem | Move etapa, corrige dados e anota |
| **Atualização para o cliente** | A pedido | Escreve a mensagem a partir de uma anotação |
| **Cobrança mensal** | Nas datas de cada cliente | Publica cliente e link de pagamento no grupo interno |
| **Gerador de contratos** | No clique | Preenche o documento com os dados do CRM |

## Vigilância

<img src="../assets/vitrines/auto-vigilancia.png" alt="Vigilância: exemplos de origem, regra e destino">

Uma automação parada não avisa que parou. Por isso, outros fluxos vigiam os principais.

| Automação | Quando | O que faz |
|---|---|---|
| **Alerta imediato** | No erro | Informa qual fluxo falhou e em que etapa |
| **Vigia periódico** | A cada 30 min | Procura falhas que escaparam do alerta |
| **Sentinela de silêncio** | Por agendamento | Percebe a rotina que deveria ter rodado |
| **Checagem de credenciais** | Todo dia, 8h | Encontra acesso vencido antes do uso |
| **Modelos do WhatsApp** | Periódica | Acompanha a aprovação na Meta |
| **Agenda da expansão** | A cada 15 min | Compara reuniões do CRM com a agenda |
| **Atividade do banco** | A cada 6 dias | Evita a pausa por falta de uso |

## O que torna essas automações confiáveis

- **Não repetem.** Cada registro tratado fica marcado, e a reentrega é ignorada.
- **Não apagam trabalho manual.** Nas planilhas, só células vazias são preenchidas.
- **Respeitam horário e fuso.** O contato considera o relógio de quem recebe.
- **Insistem com critério.** Falhas temporárias têm novas tentativas, e as definitivas viram alerta.
- **Pedem aprovação quando importa.** A ata só sai depois da leitura de uma pessoa.

Os mecanismos estão em [Confiabilidade](confiabilidade.md). As rotinas da APTK Spirits e do Kempinski Laje de Pedra aparecem também nas fichas da [Lara](consultora-de-expansao.md) e da [Helena](helena-kempinski.md).

## Arquitetura

```mermaid
flowchart LR
    A["Agenda, webhook ou arquivo"] --> B["Leitura da origem"]
    B --> C["Normalização e validação"]
    C --> D{"Já processado?"}
    D -->|"Sim"| E["Encerra"]
    D -->|"Não"| F["Destino externo"]
    F --> G{"Aceito?"}
    G -->|"Sim"| H["Registra o resultado"]
    G -->|"Não"| I["Nova tentativa ou alerta"]
```

O diagrama mostra o padrão dos fluxos de leads. Relatórios e rotinas de planilhas usam variações dele.

## Etapas de processamento

1. O fluxo lê a origem e padroniza nome, telefone, e-mail e data.
2. Registros de teste, incompletos ou já tratados são separados.
3. O dado é entregue ao destino e a resposta é avaliada.
4. O resultado fica registrado, e falhas seguem para nova tentativa ou alerta.

## Condições e regras

- Avisos por WhatsApp aos responsáveis por leads só saem quando o modelo está aprovado na Meta.
- A ata só chega ao cliente depois da aprovação de uma pessoa.
- Problemas de leitura nas planilhas viram aviso interno, nunca cobrança ao cliente.
- O lembrete só é registrado como enviado depois da confirmação do serviço de mensagens.
- Arquivos já existentes na pasta do mês não são enviados de novo.

## Ferramentas e integrações

| Grupo | Serviços |
|---|---|
| CRMs e tarefas | GoHighLevel, Gymdesk, Kicksite, ClickUp e CRM em Supabase |
| Anúncios | Meta Marketing API e Google Ads por planilha |
| Documentos e agenda | Google Sheets, Google Drive, Google Calendar, Tactiq e anotações do Gemini |
| Mensagens | WhatsApp Cloud API para avisos de leads, Z-API para grupos e SMTP para e-mail |

## Tratamento de erros

- Leituras de planilhas e envios importantes têm novas tentativas.
- Quando o destino recusa telefone ou e-mail, o fluxo da Kicksite tenta criar o lead com os dados no comentário e avisa a equipe.
- A verificação de planilhas espera e lê novamente quando o Google limita as consultas.
- Falhas definitivas geram alerta para tratamento manual.

## Limites conhecidos

- As rotinas por agendamento têm atraso igual ao intervalo de leitura.
- Integrações dependem da disponibilidade e das regras de cada serviço.
- Os dados de Google Ads no CRM acompanham a frequência de atualização da planilha de origem.

[Voltar aos agentes](README.md)
