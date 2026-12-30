<img src="../assets/vitrines/agente-flavia-voz.png" alt="Flávia por voz em uma ligação fictícia">

*Ilustração com dados fictícios.*

# Flávia por voz: agente de ligações

A Flávia por voz atende e faz ligações com leads da Funil Faixa Preta. A conversa falada acontece no ElevenLabs, e os workflows do n8n fornecem contexto, consultam e alteram a agenda, controlam o consentimento e registram o resultado no CRM. O agente de voz compartilha memória com a [Flávia SDR](flavia-sdr.md), que atende por texto, de modo que o assunto continua ao trocar de canal.

**Para que serve:** atender na hora quem prefere falar e aproveitar a ligação para já sair com a reunião marcada.

| Item | Descrição |
|---|---|
| Canal | Ligação de voz pelo WhatsApp, com continuidade por mensagem |
| Gatilhos | Ligação recebida, pedido da equipe, pedido do próprio lead, aceite de permissão, fim da ligação |
| Modelo de IA | Configurado no ElevenLabs Agents, fora do n8n |
| Integrações | ElevenLabs, WhatsApp Cloud API (Meta), Google Calendar e Google Meet, CRM em Supabase, Redis |

## Por que não soa como um robô

A conversa foi ajustada a partir de ligações de teste e da análise das gravações. Cada comportamento tem uma solução técnica por trás.

| Na conversa | O que foi feito |
|---|---|
| Para de falar quando a pessoa interrompe | A voz de quem liga chegava cerca de 15 a 20 dB mais baixa. O ganho automático no servidor de telefonia, em Asterisk, corrigiu a escuta e a interrupção |
| Atende sem demora e já sabe o assunto | O contexto é carregado antes do alô, e não durante a primeira resposta |
| Tem voz e jeito próprios | Voz criada para ela, com sotaque carioca, ritmo rápido e expressão moderada |
| Fala como em uma conversa | Falas de até duas frases, exemplos no lugar de listas e cada expressão usada uma vez por ligação |
| Não inventa horário | A orientação é consultar a agenda antes de afirmar qualquer data |
| Lida com o silêncio | Pergunta se a pessoa está ouvindo e, depois de duas tentativas, continua por mensagem |
| Espera a despedida | Encerrar a ligação é uma ação separada da última fala, para não desligar antes do "tchau" |
| Pronuncia o nome da empresa direito | Um dicionário de pronúncia orienta a voz |

**O que aprendi:** boa parte do que parece "robótico" não vem do modelo de linguagem. Vem de áudio baixo, ferramenta chamada na hora errada e silêncio mal tratado.

## O que ela pode fazer

| Situação | O que acontece |
|---|---|
| Alguém liga para o WhatsApp | Atende com o nome do lead e o assunto em andamento |
| Lead aceita receber ligação | Liga em seguida, dentro do horário local dele |
| Lead: "Tem horário na quinta?" | Consulta a agenda durante a chamada e marca |
| Lead: "Vou te passar meu e-mail" | Pede o endereço por escrito para evitar erro de escuta |
| Equipe pede uma ligação com um objetivo | Conduz a conversa a partir da instrução recebida |
| A ligação cai | Envia mensagem para continuar por texto ou receber nova chamada |

## Diferenciais

- **Chega sabendo o contexto.** Conversas, reunião marcada e pedido da equipe entram antes do primeiro "alô".
- **Liga somente com permissão.** Sem aceite no WhatsApp, a chamada não acontece.
- **Marca durante a conversa.** O lead desliga com data e hora definidas.
- **Fala dois idiomas.** Português ou inglês, conforme o país do número.
- **Deixa registro completo.** Gravação, transcrição, resumo e próximo passo ficam na ficha do lead.

## Capacidades

| Capacidade | O que faz |
|---|---|
| Ligação receptiva | Identifica quem liga, busca o lead no CRM e abre a conversa com saudação e contexto próprios |
| Ligação ativa | Liga a pedido da equipe ou do lead, respeitando a permissão concedida no WhatsApp |
| Consentimento | Consulta a permissão antes de ligar e, quando ela não existe, envia o pedido por mensagem e aguarda |
| Agendamento por voz | Consulta horários, marca, remarca e cancela reuniões durante a chamada |
| Continuidade por texto | Pede o e-mail por escrito ou envia um contato da equipe pelo WhatsApp depois da ligação |
| Pós-ligação | Salva transcrição, resumo, próximo passo e gravação no CRM |
| Dois idiomas | Escolhe português ou inglês a partir do código do país do número |

