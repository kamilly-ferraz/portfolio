<img src="../assets/vitrines/agente-reunioes.png" alt="Agentes de reunião com ata para aprovação e tarefas criadas">

*Ilustração com dados fictícios.*

# Agentes de reunião: ata e tarefas

São dois agentes da Funil Faixa Preta que entram em ação depois da conversa. O primeiro escreve a ata das reuniões com clientes. O segundo ouve o que foi ditado nas reuniões internas e cria as tarefas no CRM.

**Para que servem:** transformar o combinado em registro e responsabilidade, sem alguém dedicado a anotar.

| Item | Ata pós-reunião | Reunião para tarefas |
|---|---|---|
| Público | Cliente e equipe | Equipe |
| Fonte | Anotações do Gemini ou resumo do Tactiq | Documento do Tactiq no Drive |
| Entrega | Ata no Drive, no grupo do cliente e tarefas | Tarefas no CRM |
| Modelo de IA | OpenAI gpt-6.1-terra | OpenAI gpt-6.1-terra |

## O que eles podem fazer

| Situação | O que acontece |
|---|---|
| A reunião com o cliente terminou | A ata é montada com as próximas ações e enviada para aprovação interna |
| Alguém aprovou a ata | O texto segue para o grupo do cliente, e as ações viram tarefas |
| Alguém disse o comando de tarefa na reunião | O pedido vira tarefa com responsável, prazo e cliente |
| A transcrição ficou ruim | A prévia informa a fonte e a qualidade do material |

## Diferenciais

- **Nada chega ao cliente sem aprovação.** A equipe lê a ata antes.
- **Só cria o que foi pedido.** Comentar um problema na reunião não gera tarefa. É preciso o comando falado.
- **Avalia o próprio material.** O agente classifica a transcrição como boa, duvidosa ou ruim.
- **Tem segunda fonte.** Se faltam as anotações do Gemini, procura o resumo do Tactiq pelo título e pela data.

## Arquitetura

```mermaid
flowchart TD
    A["Reunião com cliente"] --> B["Localiza as anotações"]
    B --> C["Agente de ata"]
    C --> D{"Aprovada pela equipe?"}
    D -->|"Sim"| E["Grupo do cliente"]
    D -->|"Sim"| F["Tarefas no CRM"]
    D -->|"Não"| G["Não é enviada"]
    H["Reunião interna"] --> I["Procura o comando falado"]
    I --> J["Agente de tarefas"]
    J --> F
```

## Limites conhecidos

- Dependem de a reunião ter sido transcrita e do idioma correto na ferramenta.
- O nome citado precisa corresponder a uma pessoa cadastrada.

[Voltar aos agentes](README.md)
