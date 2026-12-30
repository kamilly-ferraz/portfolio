# Comunicação em massa

Módulo de contato com muitos destinatários ao mesmo tempo, com controle de público, de descadastro e de entrega. Reúne três canais: e-mail marketing, SMS e modelos de mensagem do WhatsApp oficial.

**Quem usa.** Cada operação liga o próprio e-mail marketing com a própria conta de envio, e o menu só aparece para a administração e a gestão da operação em que ele está ligado. O SMS fica na área de Telefonia, restrita à administração da plataforma.

| Canal | O que cobre |
|---|---|
| E-mail marketing | Da criação ao relatório |
| SMS | Conta, público, modelos, custo e envio de teste |
| Modelos de WhatsApp | Criação, aprovação e sincronização com a Meta |

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Campanhas de e-mail | Criação em quatro passos, com teste, agendamento, parada e duplicação | Reduzir erro antes de enviar para muita gente |
| Editor de blocos | Monta o e-mail com logo, título, texto, imagem, botão, divisor e espaço | Montar um e-mail da marca sem escrever código |
| Contatos e segmentos | Seleciona o público por filtros, etiquetas ou escolha manual | Falar com quem tem relação com o assunto |
| Descadastro | Página pública de saída e lista de quem não pode receber | Respeitar quem não quer receber e proteger a reputação do envio |
| Relatório da campanha | Envios, entregas, aberturas, cliques, devoluções e saídas | Decidir a próxima campanha com base na anterior |
| Preparação de SMS | Monta público e texto, calcula partes e custo e envia um teste | Conhecer o custo antes de contratar o envio |
| Modelos de WhatsApp | Cria a mensagem, envia para aprovação e acompanha a situação | Fora da janela de 24 horas, o WhatsApp só aceita modelo aprovado |

## Como funciona

![Tela de e-mail marketing](../../assets/telas/ag-email.png)

*E-mail marketing dentro do CRM. Dados fictícios.*

### Campanha de e-mail em quatro passos

Os passos são detalhes, destinatários, conteúdo e revisão. A revisão bloqueia o envio enquanto houver pendência, como assunto vazio, remetente não configurado, rodapé incompleto ou público sem ninguém. Antes de enviar é possível mandar um teste e ver a prévia com os dados de um contato real da base.

Uma campanha pode sair na hora, ser agendada, voltar a rascunho, ser interrompida no meio ou duplicada.

### Editor de blocos e variáveis

O conteúdo é montado por blocos, sem escrever HTML. Os textos aceitam variáveis, como o nome do contato, e cada variável tem um valor padrão. Assim, quem não tem o dado preenchido recebe uma frase completa em vez de um espaço vazio.

### Público e segmentos

Um segmento é um filtro salvo, não uma lista congelada: ele é recalculado quando a campanha usa, então inclui quem entrou depois e deixa de fora quem saiu do critério. Também há etiquetas e seleção manual.

### Fila de envio

O envio passa por uma fila em lotes. Cada destinatário tem uma linha própria, o que evita mensagem duplicada quando um lote é repetido e permite nova tentativa só para quem falhou. O limite diário da conta de envio é respeitado: um público maior que o limite é dividido em mais de um dia, e a tela informa isso antes da confirmação.

### Descadastro e lista de bloqueio

Todo e-mail leva o link de saída. A página pede a confirmação em um botão, porque programas de segurança abrem links automaticamente e descadastrariam a pessoa sem ela pedir.

Descadastro, devolução definitiva e marcação de spam entram na lista de bloqueio e não podem ser desfeitos pela equipe. O bloqueio manual, feito por alguém da operação, pode. A lista é verificada antes de cada envio.

### SMS

**Status: parcial.** A tela conecta a conta, escolhe o número de origem e monta o público para Brasil ou Estados Unidos. Ela mostra quantos contatos ficam de fora e por quê: sem telefone, telefone fixo, número inválido ou repetido.

O editor conta as partes da mensagem conforme a codificação. Acentos e certos símbolos reduzem o número de caracteres por parte, e por isso existe a opção de remover acentos. Também inclui a frase de saída conforme o país, estima o custo e envia uma mensagem de teste. O disparo para o público e o agendamento aparecem como próxima etapa e não estão disponíveis.

### Modelos de WhatsApp

O WhatsApp oficial só permite iniciar conversa com um modelo aprovado pela Meta. O construtor reúne cabeçalho, corpo com variáveis e exemplos, rodapé e botões, com prévia ao lado. O modelo é enviado para aprovação pelo próprio CRM, e a sincronização traz a situação de cada um.

Os envios com modelo que acontecem na operação são feitos pelos agentes e automações, descritos em outras páginas do portfólio.

## Fluxo de utilização

```mermaid
flowchart TD
    A["Detalhes da campanha"] --> B["Escolha do público"]
    B --> C["Montagem do conteúdo"]
    C --> D{"Revisão sem pendências?"}
    D -->|Não| A
    D -->|Sim| E["Enviar agora ou agendar"]
    E --> F["Fila em lotes"]
    F --> G{"Está na lista de bloqueio?"}
    G -->|Sim| H["Não envia"]
    G -->|Não| I["Provedor de e-mail"]
    I --> J["Entrega, abertura e clique"]
    J --> K["Relatório da campanha"]
    J --> L["Descadastro, devolução ou spam"]
    L --> M["Lista de bloqueio"]
```

1. Definir nome, assunto e remetente.
2. Escolher um segmento ou selecionar contatos.
3. Montar o conteúdo a partir de um modelo ou do zero e enviar um teste.
4. Revisar, enviar ou agendar.
5. Acompanhar o relatório e tratar as saídas.

## Automações e integrações

* **Provedores de e-mail**: conta Google da empresa por SMTP ou Brevo, com a credencial guardada em cofre.
* **Eventos do provedor**: com a Brevo, entrega, devolução e marcação de spam voltam para o CRM automaticamente.
* **Twilio**: conta, números, saldo e preço das mensagens de SMS.
* **Meta (WhatsApp Business)**: conexão da conta oficial, envio de modelos para aprovação e sincronização.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Falar com a própria base com conta de envio e remetente próprios |
| Gestores | Saber quem recebeu, abriu e clicou, e por que um contato ficou de fora |
| Clientes | Sair da lista em um clique confirmado e não voltar a receber |

[Voltar ao CRM](../README.md)
