<img src="../assets/vitrines/agente-lara.png" alt="Lara, agente da APTK Spirits, em uma conversa fictícia">

*Ilustração com dados fictícios.*

# Lara: consultora de expansão da APTK Spirits

A Lara atende pelo WhatsApp os candidatos a franqueado da APTK Spirits. Ela tira dúvidas, coleta dados de qualificação, agenda a reunião com a diretoria e acompanha o candidato até o encontro.

**Para que serve:** levar à diretoria candidatos já qualificados, com reunião marcada e contexto registrado.

| Item | Descrição |
|---|---|
| Canal | WhatsApp Cloud API (Meta) |
| Gatilhos | Mensagem recebida, entrada de lead novo, rotinas de follow-up, lembrete e retorno |
| Modelo de IA | OpenAI gpt-5.2 |
| Integrações | CRM em Supabase, Google Calendar e Google Meet, Redis |

## O que ela pode fazer

| Situação | O que acontece |
|---|---|
| "Quanto preciso investir?" | Explica os modelos e registra a capacidade informada |
| "Tenho um ponto na minha cidade" | Registra a região e segue a qualificação |
| "Quero falar com alguém" | Oferece horários e cria a reunião com Google Meet |
| "Me chama na quarta" | Guarda o combinado e retoma no dia |
| Diretoria: "Preciso mudar a de terça" | Leva novos horários ao candidato e ajusta a agenda |
| Candidato para de responder | Retoma de acordo com o ponto da conversa |

## Diferenciais

- **Cumpre o que promete.** O retorno combinado tem rotina própria e é cancelado se já houver reunião.
- **Atende os dois lados.** Candidato e diretoria resolvem a agenda com a mesma agente.
- **Não repete perguntas.** Os dados do formulário chegam antes da primeira mensagem.
- **Vigia a própria agenda.** Uma rotina confere se cada reunião marcada tem evento de verdade.
- **Abre a sala para o convidado.** A reunião é criada com acesso liberado, sem depender de alguém para admitir.

## Capacidades

| Capacidade | O que faz |
|---|---|
| Qualificação | Registra região, modelo de interesse, capacidade de investimento e experiência declaradas |
| Áudio recebido | Transcreve a mensagem de voz e guarda o áudio no CRM |
| Agendamento | Consulta a agenda, cria reunião com Google Meet, remarca e cancela |
| Retorno combinado | Agenda o contato para o momento pedido pelo candidato |
| Atendimento à diretoria | Permite que o responsável peça mudanças na agenda por conversa |
| Follow-up | Retoma conversas com modelo aprovado ou mensagem gerada a partir do contexto |
| Lembretes | Lembra o candidato e a diretoria antes da reunião |

## Arquitetura

```mermaid
flowchart TD
    A["Mensagem no WhatsApp"] --> B["Transcreve áudio e agrupa mensagens"]
    B --> C["Registra e busca o lead no CRM"]
    C --> D{"IA pausada?"}
    D -->|"Sim"| E["Atendimento humano"]
    D -->|"Não"| F["Lara"]
    F <--> G["Agenda e Google Meet"]
    F --> H["Processa a saída estruturada"]
    H --> I["Resposta no WhatsApp"]
    I --> J["Atualiza o CRM"]
    J --> K["Aviso de lead quente ou encaminhamento"]
    L["Rotinas de acompanhamento"] --> I
```

## Automações do projeto

| Automação | O que faz | Para quê |
|---|---|---|
| Página de franquias para o CRM | Grava o formulário já com modelo, cidade e faixa de capital | A Lara não pergunta de novo o que a pessoa informou |
| Anúncios da Meta para o CRM | Sincroniza os cadastros a cada 5 minutos e reconhece telefone repetido | Um candidato, uma ficha |
| Primeiro contato | Chama o lead novo com modelo aprovado | Falar enquanto o interesse é recente |
| Follow-up | Retoma quem não respondeu, conforme o ponto em que parou | Não perder candidato por silêncio |
| Retorno combinado | Cumpre o "me chama na quarta" | Honrar o que foi prometido na conversa |
| Lembrete de reunião | Avisa candidato e diretoria e confere se o evento existe | Reduzir faltas e evitar reunião sem evento na agenda |
| Oferta de remarcação | Leva ao candidato os horários propostos pela diretoria | Resolver a troca sem telefonema |
| Relatório semanal | Junta tráfego pago e funil da expansão em um e-mail | Mostrar do anúncio ao contrato em uma leitura |

No CRM, a operação tem ainda gráficos de leads por região e por modelo de loja, para mostrar onde a procura por franquias se concentra.

## Etapas de processamento

1. A mensagem é validada, transcrita quando é áudio e agrupada com as demais.
2. O lead é registrado ou localizado no CRM.
3. O agente recebe o histórico, os dados já coletados e as reuniões futuras.
4. A saída estruturada traz resposta, sentimento, etapa, qualificação, reunião e necessidade de encaminhamento.
5. O fluxo confere a pausa, envia a resposta e atualiza o CRM.
6. Leads com alto interesse e casos que exigem atenção geram aviso à equipe.

### Rotinas de acompanhamento

| Rotina | Frequência | Funcionamento |
|---|---|---|
| Primeiro contato | Na entrada do lead | Valida o telefone e envia modelo aprovado apenas a leads novos |
| Follow-up | A cada 30 minutos | Escolhe entre modelo aprovado e mensagem contextual |
| Retorno combinado | A cada 20 minutos | Cumpre o retorno entre 9h e 20h e desiste se já houver reunião |
| Oferta de remarcação | A cada minuto | Envia ao candidato os novos horários propostos, uma única vez por oferta |
| Lembrete de reunião | A cada 15 minutos | Avisa o candidato na véspera, na manhã do dia e uma hora antes. A diretoria recebe o aviso da véspera e o de uma hora antes |

## Condições e regras

- O lembrete só sai se o evento existir e estiver confirmado na agenda.
- O lembrete da véspera é dispensado quando a reunião foi marcada há pouco tempo.
- Mudanças pedidas pela diretoria são comunicadas ao candidato correspondente. Se não for possível identificar a reunião com segurança, o aviso não é enviado.
- A pausa da IA é verificada antes e durante a preparação da resposta.
- Fora da janela de 24 horas, somente modelos aprovados são usados.

## Ferramentas e integrações

| Ferramenta | Função |
|---|---|
| Verificar disponibilidade | Consulta a agenda da diretoria |
| Criar reunião | Aciona um workflow dedicado à criação do evento com Meet |
| Remarcar e cancelar | Altera o evento existente |
| Agendar retorno | Guarda data e motivo do próximo contato |
| Propor horários | Encaminha ao candidato opções sugeridas pela diretoria |

## Tratamento de erros

- Uma verificação periódica aponta reunião que sumiu da agenda, registro sem evento correspondente e agenda indisponível.
- Os alertas dessa verificação têm intervalo mínimo, para não repetir o mesmo problema.
- O follow-up registra envio ou falha e aguarda quando o modelo ainda não foi aprovado.
- Avisos à equipe têm texto alternativo e controle de duplicidade.

## Limites conhecidos

- Responde somente em texto. Não envia mensagens de voz.
- Não interpreta imagens.
- Os dados de qualificação são os declarados pelo candidato, sem verificação externa.

[Voltar aos agentes](README.md)
