# Confiabilidade e regras transversais

Esta página reúne os mecanismos que se repetem nos agentes e automações: o que acontece quando um serviço falha, quando a mesma mensagem chega duas vezes e quando uma pessoa assume a conversa. Nem todo workflow usa todos os mecanismos.

| Item | Descrição |
|---|---|
| Canal | Workflows do n8n |
| Gatilhos | Erros de execução, verificações agendadas e etapas internas dos agentes |
| Modelo de IA | Não se aplica |
| Integrações | Redis, tabelas de dados do n8n, CRM em Supabase, WhatsApp Cloud API (Meta) |

## Capacidades

<picture>
<source media="(max-width: 600px)" srcset="../assets/diagramas/falhas-celular.svg">
<img src="../assets/diagramas/falhas.svg" width="100%" alt="Mensagem repetida é descartada; resposta antiga é descartada quando chega mensagem nova; a pausa é conferida antes e depois de gerar; serviço instável tem nova tentativa e alerta; rotina parada é percebida por uma sentinela">
</picture>

### Monitoramento

Quatro workflows ativos formam o monitor global.

| Camada | Finalidade |
|---|---|
| Alerta imediato | Recebe o erro de execução dos workflows que o definem como tratador |
| Watchdog | Verificação periódica, a cada 30 minutos |
| Sentinela de silêncio | Acompanha rotinas que deveriam ter rodado |
| Checagem de credenciais | Verificação diária dos acessos usados pelos workflows |

O alerta imediato está configurado nos atendimentos da Flávia SDR, da Fernanda e da Lara, no agente de social media e em diversas automações. Um quinto workflow acompanha a aprovação de modelos de mensagem na Meta.

### Mecanismos nos workflows

| Mecanismo | Como é aplicado |
|---|---|
| Novas tentativas | Chamadas a serviços externos são repetidas, com espera entre tentativas. Um reprocessador usa intervalo crescente |
| Deduplicação | Identificadores de mensagens, ligações, eventos e leads evitam processar o mesmo item outra vez |
| Trava contra repetição | Avisos, ofertas e lembretes registram o envio e não se repetem para o mesmo fato |
| Agrupamento | Mensagens em sequência são reunidas antes da resposta |
| Pausa para atendimento humano | A IA deixa de responder quando a equipe assume a conversa |
| Alternativa de envio | Áudio que falha vira texto, e modelo indisponível pode ter mensagem substituta |
| Sinal de atividade | Fluxos de leads informam ao CRM que continuam rodando |
| Conferência posterior | A rotina do plano semanal verifica se o e-mail saiu e alerta se não saiu |

## Arquitetura

```mermaid
flowchart TD
    A["Evento recebido"] --> B{"Já tratado?"}
    B -->|"Sim"| C["Descarta"]
    B -->|"Não"| D{"IA pausada?"}
    D -->|"Sim"| E["Registra para a equipe"]
    D -->|"Não"| F["Processa e prepara o envio"]
    F --> G{"Dentro de 24 horas?"}
    G -->|"Sim"| H["Mensagem livre"]
    G -->|"Não"| I["Modelo aprovado"]
    H --> J{"Enviou?"}
    I --> J
    J -->|"Sim"| K["Registra no CRM"]
    J -->|"Não"| L["Nova tentativa, alternativa ou alerta"]
```

## Etapas de processamento

1. O evento é identificado e comparado com o que já foi tratado.
2. O fluxo confere pausa, descadastro e horário permitido, conforme o caso.
3. A mensagem é preparada e o formato é escolhido pela janela do WhatsApp.
4. O envio é avaliado e registrado.
5. A falha segue para nova tentativa, alternativa de envio ou alerta.

## Condições e regras

### Janela de 24 horas do WhatsApp

A Meta permite mensagem livre até 24 horas depois da última mensagem do cliente. Fora desse período, os fluxos usam modelos aprovados. Rotinas de follow-up conferem a aprovação antes do envio e aguardam quando ela está pendente.

### Pausa para atendimento humano

A pausa é consultada quando a mensagem chega e, nos atendimentos da Flávia, da Fernanda e da Lara, também antes do envio. Isso cobre o caso em que alguém assume a conversa enquanto a resposta é gerada. Na plataforma Economia do Dia, responder pelo painel aciona a pausa.

### Horário de contato

Rotinas ativas respeitam faixas de horário. Na fila de ligações, a referência é o horário local do lead.

## Ferramentas e integrações

| Recurso | Uso |
|---|---|
| Redis | Memória, agrupamento, filas e travas com expiração |
| Tabelas de dados do n8n | Controle de envios, tentativas e lembretes |
| CRM em Supabase | Situação da conversa, pausa, histórico e resultado dos envios |
| Tratador de erros do n8n | Encaminha falhas de execução ao alerta imediato |

## Tratamento de erros

| Situação | Comportamento |
|---|---|
| Serviço externo instável | Repete a chamada nos nós configurados para isso |
| Consulta auxiliar indisponível | O atendimento continua com menos contexto, quando possível |
| Resposta da IA fora do formato | Correção automática nos fluxos com saída estruturada que a utilizam |
| Destino recusa o dado | Registra o motivo e tenta de novo ou avisa a equipe |
| Falha definitiva | Interrompe as tentativas e gera alerta |

## Limites conhecidos

- O tratador global de erros não está definido em todos os workflows.
- As regras internas das quatro camadas do monitor não são detalhadas nesta página.
- A entrega final depende da Meta, dos provedores de voz e dos sistemas de destino.

[Voltar aos agentes](README.md)
