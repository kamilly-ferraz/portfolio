<img src="../assets/vitrines/agente-helena.png" alt="Helena, agente do Kempinski Laje de Pedra, em uma conversa fictícia">

*Ilustração com conversa fictícia.*

# Helena: consultora do Kempinski Laje de Pedra

A Helena recebe pelo WhatsApp os interessados nas residências do Kempinski Laje de Pedra, em Canela, no Rio Grande do Sul. Ela apresenta o empreendimento, entende o que a pessoa busca e entrega ao corretor um lead com contexto.

**Para que serve:** responder na hora com informação do próprio empreendimento, e levar ao corretor somente quem demonstrou interesse.

| Item | Descrição |
|---|---|
| Canal | WhatsApp Cloud API (Meta) |
| Gatilhos | Mensagem recebida, formulário preenchido e rotinas de acompanhamento |
| Modelo de IA | OpenAI gpt-5.2 no atendimento |
| Integrações | DPSales, RD Station, Supabase, Redis e busca na internet |

## O que ela faz

| Situação | O que acontece |
|---|---|
| "Gostaria de conhecer o projeto" | Apresenta o empreendimento a partir do material oficial |
| "É para passar temporadas" | Ajusta a conversa ao objetivo da pessoa |
| "Quero falar com um corretor" | Encaminha com o resumo do interesse |
| Preenchimento do formulário | Faz o primeiro contato e cria o lead |
| Conversa parada | Retoma em até quatro contatos e encerra |

## Diferenciais

- **Tom de alto padrão.** Respostas próprias para um público que espera atendimento reservado.
- **Conhecimento em três fontes.** Material interno, sites oficiais e busca na internet.
- **Filtro de interesse.** Texto automático de anúncio não ocupa a fila do corretor.
- **Entrega com contexto.** O corretor recebe uma orientação sobre como continuar.
- **Relatório ao cliente.** O volume de conversas é enviado todo mês.

## Capacidades

| Capacidade | O que faz | Para quê |
|---|---|---|
| Base de conhecimento | Consulta o material do empreendimento antes de responder | Falar com precisão, sem improvisar |
| Leitura dos sites oficiais | Busca páginas do projeto durante a conversa | Complementar com informação publicada |
| Áudio recebido | Transcreve mensagens de voz | Atender quem prefere falar |
| Qualificação | Separa interesse real de contato por engano | Poupar o tempo do corretor |
| Encaminhamento | Passa a conversa a um especialista quando a pessoa pede ou aceita | Entregar o momento da venda a uma pessoa |
| Orientação ao corretor | Escreve um resumo com o que foi conversado | Evitar que o cliente repita tudo |
| Memória | Guarda o contexto recente da conversa | Manter a continuidade |

## Arquitetura

```mermaid
flowchart TD
    A["Mensagem no WhatsApp"] --> B["Transcreve áudio e agrupa mensagens"]
    B --> C["Helena"]
    C <--> D["Base de conhecimento"]
    C <--> E["Sites oficiais e busca"]
    C <--> F["Memória em Redis"]
    C --> G["Saída estruturada"]
    G --> H["Resposta no WhatsApp"]
    G --> I{"Interesse real?"}
    I -->|"Sim"| J["Lead no CRM com resumo"]
    I -->|"Não"| K["Fora da fila do corretor"]
    J --> L["Distribuição entre corretores"]
```

## RAG: a base de conhecimento

<picture>
<source media="(max-width: 600px)" srcset="../assets/diagramas/rag-celular.svg">
<img src="../assets/diagramas/rag.svg" width="100%" alt="Três fontes viram 207 trechos em uma base vetorial, consultada a cada pergunta">
</picture>

Antes de responder sobre o empreendimento, a Helena procura no material dele os trechos mais próximos da pergunta.

| Etapa | Como funciona |
|---|---|
| Fontes | Site oficial (96 trechos), material do corretor (96) e cardápio do restaurante (15) |
| Trechos | 207, cada um com a origem registrada |
| Embeddings | OpenAI text-embedding-3-small, com 1.536 dimensões |
| Armazenamento | PostgreSQL com pgvector, no Supabase |
| Busca | Função que compara a pergunta com os trechos por semelhança |
| Uso | O agente chama a busca como ferramenta e responde com o que encontrou |

```mermaid
flowchart LR
    A["Site, material e cardápio"] --> B["207 trechos"]
    B --> C["Embeddings"]
    C --> D["Base vetorial"]
    Q["Pergunta do cliente"] --> S["Busca por semelhança"]
    D --> S
    S --> R["Resposta da Helena"]
```

## Automações do projeto

| Automação | O que faz | Para quê |
|---|---|---|
| Formulário para primeiro contato | Recebe o cadastro do RD Station, envia um modelo aprovado e cria o lead | Falar com a pessoa enquanto o interesse é recente |
| Acompanhamento em quatro toques | Retoma a conversa com um resumo do assunto e encerra no dia seguinte | Recuperar quem parou de responder, com limite definido |
| Entrada no CRM | Decide pelo desfecho da conversa se o lead segue para o corretor | Manter a fila comercial limpa |
| Atualização de notas | Leva ao CRM o que surgiu depois da criação do lead | O corretor trabalha com a versão mais recente |
| Relatório mensal | Conta conversas e mensagens e envia por e-mail | Prestar contas do uso do agente |
| Monitor do canal | Consulta de hora em hora a situação do número | Saber de um problema antes de o cliente relatar |
| Alerta de erro | Avisa qual etapa falhou e o provável motivo | Reduzir o tempo de correção |

## Etapas de processamento

1. A mensagem é identificada, transcrita quando é áudio e agrupada com as seguintes.
2. O agente recebe o histórico e consulta o material do empreendimento.
3. A saída estruturada separa resposta, dados do lead, qualificação, encaminhamento e orientação ao corretor.
4. A resposta é enviada, e o estado da conversa fica guardado para as rotinas.
5. Com interesse confirmado, o lead é criado ou localizado no CRM e distribuído.

## Condições e regras

- O texto automático de um anúncio não conta como interesse.
- O acompanhamento para assim que a pessoa responde.
- Quem só preencheu o formulário recebe apenas modelo aprovado até responder.
- Se o envio do primeiro contato falha, o lead entra no CRM mesmo assim, com aviso.

## Tratamento de erros

- A ausência do lead na busca do CRM é tratada como caso normal e leva à criação.
- A falha do contador de mensagens não interrompe o atendimento.
- Os alertas têm intervalo mínimo por fluxo, para não repetir o mesmo aviso.

## Limites conhecidos

- Responde somente em texto.
- O CRM do cliente não oferece alteração de responsável por API. Trocas fora da distribuição são feitas no painel.

[Voltar aos agentes](README.md)
