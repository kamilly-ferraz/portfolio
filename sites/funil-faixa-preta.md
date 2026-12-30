# Funil Faixa Preta: site institucional e de captação

## Objetivo

Site da consultoria Funil Faixa Preta, disponível em [funilfaixapreta.com](https://funilfaixapreta.com). Apresenta os serviços de tráfego pago, landing pages e atendimento com IA e envia os pedidos de contato ao CRM. Há uma área dedicada a academias de jiu-jitsu, com páginas em português e inglês.

## Estrutura e páginas

| Área | Conteúdo |
| --- | --- |
| Início | Serviços, metodologia, comparativo, cases, equipe e formulário |
| Jiu-jitsu | Página de captação para donos de academias |
| Serviços | Consultoria, IA de vendas, landing pages, tráfego pago e franquias |
| Institucional | Sobre, perguntas frequentes e políticas de privacidade |
| Área em inglês | Marketing para academias nos EUA e na Flórida, perguntas, casos e artigos |
| Conversão | Página de agradecimento com continuação no WhatsApp |

## Funcionalidades

### Formulários

Há um formulário para a página inicial e outro para academias. A validação indica os campos pendentes e leva o foco ao primeiro erro. O contato é enviado ao CRM sem bloquear a navegação para a página de agradecimento, onde a pessoa pode continuar pelo WhatsApp.

### Português e inglês

O idioma é definido antes da primeira exibição, a partir da escolha salva ou do navegador. O servidor entrega as duas versões do conteúdo inicial, e o seletor mostra a correspondente. Isso evita que o texto troque de idioma durante o carregamento. As páginas exclusivas em inglês mantêm o idioma fixo.

### Artigos

Os artigos em inglês são dados estruturados que alimentam uma página compartilhada. O formato aceita texto, listas, tabelas, citações, fórmulas e vídeos. A mesma fonte gera as perguntas frequentes visíveis e os dados estruturados.

### Depoimentos em vídeo

O carrossel usa rolagem nativa. O player do YouTube só é carregado após o clique, no modo de privacidade ampliada, e apenas um vídeo fica ativo por vez.

## Fluxo de captação

```mermaid
flowchart LR
    A["Anúncio, busca ou acesso direto"] --> B["Página do site"]
    B --> C["Definição do idioma"]
    C --> D["Formulário"]
    D --> E{"Campos válidos?"}
    E -->|"Não"| F["Foco no campo pendente"]
    F --> D
    E -->|"Sim"| G["CRM"]
    E -->|"Sim"| H["Página de agradecimento"]
    H --> I["WhatsApp"]
```

## Tecnologias

As versões com acento circunflexo indicam a faixa declarada no projeto.

| Tecnologia | Versão | Uso |
| --- | --- | --- |
| React | ^19.2.0 | Interface |
| TanStack Start | 1.168.60 | Renderização no servidor |
| TanStack Router | 1.170.41 | Rotas por arquivo |
| TypeScript | ^5.8.3 | Tipagem |
| Vite | ^7.3.1 | Build |
| Tailwind CSS | ^4.2.1 | Estilos |
| Radix UI | Pacotes ^1 e ^2 | Base dos componentes de interface |

O projeto também usa a configuração do Lovable para TanStack e está preparado para execução na Cloudflare.

## Integrações

- CRM Funil Faixa Preta: recebimento dos formulários.
- WhatsApp: continuação do contato com mensagem no idioma da página.
- Google Tag Manager: medição.
- YouTube: depoimentos em vídeo.

Os parâmetros de campanha são preservados na sessão durante a navegação.

## Responsividade

Os componentes têm variações de tamanho, espaçamento e colunas para celular e computador. Títulos usam dimensões fluidas, tabelas largas têm rolagem própria e o carrossel mostra uma parte do próximo item em telas pequenas.

## Experiência do usuário

Campos e botões têm área ampla de toque. Erros aparecem junto ao campo e em um resumo. O carrossel respeita a preferência por menos movimento, e páginas de erro oferecem nova tentativa ou retorno ao início.

## SEO

- Título, descrição, Open Graph e endereço canônico nas páginas de conteúdo.
- Indicação de versões equivalentes em português e inglês.
- JSON-LD para organização, serviço, artigo, navegação e perguntas frequentes.
- Mapa do site, regras para robôs e arquivo de orientação para mecanismos de IA.
- Página de agradecimento fora da indexação.

## Características técnicas

- Renderização no servidor e pré-renderização da página de jiu-jitsu.
- Fontes hospedadas no próprio site e pré-carregadas.
- HTML sempre atualizado após uma publicação, com cache separado para arquivos versionados.
- Página própria para falhas de renderização no servidor.
- Arquivos de teste para idioma, parâmetros de campanha e depoimentos.

[Voltar aos sites](README.md)
