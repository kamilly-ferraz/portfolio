<img src="../assets/vitrines/ed.png" alt="Economia do Dia: plataforma educacional para certificações">

*Imagem com dados fictícios.*

# Economia do Dia: plataforma educacional

Plataforma web de estudo para certificações do mercado financeiro. Reúne cursos em vídeo, materiais de apoio, simulados corrigidos no servidor, acompanhamento de desempenho, planejamento de estudos e um assistente de inteligência artificial. O mesmo sistema inclui o site público, o checkout e o painel administrativo.

![Início da área do aluno](../assets/telas/ed-inicio.png)

*Início da área do aluno. Dados fictícios.*

## Funcionalidades em destaque

<table>
<tr>
<td width="50%" valign="top"><a href="desempenho-e-plano-de-estudos.md"><img src="../assets/telas/ed-programacao.png" alt="Programação de estudos"></a><br><b><a href="desempenho-e-plano-de-estudos.md">Programação de estudos</a></b><br>Distribui aulas e simulados até a data da prova.<br><br><b>Por quê:</b> o aluno sabe o que fazer hoje, e o plano se refaz quando algo atrasa.</td>
<td width="50%" valign="top"><a href="desempenho-e-plano-de-estudos.md"><img src="../assets/telas/ed-desempenho.png" alt="Desempenho"></a><br><b><a href="desempenho-e-plano-de-estudos.md">Desempenho</a></b><br>Notas, nota de corte e acertos por matéria.<br><br><b>Por quê:</b> dirigir o esforço para os assuntos mais fracos.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="simulados-e-avaliacoes.md"><img src="../assets/telas/ed-simulados.png" alt="Simulados"></a><br><b><a href="simulados-e-avaliacoes.md">Simulados</a></b><br>Prova cronometrada, com sorteio e correção no servidor.<br><br><b>Por quê:</b> treinar nas condições da prova sem decorar respostas.</td>
<td width="50%" valign="top"><a href="cursos-e-conteudos.md"><img src="../assets/telas/ed-curso.png" alt="Cursos"></a><br><b><a href="cursos-e-conteudos.md">Cursos</a></b><br>Aulas em módulos, materiais e progresso.<br><br><b>Por quê:</b> retomar do ponto em que parou.</td>
</tr>
</table>

*Telas com dados fictícios.*

## Público

| Perfil | O que encontra na plataforma |
| --- | --- |
| Visitante | Site, artigos, páginas dos cursos e saldo inicial de tokens ao criar a conta |
| Aluno | Aulas, materiais, simulados, desempenho, caderno de erros, programação de estudos e assistente |
| Editor de conteúdo | Cursos, perguntas, simulados, artigos e páginas, sem acesso a dados financeiros |
| Administração | Conteúdo, usuários, planos, cupons, vendas, relatórios e atendimento |

## Certificações

A plataforma permite ligar e desligar cada certificação pelo painel, sem publicar código.

| Certificação | Conteúdo |
| --- | --- |
| CNPI, Conteúdo Brasileiro (CB) | Curso e simulados |
| CNPI, Conteúdo Global (CG1), análise fundamentalista | Curso e simulados |
| CFG, fundamentos em gestão | Simulados |

## Documentação

| Página | Assunto |
| --- | --- |
| [Cursos e conteúdos](cursos-e-conteudos.md) | Cursos, trilhas, videoaulas, materiais, áudio e artigos |
| [Simulados e avaliações](simulados-e-avaliacoes.md) | Montagem da prova, correção no servidor e gabarito comentado |
| [Desempenho e plano de estudos](desempenho-e-plano-de-estudos.md) | Indicadores, pontos de melhoria e cronograma até a prova |
| [Inteligência artificial](inteligencia-artificial.md) | Assistente de estudos e uso do material do curso |
| [Painel administrativo](painel-administrativo.md) | Conteúdo, usuários, vendas, gráficos e atendimento |
| [Arquitetura](arquitetura.md) | Camadas, pagamentos, segurança e testes |

O site público está documentado em [Sites: Economia do Dia](../sites/economia-do-dia.md).

## Pilha técnica

| Camada | Tecnologias |
| --- | --- |
| Interface | HTML, CSS e JavaScript, sem framework e sem etapa de build |
| Dados e autenticação | Supabase: PostgreSQL, Auth e Storage |
| Funções de servidor | Funções SQL e Supabase Edge Functions em TypeScript (Deno) |
| Inteligência artificial | OpenAI, por chamada direta ou por um fluxo no n8n |
| Pagamentos | ASAAS no checkout próprio, Hotmart e Voomp por webhook |
| Leitura de arquivos no navegador | JSZip 3.10.1 e pdf.js 3.11.174, carregados sob demanda |
| Hospedagem | Vercel |

## Jornada do aluno

```mermaid
flowchart TD
    A["Site e artigos"] --> B["Criação da conta"]
    B --> C["Tokens iniciais"]
    C --> D["Simulado ou aula avulsa"]
    D --> E["Correção e gabarito comentado"]
    E --> F["Desempenho e caderno de erros"]
    F --> G["Programação até a data da prova"]
    G --> H["Aulas e novos simulados"]
    H --> E
    D --> I["Checkout"]
    I --> J["Plano liberado"]
    J --> H
    K["Assistente ED"] -.-> E
    K -.-> G
```

1. O visitante conhece os cursos no site e cria a conta.
2. O saldo inicial de tokens permite experimentar simulados e aulas antes da compra.
3. Cada prova entregue alimenta o desempenho e o caderno de erros.
4. A programação distribui o conteúdo restante até a data informada para a prova.
5. A compra de um plano libera os cursos e simulados correspondentes, e o progresso anterior continua na conta.

[Voltar ao portfólio](../README.md)
