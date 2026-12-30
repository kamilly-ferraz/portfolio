<img src="../assets/vitrines/agente-manual.png" alt="Manual com chat respondendo e citando a seção de origem">

*Ilustração com dados fictícios.*

# Manual que responde

O CRM da Patrimóvel tem um manual de uso extenso. Este agente recebe a dúvida do analista, encontra as seções certas e responde apenas com o que está escrito nelas.

**Para que serve:** tirar a dúvida durante o trabalho, com a fonte ao lado, sem depender de um colega disponível.

| Item | Descrição |
|---|---|
| Canal | CRM, na área do manual |
| Gatilho | Pergunta do usuário |
| Integrações | Manual em Supabase, com busca por palavra e seleção por IA |

## O que ele pode fazer

| Pedido | O que acontece |
|---|---|
| "Como coloco um lead em espera?" | Explica o passo a passo e cita a seção |
| "O que faço quando o cliente falta à visita?" | Reúne as seções ligadas ao assunto |
| Pergunta de continuação | Considera a conversa recente |

## Diferenciais

- **Encontra pelo sentido.** Além das palavras, um modelo lê o índice e aponta seções que usam outros termos.
- **Cita a fonte.** Cada referência é um link para a seção do manual.
- **Fica no manual.** A resposta usa somente o texto selecionado.
- **Ajuda a melhorar o conteúdo.** As perguntas ficam registradas e mostram o que não está claro.

## Arquitetura

```mermaid
flowchart LR
    A["Pergunta"] --> B["Busca por palavra"]
    A --> C["IA lê o índice"]
    B --> D["Seções escolhidas"]
    C --> D
    D --> E["Resposta com citações"]
    E --> F["Registro da dúvida"]
```

## Limites conhecidos

- Só responde sobre o que o manual descreve.
- Mudanças no sistema precisam ser refletidas no texto.

[Voltar aos agentes](README.md)
