# Simulados e avaliações

Módulo de provas no formato das certificações. O servidor sorteia as questões, recebe as respostas e faz a correção. O navegador só recebe o gabarito depois da entrega.

![Lista de simulados com nota e tentativas](../assets/telas/ed-simulados.png)

*Lista de simulados com nota e tentativas. Dados fictícios.*

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
| --- | --- |---|
| Composição por categoria | Define quantas questões de cada assunto entram na prova | Reproduzir a proporção de assuntos da prova real |
| Sorteio por tentativa | Monta uma nova seleção de questões a cada início | Medir conhecimento, e não memória do gabarito |
| Prova cronometrada | Exibe uma questão por vez, com navegação, contador e tempo limite | Treinar também o ritmo |
| Correção no servidor | Compara as respostas com o gabarito e grava o resultado | Impedir que o gabarito chegue ao navegador antes da entrega |
| Gabarito comentado | Mostra a alternativa correta, a explicação e o áudio, quando existirem | Entender o erro na hora em que ele acontece |
| Resultado por tópico | Separa acertos e erros por assunto | Apontar o que revisar |
| Refazer | Permite novas tentativas com novo sorteio | Acompanhar a evolução em condições comparáveis |

## Como funciona

### Montagem

No painel, cada simulado recebe uma composição: categorias de pergunta e quantidade por categoria. Também são definidos o tempo, a nota de corte, a ementa e a regra de acesso, por tokens ou só para assinantes.

Uma pergunta só entra no sorteio se estiver completa, com alternativas suficientes e uma única resposta correta. Enunciados aceitam texto formatado e figuras.

### Realização da prova

Antes de iniciar, a plataforma confere o plano para não descontar tokens de quem já tem acesso. O servidor cria a tentativa e envia enunciados e alternativas sem indicar a resposta correta.

O aluno navega livremente entre as questões e acompanha quantas já respondeu. Quando o tempo termina, a prova é enviada automaticamente.

### Correção e gabarito

O servidor corrige a tentativa e só então libera o gabarito, restrito a quem fez a prova. A revisão mostra a resposta marcada, a correta e o comentário de cada questão.

Se o envio falhar por conexão ou sessão expirada, a tela informa que a prova ainda não foi registrada e permite tentar de novo, mantendo as respostas enquanto a página estiver aberta.

### Provas dentro da área do aluno

O motor da prova é uma página própria, incorporada à área do aluno. Ao receber a entrega, a área atualiza início, desempenho e histórico sem recarregar.

## Fluxo de utilização

```mermaid
sequenceDiagram
    participant A as Aluno
    participant N as Navegador
    participant S as Servidor
    A->>N: Inicia o simulado
    N->>S: Solicita uma tentativa
    S->>S: Confere o acesso e sorteia as questões
    S-->>N: Prova sem gabarito
    A->>N: Responde e envia
    N->>S: Entrega as respostas
    S->>S: Corrige e grava o resultado
    N->>S: Solicita o gabarito da tentativa
    S-->>N: Gabarito comentado
    N-->>A: Resultado por tópico e revisão
```

[Voltar à Economia do Dia](README.md)
