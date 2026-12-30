# Atendimento

O módulo reúne as conversas de WhatsApp da operação e define quem está respondendo: a agente de IA ou uma pessoa. O problema que resolve é a passagem entre os dois. Sem controle, a IA e o atendente respondem ao mesmo tempo, ou o cliente fica sem resposta porque cada lado supõe que o outro está cuidando.

![Conversa de WhatsApp dentro do CRM](../../assets/telas/crm-conversas.png)

*Conversa de WhatsApp dentro do CRM. Dados fictícios.*

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Lista de conversas | Mostra conversas com busca, situação e filtro por etiqueta de campanha. | Encontrar a conversa certa sem usar o celular de ninguém |
| Conversa | Exibe mensagens em tempo real, com separação por dia e autor. | Acompanhar ao vivo e saber se quem falou foi a IA ou a equipe |
| Pausa da IA | Interrompe a agente para uma pessoa assumir a conversa. | Evitar que IA e pessoa respondam ao mesmo tempo |
| Resposta humana | Envia texto, foto, vídeo ou documento pelo próprio CRM. | O cliente continua no mesmo número, e o histórico fica na empresa |
| Mídia | Reproduz áudio, imagem, vídeo e documento, com transcrição de áudio recebido. | Ler um áudio é mais rápido que ouvir, e o arquivo não se perde |
| Status de entrega | Indica se a mensagem foi enviada, entregue, lida ou não entregue. | Saber se vale esperar a resposta ou ligar |
| Indicador de digitação | Avisa que a agente está preparando uma resposta. | Evitar que alguém escreva por cima da agente |
| Ligações na conversa | Insere chamadas de voz na ordem em que aconteceram. | Ler o relacionamento inteiro em ordem, por texto e por voz |

A estrutura é geral. A pausa e o envio humano são habilitados por agente, e estão descritos aqui do ponto de vista da operação da Patrimóvel.

## Como funciona

### Lista de conversas

A lista permite buscar conversas e abre com todas elas. Conversas iniciadas pela própria agente em campanhas, como reativação da base e sugestão de imóvel, têm etiquetas e podem ser separadas do atendimento do dia. Etiquetas de origem do lead não viram filtro, para não esconder um interessado novo.

Ao sair do quadro de leads para a conversa, o sistema abre o contato certo mesmo que a conversa esteja fora do período filtrado. Se não houver conversa, a tela informa.

### Pausa da IA

Uma faixa no topo mostra quem está atendendo. Ao pausar, a agente para de responder naquela conversa e o campo de envio aparece com o cursor pronto. A pausa vale até a meia-noite ou até alguém devolver a conversa para a agente. Cada nova mensagem humana mantém a pausa ativa.

Ver uma conversa e agir nela são permissões diferentes. O servidor confere as duas: quem só acompanha lê tudo, mas não pausa nem envia. Pausas e devoluções ficam registradas na própria conversa, com o nome de quem agiu.

Quando a pausa termina, o sistema informa à agente o intervalo em que houve atendimento humano, para que ela leia o que foi tratado antes de voltar a responder.

### Resposta humana

A mensagem enviada pelo CRM sai assinada com o nome de quem escreveu. É possível anexar arquivos ou colar uma imagem copiada, com legenda opcional. O sistema confere o tamanho antes do envio, conforme o tipo de arquivo.

O WhatsApp só permite mensagem livre até 24 horas depois da última mensagem do cliente. Fora dessa janela, o campo continua visível, porém bloqueado e com a explicação. A pausa é aplicada antes do envio e permanece mesmo se ele falhar, para que a IA não atropele quem está assumindo.

### Mídia

Imagens, vídeos e documentos abrem dentro da conversa. Quando o arquivo não chegou, a tela informa qual mídia está indisponível, em vez de omitir a mensagem. O reprodutor de áudio trata o formato usado pelo WhatsApp também em navegadores que não o suportam: a conversão ocorre só quando a pessoa toca em reproduzir, o que evita baixar todos os áudios ao abrir a conversa.

O áudio do cliente aparece acompanhado da transcrição feita pela agente. No áudio enviado pela agente, o texto falado também é exibido, para que quem assume leia sem precisar ouvir.

### Status de entrega e digitação

As mensagens de saída usam sinais equivalentes aos do WhatsApp: enviada, entregue, lida ou não entregue, com o motivo da falha quando informado. Como o WhatsApp nem sempre confirma a leitura de cada mensagem, a leitura da mais recente também marca as anteriores.

O indicador de digitação tem prazo. Ele some quando a resposta chega ou quando o prazo vence, para não ficar preso na tela se a automação for interrompida.

### Ligações na conversa

Chamadas aparecem como cartões entre as mensagens, com direção, duração e horário. Quando há gravação ou transcrição, o cartão permite ouvir a chamada e ler o que foi falado.

## Fluxo de utilização

```mermaid
sequenceDiagram
    participant C as Cliente
    participant I as Agente de IA
    participant R as CRM
    participant P as Atendente
    C->>I: Mensagem no WhatsApp
    I->>R: Registra mensagem e digitação
    I->>C: Resposta automática
    P->>R: Pausa a IA
    R-->>I: Conversa em atendimento humano
    P->>R: Escreve ou anexa arquivo
    R->>C: Mensagem assinada
    C-->>R: Entregue e lida
    P->>R: Devolve para a IA
    R-->>I: Intervalo do atendimento humano
    I->>C: Retoma com contexto
```

1. A agente atende e a equipe acompanha em tempo real.
2. Quando precisa intervir, a pessoa pausa a IA e responde.
3. O status de cada envio aparece na mensagem.
4. Ao terminar, devolve a conversa. Se esquecer, a agente volta à meia-noite.

## Automações e integrações

- WhatsApp pela API oficial da Meta, para mensagens, mídia e status de entrega.
- n8n para executar a agente e repassar os envios humanos.
- Supabase Realtime para atualizar a conversa sem recarregar.
- Armazenamento de arquivos para anexos e mídias.

## Inteligência artificial

A agente Fernanda conduz o atendimento inicial, interpreta texto e áudio e respeita a pausa definida pela equipe. O CRM controla o estado da conversa, e a execução da agente ocorre em workflows do n8n.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Manter o atendimento em um canal oficial, com registro único. |
| Gestores | Saber quem assumiu cada conversa e quando. |
| Corretores | Entrar na conversa sem disputar a resposta com a IA. |
| Clientes | Continuar no mesmo número ao passar da IA para uma pessoa. |

[Voltar ao CRM](../README.md)
