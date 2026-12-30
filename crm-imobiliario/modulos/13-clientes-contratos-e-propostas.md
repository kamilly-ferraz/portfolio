# Clientes, contratos e propostas

Módulo que cuida do que acontece depois do interesse: a proposta, a garantia, o contrato e o relacionamento com quem já é cliente. O problema que resolve é a negociação espalhada em mensagens e planilhas, sem registro de quem propôs o quê, quando e com qual resposta.

**Quem usa.** Há dois conjuntos de telas. A imobiliária usa propostas de imóveis, termo do proprietário, contrato de locação e carteira de locação e venda. A agência Funil Faixa Preta usa carteira com margem, contrato de prestação de serviço e gestão do que foi contratado. Cada seção abaixo indica a que público pertence.

## Funcionalidades

| Funcionalidade | Público | O que faz | Por que existe |
|---|---|---|---|
| Proposta por link | Imobiliária | O cliente aceita, recusa ou faz contraproposta sem criar conta | Responder pelo celular, sem cadastro nem impressão |
| Acompanhamento da proposta | Imobiliária | Garantia, documentos e o que falta para o contrato | Mostrar o que ainda impede a assinatura |
| Termo do proprietário | Imobiliária | Autorização de venda ou publicação com aceite pela página | Ter a autorização registrada antes de anunciar |
| Contrato de locação | Imobiliária | Preenche modelos com os dados do cadastro | Evitar erro de digitação em dado que já existe |
| Carteira e aluguéis em atraso | Imobiliária | Contratos por situação e controle de cobrança | Não depender de memória para vencimento e cobrança |
| Carteira de clientes | Agência | Fases, receita, custo, margem e acompanhamento mensal | Saber quais contratos sustentam a operação e quais consomem mais do que pagam |
| Contrato de serviço | Agência | Gera o documento, acompanha as etapas e guarda o PDF | Acompanhar da minuta à assinatura no mesmo lugar |
| Gestão de Clientes | Agência | Tarefas, plano, escopo, observações e páginas por cliente | A equipe consulta o que foi vendido antes de prometer |
| Visualizador de arquivos | Ambos | Abre PDF, Word, imagem e texto dentro do CRM | Ler sem baixar arquivos para o computador |

## Como funciona

### Proposta por link

![Página pública da proposta](../../assets/telas/crm-proposta.png)

*Proposta que o cliente responde pelo link, sem criar conta. Dados fictícios.*

A proposta nasce na ficha do lead, ligada a um imóvel. Pode ser registrada à mão, quando a negociação ocorreu por outro meio, ou enviada por link. A página pública mostra o necessário para decidir e não exibe o endereço exato nem quem é o proprietário.

O cliente informa o nome e aceita, recusa ou envia uma contraproposta com observação. A página tem validade, e uma proposta cancelada deixa de abrir. Cada resposta entra no histórico do lead.

### Do aceite ao contrato

Depois do aceite, o acompanhamento reúne a garantia escolhida e a lista de documentos conforme o tipo de negócio. As garantias previstas são seguro fiança, fiador, caução, título de capitalização, carta fiança e sem garantia. A tela indica o que falta ou informa que a proposta está pronta para contrato.

Um painel reúne as propostas da imobiliária inteira, com filtros, para que a gestão não dependa de abrir lead por lead.

### Termo do proprietário

O proprietário recebe um link com as condições da autorização de venda ou de publicação. Ele confere, informa nome e documento e aceita ou recusa. O termo pode ser impresso ou salvo em PDF e também tem validade.

### Contrato de locação

A imobiliária mantém seus modelos de texto com campos, por tipo de locação. Ao gerar um contrato, o sistema preenche os campos com o cadastro das partes e do imóvel, escreve valores, prazos e datas por extenso e monta a área de assinaturas.

A prévia destaca campos sem dado e campos que não existem, evitando que um espaço vazio chegue ao documento final. A saída é impressão, PDF ou Word.

### Carteira da imobiliária e aluguéis em atraso

O quadro separa locação, venda, aluguel em atraso e contrato encerrado. Na área de aluguéis não pagos, cada mês em atraso é registrado uma única vez. A tela mostra o total em aberto, os clientes envolvidos e o atraso mais antigo.

Um registro pode ser quitado, marcado como negociado ou reaberto. A mensagem de cobrança vem pronta e abre no WhatsApp, mas quem envia é a pessoa.

### Carteira da agência

O quadro tem as fases onboarding, ativo e churn, com valores de receita, custo e margem. A divisão dos custos só aparece para quem tem acesso financeiro. A ficha reúne informações, oportunidades de ampliação, depoimentos, indicações e documentos. Uma indicação registrada ali entra no funil comercial com essa origem.

O acompanhamento mensal de sucesso do cliente mostra primeiro quem ainda não tem registro no mês. Clientes no arquivo morto saem das contas, mas mantêm o histórico.

### Contrato de serviço da agência

Um formulário validado envia os dados para uma automação, que gera o documento no Google Docs e depois o PDF. A tela mostra cada etapa, inclusive erro. O PDF fica em armazenamento privado, aberto por link temporário. Quando fica pronto, o CRM oferece criar ou atualizar o cliente correspondente.

### Gestão de Clientes

![Página de um cliente com briefing e identidade](../../assets/telas/ag-cliente.png)

*Espaço de cada cliente: tarefas, serviço contratado e páginas. Dados fictícios.*

Reúne, por cliente, as tarefas, o plano contratado com o escopo, as observações com autor e data e as páginas de documentação. As páginas aceitam seções, modelos e checklists que salvam sozinhos.

### Visualizador de arquivos

PDF, Word, imagens e textos abrem na mesma janela, no próprio navegador, sem enviar o documento a um serviço externo de visualização. Baixar, compartilhar e excluir dependem da permissão da pessoa.

## Fluxo de utilização

```mermaid
flowchart TD
    A["Corretor cria a proposta"] --> B["Link enviado ao cliente"]
    B --> C{"Resposta do cliente"}
    C -->|Recusa| D["Resposta no histórico do lead"]
    C -->|Contraproposta| E["Corretor avalia e refaz"]
    E --> B
    C -->|Aceite| F["Escolha da garantia"]
    F --> G["Lista de documentos"]
    G --> H{"Falta algo?"}
    H -->|Sim| G
    H -->|Não| I["Pronta para contrato"]
    I --> J["Contrato preenchido pelo modelo"]
    J --> K["Carteira de clientes"]
```

1. Criar a proposta na ficha do lead e enviar o link.
2. Acompanhar a resposta no histórico ou no painel de propostas.
3. Registrar a garantia e os documentos.
4. Gerar o contrato e conferir a prévia.
5. Acompanhar o cliente na carteira.

## Automações e integrações

* **n8n e Google Docs**: geração do contrato de serviço e do PDF.
* **WhatsApp**: links de proposta e mensagens de cobrança preparados para envio pela pessoa.
* **Rotina diária**: avisa sobre contratos próximos do vencimento na operação imobiliária.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Manter proposta, resposta, documentos e contrato ligados ao mesmo lead e ao mesmo imóvel |
| Gestores | Ver todas as negociações abertas e o que impede cada uma de virar contrato |
| Corretores | Enviar a proposta e acompanhar a resposta sem montar documento à mão |
| Clientes | Responder pelo celular, sem criar conta, inclusive com contraproposta |

[Voltar ao CRM](../README.md)