## Arquitetura

```mermaid
flowchart TD
    A["Lead liga"] --> B["Prepara saudação e contexto"]
    C["Equipe ou lead pede ligação"] --> D{"Há permissão?"}
    D -->|"Sim"| E["Inicia a chamada"]
    D -->|"Não"| F["Pede permissão no WhatsApp"]
    F --> G["Fila de espera pelo aceite"]
    G --> E
    B --> H["Conversa no ElevenLabs"]
    E --> H
    H <--> I["Ferramentas no n8n"]
    I <--> J["Agenda e CRM"]
    H --> K["Processamento pós-ligação"]
    K --> L["CRM e memória do agente de texto"]
    K --> M["Aviso se a ligação caiu"]
```

## Etapas de processamento

### Ligação receptiva

1. O ElevenLabs aciona o n8n no início da chamada, por webhook autenticado.
2. O número é normalizado e o lead é procurado no CRM.
3. O fluxo reúne o contexto: conversa recente no WhatsApp, pedido da equipe, ligações anteriores e reunião existente ou combinada.
4. O agente recebe a saudação, o idioma e o contexto como variáveis da conversa.

### Ligação ativa

1. O pedido chega pela equipe, em conversa com a Flávia, ou pelo próprio lead.
2. O lead é localizado por nome ou telefone. Se houver mais de um resultado, o fluxo pede confirmação em vez de escolher.
3. O motivo e as instruções da ligação ficam guardados por tempo limitado.
4. O fluxo consulta a permissão de ligação na Meta. Com permissão, inicia a chamada por tronco SIP. Sem permissão, envia um modelo aprovado e coloca o lead na fila.
5. A cada minuto, outro workflow examina a fila, confere a permissão novamente e liga quando o aceite chega.

### Pós-ligação

1. O encerramento da chamada aciona o processamento, que busca os dados completos no ElevenLabs.
2. Direção, situação, duração, transcrição, resumo e próximo passo são gravados no CRM, junto com a gravação em áudio.
3. Quando houve conversa de fato, o resumo entra na memória do agente de texto.
4. Se a ligação caiu ou não se completou, o lead pode receber uma mensagem para escolher entre continuar por texto ou receber nova ligação.

## Condições e regras

- A fila de ligações só é atendida entre 8h e 21h no horário local do lead.
- O lead sai da fila antes da discagem, para que duas execuções não liguem para a mesma pessoa.
- Se a Meta não permitir nova ligação naquele momento, o atendimento segue por texto.
- Horários de reunião são oferecidos dentro da janela comercial e convertidos para o fuso do lead.
- Uma reunião só é marcada depois de validar horário e e-mail e de conferir a agenda outra vez.
- Mensagens após a ligação usam texto livre dentro da janela de 24 horas do WhatsApp e modelo aprovado fora dela.
- Não há aviso de ligação interrompida quando a conversa terminou com despedida ou desinteresse.

## Ferramentas e integrações

| Ferramenta na chamada | Função |
|---|---|
| Contexto | Reúne o histórico do lead no CRM, no WhatsApp e em ligações anteriores |
| Horários livres | Consulta a agenda, filtra por turno e explica quando não há vaga |
| Marcar reunião | Cria o evento com Google Meet e convite, e registra no CRM |
| Combinar por WhatsApp | Pede o e-mail por escrito após a chamada e lembra o lead se não houver resposta |
| Cancelar ou remarcar | Altera o evento, o CRM e a memória do agente de texto |
| Mandar contato | Envia o contato de alguém da equipe pelo WhatsApp |

## Tratamento de erros

- Falha ao consultar CRM ou contexto não impede o atendimento: a chamada segue com saudação genérica.
- A leitura dos dados da ligação e a gravação no CRM têm novas tentativas automáticas.
- O registro usa o identificador da ligação no provedor, o que evita duplicar a mesma chamada.
- Avisos e mensagens pós-ligação têm trava contra repetição.

## Limites conhecidos

- Depende da permissão de ligação do WhatsApp para iniciar chamadas.
- O agendamento atende a uma única agenda comercial, com duração fixa de reunião.
- O modelo de linguagem, a voz e as instruções completas da conversa ficam no ElevenLabs.

[Voltar aos agentes](README.md)
