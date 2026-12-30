<img src="../assets/vitrines/agente-grupos.png" alt="Assistente dos grupos respondendo à equipe sobre pedidos de um cliente">

*Ilustração com dados fictícios.*

# Assistente dos grupos de clientes

A Funil Faixa Preta atende clientes em grupos de WhatsApp. Este agente lê os grupos cadastrados, separa o que precisa de resposta, acompanha o prazo e responde à equipe, em conversa privada, sobre o que aconteceu em cada um.

**Para que serve:** impedir que um pedido se perca entre dezenas de mensagens e dispensar a leitura de todos os grupos.

| Item | Descrição |
|---|---|
| Canal | Grupos de WhatsApp para leitura e conversa privada para a equipe |
| Gatilhos | Mensagem nova no grupo, pergunta da equipe e verificação de prazos |
| Modelo de IA | OpenAI |
| Integrações | Z-API, tabelas de dados do n8n e Redis |

## O que ele pode fazer

| Pedido da equipe | O que acontece |
|---|---|
| "O que este cliente pediu na semana?" | Lê as mensagens do período e resume |
| "O que está sem resposta?" | Lista as pendências abertas do grupo |
| "Quem respondeu aquele pedido?" | Informa pessoa, dia e horário |
| "Resuma a conversa de ontem" | Reúne os pontos do dia |

Sem que ninguém peça, ele também:

- transcreve os áudios enviados nos grupos;
- classifica se a mensagem do cliente exige resposta;
- identifica qual resposta da equipe resolve qual pedido;
- sinaliza o pedido que passou do prazo.

## Diferenciais

- **Entende o que é pendência.** "Ok, obrigado" e figurinhas não geram cobrança.
- **Liga a resposta ao pedido certo.** Uma mensagem da equipe sobre outro assunto não encerra a pendência.
- **Economiza IA.** Mensagens simples são resolvidas por regras, e só as demais vão ao modelo.
- **Só consulta.** O assistente não escreve no grupo nem altera pendências.
- **Reconhece a equipe.** Quem não está cadastrado não recebe resposta no privado.
- **Resiste a instruções no texto.** O conteúdo dos grupos é tratado como dado, e ordens escritas nele são ignoradas.

## Arquitetura

```mermaid
flowchart TD
    A["Mensagem no grupo"] --> B["Transcreve áudio e descarta repetida"]
    B --> C{"Quem escreveu?"}
    C -->|"Cliente"| D["Classifica a mensagem"]
    D --> E["Abre pendência com prazo"]
    C -->|"Equipe"| F["Relaciona com a pendência"]
    F --> G["Encerra a que foi respondida"]
    E --> H["Verificação de prazos"]
    H --> I["Aviso à equipe"]
    J["Pergunta da equipe no privado"] --> K["Assistente dos grupos"]
    K <--> L["Mensagens e pendências"]
```

## Condições e regras

- Grupo novo é cadastrado como inativo até alguém liberar.
- O prazo pode ser diferente para cada grupo.
- Para falar do conteúdo de uma conversa, o agente precisa consultar as mensagens antes de responder.

## Tratamento de erros

- Mensagem repetida é ignorada.
- Se a IA não classificar, regras assumem a decisão.

## Limites conhecidos

- Só conhece o que foi enviado depois da entrada do número no grupo.
- A lista de equipe e de grupos precisa ser mantida atualizada.

[Voltar aos agentes](README.md)
