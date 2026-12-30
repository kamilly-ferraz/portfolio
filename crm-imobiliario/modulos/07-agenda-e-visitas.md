# Agenda e visitas

O módulo reúne visitas e ligações da operação em um calendário único e controla a confirmação de cada compromisso. Ele separa dois momentos que costumam se confundir: o horário combinado na conversa com a agente de IA e o horário confirmado por uma pessoa da equipe.

![Calendário de visitas e ligações](../../assets/telas/crm-agenda.png)

*Calendário de visitas e ligações. Dados fictícios.*

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Calendário | Mostra compromissos por ano, mês ou semana, com cores por situação. | Ver a semana de toda a equipe e evitar choque de horário |
| Visitas a confirmar | Lista o que aguarda confirmação, agrupado por dia. | A IA pré-agenda, mas quem garante a visita é uma pessoa |
| Confirmação | Valida a visita e atualiza etapa, responsável e calendário externo. | Uma ação só mantém funil e calendário iguais |
| Cancelamento e reagendamento | Exigem motivo e preservam o histórico. | Entender por que as visitas caem |
| Falta do cliente | Registra a ausência e permite pedir novo contato para remarcar. | Transformar a ausência em nova tentativa |
| Novo agendamento | Marca visita ou ligação a partir do calendário ou da ficha. | Marcar sem sair do atendimento |
| Eventos do Outlook | Exibe e permite editar compromissos criados fora do CRM. | A equipe já usa o Outlook, e as duas agendas precisam bater |
| Exportação | Gera CSV dos compromissos. | Levar os compromissos para outra análise |

## Como funciona

### Calendário

O calendário reúne três origens: visitas pré-agendadas pela agente Fernanda, agendamentos da equipe e eventos do Outlook. Cada compromisso registra quem agendou, quem confirmou e quem cancelou. Uma faixa no topo destaca as visitas que ainda aguardam confirmação.

A tela se atualiza a cada dois minutos, e os eventos do Outlook são trazidos a cada dez. Abrir um compromisso mostra um resumo do lead ao lado, sem sair da agenda.

### Confirmação

A agente pré-agenda, e uma pessoa entra em contato e confirma. Ao confirmar, o sistema move o lead para Visita Confirmada, define o responsável se ainda não houver um e registra o compromisso no Outlook. A confirmação também prepara a mensagem de aviso ao cliente.

O cancelamento exige motivo. O lead volta ao atendimento e a agente passa a saber que a visita não vai ocorrer, para não tratá-la como marcada. No reagendamento, a equipe informa se o novo horário já foi combinado com o cliente ou se ainda precisa ser confirmado.

### Falta do cliente

Uma visita já passada pode ser marcada como falta em até 14 dias. O lead volta para Em Atendimento, com uma nota no histórico. A pessoa escolhe se a agente deve chamar o cliente para remarcar. Esse contato respeita o horário das 8h às 20h.

### Novo agendamento

Na visita, o imóvel é obrigatório, e os já enviados ao lead aparecem primeiro. Na ligação, define-se a duração, de 15, 30 ou 60 minutos, e o motivo. Quem agenda pode marcar o compromisso como já confirmado, para os casos combinados diretamente com o cliente. O bloco de visitas e ligações também está na ficha do lead, com o histórico de mudanças.

### Eventos do Outlook

Compromissos criados no Outlook sem ligação com um lead aparecem no calendário e podem ser editados ou excluídos ali. Como não têm lead associado, não passam pelo fluxo de confirmação.

### Interpretação de respostas

Quando o cliente escreve sobre uma visita, o texto é classificado por regras em remarcar, cancelar, atraso, combinado com a equipe ou confirmação. A ordem é intencional: uma mensagem que confirma presença e pede outro horário é tratada como remarcação.

## Fluxo de utilização

```mermaid
flowchart TD
    A["Fernanda pré-agenda a visita"] --> B["Visitas a confirmar"]
    A2["Equipe cria agendamento"] --> B
    A2 -->|"Já combinado"| D
    B --> C{"Contato com o cliente"}
    C -->|"Confirma"| D["Visita confirmada"]
    C -->|"Muda o horário"| E["Reagendar com motivo"]
    E --> B
    C -->|"Desiste"| F["Cancelar com motivo"]
    F --> G["Lead volta ao atendimento"]
    D --> H["Outlook e aviso ao cliente"]
    H --> I{"Cliente compareceu?"}
    I -->|"Sim"| J["Segue para proposta"]
    I -->|"Não"| K["Registrar falta e remarcar"]
```

1. A visita entra como pré-agendada ou é criada pela equipe.
2. Uma pessoa fala com o cliente e confirma, reagenda ou cancela.
3. A confirmação atualiza funil, responsável e Outlook.
4. Depois do horário, a falta pode ser registrada para retomar o contato.

## Automações e integrações

- Integração com o Outlook nos dois sentidos por workflows no n8n: o CRM cria e altera eventos, e os eventos da equipe voltam ao calendário.
- Mensagem de confirmação ao cliente pelo WhatsApp quando uma pessoa confirma a visita.
- Alerta à equipe para visitas pedidas para o mesmo dia, descrito em [Painel inicial](01-painel-inicial.md).

## Inteligência artificial

A agente Fernanda combina data e horário na conversa e cria a pré-agenda. A decisão de confirmar é humana. A classificação das respostas sobre visitas usa regras de texto, não um modelo de linguagem.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Ter visitas, ligações e Outlook em um só calendário. |
| Gestores | Ver o que está sem confirmação e por que visitas foram canceladas. |
| Corretores | Agendar com o imóvel certo e o resumo do lead à mão. |
| Clientes | Receber confirmação de uma pessoa e poder remarcar pela conversa. |

[Voltar ao CRM](../README.md)
