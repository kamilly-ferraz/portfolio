<img src="../assets/vitrines/agente-copiloto.png" alt="IA Copiloto recebendo um pedido e mostrando as mudanças para aprovação">

*Ilustração com dados fictícios.*

# IA Copiloto: o CRM por conversa

O IA Copiloto fica em um botão flutuante do CRM. A pessoa escreve, fala ou envia um arquivo, e ele responde com os dados do sistema ou prepara a mudança pedida. Nada é gravado sem aprovação de quem pediu.

**Para que serve:** trocar a procura por telas, filtros e formulários por um pedido em português, mantendo a decisão com a pessoa.

| Item | Descrição |
|---|---|
| Canal | CRM, em botão flutuante e em página própria |
| Quem usa | Equipe da Patrimóvel e da Funil Faixa Preta, com recursos diferentes para cada operação |
| Entrada | Texto, voz, PDF e imagem |
| Integrações | CRM em Supabase, manual interno, agenda e WhatsApp por meio das ações do CRM |

## O que ele pode fazer

### Responder

| Pedido | O que acontece |
|---|---|
| "Quais leads estão parados e o que eu falo com cada um?" | Lê a situação dos leads e sugere a abordagem |
| "Indique 3 imóveis para locação com 3 quartos" | Busca na carteira e apresenta as opções |
| "Como confirmo uma visita pré-agendada?" | Consulta o manual e explica o caminho na tela |
| "Como respondo quando o cliente acha o aluguel caro?" | Ajuda a formular o argumento |
| "Resuma a semana" | Reúne indicadores do período escolhido |

### Executar, com aprovação

| Área | Exemplos do que pode ser pedido |
|---|---|
| Leads | Criar, mover de etapa, encaminhar, colocar em espera, anotar, anexar documento |
| Visitas e ligações | Agendar, reagendar, confirmar, cancelar e registrar falta |
| Conversas | Pausar a IA, devolver a conversa e enviar mensagem ao lead |
| Imóveis e proprietários | Cadastrar e corrigir dados, inclusive a partir de um PDF ou de uma foto, e adicionar fotos |
| Propostas e contratos | Criar proposta, registrar a resposta e gerar contrato de cliente da agência |
| Tarefas | Criar com responsável, cliente, prazo e prioridade, alterar e comentar |
| Equipe | Registrar folga, férias, contrato e documentos, para quem tem acesso ao RH |
| Marketing | Publicações, campanhas de e-mail, modelos e segmentos |
| Administração | Usuários, acessos e ramais, para quem tem permissão |

O conjunto disponível depende da operação e do acesso de cada pessoa.

![Copiloto mostra o que será gravado e espera a aprovação](../assets/telas/crm-copiloto-proposta.png)

*O cartão mostra cada campo, o valor atual e o novo. Dados fictícios.*

## Diferenciais

- **Mostra antes de gravar.** O cartão traz os valores de agora e os novos, com botões para aprovar ou recusar.
- **Usa o acesso de quem pede.** A gravação acontece com a permissão da própria pessoa. O que ela não pode alterar na tela, também não altera pela conversa.
- **Percebe que o registro mudou.** Se alguém editou o mesmo dado depois da proposta, a gravação não passa por cima.
- **Resolve pedidos de várias etapas.** Depois da aprovação, ele recebe o resultado e continua o que falta.
- **Pergunta quando há dúvida.** Dois leads com o mesmo nome viram uma pergunta com opções clicáveis, e não um palpite.
- **Libera só uma conversa.** "Aprovar tudo nesta conversa" vale naquela conversa e naquela aba. Exclusões continuam pedindo confirmação.
- **Mexe na tela.** Na operação da agência, uma setinha abre a tela, vai até cada campo e mostra a mudança. [Veja em ação](#a-setinha-na-tela).
- **Avisa a consequência.** Quando a ação envia mensagem ao cliente ou afeta uma automação, o cartão informa.

![Copiloto oferece opções quando falta uma informação](../assets/telas/crm-copiloto-pergunta.png)

*Quando falta um dado, a resposta é um clique. Dados fictícios.*

## A setinha na tela

![Setinha do Copiloto indo até Status, Prioridade e Prazo de uma tarefa](../assets/telas/crm-copiloto-setinha.gif)

*Gravação da tela real do CRM, com dados fictícios.*

Depois da aprovação, o Copiloto age à vista da pessoa:

1. Abre a tela do registro, como a tarefa ou a ficha do lead.
2. Procura o campo pelo rótulo e rola a página até ele.
3. Move a setinha, clica e mostra em um balão o novo valor.
4. Grava, atualiza a tela e avisa que terminou.

**Decisão técnica:** a setinha mostra o caminho, mas não é ela que grava. A gravação usa as funções do CRM, com a permissão da pessoa. Se um botão mudar de lugar, a animação pode não encontrá-lo, e a alteração acontece do mesmo jeito.

**Onde aparece:** nas operações de agência, em telas de computador. No celular, para quem prefere menos movimento e nas demais operações, a mudança é aplicada sem a setinha. Fechar o painel interrompe a animação.

## Arquitetura

```mermaid
flowchart TD
    A["Texto, voz, PDF ou imagem"] --> B["IA Copiloto"]
    B <--> C["Busca de registros com o acesso da pessoa"]
    B <--> D["Manual, imóveis e contexto da empresa"]
    B --> E{"O que falta?"}
    E -->|"Nada, era uma pergunta"| F["Resposta com os passos"]
    E -->|"Um dado"| G["Pergunta com opções"]
    E -->|"Uma gravação"| H["Cartão com antes e depois"]
    H -->|"Aprovado"| I["A tela grava no CRM"]
    H -->|"Recusado"| J["Nada muda"]
    I --> B
```

## Etapas de processamento

1. O pedido chega com o período escolhido e a tela aberta.
2. O áudio é transcrito, e o arquivo é lido junto com a pergunta.
3. O agente busca registros e mostra cada passo enquanto trabalha.
4. Se houver mudança, monta uma proposta somente com campos permitidos.
5. A pessoa aprova, e a própria tela grava o resultado.
6. O agente recebe o que foi feito e segue para a próxima etapa do pedido.

## Modelos

O Copiloto troca de provedor pela configuração do CRM, sem mudar a tela.

| Provedor | Recursos integrados |
|---|---|
| OpenAI | Function calling e leitura de anexos |
| Claude | Tool use |
| Gemini | Respostas em texto |

## Condições e regras

- O agente não grava no banco: ele propõe, e a tela executa.
- Dados financeiros e salários só entram para quem tem essa permissão.
- Um imóvel criado pela conversa nasce inativo, para revisão antes de aparecer.
- A mesma proposta não pode ser aplicada duas vezes.
- Quando um dado não está disponível, a instrução é dizer isso.

## Tratamento de erros

- Registro excluído ou alterado no intervalo interrompe a gravação e informa a pessoa.
- Uma proposta com vários itens mostra o que foi gravado e o que falhou.
- O áudio serve apenas para a transcrição e não é armazenado.

## Limites conhecidos

- Aceita PDF e imagem. Documentos de texto e planilhas ainda não são aceitos como anexo.
- O uso tem limite diário e mensal de orçamento.
- As respostas dependem da qualidade do que está cadastrado.

Os recursos próximos, como briefing diário e contexto da empresa, estão no [módulo Copiloto de IA](../crm-imobiliario/modulos/12-copiloto-de-ia.md).

[Voltar aos agentes](README.md)
