<img src="../assets/vitrines/agente-flavia-sdr.png" alt="Flávia SDR em conversas fictícias">

*Ilustração com dados fictícios.*

# Flávia SDR: pré-vendas pelo WhatsApp

A Flávia SDR atende leads da Funil Faixa Preta no WhatsApp oficial. Ela conversa por texto e áudio, qualifica o interesse, agenda reuniões e mantém o CRM atualizado. O mesmo número também atende a equipe interna, que consulta leads e pede ações em linguagem natural.

**Para que serve:** dar resposta imediata a cada lead e permitir que a equipe consulte e atualize o CRM por mensagem.

| Item | Descrição |
|---|---|
| Canal | WhatsApp Cloud API (Meta) |
| Gatilhos | Mensagem recebida, formulário de anúncio da Meta, agendamentos de lembrete e follow-up |
| Modelo de IA | OpenAI gpt-5.2 no atendimento e na consulta da equipe; gpt-6.1-terra na prospecção; gpt-6-luna na adaptação do texto para fala |
| Integrações | CRM em Supabase, Google Calendar e Google Meet, ElevenLabs, CloudConvert, Redis |

## O que ela pode fazer

| Situação | O que acontece |
|---|---|
| Lead: "Vi o anúncio, como funciona?" | Entende o negócio, explica o serviço e conduz para a reunião |
| Lead envia um áudio | Transcreve e responde também em áudio |
| Lead: "Prefiro que me liguem" | Aciona a ligação do agente de voz |
| Lead: "Preciso remarcar" | Mostra horários livres e troca o evento na agenda |
| Equipe: "Quais reuniões eu tenho amanhã?" | Consulta a agenda e responde no WhatsApp |
| Equipe: "Marque a Ana para quinta às 15h" | Cria a reunião e avisa o lead |
| Equipe: "Mova este lead e anote o que combinamos" | Atualiza etapa e anotações no CRM |
| Equipe: "Ligue para este lead e fale da proposta" | Repassa motivo e instruções ao agente de voz |

## Diferenciais

- **Um número, dois públicos.** O mesmo contato atende o lead e a equipe, com permissões e ferramentas separadas.
- **Voz quando a conversa pede.** Quem manda áudio pode receber áudio. Se a voz falhar, o texto chega.
- **Memória compartilhada.** O que foi dito na ligação aparece na conversa por texto, e o contrário também.
- **Confere a pausa duas vezes.** Se alguém assume enquanto a resposta é escrita, a IA não envia.
- **Pergunta antes de alterar.** Dois leads com nomes parecidos geram uma confirmação.

## Capacidades

| Capacidade | O que faz |
|---|---|
| Texto | Conversa com o lead e com a equipe |
| Áudio recebido | Baixa, converte e transcreve a mensagem de voz |
| Áudio enviado | Responde com voz sintetizada quando o lead mandou áudio ou pediu resposta em áudio |
| Agendamento | Consulta horários, cria, remarca e cancela reuniões |
| Ligação | Aciona o [agente de voz](agente-de-voz.md) quando o lead pede para receber uma chamada |
| Lembretes | Lembra a reunião e trata os botões de confirmar, cancelar e remarcar |
| Follow-up | Retoma conversas sem resposta, com opção de vídeo |
| Consulta da equipe | Busca leads, lê conversas, consulta a agenda e executa ações pedidas pela equipe |

### Caminhos de atendimento

| Caminho | Público | Resposta em áudio |
|---|---|---|
| Atendimento principal | Leads da agência | Sim |
| Pós-atendimento | Leads que já passaram pela qualificação | Não |
| Prospecção | Academias de jiu-jitsu contatadas ativamente | Não |
| Consulta da equipe | Equipe interna, por texto ou áudio | Não |

## Arquitetura

```mermaid
flowchart TD
    A["Mensagem no WhatsApp"] --> B{"Quem escreve?"}
    B -->|"Equipe"| C["Agente de consulta"]
    B -->|"Prospecção"| D["Agente de prospecção"]
    B -->|"Lead"| E["Transcreve áudio e agrupa mensagens"]
    E --> F{"IA pausada?"}
    F -->|"Sim"| G["Atendimento humano"]
    F -->|"Não"| H["Agente SDR"]
    H <--> I["Agenda, ligação e memória"]
    H --> J{"Responder em áudio?"}
    J -->|"Sim"| K["Roteiro falado e síntese de voz"]
    J -->|"Não"| L["Texto no WhatsApp"]
    K --> M["CRM"]
    L --> M
```

## Etapas de processamento

1. O webhook recebe a mensagem e separa equipe, lead e prospecção.
2. Áudios são baixados da Meta, convertidos e transcritos.
3. Mensagens enviadas em sequência são agrupadas, e só a última dispara a resposta.
4. O fluxo confere pedidos de descadastro e a pausa da IA.
5. O agente responde em formato estruturado, usando memória da conversa e ferramentas.
6. A pausa é conferida outra vez antes do envio.
7. A resposta sai em texto ou áudio. Links contidos em uma resposta falada seguem também por escrito.
8. Conversa, etapa e dados do lead são registrados no CRM.

### Ações da equipe sobre o lead

Um workflow próprio move o lead de etapa, atualiza nome, e-mail, valor e Instagram e acrescenta anotações com data e autoria. Ele valida os dados, pergunta quando o nome corresponde a mais de um lead e confere a gravação antes de confirmar.

## Condições e regras

- A resposta em áudio só é usada quando a conversa pede esse formato.
- Quem pede para não receber mensagens é bloqueado para envios automáticos, e o CRM é atualizado.
- Lembretes são conciliados com a agenda antes do envio.
- Follow-ups conferem descadastro, situação do lead e aprovação do modelo na Meta.
- Com a IA pausada, o atendimento automático não responde nem envia lembretes e follow-ups da prospecção.

## Ferramentas e integrações

| Agente | Ferramentas |
|---|---|
| Atendimento | Consultar disponibilidade, criar evento, cancelar ou remarcar, pedir ligação |
| Pós-atendimento | Consultar disponibilidade, criar evento e consultar base de conhecimento |
| Prospecção | Consultar disponibilidade, criar evento, cancelar ou remarcar, pedir ligação |
| Consulta da equipe | Buscar lead, leads recentes, conversa do lead, agenda, gerenciar reunião, atualizar lead, ligar para lead |

Dois workflows complementares estão ativos, um para a agenda pedida pela equipe e outro para retomar a conversa depois da pausa. O funcionamento interno deles não é detalhado nesta ficha.

## Tratamento de erros

- Se a síntese ou o envio do áudio falhar, a mesma resposta é enviada em texto.
- Consultas de pausa e síntese de voz têm nova tentativa automática.
- No atendimento principal, uma saída fora do formato esperado passa por correção antes de seguir.
- Avisos à equipe são deduplicados e têm texto alternativo quando o modelo não pode ser usado.
- Falhas de execução seguem para o alerta descrito em [Confiabilidade](confiabilidade.md).

## Limites conhecidos

- Não interpreta imagens: o recebimento é apenas registrado.
- A resposta em áudio existe somente no atendimento principal.
- Fora da janela de 24 horas, o contato depende de modelos aprovados pela Meta.

[Voltar aos agentes](README.md)
