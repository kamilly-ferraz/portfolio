# Arquitetura

O CRM é uma aplicação web de página única apoiada em um banco PostgreSQL com regras de acesso por linha e em funções de servidor para tudo o que envolve segredo, terceiros ou privilégio maior. Uma única base de código atende várias empresas, separadas por organização e por módulos ligados.

Os números desta página foram contados no código publicado em 28 de dezembro de 2026.

## Visão geral

```mermaid
flowchart TB
    U["Equipe no navegador ou celular"] --> W["Aplicação React"]
    P["Cliente em página pública"] --> W
    W --> A["Autenticação"]
    W --> D["PostgreSQL com regras por linha"]
    W --> F["Funções de servidor"]
    F --> D
    D --> R["Tempo real"]
    R --> W
    F --> S["Armazenamento privado"]
    C["Rotinas agendadas"] --> D
    C --> F
    F <--> N["n8n e agentes de IA"]
    F <--> E["WhatsApp, telefonia, e-mail e portais"]
    F --> M["Modelos de linguagem"]
```

## Pilha

Versões conforme declaradas no arquivo de dependências.

| Camada | Tecnologia | Versão |
|---|---|---|
| Interface | React | ^18.3.1 |
| Linguagem | TypeScript | ^5.8.3 |
| Compilação | Vite com SWC | ^5.4.19 |
| Estilo | Tailwind CSS | ^3.4.17 |
| Componentes | Radix UI no padrão shadcn/ui | por componente |
| Rotas | React Router | ^7.12.0 |
| Dados no cliente | TanStack Query | ^5.83.0 |
| Formulários e validação | React Hook Form e Zod | ^7.61.1 e ^3.25.76 |
| Gráficos | Recharts | ^2.15.4 |
| Arrastar e soltar | dnd-kit | ^6.3.1 |
| Editor de texto | Milkdown Crepe | 7.23.1 |
| Leitura de PDF | PDF.js | ^4.10.38 |
| Telefone no navegador | JsSIP | 3.10.1 |
| Cliente de backend | Supabase JS | ^2.78.0 |
| Funções de servidor | Supabase Edge Functions, em Deno | gerenciado |
| Banco | PostgreSQL no Supabase | gerenciado |
| Testes e pacotes | Bun | definido no CI |

## Camadas

**Interface.** São 35 páginas, carregadas sob demanda. Componentes de tela ficam separados dos hooks que buscam e gravam dados. Regras de negócio puras, como cálculo de períodos, textos de contrato e validações, ficam em uma biblioteca interna sem dependência de tela, o que permite testá-las isoladamente.

**Dados no cliente.** O TanStack Query guarda as consultas em cache e as invalida depois de uma gravação ou de um evento em tempo real. Isso evita recarregar a página para ver o que outra pessoa mudou.

**Banco.** Concentra as regras de acesso, os gatilhos de histórico e os cálculos de relatório. A estrutura evolui por 407 arquivos de migração versionados junto com o código.

**Funções de servidor.** São 79 funções com responsabilidade definida. Elas guardam o contato com serviços externos e as ações que exigem privilégio. Código comum, como validação de assinatura, telefone, provedores e transcrição, fica em uma pasta compartilhada.

**Orquestração.** Os agentes de atendimento rodam no n8n e trocam dados com o CRM pelas funções de servidor. O CRM mantém o histórico e o controle humano, e o n8n executa a conversa e os envios.

## Funções de servidor por grupo

| Grupo | Responsabilidade |
|---|---|
| Conversas | Receber mensagens, registrar entrega e leitura, pausar a IA e responder pelo CRM |
| Modelos de WhatsApp | Conectar a conta oficial, enviar para aprovação e sincronizar |
| Leads e agenda | Entrada de leads, avisos e compromissos |
| Imóveis e portais | Feed para portais, vitrine, leads de portais e enriquecimento de cadastro |
| Contratos | Geração de documento e PDF, com retorno do andamento |
| Telefonia e SMS | Chamadas, ramais, gravações, créditos e conta de mensagens |
| E-mail | Fila, rastreio, eventos do provedor e descadastro |
| Inteligência artificial | Copiloto, transcrição, briefing, manual e redes sociais |
| Administração | Usuários, visualização como outra pessoa e notificações |
| API do CRM | Consulta de leads e imóveis por chave com escopo |

