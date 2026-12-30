<img src="../assets/vitrines/agente-ed.png" alt="Assistente ED respondendo sobre a questão aberta na tela">

*Ilustração com dados fictícios.*

# Assistente ED: dúvidas dentro da plataforma

O Assistente ED acompanha o aluno da Economia do Dia na área de estudo. Ele sabe em que aula ou questão a pessoa está, conhece o desempenho dela e procura a resposta no material do curso.

**Para que serve:** responder no momento da dúvida, sem que o aluno precise sair da tela ou explicar o contexto.

| Item | Descrição |
|---|---|
| Canal | Área do aluno, em botão flutuante e em página própria |
| Gatilho | Pergunta do aluno com sessão ativa |
| Modelo de IA | OpenAI, por fluxo no n8n ou por chamada direta do servidor |
| Integrações | Supabase, com busca textual em português no material do curso |

## O que ele pode fazer

| Pedido | O que acontece |
|---|---|
| "Não entendi esta questão" | Usa a questão aberta como ponto de partida |
| "Onde estou errando mais?" | Lê resultados e erros recentes do próprio aluno |
| "Explique este conceito de outro jeito" | Busca trechos do material e reformula |
| "O que reviso hoje?" | Relaciona os temas com mais erros |

## Diferenciais

- **Parte da tela aberta.** O aluno não precisa copiar o enunciado.
- **Responde com o material do curso.** A equipe envia os arquivos e testa no painel quais trechos cada pergunta recupera.
- **Não vira atalho para o gabarito.** O banco de questões e as respostas não fazem parte da base consultada.
- **Não promete aprovação.** Ele não estima chance de passar nem afirma que o aluno está pronto.
- **Continua útil sem o modelo.** Se a IA falhar, uma resposta por regras usa os dados do aluno, e o token é devolvido.
- **Mostra à equipe o que confunde.** O relatório reúne temas com mais dúvidas, perguntas repetidas e perguntas sem resposta.

## Arquitetura

```mermaid
flowchart LR
    A["Pergunta"] --> B["Sessão e limite de uso"]
    B --> C["Tela, desempenho e material"]
    C --> D["Modelo de IA"]
    D -->|"Respondeu"| E["Resposta ao aluno"]
    D -->|"Falhou"| F["Resposta por regras e token devolvido"]
```

## Condições e regras

- Há limite diário por aluno. Quem não tem plano usa tokens por pergunta.
- Assuntos de cobrança são encaminhados ao atendimento.
- O material encontrado é tratado como consulta, e não como instrução.

## Limites conhecidos

- Em uma aula, conhece o título e o módulo, mas não o conteúdo do vídeo.
- Os trechos encontrados dependem do material enviado pela equipe.

O funcionamento completo está em [Inteligência artificial da plataforma](../economia-do-dia/inteligencia-artificial.md). No WhatsApp, quem atende é o [Estagiário Sr.](estagiario-senior.md).

[Voltar aos agentes](README.md)
