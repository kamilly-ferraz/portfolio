# Corretores e equipe

O módulo é a área de trabalho de quem atende. Ele mostra os leads de cada profissional, os que aguardam alguém e o que está parado, e define o que cada papel pode ver e fazer. O nome do papel é configurável por operação: na Patrimóvel, o sistema chama esses profissionais de **Analistas**. Esta página usa "corretor" como termo genérico do setor.

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Tela Leads | Reúne a carteira própria, a fila e os leads dos colegas em listas prontas. | Separar o que é meu, o que espera alguém e o que é do colega |
| Assumir, encaminhar e devolver | Controla a passagem do lead entre pessoas e agente de IA. | Deixar claro quem responde pelo cliente em cada momento |
| Indicadores de urgência | Destaca quem pediu uma pessoa, quem espera resposta e quem está parado. | Trabalhar por prioridade, e não por ordem de chegada |
| Ficha de trabalho | Concentra dados, conversa, ações e histórico do lead. | Atender sem alternar entre telas |
| Interesse do lead | Mostra os imóveis que o cliente viu, recebeu ou pelos quais chegou. | Começar a conversa pelo imóvel que interessou |
| Papéis e permissões | Define acesso por função, por operação e por menu. | Cada pessoa vê e altera apenas o que sua função exige |
| Roleta e times | Distribui leads automaticamente em operações que usam esse modelo. | Dividir o volume com regra conhecida por todos |
| Carteira de clientes | Acompanha locações e vendas depois do fechamento. | O relacionamento continua depois da assinatura |

A tela Leads e a fila da equipe são da operação imobiliária. A roleta é um recurso geral, não utilizado no modelo de fila da Patrimóvel.

## Como funciona

### Tela Leads

A tela abre em listas prontas: meus leads, visita agendada em diante, hoje, todos, pediram uma pessoa, com a agente, sem dono e uma para cada colega. A lista de hoje considera somente interações feitas por pessoas, para refletir o trabalho do dia sem contar mensagens automáticas.

A busca percorre a operação inteira, inclusive por imóvel, independentemente da lista aberta. Os filtros incluem etapa, temperatura, tipo de negócio, origem, período de entrada e tempo sem atualização. A ordem padrão é por urgência.

### Indicadores de urgência

O sistema destaca, nesta ordem, quem pediu para falar com uma pessoa e quem espera resposta. Uma ligação atendida conta como resposta. Um lead sem movimento há três dias ou mais recebe um aviso, mas não muda de dono nem de etapa por causa disso.

### Assumir, encaminhar e devolver

Assumir torna a pessoa responsável pelo lead. Se ele já tiver dono, o sistema pede confirmação e avisa o colega. Encaminhar transfere e notifica quem recebe. Devolver recoloca o lead com a agente. Todas as trocas entram no histórico de transferências.

Ao cadastrar um lead com telefone já existente, o sistema abre a ficha atual em vez de criar outra. Da visita em diante, o lead passa para a lista própria dessas etapas e mantém o responsável.

### Ficha de trabalho

A ficha tem quatro partes: dados, conversa, ações e histórico. As ações ficam disponíveis para o responsável: registrar nota, ligação, WhatsApp, reunião ou visita, mover de etapa, marcar follow-up e registrar perda com motivo. Quem não é responsável pode acompanhar sem alterar.

### Interesse do lead

O quadro de interesse reúne os imóveis vistos ou favoritados no site, os que originaram contato por portal ou anúncio e os apresentados pela agente. A partir deles, exibe um perfil deduzido, como bairros e faixa de valor. O corretor começa a conversa sabendo o que o cliente já viu.

### Papéis e permissões

| Papel | Escopo geral |
|---|---|
| Administração | Todas as operações da plataforma. |
| Empresa | A própria operação. |
| Gestão | Coordenação da operação, em níveis de CEO, gestor e supervisor. |
| Corretor, chamado de Analista na Patrimóvel | A própria carteira ou, se a operação permitir, os leads do time inteiro. |

A coordenação pode liberar ou bloquear menus para cada pessoa. As regras são aplicadas no banco de dados, não apenas na interface, portanto valem também para links diretos.

### Roleta e times

![Regras de distribuição de leads](../../assets/telas/crm-distribuicao.png)

*Regras de distribuição: prazo para assumir, limite de leads e meta. Dados fictícios.*

Nas operações com roleta, o profissional informa disponibilidade e recebe leads para aceitar ou recusar dentro de um prazo, com acesso prévio à conversa. A distribuição pode seguir rodízio com pesos, pessoa fixa ou quem captou o imóvel. Os times podem ter perfil por bairro, negócio, tipo, valor, horário e dia.

### Carteira de clientes

Depois do fechamento, um quadro separado acompanha a relação com o cliente: locação, venda, aluguel em atraso e contrato encerrado.

## Fluxo de utilização

```mermaid
flowchart TD
    A["Lead com a agente de IA"] --> B["Pediu uma pessoa"]
    B --> C["Lista visível para o time"]
    C --> D["Corretor assume"]
    D --> E["Lê conversa e interesse"]
    E --> F["Registra ações e move etapa"]
    F --> G{"Quem continua?"}
    G -->|"O mesmo"| F
    G -->|"Um colega"| H["Encaminhar, com aviso"]
    H --> E
    G -->|"A agente"| I["Devolver"]
    I --> A
    F --> J["Visita, proposta e fechamento"]
```

1. O corretor abre a tela Leads e vê primeiro o que é urgente.
2. Assume um lead da fila e lê o contexto.
3. Registra as ações na ficha.
4. Encaminha, devolve ou conduz até o fechamento.

## Automações e integrações

- Notificação no CRM e no celular quando um lead é encaminhado ou entra na fila.
- Pedido de transferência feito à agente por WhatsApp pela própria equipe.
- Rodízio automático nas operações com roleta.

## Inteligência artificial

A agente Fernanda faz o pré-atendimento e entrega o lead à fila quando há pedido de atendimento humano. Etiquetas mostram se o lead está com ela ou com uma pessoa.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Manter visível para o time todo lead que espera um responsável. |
| Gestores | Ver a carga de cada pessoa e ajustar acessos. |
| Corretores | Trabalhar por prioridade, com contexto e carteira própria. |
| Clientes | Ser atendidos por quem já conhece a conversa e os imóveis vistos. |

[Voltar ao CRM](../README.md)
