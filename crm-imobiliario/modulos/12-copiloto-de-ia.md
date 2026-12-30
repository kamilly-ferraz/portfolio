# Copiloto de IA

Assistente que conversa sobre os dados do CRM e propõe alterações nele. Resolve a distância entre a pergunta e a tela certa: a pessoa pede em linguagem natural, o assistente consulta os dados da organização dela e, se for preciso mudar algo, apresenta a mudança para aprovação.

Esta página também cobre três recursos próximos: o briefing diário, o manual com chat e o agente de redes sociais.

**Quem usa.** O Copiloto é um botão flutuante disponível para as pessoas logadas em uma organização, com conjuntos de recursos diferentes para a imobiliária e para a agência. O manual com chat existe nas operações que têm manual cadastrado, como a Patrimóvel. O agente de redes sociais é da agência Funil Faixa Preta e exige permissão própria.

![Conversa com o Copiloto sobre os dados do CRM](../../assets/telas/crm-copiloto.png)

*Conversa com o Copiloto sobre os dados do CRM. Dados fictícios.*

![Cartão de aprovação com valores atuais e novos](../../assets/telas/crm-copiloto-proposta.png)

*Nada é gravado sem aprovação. Dados fictícios.*

Veja exemplos de pedidos e diferenciais na [ficha do IA Copiloto](../../agentes-ia/ia-copiloto.md).

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Conversa sobre o CRM | Responde com os dados da organização, mostrando cada passo | Fazer uma pergunta em português no lugar de montar um filtro |
| Alterações com aprovação | Mostra antes e depois e só grava quando a pessoa aprova | A IA ajuda, mas a decisão e a permissão são da pessoa |
| Anexos e voz | Lê PDF e imagem e transcreve áudio gravado na conversa | Aproveitar documentos e falar quando digitar atrapalha |
| Contexto da empresa | Guarda informações do negócio que orientam as respostas | Evitar respostas genéricas |
| Briefing diário | Resume indicadores, reuniões e tarefas em um texto curto | Chegar à reunião sabendo o que mudou |
| Manual com chat | Responde dúvidas de uso citando a seção do manual | Tirar a dúvida na hora, com a fonte |
| Agente de redes sociais | Planeja, cria e revisa publicações da agência | Sair da página em branco no planejamento do mês |

## Como funciona

### Conversa com os dados do CRM

O assistente recebe o período escolhido, a tela aberta e ferramentas de busca. O contexto inicial é um retrato do período, limitado à organização da pessoa. As buscas de registros feitas durante a conversa rodam com o acesso de quem pergunta. Dados financeiros e salários só entram para quem tem essa permissão.

A resposta chega aos poucos, com a lista de passos em andamento. Quando um dado não está disponível, a instrução é declarar isso em vez de estimar. Quando o pedido é ambíguo, o assistente pergunta e oferece de duas a quatro opções clicáveis.

### Alterações com aprovação humana

A IA não grava no CRM. Ela monta uma proposta, e a tela mostra um cartão com os valores atuais e os novos. Só depois da aprovação a própria tela faz a gravação, com as permissões da pessoa. O resultado volta para o assistente, que continua o pedido.

Regras do cartão:

* Se o registro mudou depois da proposta, a gravação não acontece por cima da mudança.
* A opção "Aprovar tudo nesta conversa" dispensa os próximos cliques, mas vale só naquela conversa e naquela aba do navegador.
* Exclusões sempre pedem confirmação, mesmo com essa opção ligada.
* Para a equipe da agência, uma setinha abre a tela do registro, vai até cada campo e mostra o que está mudando.

![Setinha do Copiloto alterando os campos de uma tarefa](../../assets/telas/crm-copiloto-setinha.gif)

*A setinha em ação, com dados fictícios. [Como funciona](../../agentes-ia/ia-copiloto.md#a-setinha-na-tela).*

### Anexos e voz

A conversa aceita PDF e imagem, por seleção, colagem ou arraste. O áudio gravado é transcrito e vira texto na caixa de mensagem. O arquivo de som não é armazenado.

### Contexto da empresa

Uma aba guarda oferta, público, processo comercial, objeções e foco da semana. A pessoa pode escrever livremente e pedir que a IA distribua o texto pelos campos. Ela revisa e salva.

### Briefing diário

Na tela inicial e no Copiloto, um cartão gera um resumo executivo curto. Ele considera as métricas dos últimos sete dias, as reuniões e as tarefas, além do contexto da empresa quando preenchido.

### Manual com chat

O manual tem índice, busca e leitura por seção. O chat trabalha em dois passos: primeiro escolhe as seções relacionadas à dúvida e depois responde apenas com os trechos delas. As citações são clicáveis e levam à seção. As perguntas ficam registradas, o que ajuda a identificar o que o manual não explica bem.

### Agente de redes sociais

O chat lista, cria e edita publicações, muda a situação de várias de uma vez e gera o cronograma do mês. Cada publicação passa por rascunho, em análise, aprovado, agendado, postado ou descartado e tem histórico de revisões. O contexto de marca orienta os textos.

A geração do cronograma corre em segundo plano e avisa quando termina. O calendário da IA e o calendário manual do time convivem na mesma área.

## Fluxo de utilização

```mermaid
flowchart TD
    A["Pedido em texto, voz ou arquivo"] --> B["Assistente"]
    B --> C["Busca de registros com o acesso da pessoa"]
    C --> B
    B --> D{"Precisa alterar algo?"}
    D -->|Não| E["Resposta com os passos visíveis"]
    D -->|Sim| F["Cartão com antes e depois"]
    F --> G{"A pessoa aprova?"}
    G -->|Não| H["Nada é gravado"]
    G -->|Sim| I{"O registro mudou nesse meio tempo?"}
    I -->|Sim| H
    I -->|Não| J["A tela grava"]
    J --> K["Resultado volta ao assistente"]
```

1. Abrir o botão flutuante em qualquer tela.
2. Perguntar ou pedir uma alteração.
3. Conferir os passos e a resposta.
4. Se houver cartão, comparar os valores e aprovar ou recusar.

## Automações e integrações

* **Provedores de IA**: o provedor e o modelo são configurados na área de IA da administração.
* **Orçamento de IA**: há limite diário e mensal, e o uso é registrado com o custo.
* **n8n**: executa a geração do cronograma de redes sociais e devolve o resultado ao CRM.

## Inteligência artificial

| Recurso | Papel da IA | Quem decide |
|---|---|---|
| Copiloto | Consulta, explica e propõe | A pessoa aprova cada gravação ou libera a conversa |
| Contexto | Organiza texto livre em campos | A pessoa salva |
| Briefing | Resume indicadores | Leitura apenas |
| Manual | Localiza seções e responde com elas | Leitura, com citação da fonte |
| Redes sociais | Gera e edita publicações | A equipe revisa e aprova a publicação |

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Usar IA sobre os dados internos com gravação sujeita à aprovação e às permissões de cada pessoa |
| Gestores | Fazer perguntas sobre a operação sem montar um relatório |
| Corretores | Consultar imóveis, fichas e regras de uso sem trocar de tela |

[Voltar ao CRM](../README.md)
