# Proprietários e captação

O módulo cuida do lado da oferta: descobrir quais imóveis faltam, conversar com proprietários e formalizar a autorização para anunciar. Ele parte da demanda já registrada no CRM, para que a captação procure o que os leads estão pedindo.

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Funil de Captação | Agrupa por bairro os leads que não têm imóvel compatível na carteira. | Captar o que os clientes já procuram, e não ao acaso |
| Oferta de disponíveis | Cruza cada imóvel ativo com os leads que podem se interessar. | Imóvel recém-chegado pode servir a quem já esperava |
| Envio manual para captação | Registra o que o cliente procura a partir da ficha do lead. | Não perder a procura quando a carteira não atende |
| Prospecção | Acompanha o contato com proprietários até a captação. | Saber com quais donos já se falou e o resultado |
| Cadastro de proprietários | Reúne contato, documento, observações e imóveis de cada dono. | Falar com o dono certo sem procurar em planilhas |
| Complemento por planilha | Preenche contatos que faltam, com prévia antes de gravar. | Completar cadastros antigos sem digitar um a um |
| Termos e autorizações | Gera o documento, envia o link e acompanha o aceite. | Só anunciar com autorização registrada |
| Página pública do termo | Permite ao proprietário conferir, aceitar ou recusar sem login. | O proprietário resolve pelo celular, sem criar conta |

## Como funciona

### Funil de Captação

![Bairros com procura e sem imóvel disponível](../../assets/telas/crm-captacao.png)

*Funil de Captação: bairros ordenados pela quantidade de clientes sem opção. Dados fictícios.*

O funil tem duas visões. "Sem imóvel (captar)" mostra, por bairro, quantos leads não encontram oferta compatível e o que eles pedem: negócio, tipo, quartos e valor. "Disponíveis (oferecer)" faz o caminho inverso: parte de um imóvel ativo e lista os leads compatíveis, separando quem já o conhece e quem recebeu sugestão da agente.

Para saber o que um lead quer, o sistema combina a conversa com a agente, o anúncio de origem, o que foi visto no site e o que a equipe informou. Um imóvel sugerido automaticamente não conta como interesse, porque foi uma escolha da imobiliária e não do cliente. Nomes de bairro são padronizados, incluindo apelidos e regiões.

A compatibilidade considera negócio, categoria, valor, quartos, metragem e rua ou orla pedida. O valor tem uma margem, exceto quando o cliente declarou um teto. Informação que falta não elimina o lead, para que um cadastro incompleto não esconda uma oportunidade.

### Envio manual para captação

Quando a equipe já sabe que não há oferta, envia o lead ao funil pela ficha, informando bairros, tipos, quartos, valor e observações. O pedido pode ser editado ou retirado com motivo. No quadro de leads, a coluna de captação é apenas uma visualização: a etapa real do lead é preservada.

### Prospecção

Cada contato com um proprietário passa por quatro situações: em contato, avaliação marcada, captado ou descartado. O canal também é registrado, como placa, indicação, portal ou ligação. Um placar por pessoa mostra o resultado em 7, 30 ou 90 dias. Cada profissional altera os próprios registros, e a coordenação pode alterar todos.

### Cadastro de proprietários

O dado é confidencial. Apenas quem cadastra imóveis tem acesso, e ele não é enviado à agente de IA nem aos portais. A ficha mostra todos os imóveis do mesmo dono.

Para completar contatos em volume, a equipe baixa a lista dos que faltam, preenche e importa. O sistema associa as linhas por código do imóvel, e-mail ou nome sem duplicidade, mostra uma prévia e, por padrão, só preenche campos vazios. A substituição de dados existentes precisa ser marcada.

### Termos e autorizações

![Página pública do termo de publicação](../../assets/telas/crm-termo.png)

*Termo que o proprietário lê e autoriza pelo link. Dados fictícios.*

O documento varia conforme o negócio. Na venda, é uma autorização de venda, com ou sem exclusividade, condições configuráveis e valores por extenso. Na locação, é um termo de publicação, que pode ser gerado em lote. A tela separa o que falta enviar, o que aguarda resposta, o que vence em 30 dias e o que está válido.

Depois de gerar o documento, a pessoa abre o WhatsApp do proprietário com o link e a mensagem já preenchidos. Na página, o proprietário confere os dados do imóvel e as condições, aceita ou recusa informando nome e documento e pode salvar em PDF. A resposta atualiza a situação do termo no CRM.

## Fluxo de utilização

```mermaid
flowchart TD
    A["Leads com perfil de busca"] --> B{"Há imóvel compatível?"}
    B -->|"Sim"| C["Disponíveis: oferecer ao lead"]
    B -->|"Não"| D["Sem imóvel: demanda por bairro"]
    D --> E["Prospecção de proprietários"]
    E --> F{"Resultado"}
    F -->|"Descartado"| G["Registro encerrado"]
    F -->|"Captado"| H["Cadastro do imóvel e do proprietário"]
    H --> I["Gerar termo ou autorização"]
    I --> J["Link enviado por WhatsApp"]
    J --> K{"Proprietário aceita?"}
    K -->|"Sim"| L["Autorização válida"]
    K -->|"Não"| M["Recusa registrada"]
    L --> C
```

1. A coordenação consulta a demanda sem oferta por bairro.
2. A equipe registra e acompanha os contatos de prospecção.
3. O imóvel captado é cadastrado com o proprietário.
4. O termo é enviado e respondido pela página pública.
5. O imóvel volta ao funil como oferta para os leads compatíveis.

## Automações e integrações

- Recálculo do cruzamento entre leads e imóveis a partir dos dados atuais.
- Abertura do WhatsApp com o link e a mensagem do termo prontos para a pessoa enviar.
- Exportação e importação em CSV.

## Inteligência artificial

A agente Fernanda fornece parte dos sinais de interesse, extraídos das conversas. O funil mostra também a situação das sugestões feitas por ela: na fila, enviada ou respondida. O cruzamento entre lead e imóvel usa regras definidas, não um modelo de linguagem.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Orientar a captação pela demanda registrada e formalizar autorizações. |
| Gestores | Acompanhar prospecção por pessoa e canal, e termos a vencer. |
| Corretores | Saber a quem oferecer cada imóvel novo. |
| Clientes | O proprietário autoriza pelo celular, e o interessado pode ser lembrado quando surge oferta compatível. |

[Voltar ao CRM](../README.md)
