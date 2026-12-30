<img src="../assets/vitrines/agente-bella.png" alt="Atendente de refeições em uma conversa fictícia">

*Ilustração com dados fictícios.*

# Atendente de refeições saudáveis

Agente criado para uma empresa de refeições prontas. Recebe o cliente no WhatsApp, apresenta os cardápios, tira dúvidas de preço e entrega e registra o pedido. O nome da empresa não é citado.

**Para que serve:** atender na hora quem quer comprar e deixar para a responsável o pagamento e a produção.

| Item | Descrição |
|---|---|
| Canal | WhatsApp Cloud API (Meta) |
| Gatilhos | Mensagem recebida e rotinas de retomada |
| Modelo de IA | OpenAI gpt-4.1 |
| Integrações | CRM em Supabase, tabelas de dados do n8n |

## O que ele faz

| Pedido | O que acontece |
|---|---|
| "Quero ver o cardápio" | Explica as opções e envia a imagem do cardápio escolhido |
| "Quanto fica um combo?" | Responde com os preços da base |
| "Entrega no meu bairro?" | Informa dias e regras de entrega |
| "Qual é o meu cardápio?" | Consulta o plano personalizado ligado ao número da conversa |
| "Quero fechar" | Registra itens e valor no CRM e avisa a responsável |

## Diferenciais

- **Mostra em vez de listar.** A arte do cardápio substitui dezenas de linhas de texto.
- **Três ações em cada pedido.** Registro no CRM, início da contagem para recompra e aviso à responsável.
- **Lembra a reposição.** Cinco dias após o pedido, pergunta se é hora de repor.
- **Tem limites claros.** Não prescreve dieta, não cria desconto e não trata do pagamento.
- **Retoma com medida.** Uma mensagem após uma hora e outra na manhã seguinte, canceladas quando o cliente responde.

## Arquitetura

```mermaid
flowchart TD
    A["Mensagem"] --> B["Registro no CRM"]
    B --> C["Atendente"]
    C <--> D["Cardápios e regras"]
    C <--> E["Plano personalizado"]
    C --> F["Imagem do cardápio"]
    C --> G["Pedido fechado"]
    G --> H["CRM"]
    G --> I["Aviso à responsável"]
    G --> J["Contagem para recompra"]
```

## Limites conhecidos

- Responde apenas a mensagens de texto. As demais ficam registradas.
- O cardápio do mês é atualizado manualmente.

[Voltar aos agentes](README.md)
