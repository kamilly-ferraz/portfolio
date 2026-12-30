<img src="../assets/vitrines/agente-estagiario.png" alt="Estagiário Sr. em uma conversa fictícia de estudo">

*Ilustração com dados fictícios.*

# Estagiário Sr.: tutor e atendimento do Economia do Dia

O Estagiário Sr. atende no WhatsApp quem estuda ou pretende estudar com a plataforma Economia do Dia. Ele explica conteúdo, resolve questões enviadas por texto, áudio ou foto, consulta o material da plataforma e apresenta os planos disponíveis.

**Para que serve:** tirar a dúvida no momento do estudo, com base no material do curso, e apresentar os planos a quem ainda não é aluno.

| Item | Descrição |
|---|---|
| Canal | WhatsApp Cloud API (Meta) |
| Gatilhos | Mensagem recebida, rotina de follow-up, resposta enviada pelo painel |
| Modelo de IA | OpenAI gpt-5.2, com pesquisa na internet |
| Integrações | Plataforma Economia do Dia em Supabase, OpenAI, Redis |

## O que ele pode fazer

| Situação | O que acontece |
|---|---|
| Foto de uma questão | Lê enunciado, alternativas, gráfico e tabela e explica a solução |
| Áudio com uma dúvida | Transcreve e responde por etapas |
| "Quero treinar esse tema" | Traz uma questão semelhante do banco |
| "Como fui no último simulado?" | Consulta a conta ligada ao número da conversa |
| "Qual plano serve para mim?" | Consulta o catálogo ativo e compara as opções |

## Diferenciais

- **Enxerga a questão.** O aluno fotografa a tela ou a apostila, sem digitar.
- **Usa o comentário oficial.** Quando a questão existe no banco, a explicação parte dele.
- **Protege a conta do aluno.** Só consulta os dados do número que está conversando.
- **Não responde preço de memória.** O valor vem do catálogo no momento da pergunta.
- **Divide o atendimento com a equipe.** Uma resposta pelo painel pausa a IA.

## Capacidades

| Capacidade | O que faz |
|---|---|
| Dúvidas de conteúdo | Responde com apoio das apostilas e de pesquisa na internet |
| Questões de simulado | Localiza questões semelhantes no banco e usa o comentário oficial quando existe |
| Leitura de imagem | Extrai enunciado, alternativas, gráficos e tabelas de uma foto |
| Áudio recebido | Transcreve mensagens de voz |
| Conta do aluno | Consulta provas recentes, notas e questões erradas de quem está conversando |
| Planos | Consulta o catálogo ativo antes de informar valores e conteúdo |
| Registro de lead | Atualiza interesse, certificação e etapa no painel |

## Arquitetura

```mermaid
flowchart TD
    A["Mensagem no WhatsApp"] --> B{"Tipo de mensagem"}
    B -->|"Texto"| E["Agrupa mensagens"]
    B -->|"Áudio"| C["Transcrição"]
    B -->|"Imagem"| D["Leitura da imagem"]
    B -->|"Outro"| O["Informa os formatos aceitos"]
    C --> E
    D --> E
    E --> F{"IA pausada?"}
    F -->|"Sim"| G["Equipe responde pelo painel"]
    F -->|"Não"| H["Estagiário Sr."]
    H <--> I["Catálogo, questões, apostilas e conta"]
    H --> J["Resposta em balões"]
    J --> K["Registro no painel"]
    H --> L["Aviso à equipe"]
```

## Etapas de processamento

1. O webhook confirma o recebimento à Meta e separa a mensagem por tipo.
2. Áudio é transcrito e imagem é convertida em texto.
3. O fluxo espera a pessoa terminar de escrever e reúne as mensagens.
4. A mensagem é registrada no painel e a pausa da IA é conferida.
5. O agente recebe a situação da conversa e a identificação do cliente, consulta ferramentas e responde.
6. A resposta é ajustada ao formato do WhatsApp, dividida em balões e enviada.
7. O painel recebe a resposta e as confirmações de entrega e leitura.

### Follow-up

A cada 10 minutos, uma rotina procura conversas sem resposta. São no máximo três mensagens, com 24 horas entre elas, enviadas das 9h às 20h. A contagem recomeça quando a pessoa responde. A rotina pode ser ligada ou desligada pela configuração da plataforma.

### Resposta pelo painel

A equipe pode assumir a conversa no painel administrativo. O workflow valida o acesso, pausa a IA, envia texto, foto, documento, vídeo ou áudio e grava o resultado. O envio é recusado quando não há permissão ou quando a janela de 24 horas terminou.

## Condições e regras

- Preços e planos são consultados no catálogo, e não respondidos de memória.
- A consulta à conta usa o número da própria conversa.
- Reações e mensagens de sistema não geram resposta.
- Conversas de teste passam pelo fluxo sem envio ao WhatsApp.

## Ferramentas e integrações

| Ferramenta | Função |
|---|---|
| Consultar catálogo | Planos, simulados e condições de pagamento vigentes |
| Buscar questão | Questões parecidas com o texto recebido |
| Buscar apostila | Trechos do material sobre um tema |
| Consultar minha conta | Desempenho do próprio aluno |
| Registrar lead | Dados e etapa no painel |

## Tratamento de erros

- A transcrição tem nova tentativa, e o envio da resposta tem até três tentativas.
- Falhas ao registrar no painel não impedem a resposta ao cliente.
- O follow-up grava envio ou falha por contato.

## Limites conhecidos

- O agente responde somente em texto. O envio de áudio existe apenas para a equipe, pelo painel.
- Não lê documentos nem vídeos enviados pelo cliente.
- Não faz agendamentos.

[Voltar aos agentes](README.md)
