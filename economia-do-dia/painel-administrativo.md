# Painel administrativo

Aplicação interna para operar a plataforma. Concentra conteúdo, usuários, vendas, relatórios e atendimento, com permissões conferidas no banco em cada ação.

## Funcionalidades

| Área | O que permite fazer | Por que existe |
| --- | --- |---|
| Painel de Controle | Ver o resumo do dia, os gráficos de atividade e os simulados mais feitos | Perceber mudanças sem montar relatório |
| Conteúdo | Editar cursos, aulas, simulados, perguntas, artigos, páginas, popups e blocos do site | Publicar sem depender de desenvolvimento |
| Usuários | Consultar alunos, acessos, progresso, desempenho e pagamentos | Resolver o suporte com o histórico do aluno à vista |
| Vendas | Administrar assinaturas, planos, cupons, descontos e pedidos | Ajustar oferta e preço sem alterar código |
| WhatsApp | Acompanhar conversas em lista ou kanban e assumir o atendimento | Passar da IA para uma pessoa quando necessário |
| Relatório | Analisar vendas, cursos, alunos e uso do assistente por período | Decidir conteúdo e campanha com dados |
| Sistema | Configurar identidade, SEO e regras de tokens e consultar integrações | Trocar regras do negócio com segurança |

## Como funciona

### Conteúdo

Cursos são divididos em módulos e aulas. Uma tela específica lista todas as aulas e mostra quais ainda não têm vídeo. As perguntas podem ser criadas individualmente ou importadas por CSV, com conferência antes da gravação.

O painel também edita artigos, páginas, tags, imagens e blocos do site. Popups aceitam regras de página, gatilho e frequência. No modo ao vivo, a equipe reordena elementos sobre a própria área do aluno.

### Usuários

A listagem tem busca, filtros, ordenação e paginação. A ficha reúne planos, tokens, progresso, desempenho e pagamentos. Administradores podem liberar, prorrogar, trocar ou encerrar um acesso, e as ações ficam registradas.

| Papel | Alcance |
| --- | --- |
| Administração | Conteúdo, usuários, acessos, financeiro e relatórios |
| Edição | Conteúdo e consulta de alunos, sem dados financeiros nem mudança de acesso |
| Aluno | Somente a própria área |

### Planos, cupons e vendas

Cada plano define validade, conteúdo liberado e exibição no site. Cupons aceitam desconto percentual ou fixo, validade, limite de uso, restrição por plano e valor mínimo. Também é possível configurar desconto por forma de pagamento.

A área de assinaturas separa acessos próximos do vencimento e vencidos. Os pedidos mostram a situação do pagamento.

### Gráficos e relatórios

Os gráficos comparam o período escolhido com o anterior, por dia ou por hora. Eles são desenhados em SVG por um módulo próprio, sem biblioteca externa. Os relatórios podem ser exportados em CSV.

### Atendimento

A conversa do WhatsApp aparece ao lado da ficha do contato. A equipe pode pausar a IA, responder com texto, arquivo, foto ou áudio gravado e acompanhar a entrega e a leitura. O quadro kanban organiza os contatos por etapa. O agente que atende o canal está em [Estagiário Sr.](../agentes-ia/estagiario-senior.md).

### Ajuda do painel

Um chat de ajuda explica onde encontrar cada função. Ele responde por correspondência de palavras em uma base fixa, sem usar modelo de linguagem.

## Fluxo de publicação de um simulado

```mermaid
flowchart LR
    A["Categorias de pergunta"] --> B["Perguntas ou importação CSV"]
    B --> C["Validação das alternativas"]
    C --> D["Composição do simulado"]
    D --> E["Tempo, corte e acesso"]
    E --> F["Ativação"]
    F --> G["Área do aluno"]
    G --> H["Relatórios"]
```

[Voltar à Economia do Dia](README.md)
