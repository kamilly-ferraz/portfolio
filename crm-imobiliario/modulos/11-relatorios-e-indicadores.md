# Relatórios e indicadores

Módulo que transforma o que a equipe registra no CRM em números consultáveis por período, por pessoa e por origem. O foco está em duas perguntas: onde os negócios param e de onde vêm os que avançam. Os cartões do relatório comercial abrem a lista do que foi contado, para que o número possa ser conferido.

**Quem usa.** As abas mudam conforme a operação. A imobiliária vê Comercial, Analistas, Ligações, Agente de IA e Mapa de calor. As demais operações veem resumo geral, leads, vendas, tráfego, campanhas e outras. Quem não coordena abre direto nos próprios números, e só a administração da plataforma escolhe outra operação.

![Relatório comercial com a régua do contato ao contrato](../../assets/telas/crm-relatorio-comercial.png)

*Relatório comercial com a régua do contato ao contrato. Dados fictícios.*

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Régua comercial | Do contato ao contrato, com conversão entre etapas e comparação com o passado | Descobrir em qual passagem os negócios param |
| Detalhamento comercial | Tempo por etapa, perdas, mídias, propostas, visitas e temperatura do funil | Explicar o número, e não apenas mostrá-lo |
| Analistas | Tempo de resposta, carteira e resultado de cada pessoa, com visão individual | Apoiar a conversa individual com fatos |
| Quando os leads chegam | Grade de dia da semana por hora, com a lista de quem chegou | Escalar a equipe para os horários de maior procura |
| Agente de IA | Volume atendido, tempo de resposta e custo de IA | Acompanhar o que a IA atende e quanto custa |
| Mapa de calor de uso | Quais áreas do CRM a equipe usa e em que horários | Saber se o sistema é usado e onde falta treinamento |
| Tráfego e campanhas | Investimento cruzado com leads, reuniões e receita | Ligar o gasto em anúncio à venda |
| Exportação | Planilhas em CSV, com a versão completa restrita à coordenação | Permitir outras análises sem expor a base inteira |

## Como funciona

![Relatório por analista](../../assets/telas/crm-analistas.png)

*Tempo de resposta, carteira e resultado por pessoa. Dados fictícios.*

### Período e comparação

O período pode ser um intervalo pronto, um mês, um ano ou duas datas. O relatório comercial compara com o período anterior de mesmo tamanho e, quando há histórico, com a média de períodos mais antigos. Sem base de comparação, a tela escreve que não há base em vez de mostrar uma variação enganosa.

### Régua comercial da imobiliária

A régua tem contato, visita agendada, visita realizada, proposta e contrato fechado. Cada etapa conta os leads que chegaram nela dentro do período, separados por venda e locação. O número de cada cartão abre a lista correspondente, e cada item leva à ficha do lead ou do imóvel.

Há uma regra de crédito: visita realizada e proposta contam para quem fez a visita, segundo o histórico, mesmo que o lead esteja hoje com outra pessoa. Captações contam os imóveis cadastrados no período, por quem cadastrou.

### Detalhamento comercial

O bloco responde de onde vem o resultado e onde ele se perde. Mostra a mediana de dias em cada etapa, a etapa em que os leads estavam ao serem perdidos e os motivos registrados. Inclui o desempenho por mídia e por tipo de negócio, propostas por situação, contrapropostas, visitas remarcadas ou canceladas e a temperatura dos leads em aberto.

### Analistas e visão individual

A aba mede o tempo até o primeiro atendimento por faixas, a carteira por etapa, os leads parados há mais de sete dias e o valor negociado. Atendimento sem registro aparece como "sem registro", e não como zero.

A visão individual compara a pessoa com ela mesma no período anterior e mostra a evolução de doze meses. A tabela de leads tem filtros rápidos para parados, sem atendimento, novos e quentes.

### Quando os leads chegam

Uma grade cruza dia da semana e hora de entrada, sempre no horário de Brasília. Clicar em um quadrado lista quem chegou naquele momento, com origem, campanha, anúncio e etapa atual. Serve para planejar plantões e conferir o efeito de uma campanha.

### Mapa de calor de uso

Mede a adoção do próprio CRM. Uma parte conta as ações feitas por pessoa em cada área, e outra soma o tempo em cada tela, considerando apenas a aba visível no navegador. O endereço registrado não guarda qual ficha foi aberta. Se o período escolhido começa antes do início dessa medição, a tela informa.

![Mapa de calor de uso do CRM](../../assets/telas/crm-mapa-de-calor.png)

*Mapa de calor de uso do CRM. Dados fictícios.*

### Tráfego e campanhas

Usado principalmente pela agência. Reúne investimento, custo por lead, por reunião e por cliente, funil de conversão, tempo entre etapas, ausência em reuniões e resultado por vendedor. A aba de campanhas organiza campanha, conjunto e anúncio, cruza cada nível com o que aconteceu no CRM e aponta desgaste de criativo.

Três cuidados evitam leitura errada. Moedas diferentes não são somadas. O número de leads da plataforma de anúncios fica separado do número do CRM. Quando poucos leads chegam com a campanha identificada, a tela mostra essa cobertura. Investimento que o CRM não lê sozinho pode ser lançado à mão por mês.

### Exportação

Várias tabelas têm planilha própria. A exportação completa de leads, agenda e imóveis é restrita a quem coordena, e essa regra é conferida também no banco de dados, não apenas na tela.

## Fluxo de utilização

```mermaid
flowchart LR
    A["Mensagens, visitas, propostas e contratos"] --> D["Banco de dados do CRM"]
    B["Ligações"] --> D
    C["Meta Ads e Google Ads"] --> D
    D --> E["Cálculo no banco, com a permissão de quem consulta"]
    E --> F["Período, operação e pessoa"]
    F --> G["Cartões e gráficos"]
    G --> H["Lista do que foi contado"]
    H --> I["Ficha do lead ou do imóvel"]
    G --> J["Planilha CSV"]
```

1. Escolher o período e, se coordenar, a pessoa.
2. Ler a régua e identificar a etapa com maior perda.
3. Abrir a lista do cartão e chegar às fichas.
4. Exportar quando a análise continuar fora do CRM.

## Automações e integrações

* **Meta Ads e Google Ads**: investimento e métricas entram por rotinas de coleta.
* **Telefonia**: a central de ligações aparece como aba, no período escolhido.
* **Atendimento por IA**: mensagens e custos registrados durante o atendimento alimentam a aba do agente.

## Inteligência artificial

A aba do agente mostra leads atendidos, mensagens da IA e da equipe, tempo de resposta pela mediana e pelo percentil 90, qualificados e custo. Na Patrimóvel, um quadro separa o trabalho da agente Fernanda em três frentes: leads novos, reativação da base e sugestão de imóvel.

A tela traz uma ressalva: movimentações sem usuário identificado incluem automações, e não só a IA.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Comparar mídias e tipos de negócio pelo contrato fechado, e não só pelo volume de leads |
| Gestores | Localizar a etapa e a carteira que pedem atenção e conferir a lista por trás do número |
| Corretores | Acompanhar a própria evolução com o mesmo critério usado para a equipe |

[Voltar ao CRM](../README.md)
