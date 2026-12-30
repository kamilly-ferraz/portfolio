<img src="../assets/vitrines/agente-fernanda.png" alt="Fernanda em uma conversa fictícia sobre imóveis">

*Ilustração com dados fictícios.*

# Fernanda: consultora imobiliária

A Fernanda atende clientes da Patrimóvel pelo WhatsApp. Ela entende o que a pessoa procura, consulta o acervo no CRM, apresenta imóveis com o link do anúncio, organiza visitas e ligações e repassa ao time o que exige atendimento humano.

**Para que serve:** responder com a carteira real a qualquer hora e deixar para a equipe a visita e a negociação.

| Item | Descrição |
|---|---|
| Canal | WhatsApp Cloud API (Meta) |
| Gatilhos | Mensagem do cliente, retomada após pausa, formulário de portal, rotinas de follow-up |
| Modelo de IA | OpenAI gpt-5.2; pesquisa na internet no fluxo de mercado |
| Integrações | CRM em Supabase, Microsoft Outlook, OpenAI, Redis |

## O que ela pode fazer

| Situação | O que acontece |
|---|---|
| "Procuro 3 quartos perto da praia" | Busca na carteira e apresenta opções com dados e link |
| "Tem alguma escola por perto?" | Informa os pontos próximos do imóvel |
| "Quero visitar no sábado" | Consulta a agenda e pré-agenda a visita |
| "Não vou poder ir" | Cancela e oferece outro momento |
| Pedido que a carteira não atende | Pesquisa o mercado e avisa a equipe sobre possíveis parcerias |
| Imóvel novo compatível com quem espera | Chama o lead que procurava aquele perfil |
| Equipe: "Fale com esta indicação" | Cria o lead, envia a primeira mensagem e avisa se falhar |

## Diferenciais

- **Fala somente do que existe.** Os imóveis vêm da carteira, e o link é conferido antes do envio.
- **Lembra do que a pessoa queria.** Um imóvel cadastrado hoje pode atender um pedido de semanas atrás.
- **Acompanha por até 90 dias.** As retomadas mudam conforme o tempo sem resposta.
- **Trabalha com a agenda da equipe.** CRM e Outlook ficam sincronizados nos dois sentidos.
- **Não atropela a conversa.** Se o cliente escreve durante o preparo da resposta, ela é refeita.
- **Sabe a hora de sair.** A equipe assume, e a agente só retorna quando é devolvida.

## Capacidades

| Capacidade | O que faz |
|---|---|
| Busca de imóveis | Procura por código, endereço, perfil, região e preferências |
| Visão do acervo | Resume a oferta por finalidade, tipo e bairro |
| Entorno | Informa escolas, praias, comércio e outros pontos próximos de um imóvel ou bairro |
| Áudio recebido | Transcreve mensagens de voz e guarda o áudio no CRM |
| Visitas e ligações | Consulta a agenda, cria o compromisso no Outlook e sincroniza com o CRM |
| Pesquisa de mercado | Procura opções externas quando a carteira não atende ao pedido |
| Primeiro contato | Chama quem preencheu formulário em portal imobiliário |
| Pedidos da equipe | Recebe indicações e pedidos de agenda por texto ou áudio e contata o cliente |

## Arquitetura

<picture>
<source media="(max-width: 600px)" srcset="../assets/diagramas/arquitetura-celular.svg">
<img src="../assets/diagramas/arquitetura.svg" width="100%" alt="Entrada, contexto, modelo com ferramentas, conferência, ação, vigilância e atendimento humano">
</picture>

```mermaid
flowchart TD
    A["Mensagem do cliente"] --> B["Descarta reentrega e transcreve áudio"]
    B --> C["Agrupa mensagens em sequência"]
    C --> D["Busca o lead no CRM"]
    D --> E{"IA pausada?"}
    E -->|"Sim"| F["Atendimento humano"]
    E -->|"Não"| G["Fernanda"]
    G <--> H["Acervo, entorno e agenda"]
    G --> I["Confere links, disponibilidade e agenda"]
    I --> J["Resposta em balões"]
    J --> K["Atualiza o CRM"]
    K --> L["Visita ou ligação no Outlook"]
    K --> M["Avisos à equipe"]
    K --> N["Pesquisa de mercado"]
```

## Etapas de processamento

1. Reentregas da mesma mensagem pela Meta são descartadas.
2. Áudios são transcritos e mensagens em sequência são reunidas.
3. O contexto do lead é montado com dados do CRM, visitas e pedidos da equipe.
4. O agente consulta as ferramentas e devolve uma saída estruturada: resposta, dados do lead, etapa, compromisso e necessidade de encaminhamento.
5. O fluxo troca cada link pelo endereço real do cadastro e confere se o imóvel da visita está disponível.
6. A resposta é dividida em balões, com cada imóvel ao lado do próprio link.
7. O CRM é atualizado e, conforme o caso, são criados o evento, o aviso ou a pesquisa.

### Fluxos ligados ao atendimento

| Fluxo | Funcionamento |
|---|---|
| Primeiro contato | Envia modelo aprovado entre 8h e 20h e reprocessa pendências a cada 30 minutos |
| Leads de portais por e-mail | Lê a caixa a cada 2 minutos, extrai os dados e entrega o lead ao CRM |
| Follow-up de leads sem responsável | Aborda um lead por vez em dias úteis e registra cada envio. |
| Pesquisa de mercado | Busca em portais, descarta anúncios próprios e repetidos e anota o resultado no lead |
| Indicações e pedidos da equipe | Interpreta o pedido, cria ou localiza o lead, envia a mensagem e avisa se o envio falhar |

Há ainda workflows ativos para follow-up entre 1 hora e 90 dias, aviso de imóvel compatível, pós-ligação, retomada, confirmação de visita e sincronização entre CRM e Outlook. O funcionamento interno deles não é detalhado nesta ficha.

## Condições e regras

- Visitas só são marcadas para imóveis disponíveis na carteira ou para o estande de um lançamento atendido.
- Quando o cliente apenas confirma a visita, a agenda não é alterada.
- Respostas automáticas do WhatsApp do cliente não são tratadas como conversa.
- Se chegar mensagem nova enquanto a resposta é preparada, a resposta antiga é descartada.
- A pausa da IA é conferida antes e depois da geração da resposta.
- A pesquisa de mercado tem limite de uso por lead.

## Ferramentas e integrações

| Ferramenta | Função |
|---|---|
| Buscar imóveis | Consulta a carteira por critérios combinados |
| Resumo do acervo | Mostra a composição atual da oferta |
| Arredores do imóvel | Lista pontos próximos e distâncias |
| Explorar região | Pesquisa bairros e lugares sem depender de um imóvel |
| Ver horários | Mostra os períodos ocupados na agenda da equipe comercial |

## Tratamento de erros

- Transcrição, pesquisa e leitura de e-mails têm novas tentativas.
- Avisos à equipe usam modelo aprovado, com texto como alternativa.
- Leads de portal recusados pelo CRM voltam a ser processados, e avisos sem dados legíveis geram alerta.
- Falhas de execução do atendimento seguem para o alerta descrito em [Confiabilidade](confiabilidade.md).

## Limites conhecidos

- Responde somente em texto. Não envia mensagens de voz.
- Não interpreta imagens enviadas pelo cliente.
- O resultado da pesquisa de mercado depende do que está publicado nos portais e é destinado à análise da equipe.

[Voltar aos agentes](README.md)
