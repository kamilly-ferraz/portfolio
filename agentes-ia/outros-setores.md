<img src="../assets/vitrines/agentes-setores.png" alt="Agentes em restaurante, plano de saúde, clínica médica e eventos">

# Agentes em outros setores

Agentes criados para outros ramos. Os clientes aparecem somente pelo setor. Cada um resolve um problema diferente de atendimento.

| Agente | Setor |
|---|---|
| [Equipe de reservas](#equipe-de-reservas-para-restaurante) | Restaurante |
| [Consultor de planos](#consultor-de-plano-de-saúde-empresarial) | Plano de saúde empresarial |
| [Agendamento de consultas](#agendamento-para-clínica-médica) | Clínica médica |
| [Concierge de eventos](#concierge-de-eventos) | Festas e eventos |
| [Recepção com triagem](#recepção-com-triagem) | Clínica |

## Equipe de reservas para restaurante

Um orquestrador recebe a mensagem e a entrega a um de três especialistas: café da manhã, rodízio ou assuntos gerais.

| O que faz | Diferencial |
|---|---|
| Tirar dúvidas de horário, preço e regras | Consulta planilhas mantidas pelo restaurante, sem responder de memória |
| Criar, alterar e cancelar reservas na agenda | Só confirma depois do retorno da agenda |
| Controlar a lotação por dia e serviço | Oferece outras datas quando não há vaga |
| Passar para uma pessoa | Detecta o pedido e avisa a equipe |

```mermaid
flowchart TD
    A["Mensagem do cliente"] --> B["Orquestrador"]
    B --> C["Café da manhã"]
    B --> D["Rodízio"]
    B --> E["Assuntos gerais"]
    C <--> F["Regras e agenda"]
    D <--> F
    E <--> F
    F --> G["Resposta com uma só voz"]
```

**Por que vários agentes:** cada serviço tem horário, preço e capacidade próprios. Separar as regras evita misturar uma com a outra.

## Consultor de plano de saúde empresarial

Primeiro contato com empresas interessadas em plano de saúde.

| O que faz | Diferencial |
|---|---|
| Entender quantidade de pessoas, idades e plano atual | Faz perguntas abertas antes de sugerir qualquer caminho |
| Transcrever áudios e reunir mensagens seguidas | Responde uma vez, com o raciocínio completo |
| Registrar dados estruturados no CRM | A equipe recebe o cenário já organizado |
| Retomar quem parou de responder | Três contatos com objetivos diferentes, em horário comercial |
| Reconhecer quem já é cliente | Pedido de segunda via não recebe mensagem de venda |

O agente não promete preço nem substitui a análise técnica.

## Agendamento para clínica médica

Marcação de consultas presenciais e on-line pelo WhatsApp.

| O que faz | Diferencial |
|---|---|
| Localizar o paciente no sistema da clínica | Evita cadastro em dobro |
| Mostrar horários por profissional | Consulta a agenda do sistema, sem supor disponibilidade |
| Registrar a consulta | Não diz "agendado" antes da confirmação do sistema |
| Encaminhar para a recepção | Interrompe o atendimento automático |

A conversa passa por três estados: atendimento, consulta de horários e tentativa de agendamento. A gravação é feita por etapas fixas do fluxo, e não pela IA.

## Concierge de eventos

Atendimento de dúvidas sobre festas, ingressos, retirada, hospedagem e transporte.

| O que faz | Diferencial |
|---|---|
| Responder sobre datas, setores e regras | Quatro bases consultadas em ordem definida |
| Indicar hospedagem, restaurante e transporte | Filtra pela cidade do evento |
| Reconhecer nomes e apelidos dos eventos | Pede só cidade ou data quando há mais de um resultado |
| Separar propostas comerciais | Encaminha sem informar valores |

Campo vazio na base é respondido como "ainda não divulgado". Reembolso, segurança e acessibilidade seguem para uma pessoa.

## Recepção com triagem

Recepção em chat que acolhe a pessoa, entende o motivo do contato e classifica a urgência em quatro níveis, somente pelo que foi relatado.

| O que faz | Diferencial |
|---|---|
| Conduzir uma pergunta por vez | Reage ao relato antes de pedir dados |
| Classificar a urgência | Não atribui gravidade além do que a pessoa contou |
| Reconhecer sinais de emergência | Orienta a procura imediata por pronto atendimento |
| Devolver dados estruturados | Resposta, etapa e resumo em campos separados |

[Voltar aos agentes](README.md)