## Caminho de uma mensagem de WhatsApp até a tela

```mermaid
sequenceDiagram
    participant L as Lead
    participant W as Canal de WhatsApp
    participant F as Função de entrada
    participant B as Banco de dados
    participant S as Armazenamento
    participant T as Tempo real
    participant C as Tela do CRM
    L->>W: Envia mensagem
    W->>F: Entrega o evento
    F->>F: Confere autenticidade e normaliza
    F->>B: Localiza organização, contato e conversa
    F->>S: Copia a mídia, se houver
    F->>B: Grava a mensagem sem duplicar
    B->>T: Publica a mudança
    T->>C: Avisa a conversa aberta
    C->>B: Lê com a permissão da pessoa
```

A função aceita formatos de mais de um provedor e os converte para um único modelo interno. Depois identifica a organização pelo canal que recebeu a mensagem e localiza o contato, tolerando a variação do nono dígito em celulares brasileiros. Se não existir contato, ele é criado com a origem do anúncio, quando informada.

Cada lead mantém uma conversa, reaberta se estava fechada. O identificador externo da mensagem impede registro duplicado quando o provedor reenvia o mesmo evento. A mídia é copiada para armazenamento próprio, porque os links dos provedores expiram.

Se a IA está pausada naquela conversa, a pessoa responsável recebe um aviso. A resposta escrita no CRM faz o caminho inverso, e os estados de enviada, entregue e lida voltam por eventos do canal.

## Tempo real

Mudanças no banco chegam à tela sem recarregar em mensagens, indicação de digitação, notificações, chamadas telefônicas, avisos internos e acompanhamento de clientes. O evento informa que algo mudou, e a leitura seguinte passa pelas mesmas regras de acesso de qualquer consulta.

## Rotinas agendadas

O agendador do banco executa tarefas periódicas. Entre elas estão fila de e-mail, cópia de gravações, tarefas recorrentes, aviso de contratos perto do vencimento, tratamento de fotos de imóveis, lembretes de leads em espera e coleta de métricas de anúncios.

## Integrações externas

| Área | Serviços |
|---|---|
| WhatsApp | Meta Cloud API, Z-API e Evolution API |
| Anúncios | Meta Ads e Google Ads |
| Telefonia e SMS | Api4Com e Twilio |
| E-mail | Google (SMTP) e Brevo |
| Documentos | Google Docs e Google Drive |
| Inteligência artificial | Provedores de modelos de linguagem, configuráveis pela administração |
| Automação | n8n |
| Observabilidade | Sentry |

## Testes

O repositório tem 118 arquivos de teste automatizado, 103 na aplicação e 15 nas funções de servidor. Eles se concentram em regras de negócio: períodos de relatório, propostas, contratos, distribuição, permissões de menu, telefone e idioma. O fluxo de publicação executa os testes de idioma e da biblioteca de regras.

## Publicação

```mermaid
flowchart LR
    A["Mudança na branch principal"] --> B["Instala dependências"]
    B --> C["Testes"]
    C -->|Falha| X["Publicação interrompida"]
    C -->|Passa| D["Compilação"]
    D --> E["Conferência dos arquivos gerados"]
    E --> F["Envio ao servidor"]
    F --> G["Verifica se a versão publicada é a gerada"]
```

O fluxo roda no GitHub Actions, uma publicação por vez, sem cancelar a que está em andamento. A compilação acontece no próprio CI, então o servidor recebe apenas arquivos prontos. Quem está com o CRM aberto recebe um aviso de nova versão disponível.

## Decisões de projeto

| Decisão | Motivo |
|---|---|
| Regras de acesso no banco | Valem para a tela, para relatórios e para integrações, sem depender da interface |
| Funções de servidor para terceiros | Credenciais não chegam ao navegador |
| Agentes fora do CRM, no n8n | O atendimento por IA evolui sem nova publicação da aplicação |
| IA propõe e a tela grava | A alteração passa pela aprovação e pelas permissões da pessoa |
| Regras puras separadas da interface | Podem ser testadas sem navegador nem banco |

[Voltar ao CRM](README.md)
