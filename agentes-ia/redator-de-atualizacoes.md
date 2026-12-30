<img src="../assets/vitrines/agente-redator.png" alt="Redator transformando uma anotação curta em mensagem para o cliente">

*Ilustração com dados fictícios.*

# Redator de atualizações

A equipe da Funil Faixa Preta anota o que fez na conta de um cliente do jeito que conseguir. O Redator transforma essa anotação em uma mensagem clara para o grupo do cliente e pergunta o que falta antes de escrever.

**Para que serve:** manter o cliente informado com qualidade, sem depender do tempo ou do estilo de quem escreve.

| Item | Descrição |
|---|---|
| Canal | Página web própria, usada pela equipe |
| Gatilho | Anotação enviada pela página |
| Modelo de IA | OpenAI gpt-6.1-terra |
| Integrações | n8n, com página publicada na Vercel |

## O que ele pode fazer

| Entrada | O que acontece |
|---|---|
| Anotação solta com siglas | Reescreve em linguagem que o cliente entende |
| Informação incompleta | Faz perguntas em vez de preencher por conta própria |
| "Deixa mais curto" | Ajusta o texto sem recomeçar |
| Cliente que fala inglês | Escreve a mensagem em inglês |

## Diferenciais

- **Confere antes de escrever.** Verifica se há dados suficientes para uma atualização compreensível.
- **Não inventa número.** O dado ausente vira pergunta para a equipe.
- **Não promete resultado.** A orientação impede garantias ao cliente.
- **Traduz o jargão.** Siglas de tráfego pago são explicadas em palavras comuns.
- **Mantém o padrão.** Todas as mensagens abrem da mesma forma, em português ou inglês.

## Arquitetura

```mermaid
flowchart LR
    A["Anotação da equipe"] --> B{"Dados suficientes?"}
    B -->|"Não"| C["Perguntas"]
    C --> A
    B -->|"Sim"| D["Mensagem pronta"]
    D --> E["Pedido de ajuste"]
    E --> D
    D --> F["A pessoa copia e envia"]
```

## Condições e regras

- O envio ao cliente é feito por uma pessoa.
- A resposta segue um formato fixo, que a página sabe apresentar.

## Limites conhecidos

- Trabalha com o que foi informado. Não consulta as contas de anúncio.

[Voltar aos agentes](README.md)
