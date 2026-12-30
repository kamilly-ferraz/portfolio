# Desempenho e plano de estudos

Módulo que transforma provas entregues e aulas assistidas em indicadores, lista de revisão e cronograma. Os números exibidos vêm da atividade registrada do aluno. A plataforma não estima probabilidade de aprovação.

![Indicadores de desempenho do aluno](../assets/telas/ed-desempenho.png)

*Indicadores de desempenho do aluno. Dados fictícios.*

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
| --- | --- |---|
| Próximo passo | Sugere uma ação a partir dos erros recentes ou da atividade em andamento | Eliminar a dúvida sobre o que estudar agora |
| Evolução das notas | Compara resultados com a nota de corte, por certificação | Mostrar a distância até a aprovação |
| Desempenho por matéria | Soma acertos e erros por assunto | Dirigir o esforço para os assuntos mais fracos |
| Revisão de provas | Reabre cada tentativa, questão por questão | Aprender com a prova feita, e não só com a nota |
| Caderno de erros | Reúne as questões cuja última resposta foi incorreta | Repetir o que se errou até acertar |
| Programação de estudos | Distribui aulas e simulados até a data da prova | Transformar a data da prova em tarefas por dia |
| Histórico | Organiza provas e aulas em uma linha do tempo com filtros | Encontrar qualquer atividade passada |

## Como funciona

### Indicadores

A tela de desempenho apresenta provas entregues, melhor nota, média, tempo de prova e acertos por matéria. O aluno pode filtrar por certificação e abrir uma tentativa para revisar as respostas.

Provas importadas de um sistema anterior mostram apenas a nota, porque o detalhe por questão não existe para elas. A tela informa essa diferença.

### Pontos de melhoria

O início identifica a matéria com mais erros recentes e sugere o simulado que mais cobra aquele assunto. Sem dados suficientes, a sugestão passa a ser começar ou continuar um conteúdo.

O caderno de erros considera a última resposta dada a cada questão. Quando o aluno acerta a questão em uma nova tentativa, ela sai da lista. É possível filtrar por matéria e consultar o comentário.

![Programação de estudos calculada até a data da prova](../assets/telas/ed-programacao.png)

*Programação de estudos calculada até a data da prova. Dados fictícios.*

### Planejamento conforme a data da prova

O aluno informa curso ou certificação, dias de estudo por semana, horas por dia e data da prova. O sistema soma o conteúdo ainda não concluído, desconta o progresso parcial das aulas e calcula o ritmo necessário.

O resultado indica se o ritmo é leve, moderado, intensivo ou apertado. Quando o conteúdo não cabe no período, a tela avisa e sugere um ajuste. O calendário separa dias de estudo, descanso e prova, distribui os simulados entre as semanas e reserva a última para a reta final.

O cálculo é refeito conforme o progresso. As preferências do cronograma ficam salvas no navegador utilizado.

## Fluxo de utilização

```mermaid
flowchart LR
    A["Aulas concluídas"] --> D["Conteúdo restante"]
    B["Simulados feitos"] --> D
    B --> E["Erros por matéria"]
    C["Data da prova e disponibilidade"] --> F["Ritmo necessário"]
    D --> F
    F --> G["Calendário semanal"]
    E --> H["Caderno de erros"]
    E --> I["Próximo passo"]
    G --> A
    I --> B
```

1. O aluno define a data da prova e a disponibilidade.
2. A programação mostra o ritmo e o que estudar em cada semana.
3. As provas entregues atualizam os indicadores e o caderno de erros.
4. O próximo passo e o calendário mudam conforme o avanço.

[Voltar à Economia do Dia](README.md)
