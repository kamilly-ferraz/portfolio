# Arquitetura

A plataforma usa páginas estáticas no navegador e concentra as regras de negócio no PostgreSQL e em funções de servidor. Preço, acesso, sorteio de provas e correção não dependem de cálculos do navegador.

## Visão geral

```mermaid
flowchart TB
    subgraph N["Navegador"]
        A["Site e checkout"]
        B["Área do aluno e simulado"]
        C["Painel administrativo"]
    end
    subgraph S["Supabase"]
        D["Auth"]
        E["PostgreSQL e regras de acesso"]
        F["Storage"]
        G["Edge Functions"]
    end
    A --> E
    B --> D
    B --> E
    C --> E
    B --> F
    A --> G
    G --> E
    G <--> H["ASAAS, Hotmart e Voomp"]
    G --> I["OpenAI ou n8n"]
```

## Camadas

| Camada | Responsabilidade |
| --- | --- |
| Páginas | Interface, navegação e estado da tela |
| Módulos JavaScript compartilhados | Acesso à API, progresso, vídeo, áudio, gráficos, artigos e sanitização |
| Funções SQL | Regras de acesso, provas, planos, pedidos, indicadores e relatórios |
| Edge Functions | Pagamentos, webhooks, assistente e criação administrativa de contas |
| Storage | Imagens públicas e materiais restritos |
| Vercel | Distribuição das páginas, cabeçalhos, reescritas e redirecionamentos |

A área do aluno e o painel são aplicações de página única com navegação por hash. Um cliente REST próprio faz a comunicação com o Supabase e renova a sessão, sem carregar um SDK no navegador.

## Pagamentos e webhooks

```mermaid
sequenceDiagram
    participant C as Checkout
    participant S as Servidor
    participant P as ASAAS
    C->>S: Itens, dados e cupom
    S->>S: Calcula o total e cria o pedido
    C->>S: Forma de pagamento
    S->>P: Cria a cobrança
    P-->>C: Pix, boleto ou página segura do cartão
    P->>S: Webhook de confirmação
    S->>S: Autentica, confere e registra uma vez
    S->>S: Libera o plano
    C->>S: Consulta a situação
    S-->>C: Pagamento confirmado
```

O preço vem do cadastro no servidor, junto com os descontos de cupom e de forma de pagamento. A plataforma não coleta os dados do cartão: essa etapa ocorre na página do ASAAS.

Os webhooks são idempotentes, portanto a repetição de um aviso não duplica o efeito. Reembolso e contestação encerram o acesso correspondente. Vendas da Hotmart e da Voomp seguem a mesma lógica. Quando o comprador ainda não tem conta, a liberação aguarda o cadastro com o e-mail confirmado.

## Segurança

| Princípio | Aplicação |
| --- | --- |
| Acesso por linha | Regras do PostgreSQL limitam cada aluno aos próprios dados |
| Menor privilégio | Papéis separam conteúdo, financeiro e área do aluno |
| Decisão no servidor | Preço, plano, tentativa e correção são validados fora do navegador |
| Arquivos restritos | Materiais privados usam links assinados |
| Conteúdo seguro | HTML e incorporações passam por sanitização |
| Minimização de dados | Avisos da Hotmart e da Voomp são guardados sem documento, telefone e endereço do comprador |
| Proteção no transporte | Cabeçalhos limitam incorporação externa, tipos de conteúdo e permissões |

## Desempenho

Resumos periódicos evitam recalcular relatórios a cada abertura. As regras de acesso são escritas para avaliar a identidade uma vez por consulta, e rotinas agendadas mantêm os dados agregados. Bibliotecas de leitura de documentos só são carregadas quando necessárias.

## Testes e operação

As mudanças de banco são versionadas em migrações. Os roteiros de teste SQL executam em transação, alternam entre papéis de acesso e desfazem as alterações no final. Eles cobrem temas como planos, cupons, provas, materiais, isolamento de dados e atendimento.

Há também verificações em Python e HTML e um roteiro que cria o backup e testa sua restauração.

[Voltar à Economia do Dia](README.md)
