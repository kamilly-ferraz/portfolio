<img src="../assets/vitrines/agente-social-media.png" alt="Agente de Social Media com publicações fictícias">

*Ilustração com dados fictícios.*

# Agente de Social Media Estratégico

Este agente prepara o calendário mensal de conteúdo para redes sociais. Ele não conversa com clientes: analisa o contexto da marca, define a estratégia, redige cada publicação e entrega rascunhos no CRM para revisão humana.

**Para que serve:** entregar um mês planejado e redigido, para que a equipe use o tempo em revisar e produzir.

| Item | Descrição |
|---|---|
| Canal | CRM, sem conversa direta por WhatsApp |
| Gatilhos | Agendamento mensal, no primeiro dia do mês, e pedido feito pelo CRM |
| Modelo de IA | OpenAI gpt-6.1-terra, em dois agentes |
| Integrações | CRM em Supabase, Serper, Instagram pela Meta Graph API |

## O que ele pode fazer

| Situação | O que acontece |
|---|---|
| Virada do mês | Prepara o calendário completo sem ser acionado |
| "Gere o cronograma" no CRM | Inicia uma rodada extra |
| "Reescreva a legenda da quinta" no chat | Edita a publicação e guarda a revisão |
| "Aprove estas cinco" | Muda a situação de várias publicações |
| Contexto de marca atualizado | Passa a orientar os próximos textos |

## Diferenciais

- **Separa pensar de escrever.** Um agente define a estratégia, e outro redige cada item.
- **Olha para fora antes.** Consulta o perfil e referências na internet para montar o mês.
- **Entrega material utilizável.** Cada item traz legenda, chamada, hashtags e roteiro.
- **Mantém a decisão humana.** Tudo entra como rascunho e nada é publicado sozinho.
- **Conversa sobre o calendário.** No CRM, um chat próprio altera o que foi planejado.

## Capacidades

| Capacidade | O que faz |
|---|---|
| Auditoria | Consulta dados do Instagram e referências na internet |
| Estratégia | Define objetivos, pilares e distribuição de formatos |
| Calendário | Planeja 30 itens por mês entre Reels, Carrossel e Stories |
| Redação | Produz legenda, chamada para ação, hashtags e roteiro de cada item |
| Entrega | Grava cada publicação como rascunho e fecha a rodada com um relatório |

## Arquitetura

```mermaid
flowchart LR
    A["Agenda mensal ou pedido no CRM"] --> B["Abre a rodada"]
    B --> C["Agente estrategista"]
    C <--> D["Busca web e Instagram"]
    C --> E["Calendário estruturado"]
    E --> F["Um item por vez"]
    F --> G["Agente redator"]
    G --> H["Rascunho no CRM"]
    H --> F
    F --> I["Relatório da rodada"]
```

## Etapas de processamento

1. A rodada é aberta no CRM.
2. O estrategista pesquisa, avalia o perfil e devolve o calendário em formato estruturado.
3. O calendário é separado em itens.
4. O redator trabalha um item por vez e o resultado é salvo como rascunho.
5. Ao final, a rodada é encerrada com o relatório.

## Condições e regras

- O pedido pelo CRM usa webhook autenticado.
- Cada item recebe formato, objetivo e pilar definidos na etapa de estratégia.
- Nada é publicado automaticamente: a entrega é um rascunho.

## Ferramentas e integrações

| Ferramenta | Função |
|---|---|
| Serper | Pesquisa de temas e referências na internet |
| Meta Graph API | Leitura de dados do Instagram |
| CRM | Armazena a rodada, os rascunhos e o relatório |

## Tratamento de erros

- Se a pesquisa ou o Instagram não responder, o estrategista continua com o que tem.
- A saída estruturada passa por correção automática de formato.
- A falha em um item não interrompe os demais.
- Falhas de execução seguem para o alerta descrito em [Confiabilidade](confiabilidade.md).

## Limites conhecidos

- Produz texto e roteiro, sem gerar imagens ou vídeos.
- A publicação e a aprovação dependem da equipe.

[Voltar aos agentes](README.md)
