# Telefonia

Módulo que coloca o telefone dentro do CRM. A ligação sai e entra pelo navegador, fica vinculada ao lead, é gravada, transcrita e resumida, e alimenta uma central com números por atendente. O problema que resolve é a perda de contexto: sem ele, a conversa por telefone acontece fora do sistema e só existe se alguém lembrar de anotar.

**Quem usa.** A configuração (conta, ramais, créditos) é restrita à administração da plataforma, feita pela equipe da Funil Faixa Preta. Quem tem ramal liga e vê as próprias chamadas, e quem coordena uma operação acompanha as chamadas da equipe dela. O módulo é ligado operação por operação.

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Telefone no navegador | Faz e recebe chamadas sem aparelho nem aplicativo separado | Ligar de qualquer computador da equipe |
| Ligar a partir do lead | Botão na ficha, no cartão do Kanban e na Central, além do teclado para digitar um número | Eliminar a discagem manual e ligar a chamada à ficha |
| Chamadas recebidas | Toca no CRM, identifica o lead e permite atender, recusar ou retornar | Saber quem é antes de atender |
| Resultado e anotação | Registra o desfecho da chamada logo depois que ela termina | Medir contato de verdade, e não só tentativas |
| Gravação, transcrição e resumo | Guarda o áudio, separa quem falou e resume a conversa | Quem assume o lead sabe o que foi dito por telefone |
| Central de ligações | Painel, atendentes, gravações, leads e histórico, com filtros | Ver horários e pessoas com melhor atendimento |
| Ramais | Cria, conecta, transfere e libera o ramal de cada pessoa | Trocar a equipe sem refazer a configuração |
| Créditos | Mostra o saldo da conta e gera recarga por PIX, boleto ou cartão | Evitar que as ligações parem por falta de saldo |

## Como funciona

![Painel da central de ligações](../../assets/telas/crm-ligacoes.png)

*Central de ligações: atendimento, tempo falado e melhor horário para ligar. Dados fictícios.*

### Ligação feita pelo CRM

Ao clicar em Ligar, a operadora chama primeiro o ramal da pessoa, que o navegador atende sozinho, e só então chama o lead. O estado da chamada é atualizado ao vivo na tela. Se o número foi digitado no teclado e pertence a um lead conhecido, a chamada é ligada à ficha dele. Números internacionais são aceitos com a escolha do país.

A chamada continua quando a pessoa troca de tela, e há aviso antes de recarregar a página no meio de uma conversa. Durante a ligação é possível silenciar o microfone, enviar tons do teclado (para menus de atendimento eletrônico) e trocar microfone, saída de áudio, volume e tratamento de ruído sem desligar.

### Um ramal, uma aba

O mesmo ramal aberto em várias abas provocaria toque duplicado e disputa pela chamada. Por isso só uma aba fica com o telefone ativo, e as demais oferecem a opção "usar nesta aba".

### Chamadas recebidas

A chamada toca com as opções Atender e Recusar, mostra quem é o lead quando o número é conhecido e dispara a notificação do navegador. Quem já está em ligação não é interrompido: a nova chamada vira perdida e ganha a ação Retornar. Chamadas que chegaram com o CRM fechado são registradas depois, por uma rotina de conferência com a operadora.

### Resultado da chamada

Ao desligar, o CRM pede o resultado: conversou, pediu retorno, sem interesse, não atendeu, caixa postal ou número errado. O sistema sugere um deles a partir do estado final da chamada, e a pessoa confirma ou corrige e acrescenta uma anotação. Chamadas sem resultado são contadas na Central, o que torna visível o que ficou por registrar.

### Gravação e transcrição

Uma rotina periódica copia o áudio da operadora para um armazenamento privado do CRM. A partir daí ele pode ser ouvido ou baixado por um link temporário. Em seguida vêm a transcrição, com indicação de quem falou, e o resumo. Falhas são tentadas de novo um número limitado de vezes, e a mesma rotina encerra registros de chamadas que ficaram presas em andamento.

A própria tela lembra a equipe de avisar o lead de que a ligação pode ser gravada.

### Central de ligações

O painel reúne ligações feitas, atendidas, recebidas e perdidas, tempo falado, tempo médio, leads contatados, pedidos de retorno e chamadas sem resultado. Também mostra a distribuição por dia, os horários com mais atendimento e o desempenho por atendente. A mesma central aparece como aba dos Relatórios, respeitando o período e a operação escolhidos ali.

### Ramais e créditos

A conta da operadora é conectada uma vez: o acesso informado serve para obter a credencial de integração, que fica em um cofre de segredos, e a senha não é guardada. O ramal de cada pessoa é criado por convite. Depois que ela confirma o cadastro, o CRM conclui a conexão sozinho. Um ramal pode ser passado a outra pessoa ou liberado.

Na aba de créditos, a recarga gera uma cobrança com link, e o pagamento acontece na página da operadora, fora do CRM.

## Fluxo de utilização

```mermaid
flowchart TD
    A["Clique em Ligar"] --> B["Operadora chama o ramal"]
    B --> C["Navegador atende o ramal"]
    C --> D["Operadora chama o lead"]
    D --> E{"Lead atendeu?"}
    E -->|Sim| F["Conversa"]
    E -->|Não| G["Resultado e anotação"]
    F --> G
    F --> H["Cópia do áudio para armazenamento privado"]
    H --> I["Transcrição com quem falou"]
    I --> J["Resumo e próximo passo"]
    G --> K["Histórico do lead e Central"]
    J --> K
```

1. A pessoa abre a ficha do lead e clica em Ligar.
2. O navegador conecta o ramal e o lead é chamado.
3. Ao desligar, ela confirma o resultado e anota o que for necessário.
4. A gravação, a transcrição e o resumo aparecem depois, na ligação e na conversa do lead.
5. A coordenação acompanha os números na Central.

## Automações e integrações

* **Api4Com**: operadora que fornece ramais, chamadas, gravações e créditos.
* **SIP sobre WebSocket seguro**: protocolo do telefone no navegador, com a biblioteca JsSIP.
* **Eventos da operadora**: atualizam o estado de cada chamada no CRM em tempo real.
* **Rotina periódica**: copia gravações, reconcilia chamadas presas e registra as que tocaram com o CRM fechado.
* **Conversa do lead**: as ligações aparecem intercaladas às mensagens de WhatsApp, na ordem em que aconteceram.

## Inteligência artificial

* **Transcrição** do áudio por modelo da OpenAI.
* **Identificação de quem falou e resumo** por modelo de linguagem, com pontos principais e próximo passo sugerido. A transcrição pode ser baixada em texto.
* **Depois da ligação**: na operação da Patrimóvel, a tela da chamada mostra o que a agente Fernanda atualizou na ficha do lead a partir da conversa e as ações que ficaram para a equipe.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Manter as conversas por telefone no mesmo histórico do WhatsApp |
| Gestores | Ouvir, ler ou consultar o resumo de uma chamada e comparar atendentes com o mesmo critério |
| Corretores | Ligar sem sair da ficha e retomar o contato com o resumo da última conversa |
| Clientes | Não repetir por mensagem o que já foi dito por telefone |

[Voltar ao CRM](../README.md)
