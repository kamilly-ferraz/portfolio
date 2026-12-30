# Leads e funil

O módulo organiza cada interessado em um quadro por etapas, do primeiro contato ao fechamento. Ele resolve três problemas comuns da operação imobiliária: saber em que ponto está cada negociação, saber quem cuida dela e preservar o que já aconteceu, inclusive de onde o lead veio.

![Quadro de leads por etapa](../../assets/telas/crm-funil.png)

*Quadro de leads por etapa. Dados fictícios.*

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Quadro por etapas | Exibe todos os leads em um funil único, com arraste no computador e menu de mudança no celular. | Ver em que ponto cada negócio está e onde a fila cresce |
| Etapas configuráveis | Permite renomear, reordenar, recolorir e ocultar colunas por operação. | Cada operação vende de um jeito e usa nomes próprios |
| Busca e filtros | Combina responsável, tipo de negócio, temperatura, mídia, imóvel, campanha e situação. | Achar um lead entre muitos por qualquer dado que se lembre |
| Distribuição | Entrega leads por fila da equipe ou por roleta, conforme a operação. | Todo lead precisa de um responsável definido |
| Origem do lead | Registra campanha, público, anúncio e formulário capturados na entrada. | Saber qual anúncio trouxe o cliente, e não só quantos vieram |
| Ficha do lead | Reúne dados, histórico, tarefas, propostas, documentos e anexos. | Evitar procurar a mesma pessoa em vários lugares |
| Histórico e transferências | Mantém linha do tempo que não se edita e o registro de quem passou cada lead para quem. | Resolver dúvidas sobre quem atendeu e quando |
| Documentos do lead | Organiza a documentação por pessoa e por tipo. | Saber o que já chegou e o que falta para o contrato |
| Propostas | Cria proposta com link para o cliente responder ou registra uma recebida por fora. | Registrar valor e resposta fora da conversa solta |
| Standby | Suspende os contatos automáticos da agente de IA sem tirar o lead da etapa. | Respeitar quem pediu um tempo, sem perder o lead de vista |
| Perda e recuperação | Exige motivo na perda e permite devolver o lead ao funil. | Entender por que se perde e poder retomar depois |

O quadro, os filtros, a origem e o histórico de etapas são gerais. Temperatura, tipo de negócio, imóvel, propostas, documentos, fila da equipe e standby pertencem à operação imobiliária.

## Como funciona

![Ficha do lead aberta sobre o funil](../../assets/telas/crm-lead.png)

*Ficha do lead, com histórico, tarefas, propostas e documentos em abas. Dados fictícios.*

### Quadro por etapas

O quadro reúne os leads de todas as origens. O cartão mostra nome, contato, responsável, temperatura, tipo de negócio, próximo compromisso e etiqueta de standby quando existe. Na Patrimóvel, o percurso passa por pré-atendimento, fila de atendimento humano, em atendimento, visita agendada, visita confirmada e etapas de proposta, até Fechados ou perda.

As etapas de proposta são quatro: em andamento, condicional ou intenção, aguardando documentação e em minuta. Essa divisão mostra onde uma negociação está parada, em vez de concentrar tudo em uma coluna de proposta.

Algumas mudanças pedem informação antes de serem gravadas. Mover para Fechados solicita o valor do negócio, usado nos relatórios. Mover para perda solicita um motivo. No celular, o quadro mostra uma etapa por vez, com uma faixa para pular entre elas, e o cartão ganha um menu para mudar de etapa com as mesmas regras do arraste.

### Etapas configuráveis

Cada operação ajusta nome, cor, ordem e visibilidade das colunas sem afetar as demais empresas da plataforma. Colunas ocultas podem voltar. Etapas conduzidas pela IA ficam protegidas contra ocultação na preferência individual de colunas.

### Busca e filtros

A busca encontra por nome, telefone ou origem. O filtro de imóvel aceita código, endereço ou proprietário. O conjunto inteiro de filtros pode ser salvo com um nome e reaplicado depois.

O filtro de perdidos mostra cada lead na coluna em que estava quando se perdeu, com data e motivo. Isso ajuda a ver em que etapa a operação perde negócios. O resultado filtrado pode ser exportado, e a seleção múltipla permite transferir responsável ou mudar etapa em lote. A perda fica fora das ações em lote porque o motivo é escolhido lead a lead.

### Distribuição

Existem dois modelos. Na roleta, o sistema oferece o lead a um profissional disponível, que aceita ou recusa dentro de um prazo. Na fila da equipe, usada pela Patrimóvel, nenhum lead entra com dono: ele fica com a agente de IA Fernanda até haver pedido de atendimento humano, e então aparece para o time inteiro.

