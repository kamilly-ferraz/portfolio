# Painel inicial

O painel inicial é a primeira tela depois do login. Ele responde a uma pergunta diferente para cada papel: a coordenação quer saber como está a operação, e o profissional de atendimento quer saber o que resolver agora. Na operação imobiliária, a tela é complementada por uma central de alertas que reúne, em um só lugar, pendências de leads, visitas, ligações e imóveis.

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Painel por papel | Mostra uma composição diferente para administração, gestão, atendimento e conta da empresa. | Cada função começa o dia com uma pergunta diferente |
| Central de alertas | Agrupa pendências da imobiliária por assunto e por urgência. Disponível no painel da empresa e no do profissional de atendimento. | Uma visita ou resposta esquecida custa o negócio, então o urgente vem primeiro |
| Aviso de visita para hoje | Mantém um aviso fixo em qualquer tela até alguém da equipe assumir a pendência. | Visita do mesmo dia não pode depender de alguém abrir a tela certa |
| Painel do profissional de atendimento | Resume carteira, fila, fechamentos do mês, meta e tempo de resposta. | Mostrar à pessoa o próprio andamento sem pedir relatório |
| Painel de gestão | Resume funil, volume de mensagens e tempo médio de resposta por período. | Dar à gestão a leitura do período em uma tela |
| Painel administrativo | Consolida os números de todas as operações atendidas pela plataforma. | Acompanhar várias empresas sem entrar em cada uma |
| Central de tarefas | Lista tarefas novas, comentários, menções e prazos para quem usa a gestão de tarefas. | Reunir o que mudou sem abrir tarefa por tarefa |
| Briefing por IA | Gera, a pedido, um resumo escrito do dia. | Começar o dia com um texto curto no lugar de vários números |

Os painéis por papel, o briefing e a central de tarefas são recursos gerais da plataforma. A central de alertas e o aviso de visita dependem do módulo imobiliário.

## Como funciona

### Painel por papel

Ao abrir a tela, o sistema identifica o papel da pessoa e carrega somente o painel correspondente. A separação evita consultas a dados que a pessoa não pode ver, já que o banco aplica as permissões linha a linha e devolveria listas vazias.

A conta da empresa recebe uma visão geral: próximas reuniões, tarefas atrasadas e do dia, números dos últimos sete dias (conversas, mensagens, leads quentes e reuniões), clima da cidade, atalhos e exportação de leads.

### Central de alertas

![Central de alertas com pendências por urgência](../../assets/telas/crm-alertas.png)

*Central de alertas: atendimento, visitas, ligações e imóveis na mesma lista. Dados fictícios.*

A central organiza as pendências em quatro quadros: Atendimento, Visitas, Ligações e Imóveis. Cada item recebe uma faixa de prazo (Resolver agora, Hoje ou Próximos dias), e os urgentes aparecem primeiro. Entre os casos cobertos estão cliente esperando resposta, lead que pediu para falar com uma pessoa, lead sem contato pelo WhatsApp, visita pedida para o mesmo dia e mudança informada em um imóvel.

O quadro de imóveis aponta falhas de cadastro que prejudicam o anúncio: revisão vencida, mídia incompleta, rua ou condomínio fora do anúncio, dados que os portais pedem e proprietário ausente ou sem telefone. As pendências de proprietário só aparecem para quem pode cadastrar imóveis, porque esse dado é restrito. Clicar em um alerta abre a ficha do lead ou a carteira já filtrada.

O botão Ok retira o alerta para a equipe inteira, não só para quem clicou, e oferece a opção de desfazer. Assim duas pessoas não tratam a mesma pendência. A central se atualiza a cada minuto, mesmo com a aba em segundo plano, e as pendências de imóveis a cada cinco minutos. Uma aba separada mostra os avisos enviados à equipe por WhatsApp nas últimas 24 horas, com destinatário e eventuais falhas de envio.

### Aviso de visita para hoje

Pedido de visita para o mesmo dia tem pouco tempo de reação. Por isso ele também aparece como aviso fixo em qualquer tela do sistema, não apenas no painel, e só desaparece quando alguém da equipe confirma que viu.

### Painel do profissional de atendimento

Mostra a carteira atual, os negócios fechados no mês, a comissão, a meta com barra de progresso (por quantidade ou por valor), o tempo médio de resposta e atalhos compatíveis com as permissões da pessoa. O primeiro indicador muda conforme o modelo de distribuição: em operações com fila compartilhada, como a da Patrimóvel, mostra quantos leads aguardam atendimento humano; em operações com roleta, mostra os leads pendentes de aceite.

### Painéis de gestão e de administração

O painel de gestão reúne leads quentes, compromissos no funil, contratos fechados, convertidos, perdidos e membros da equipe. Mensagens recebidas, mensagens enviadas e tempo médio de resposta podem ser vistos por hoje, 7 ou 30 dias.

O painel administrativo consolida todas as operações: organizações, usuários, agentes ativos, conversas abertas, reuniões, gráfico de sete dias e atividade por organização. A central de tarefas separa itens não lidos e permite marcar como lidos individualmente ou em conjunto.

## Fluxo de utilização

```mermaid
flowchart TD
    A["Login"] --> B{"Qual o papel?"}
    B -->|"Administração"| C["Painel administrativo"]
    B -->|"Gestão"| D["Painel de gestão"]
    B -->|"Atendimento"| E["Painel do profissional"]
    B -->|"Empresa"| F["Visão geral e briefing"]
    D --> L["Funil, mensagens e tempo de resposta"]
    E --> G{"Operação imobiliária?"}
    F --> G
    G -->|"Sim"| H["Central de alertas"]
    H --> I["Abrir lead ou carteira filtrada"]
    I --> J["Resolver a pendência"]
    J --> K["Ok retira o alerta para o time"]
```

1. A pessoa entra e recebe o painel do seu papel.
2. Na operação imobiliária, confere primeiro a faixa Resolver agora.
3. Clica no alerta e chega direto ao lead ou ao imóvel.
4. Trata a pendência e marca Ok, o que a retira da tela de todos.

## Automações e integrações

- Atualização periódica dos alertas, sem recarregar a página.
- Registro dos avisos enviados à equipe por WhatsApp, inclusive dos que falharam.
- Serviço de previsão do tempo para o indicador de clima.

## Inteligência artificial

O briefing é um texto gerado por modelo de linguagem a partir das métricas, reuniões, tarefas e contexto da operação. Ele só é produzido quando a pessoa pede, aparece na tela conforme é escrito e fica guardado no navegador durante o dia, por idioma. Um botão permite gerar uma nova versão.

A central de alertas não usa IA para classificar: urgência e prazo seguem regras fixas.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Enxergar em um só lugar pendências de atendimento e de carteira. |
| Gestores | Acompanhar funil, volume e tempo de resposta sem montar relatório. |
| Corretores | Começar o dia pela lista do que é urgente, com acesso direto à ficha. |
| Clientes | Ter pedidos de visita e de atendimento humano sinalizados à equipe inteira. |

[Voltar ao CRM](../README.md)
