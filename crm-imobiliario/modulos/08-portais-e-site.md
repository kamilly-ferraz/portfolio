# Portais e site

O módulo publica a carteira nos canais de divulgação e traz de volta os contatos gerados por eles. O cadastro é feito uma vez no CRM, e a disponibilidade definida ali determina o que aparece nos portais e no site.

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Feed para portais | Gera um arquivo XML no padrão VRSync com os imóveis publicáveis. | Cadastrar uma vez e publicar em vários portais |
| Publicação por canal | Define em quais portais cada imóvel aparece e com qual destaque. | Escolher onde investir destaque |
| Conversão de fotos | Entrega imagens em JPG aos portais. | Alguns formatos de foto não são aceitos pelos portais |
| Leads de portais | Recebe contatos, evita duplicidade e associa o imóvel de interesse. | O lead do portal precisa entrar na mesma fila dos demais |
| Recuperação de recusados | Guarda contatos que não puderam ser processados. | Nenhum contato some por erro de formato |
| Sincronização com a Arbo | Atualiza a carteira a partir do sistema de origem. | Manter a carteira igual à do sistema de origem |
| Cópia das fotos | Mantém as imagens em armazenamento próprio. | As fotos continuam no ar mesmo se a origem mudar |
| Vitrine pública | Exibe os imóveis disponíveis em página própria ou incorporada ao site. | Mostrar a carteira sem depender de portal |

## Como funciona

### Feed para portais

O feed atende o Canal Pro, que distribui para ZAP Imóveis, Viva Real e OLX, e pode ser usado por outros portais que aceitam o mesmo padrão. Os portais buscam o arquivo periodicamente em um endereço autenticado e exclusivo da operação. A resposta fica em cache por alguns minutos, para reduzir consultas repetidas ao banco.

Só entram imóveis disponíveis. Ao sair da carteira, o imóvel deixa o feed e é retirado na próxima leitura do portal. O destaque pode ser padrão, destaque ou super destaque, dentro da cota contratada com o portal.

### Conversão de fotos

Portais podem recusar formatos de imagem mais novos. O sistema identifica o formato pelo conteúdo do arquivo, não pela extensão, e gera uma cópia em JPG. Uma foto que ainda não tem cópia compatível fica fora do feed até ser convertida, em vez de gerar uma imagem quebrada no anúncio.

### Leads de portais

O contato chega por webhook, é validado e procurado na base por telefone, com ou sem o nono dígito, ou por e-mail. Se for novo, entra no funil com o imóvel e o portal de origem. Se já existir, mantém a etapa em que está e ganha o novo imóvel e um registro no histórico.

Na operação com fila da equipe, o lead novo fica com a agente de IA e sem responsável. Nas demais, segue a roleta ou o responsável pelo imóvel. Quando um contato já tem dono, essa pessoa é avisada no CRM e no celular.

Contatos que não passam na validação são guardados com o motivo, para que a equipe possa recuperá-los. Portais que só enviam e-mail são tratados por um workflow no n8n, que lê a caixa de entrada a cada dois minutos e converte a mensagem para o mesmo formato de entrada.

### Sincronização com a Arbo

Para operações que usam a Arbo, da Superlógica, a carteira pode ser sincronizada de hora em hora. A rotina tem proteções: não inativa imóveis em massa diante de uma resposta incompleta da origem, não substitui uma galeria por outra com menos fotos e respeita a situação alterada por uma pessoa no CRM.

O cadastro também pode ser mantido apenas no CRM. Nesse modo, a sincronização é desligada e a carteira passa a ser editada pela equipe no próprio sistema.

### Vitrine pública

![Vitrine pública de imóveis](../../assets/telas/crm-vitrine.png)

*Vitrine gerada a partir da carteira do CRM. Dados fictícios.*

A vitrine mostra os imóveis disponíveis marcados para o site, com busca, finalidade, quartos, galeria, vídeo e tour. Não exige login e não exibe endereço exato. O botão de contato abre o WhatsApp da operação.

Ela funciona como página própria ou incorporada a outro site. Os mesmos dados podem ser consumidos em formato estruturado por um site externo, e cada imóvel tem uma imagem de capa adequada à prévia de links em aplicativos de mensagem.

## Fluxo de utilização

```mermaid
flowchart LR
    A["Arbo, se a sincronização estiver ligada"] --> B["Carteira no CRM"]
    A2["Cadastro da equipe"] --> B
    B --> C["Cópia e conversão das fotos"]
    C --> D["Feed VRSync"]
    B --> E["Vitrine e site"]
    D --> F["Canal Pro e outros portais"]
    F --> G["Contato do interessado"]
    G --> H{"Contato válido?"}
    H -->|"Não"| I["Guardado para recuperação"]
    H -->|"Sim"| J{"Já existe na base?"}
    J -->|"Sim"| K["Acrescenta imóvel e avisa o responsável"]
    J -->|"Não"| L["Novo lead no funil"]
```

1. O imóvel é cadastrado ou sincronizado e marcado para publicação.
2. As fotos são copiadas e convertidas.
3. Portais leem o feed, e o site consulta a vitrine.
4. O contato volta ao CRM com o imóvel de interesse.

## Automações e integrações

- Canal Pro, para ZAP Imóveis, Viva Real e OLX, por feed e webhook.
- Imovelweb, Casa Mineira e Dream Casa como canais reconhecidos pelo CRM.
- Arbo, da Superlógica, na sincronização da carteira.
- Repasse opcional de cada lead recebido a outro sistema da operação.
- Rotinas agendadas para sincronização, cópia e conversão de fotos.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Publicar em vários canais com um só cadastro. |
| Gestores | Saber de qual canal e de qual imóvel veio cada contato. |
| Corretores | Receber o lead já associado ao imóvel de interesse. |
| Clientes | Consultar imóveis disponíveis sem criar conta. |

[Voltar ao CRM](../README.md)