Na fila, automações não atribuem responsável. Um lead só ganha dono por decisão de uma pessoa: ao assumir, ao transferir ou ao pedir a transferência à agente pelo WhatsApp. Quando alguém assume, o cartão vai para Em Atendimento. Se devolver para a agente, volta ao pré-atendimento.

### Origem do lead

Campanha, público, anúncio, plataforma e formulário são capturados na entrada e ficam somente para leitura. A classificação geral da fonte continua editável. A separação evita que a atribuição de mídia seja alterada por opinião e permite filtrar o funil pelo anúncio que trouxe o lead.

Leads também entram por cadastro manual ou por planilha CSV. A importação informa quantos foram criados, quantos já existiam e quais linhas têm erro. Quem já está cadastrado não é duplicado: apenas recebe o imóvel de interesse.

### Histórico e transferências

A linha do tempo reúne mudanças de etapa, anotações, propostas, trocas de responsável e anexos, sempre com autor. Uma anotação pode ser do tipo nota, ligação, WhatsApp, e-mail, visita ou reunião. Registros não são editados nem apagados: um erro se corrige com um novo registro.

O histórico de transferências cobre os últimos 90 dias e responde com quem está um lead que foi passado adiante. Há filtros para as feitas pela pessoa, as recebidas por ela e todas.

### Documentos do lead

A documentação é separada por até quatro pessoas, dois locatários e dois fiadores, e por três grupos: pessoa física, pessoa jurídica e comprovação de renda. Cada tipo de documento aceita vários arquivos em PDF, imagem ou Word, com até 25 MB cada. A tela mostra o progresso de cada grupo. Os arquivos ficam em armazenamento privado, acessível à equipe da imobiliária.

### Propostas

A proposta por link abre uma página em que o cliente aceita, recusa ou faz contraproposta sem precisar de login. A página não mostra endereço exato nem dados do proprietário. Propostas recebidas por outro meio são registradas manualmente.

Depois do aceite, o acompanhamento mostra o que falta para o contrato: documentos entregues e, na locação, tipo e situação da garantia. Toda criação e toda resposta entram no histórico do lead.

### Standby

O standby atende o caso em que a equipe precisa verificar algo antes de seguir, como uma regra do condomínio. A agente avisa o cliente que o atendimento está em análise e suspende follow-ups, retomadas e sugestões. O lead mantém etapa e responsável.

A cada 12 horas, quem pediu a pausa recebe um lembrete até decidir. Ao retomar, a contagem dos follow-ups recomeça naquele momento, sem disparar mensagens acumuladas. O standby é independente da pausa da conversa, descrita em [Atendimento](03-atendimento.md).

## Fluxo de utilização

```mermaid
flowchart TD
    A["Lead entra: site, portal, anúncio ou cadastro"] --> B["Pré-atendimento pela agente Fernanda"]
    B --> C{"Precisa de uma pessoa?"}
    C -->|"Ainda não"| B
    C -->|"Sim"| D["Fila: aguardando atendimento humano"]
    D --> E["Alguém da equipe assume"]
    E --> F["Em atendimento"]
    B --> G["Visita agendada"]
    F --> G
    G --> H["Visita confirmada"]
    H --> I["Etapas de proposta"]
    I --> J["Fechados, com valor"]
    F --> K["Perda, com motivo"]
    I --> K
```

1. O lead entra com a origem registrada e começa no pré-atendimento.
2. Quando há pedido de atendimento humano, ele aparece na fila da equipe.
3. Quem assume passa a ser o responsável e registra o andamento na ficha.
4. Visita, proposta e documentação avançam o cartão até o fechamento ou a perda.

## Automações e integrações

- Entrada automática por portais, site e campanhas.
- Avisos de transferência ao novo responsável no CRM.
- Lembretes periódicos de leads em standby.
- Execução das conversas e dos follow-ups pela agente em n8n, com WhatsApp pela API oficial da Meta.

## Inteligência artificial

A agente Fernanda registra no lead o que apurou na conversa: tipo de imóvel, região, quartos, faixa de valor, temperatura e finalidade. O cartão e a ficha exibem esse resumo. Temperatura e tipo de negócio também podem ser corrigidos por uma pessoa, e a correção permanece até que a avaliação da IA mude.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Manter histórico íntegro e origem de cada negociação. |
| Gestores | Ver onde os leads param, por que se perdem e com quem estão. |
| Corretores | Assumir leads já qualificados e com contexto. |
| Clientes | Responder propostas por link e não repetir o que já informaram. |

[Voltar ao CRM](../README.md)
