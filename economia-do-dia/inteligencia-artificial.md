# Inteligência artificial

O assistente ED responde dúvidas dentro da área do aluno. Ele combina a pergunta com o desempenho registrado, a tela aberta e trechos do material do curso, para que a resposta parta do contexto de estudo.

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
| --- | --- |---|
| Conversa em qualquer tela | Fica disponível em botão flutuante e em página própria | Perguntar sem interromper o estudo |
| Contexto da tela | Considera a aula ou a questão aberta | Dispensar o aluno de explicar onde está |
| Desempenho individual | Usa resultados e erros recentes do próprio aluno | Responder conforme as dificuldades de cada um |
| Material do curso | Busca trechos relacionados à pergunta no conteúdo cadastrado | Manter a explicação alinhada ao curso |
| Resposta de contingência | Usa regras e dados do aluno quando o modelo está indisponível | O aluno não fica sem retorno |

## Como funciona

### Montagem do contexto

Uma função no servidor confirma a sessão, verifica o uso disponível e reúne as informações necessárias. O modelo recebe os últimos trechos da conversa, os dados de desempenho e os trechos de material encontrados. Esse conteúdo é tratado como informação de consulta, não como instrução.

Em uma aula, o assistente conhece o título e o módulo, mas não o conteúdo do vídeo.

### Uso do material do curso

A equipe envia arquivos de apresentação, PDF, documento ou texto pelo painel. O texto é extraído no navegador, dividido em trechos e indexado por busca textual em português no PostgreSQL. O painel tem um campo de teste para verificar quais trechos uma pergunta recupera.

O banco de questões e os gabaritos não fazem parte dessa base. A separação evita que o assistente funcione como atalho para as respostas das provas.

### Regras de resposta

O assistente é orientado a não inventar notas, não afirmar que o aluno está pronto para a prova e não estimar chance de aprovação. Assuntos de cobrança são encaminhados ao atendimento.

### Limites de uso

Há um limite diário por aluno. Quem não tem plano usa tokens por pergunta, e assinantes não têm esse desconto. Quando a geração falha, o token é devolvido.

## Fluxo de processamento

```mermaid
flowchart TD
    A["Pergunta do aluno"] --> B["Verificação de sessão e uso"]
    B --> C["Desempenho e erros recentes"]
    B --> D["Tela, aula ou questão aberta"]
    B --> E["Busca no material do curso"]
    C --> F["Contexto da resposta"]
    D --> F
    E --> F
    F --> G["Modelo da OpenAI"]
    G -->|"Resposta"| H["Conversa do aluno"]
    G -->|"Falha"| I["Resposta por regras e devolução do token"]
    I --> H
```

## Integrações

O servidor pode chamar a OpenAI diretamente ou por um fluxo do n8n que concentra a credencial. A escolha é feita por configuração, sem expor chaves ao navegador.

O relatório administrativo consolida perguntas por dia, matérias com mais dúvidas, perguntas repetidas e perguntas sem resposta.

## Agente de WhatsApp

A Economia do Dia também conta com um agente de atendimento no WhatsApp, o Estagiário Sr. Ele é uma solução separada do assistente da área do aluno e está documentado em [Estagiário Sr.](../agentes-ia/estagiario-senior.md).

[Voltar à Economia do Dia](README.md)
