# Gestão interna

Módulo de organização do trabalho da equipe: tarefas, base de conhecimento, pessoas e acompanhamento das automações. Resolve a separação entre o sistema em que os clientes são atendidos e as ferramentas em que o time se organiza.

Na agência, este módulo substituiu o Notion. A história da troca e as telas estão em [Operação da agência](../../operacao-da-agencia/README.md).

**Quem usa.** Tarefas, páginas, RH e automações internas são da agência Funil Faixa Preta. Um segundo time tem espaço próprio de tarefas e páginas. A área Equipe, com corretores, times e distribuição de leads, é da operação imobiliária.

## Funcionalidades

| Funcionalidade | Público | O que faz | Por que existe |
|---|---|---|---|
| Tarefas | Agência | Quadro, lista, calendário, painel da equipe e recorrentes | O trabalho fica ao lado do cliente a que se refere |
| Páginas | Agência | Base de conhecimento em árvore, com busca, versões e comentários | O processo deixa de depender de quem o conhece de cabeça |
| Acessos por área | Agência | Nível geral por pessoa, com exceção por área | Compartilhar sem abrir tudo para todos |
| RH | Agência, restrito | Pessoas, contratos, férias, documentos e ferramentas | Tirar informações pessoais de planilhas soltas |
| Meu cadastro | Equipe | Cada pessoa vê os próprios dados e informa sua alocação de tempo | Dar transparência à pessoa e medir a dedicação por cliente |
| Automações internas | Agência | Situação das automações e avisos de lead | Descobrir uma automação parada antes do cliente |
| Equipe | Imobiliária | Corretores, times, regras de distribuição e cadastros de apoio | Mudar a distribuição de leads sem alterar o sistema |
| Atendimento sem resposta | Operações com IA | Avisa quando uma conversa assumida por pessoa fica esperando | Pausar a IA não pode significar deixar o cliente sem resposta |

## Como funciona

### Tarefas

![Quadro de tarefas da equipe](../../assets/telas/ag-tarefas.png)

*Quadro de tarefas por situação. Dados fictícios.*

A tela abre em "Minhas tarefas". O mesmo conjunto pode ser visto em quadro, lista ou calendário, com filtros por pessoa, cliente e prioridade e busca em todo o histórico. No celular, o quadro mostra uma coluna por vez, e a mudança de situação é feita por um botão, sem depender de arrastar.

A tarefa salva sozinha. Um indicador mostra se o conteúdo foi gravado e oferece nova tentativa quando a conexão falha. O texto é escrito em um editor visual com blocos, e os comentários aceitam menção, anexo e áudio.

Tarefas recorrentes têm frequência diária, semanal ou mensal, com intervalo. São criadas de manhã por uma rotina, e é possível criar uma antes da hora ou pausar a série.

Ao compartilhar o link de uma tarefa em um mensageiro, a prévia mostra título, situação, prazo e prioridade. Descrição, comentários e arquivos não aparecem.

### Páginas

![Central de conhecimento da empresa](../../assets/telas/ag-base.png)

*Central de conhecimento, com busca, favoritas e novidades. Dados fictícios.*

A base de conhecimento organiza páginas em árvore, com favoritas, recentes, busca por atalho de teclado e índice lateral. Cada página guarda versões que podem ser restauradas. Edições seguidas em poucos minutos contam como uma só, o que mantém o histórico legível.

### Acessos por área

![Níveis de acesso por pessoa e área](../../assets/telas/ag-acessos.png)

*Níveis de acesso por pessoa e por área. Dados fictícios.*

Há quatro níveis: ver, comentar, editar e controle total. A pessoa tem um nível geral e pode ter outro em uma área específica. A regra é aplicada no banco de dados, e não só na tela.

### RH

![Área de RH](../../assets/telas/ag-rh.png)

*Área de RH, com acesso restrito. Dados fictícios.*

Reúne ficha das pessoas, aniversários, contratos, férias, dias de folga, documentos e páginas. O saldo de férias é calculado conforme o tipo de vínculo. Salários e documentos financeiros exigem permissão específica.

A área de ferramentas registra assinaturas de software, distribui o custo entre clientes e mostra a economia prevista ao cancelar. Moedas diferentes são mantidas separadas.

### Meu cadastro

Cada pessoa consulta o próprio cargo e salário e informa como divide o tempo entre clientes e projeto interno, somando 100%.

### Automações internas

![Situação das automações internas](../../assets/telas/ag-automacoes.png)

*Cada automação informa se está rodando, atrasada ou parada. Dados fictícios.*

Cada automação envia um sinal de vida periódico. A tela compara o último sinal com o intervalo esperado e classifica como rodando, atrasada ou parada. Há também um histórico de avisos de lead, com o estado de envio para cada destinatário e proteção contra aviso repetido.

### Equipe da operação imobiliária

A coordenação cadastra corretores com peso, comissão, meta e disponibilidade, monta times por perfil de imóvel ou de horário e define como os leads são distribuídos. As formas são rodízio, pessoa fixa ou quem captou o imóvel. Também define prazo de aceite e limite de leads.

Quando a operação trabalha sem roleta, como a Patrimóvel, essas telas saem do caminho e os leads vão para uma fila em que o time assume.

Na mesma área ficam os cadastros de mídias e motivos de perda e as chaves de integração. A chave é mostrada uma única vez, tem escopo definido e pode ser revogada.

### Atendimento sem resposta

Quando alguém da equipe assume uma conversa e o cliente fica esperando além do tempo configurado, o responsável e a gestão são avisados. O aviso não se repete para a mesma espera.

## Fluxo de utilização

```mermaid
flowchart LR
    A["Pessoa cria a tarefa"] --> D["Quadro da equipe"]
    B["Modelo recorrente"] --> C["Rotina da manhã"]
    C --> D
    D --> E["Responsável recebe o aviso"]
    E --> F["Execução com comentários e anexos"]
    F --> G["Menção avisa a pessoa citada"]
    G --> F
    F --> H["Concluída"]
    H --> I["Busca no histórico"]
```

1. Criar a tarefa com responsável, prazo, cliente e prioridade.
2. A pessoa responsável recebe o aviso no CRM.
3. O trabalho é discutido nos comentários da própria tarefa.
4. Ao concluir, a tarefa sai da visão principal e continua na busca.

## Automações e integrações

* **Rotina da manhã**: cria as tarefas recorrentes do dia.
* **Avisos por e-mail**: comentários em tarefas podem gerar e-mail aos envolvidos, com envio pelo n8n.
* **WhatsApp**: o link da tarefa pode ser enviado a alguém, com a conversa aberta para a pessoa confirmar o envio. O alerta de atendimento sem resposta também usa esse canal.
* **Sinal de vida**: as automações informam que estão ativas por um endereço de entrada autenticado.

## Inteligência artificial

Ao anexar um contrato de trabalho em PDF, um modelo de linguagem sugere a pessoa, o tipo de vínculo e as datas. Nada é gravado sem conferência. Remuneração, dados bancários e números de documentos não fazem parte do que a leitura devolve.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Definir como os leads chegam a cada pessoa sem alterar o sistema |
| Gestores | Ver carga, prazos e automações paradas no mesmo lugar |
| Corretores | Receber leads conforme perfil, disponibilidade e regras conhecidas |

[Voltar ao CRM](../README.md)
