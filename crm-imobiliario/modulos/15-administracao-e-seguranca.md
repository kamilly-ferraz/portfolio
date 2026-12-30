# Administração e segurança

Módulo que define quem entra, o que cada pessoa vê e como empresas diferentes usam o mesmo sistema sem misturar dados. Reúne também os recursos que valem para o CRM inteiro: idioma, tema, uso no celular e notificações.

**Quem usa.** Organizações, agentes e provedores de IA são administrados pela equipe da Funil Faixa Preta, que opera a plataforma. A coordenação de cada operação cuida da própria equipe. As preferências pessoais estão disponíveis para todos.

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Organizações | Cria e configura o espaço de cada empresa | Atender empresas diferentes com a mesma base de código |
| Papéis e permissões | Define o acesso por papel, com ajuste por pessoa | Limitar o acesso ao necessário para cada função |
| Menus por pessoa | Permite à coordenação retirar áreas de um membro | Simplificar a tela de quem usa poucas áreas |
| Visualizar como | Mostra o CRM como outra pessoa vê, somente para leitura | Dar suporte vendo o mesmo que a pessoa, sem risco de alterar |
| Isolamento por organização | Separa os dados das empresas no banco | Uma empresa nunca pode ver dados de outra |
| Cofre de segredos | Guarda credenciais de integrações fora das tabelas comuns | Chaves não ficam expostas a quem consulta o banco |
| Idioma | Interface em português e inglês | Atender equipes e clientes fora do Brasil |
| Tema | Claro ou escuro | Conforto em jornadas longas de uso |
| Celular | Aplicativo instalável, com navegação própria para tela pequena | O corretor trabalha na rua |
| Notificações | Central no CRM e aviso no aparelho | Avisar quem não está com o CRM aberto |

## Como funciona

### Organizações

Cada empresa é uma organização, com equipe, funil, agentes de IA e módulos próprios. Os módulos são ligados conforme a operação: uma imobiliária vê imóveis e propostas, e outra empresa não. Até o vocabulário muda. Quem recebe leads pode se chamar corretor em uma operação e analista em outra, e a interface inteira acompanha.

### Papéis e permissões

Os papéis separam administração da plataforma, gestão, cliente, time e corretor. A gestão tem níveis, e áreas como contratos e financeiro dependem deles. Sobre o papel, há ajustes por pessoa, por exemplo o acesso a dados financeiros.

### Menus por pessoa

A coordenação pode retirar áreas de um membro da equipe. O item some do menu, a tela não abre por endereço direto e o banco de dados aplica a mesma restrição. Ninguém altera os próprios menus.

### Visualizar como

Serve para conferir o que outra pessoa enxerga, útil em suporte e em mudança de permissão. O acesso é restrito, a sessão fica registrada e uma faixa permanece na tela durante o uso. A visualização é somente leitura, e essa garantia é dada pelo banco de dados, não apenas pela interface.

### Isolamento por organização

A separação entre empresas é feita com segurança em nível de linha no banco: cada consulta devolve apenas os registros que a pessoa pode ver. As funções de servidor conferem a identidade e a permissão antes de executar ações com privilégio maior.

O modelo segue camadas. A interface esconde o que não se aplica, as funções de servidor validam o pedido e o banco decide o que pode ser lido ou gravado.

### Credenciais e arquivos

Credenciais de integrações ficam em um cofre de segredos. Chaves de API emitidas pelo CRM são mostradas uma vez e guardadas de forma que não podem ser lidas depois. Arquivos sensíveis, como contratos e gravações, ficam em armazenamento privado, abertos por links temporários.

### Idioma

A interface segue a preferência da pessoa. Se ela não escolheu, vale o padrão da empresa. Um teste automatizado confere se português e inglês têm as mesmas chaves e se nenhum texto está vazio, e ele roda antes de cada publicação.

### Celular

O CRM pode ser instalado na tela inicial do aparelho. Na tela pequena há uma barra inferior com atalhos escolhidos entre os itens do menu da própria pessoa e um botão para o restante. Quadros, calendários e fichas têm disposição própria para esse tamanho.

### Notificações

O sino atualiza em tempo real. O aviso no aparelho é opcional e funciona com o CRM fechado, e o clique abre a tela correspondente. Cada aviso é enviado somente à pessoa a quem pertence, e aparelhos que deixaram de responder são removidos da lista.

### Senha

A recuperação de acesso é feita por link enviado ao e-mail. A nova senha é conferida contra regras mínimas, exibidas durante o preenchimento.

## Fluxo de utilização

```mermaid
flowchart TD
    A["Pessoa entra no CRM"] --> B["Identidade confirmada"]
    B --> C["Organização e papel"]
    C --> D["Menus e módulos da operação"]
    D --> E["Pedido de leitura ou gravação"]
    E --> F{"Exige função de servidor?"}
    F -->|Sim| G["Função confere identidade e permissão"]
    F -->|Não| H["Banco aplica a regra por linha"]
    G --> H
    H --> I["Somente dados permitidos"]
```

1. A administração cria a organização e liga os módulos.
2. As pessoas são cadastradas com papel e permissões.
3. A coordenação ajusta menus conforme a função de cada uma.
4. Em caso de dúvida, a visualização somente leitura confirma o resultado.

## Automações e integrações

* **Web Push**: padrão usado para os avisos no aparelho, sem aplicativo de loja.
* **Provedores de IA**: chaves e modelos administrados em uma área própria, com registro de custo.
* **Monitoramento de erros**: funções de servidor podem enviar falhas ao Sentry.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Ter um espaço próprio, com seus módulos e seu vocabulário |
| Gestores | Ajustar o acesso da equipe e conferir o resultado antes de comunicar |
| Corretores | Trabalhar pelo celular, com avisos e apenas o que faz parte da função |
| Clientes | Ter documentos e conversas acessíveis só a quem tem permissão |

[Voltar ao CRM](../README.md)
