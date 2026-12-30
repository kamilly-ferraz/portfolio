<img src="assets/vitrines/abertura.png" alt="Kamilly Ferraz: sistemas, sites e agentes de IA em uso no dia a dia de empresas">

Aqui estão os sistemas que desenvolvi: um CRM com IA usado por uma imobiliária e pela própria agência, uma plataforma de cursos, um sistema para clínicas odontológicas, sites e agentes que atendem por WhatsApp e por voz. Clique em um projeto para ver o que cada funcionalidade faz e por que existe.

**[CRM](crm-imobiliario/README.md)** · **[Operação da agência](operacao-da-agencia/README.md)** · **[Economia do Dia](economia-do-dia/README.md)** · **[SorrIA](sorria/README.md)** · **[Sites](sites/README.md)** · **[Agentes de IA](agentes-ia/README.md)** · **[Automações](agentes-ia/automacoes.md)** · **[Experiência](experiencia.md)** · **[Minha participação](participacao.md)**

## Impacto real

<picture>
<source media="(max-width: 600px)" srcset="assets/diagramas/impacto-celular.svg">
<img src="assets/diagramas/impacto.svg" width="100%" alt="R$ 20 mil por ano é o que custaria pagar uma pessoa só para digitar o que a IA escreve. Em 52 dias foram 131 horas, ou 16 dias de trabalho, ou R$ 2.895 em salário. Estimativa pelo salário médio de pré-vendas; o uso da IA é pago à parte. A IA responde em 35 segundos, na mediana. 8.158 mensagens escritas pela IA. 35% das mensagens chegaram fora do horário comercial. 308 de 782 contatos voltaram a escrever após um follow-up.">
</picture>

**Como cheguei a R$ 20 mil por ano**

| Passo | Valor | De onde vem |
|---|---|---|
| Texto escrito pela IA | 2.049.282 caracteres | CRM, contando cada texto repetido uma vez só |
| Tempo para digitar | 131 horas | [52 palavras por minuto](https://www.cam.ac.uk/research/news/what-makes-a-faster-typist), média de um estudo com 168 mil pessoas, com 5 caracteres por palavra |
| Em dias de trabalho | 16 dias | 131 horas divididas por 8 horas por dia |
| Salário por hora | R$ 22,04 | [Salário médio de pré-vendas](https://www.salario.com.br/profissao/sdr-cbo-354135/), de R$ 4.738,85 por 43 horas semanais, sem encargos |
| Salário em 52 dias | R$ 2.895 | 131 horas vezes R$ 22,04 |
| No ritmo de um ano | R$ 20 mil | Projeção do período medido |

*O valor é o salário que se pagaria a uma pessoa para digitar os mesmos textos. É uma estimativa, e não um número da contabilidade. O uso da IA é pago à parte e não foi descontado. Também não soma o tempo de ler a conversa, procurar informação e consultar a agenda.*

**O que foi medido no CRM**

| Medida | Resultado | Como foi medida |
|---|---|---|
| Tempo de resposta | 35 segundos | Mediana entre a mensagem do cliente e a resposta da IA, em 2.584 respostas dadas em até um dia |
| Respostas em até 1 minuto | 94% | 2.438 das 2.584 respostas |
| Mensagens escritas pela IA | 8.158 | Enviadas em 1.831 conversas, com os follow-ups incluídos |
| Fora do horário comercial | 35% | 1.292 das 3.725 mensagens recebidas, antes das 9h, depois das 18h ou no fim de semana |
| Retorno após follow-up | 308 de 782 contatos | Contatos que escreveram até 3 dias depois de um follow-up |

*Dados do CRM, de 9 de novembro a 30 de dezembro de 2026, somando os agentes de WhatsApp de duas empresas. Os contatos marcados como teste ficaram de fora. O retorno após o follow-up mostra o que aconteceu em seguida, sem comparação com um grupo que não recebeu a mensagem.*

<br>

<a href="crm-imobiliario/README.md"><img src="assets/vitrines/crm.png" alt="CRM Inteligente: do primeiro contato ao contrato, com telas do funil e das conversas"></a>

### Uma imobiliária inteira no mesmo sistema

Em uso pela Patrimóvel. O lead chega pelo site, por portal ou por anúncio, conversa com uma agente de IA e segue até a visita, a proposta e o contrato sem sair do CRM.

<table>
<tr>
<td width="50%" valign="top"><a href="crm-imobiliario/modulos/01-painel-inicial.md"><img src="assets/telas/crm-alertas.png" alt="Alertas por urgência"></a><br><b><a href="crm-imobiliario/modulos/01-painel-inicial.md">Alertas por urgência</a></b><br>Pendências de leads, visitas e imóveis.<br><br><b>Por quê:</b> uma pendência esquecida custa o negócio.</td>
<td width="50%" valign="top"><a href="crm-imobiliario/modulos/03-atendimento.md"><img src="assets/telas/crm-conversas.png" alt="IA e equipe na mesma conversa"></a><br><b><a href="crm-imobiliario/modulos/03-atendimento.md">IA e equipe na mesma conversa</a></b><br>A pessoa pausa a agente e assume.<br><br><b>Por quê:</b> responder a qualquer hora sem prender o cliente em um robô.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="crm-imobiliario/modulos/05-proprietarios-e-captacao.md"><img src="assets/telas/crm-captacao.png" alt="Funil de Captação"></a><br><b><a href="crm-imobiliario/modulos/05-proprietarios-e-captacao.md">Funil de Captação</a></b><br>Bairros com procura e sem oferta.<br><br><b>Por quê:</b> captar o que já tem interessado.</td>
<td width="50%" valign="top"><a href="crm-imobiliario/modulos/09-telefonia.md"><img src="assets/telas/crm-ligacoes.png" alt="Telefone no navegador"></a><br><b><a href="crm-imobiliario/modulos/09-telefonia.md">Telefone no navegador</a></b><br>Gravação, transcrição e resumo na ficha.<br><br><b>Por quê:</b> a ligação também vira histórico.</td>
</tr>
</table>

| 15 | 79 | 407 | 118 |
|:---:|:---:|:---:|:---:|
| módulos documentados | funções de servidor | migrações de banco | arquivos de teste |

`React` `TypeScript` `Tailwind CSS` `PostgreSQL` `Supabase` `n8n`

**[Explorar os módulos](crm-imobiliario/README.md)** · [Ver a arquitetura](crm-imobiliario/arquitetura.md)

<br>

<a href="operacao-da-agencia/README.md"><img src="assets/vitrines/operacao.png" alt="Do Notion para o CRM: tarefas e central de conhecimento da agência"></a>

### A agência trocou o Notion pelo próprio CRM

A operação interna da Funil Faixa Preta, uma empresa de marketing, passou para o CRM em dezembro de 2026. A troca levou junto o histórico de tarefas, páginas, comentários e arquivos.

<table>
<tr>
<td width="50%" valign="top"><a href="operacao-da-agencia/README.md"><img src="assets/telas/ag-tarefa-aberta.png" alt="Tarefas"></a><br><b><a href="operacao-da-agencia/README.md">Tarefas</a></b><br>Quadro, calendário, recorrentes, checklist e comentários.<br><br><b>Por quê:</b> a tarefa fica ligada ao cliente a que se refere.</td>
<td width="50%" valign="top"><a href="operacao-da-agencia/README.md"><img src="assets/telas/ag-cliente.png" alt="Gestão de Clientes"></a><br><b><a href="operacao-da-agencia/README.md">Gestão de Clientes</a></b><br>Serviço contratado, observações e páginas de cada cliente.<br><br><b>Por quê:</b> consultar o combinado antes de executar.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="operacao-da-agencia/README.md"><img src="assets/telas/ag-trafego.png" alt="Tráfego e ROI"></a><br><b><a href="operacao-da-agencia/README.md">Tráfego e ROI</a></b><br>Investimento, reuniões, clientes e receita.<br><br><b>Por quê:</b> avaliar a campanha pela venda.</td>
<td width="50%" valign="top"><a href="operacao-da-agencia/README.md"><img src="assets/telas/ag-automacoes.png" alt="Automações internas"></a><br><b><a href="operacao-da-agencia/README.md">Automações internas</a></b><br>Situação de cada automação e avisos enviados.<br><br><b>Por quê:</b> descobrir uma parada antes do cliente.</td>
</tr>
</table>

**[Ver a operação completa](operacao-da-agencia/README.md)**

<br>

<a href="economia-do-dia/README.md"><img src="assets/vitrines/ed.png" alt="Economia do Dia: plataforma de estudo, com telas do início e da programação"></a>

### O aluno informa a data da prova e recebe o plano

Plataforma de cursos e simulados para certificações do mercado financeiro, com área do aluno, checkout e painel administrativo.

- **O cronograma se refaz.** Aulas e simulados que faltam são distribuídos até a prova, conforme o tempo disponível.
- **O erro vira revisão.** A questão errada entra no caderno e sai quando o aluno acerta.
- **O gabarito só chega depois da entrega.** Sorteio e correção acontecem no servidor.

`JavaScript` `PostgreSQL` `Supabase` `OpenAI` `Vercel`

**[Conhecer a plataforma](economia-do-dia/README.md)** · [Ver a arquitetura](economia-do-dia/arquitetura.md)

<br>

<a href="sorria/README.md"><img src="assets/vitrines/sorria.png" alt="SorrIA: agenda da clínica e odontograma"></a>

### Uma clínica odontológica do agendamento ao prontuário

Sistema com agenda, pacientes, odontograma, relatórios e auditoria. A Bia, recepcionista virtual, marca consultas nos horários livres da clínica.

- **O dente tem histórico.** O odontograma usa a numeração FDI e guarda diagnóstico e observação.
- **A privacidade está no fluxo.** O cadastro exige consentimento, e cada acesso ao prontuário é registrado.
- **Cada clínica vê só o que é dela.** A separação vale também no banco de dados.

`React` `TypeScript` `Supabase` `Vitest` `Playwright` `n8n`

**[Conhecer o SorrIA](sorria/README.md)**

<br>

<a href="sites/README.md"><img src="assets/vitrines/sites.png" alt="Sites na web: página inicial, busca e ficha de imóvel da Patrimóvel"></a>

### Sites que conversam com a operação

- **[Patrimóvel](sites/patrimovel.md):** a vitrine vem do CRM, e o proprietário anuncia o próprio imóvel em oito etapas.
- **[Funil Faixa Preta](sites/funil-faixa-preta.md):** site em português e inglês, com formulários que chegam ao CRM.
- **[Economia do Dia](sites/economia-do-dia.md):** cursos, artigos e checkout com Pix, boleto e cartão.

`React` `TanStack Start` `Tailwind CSS` `Vercel` `Cloudflare`

**[Ver os sites](sites/README.md)** · [Projetos com código aberto](sites/projetos-publicos.md)

<br>

<a href="agentes-ia/README.md"><img src="assets/vitrines/agentes.png" alt="Agentes de IA: exemplo de conversa que termina em uma visita pré-agendada"></a>

### 21 agentes para vender, atender, estudar e operar

Alguns conversam com clientes. Outros trabalham com a equipe, nas reuniões, nos grupos e dentro do CRM. São 21 ao todo.

<table>
<tr>
<td width="50%" valign="top"><a href="agentes-ia/ia-copiloto.md"><img src="assets/vitrines/agente-copiloto.png" alt="IA Copiloto"></a><br><b><a href="agentes-ia/ia-copiloto.md">IA Copiloto</a></b> · Patrimóvel e Funil Faixa Preta<br>Responde e executa ações no CRM, com aprovação.<br><br><b>Para quê:</b> pedir em uma frase o que exigiria várias telas.</td>
<td width="50%" valign="top"><a href="agentes-ia/agente-de-voz.md"><img src="assets/vitrines/agente-flavia-voz.png" alt="Flávia por voz"></a><br><b><a href="agentes-ia/agente-de-voz.md">Flávia por voz</a></b> · Funil Faixa Preta<br>Atende e faz ligações, em português ou inglês.<br><br><b>Para quê:</b> quem prefere falar sai da ligação com a reunião marcada.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="agentes-ia/fernanda-imobiliaria.md"><img src="assets/vitrines/agente-fernanda.png" alt="Fernanda"></a><br><b><a href="agentes-ia/fernanda-imobiliaria.md">Fernanda</a></b> · Patrimóvel<br>Procura imóveis na carteira e pré-agenda visitas.<br><br><b>Para quê:</b> o cliente recebe opções a qualquer hora, e a equipe cuida da visita.</td>
<td width="50%" valign="top"><a href="agentes-ia/flavia-sdr.md"><img src="assets/vitrines/agente-flavia-sdr.png" alt="Flávia SDR"></a><br><b><a href="agentes-ia/flavia-sdr.md">Flávia SDR</a></b> · Funil Faixa Preta<br>Qualifica leads, agenda e atende pedidos da equipe.<br><br><b>Para quê:</b> nenhum lead espera, e a equipe usa o CRM por mensagem.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="agentes-ia/consultora-de-expansao.md"><img src="assets/vitrines/agente-lara.png" alt="Lara"></a><br><b><a href="agentes-ia/consultora-de-expansao.md">Lara</a></b> · APTK Spirits<br>Qualifica candidatos a franqueado e marca reunião.<br><br><b>Para quê:</b> a diretoria conversa com quem já tem perfil e contexto.</td>
<td width="50%" valign="top"><a href="agentes-ia/estagiario-senior.md"><img src="assets/vitrines/agente-estagiario.png" alt="Estagiário Sr."></a><br><b><a href="agentes-ia/estagiario-senior.md">Estagiário Sr.</a></b> · Economia do Dia<br>Explica conteúdo e resolve questões por texto, áudio ou foto.<br><br><b>Para quê:</b> a dúvida é resolvida durante o estudo.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="agentes-ia/assistente-ed.md"><img src="assets/vitrines/agente-ed.png" alt="Assistente ED"></a><br><b><a href="agentes-ia/assistente-ed.md">Assistente ED</a></b> · Economia do Dia<br>Responde a partir da tela aberta e do desempenho do aluno.<br><br><b>Para quê:</b> ninguém interrompe o estudo para explicar onde está.</td>
<td width="50%" valign="top"><a href="agentes-ia/assistente-dos-grupos.md"><img src="assets/vitrines/agente-grupos.png" alt="Assistente dos grupos"></a><br><b><a href="agentes-ia/assistente-dos-grupos.md">Assistente dos grupos</a></b> · Funil Faixa Preta<br>Acompanha pedidos e prazos nos grupos de clientes.<br><br><b>Para quê:</b> nenhum pedido se perde entre as mensagens.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="agentes-ia/helena-kempinski.md"><img src="assets/vitrines/agente-helena.png" alt="Helena"></a><br><b><a href="agentes-ia/helena-kempinski.md">Helena</a></b> · Kempinski Laje de Pedra<br>Apresenta as residências e encaminha interessados.<br><br><b>Para quê:</b> o corretor recebe interesse real, com resumo da conversa.</td>
<td width="50%" valign="top"><a href="agentes-ia/agente-de-social-media.md"><img src="assets/vitrines/agente-social-media.png" alt="Social Media Estratégico"></a><br><b><a href="agentes-ia/agente-de-social-media.md">Social Media Estratégico</a></b> · Funil Faixa Preta<br>Planeja 30 itens por mês e escreve cada um.<br><br><b>Para quê:</b> a equipe revisa em vez de começar do zero.</td>
</tr>
</table>

Também na documentação: [agentes de reunião](agentes-ia/agentes-de-reuniao.md), [redator de atualizações](agentes-ia/redator-de-atualizacoes.md), [manual que responde](agentes-ia/manual-que-responde.md), [atendente de refeições](agentes-ia/atendente-de-refeicoes.md), [Bia, do SorrIA](sorria/README.md#bia-a-recepcionista-virtual) e [agentes em outros setores](agentes-ia/outros-setores.md).

`n8n` `OpenAI` `ElevenLabs` `WhatsApp Cloud API` `Redis`

**[Conhecer todos os agentes](agentes-ia/README.md)**

<br>

<a href="agentes-ia/automacoes.md"><img src="assets/vitrines/automacoes.png" alt="Automações: origens, conferência e destinos"></a>

### 79 automações que trabalham em silêncio

<table>
<tr>
<td width="50%" valign="top"><a href="agentes-ia/automacoes.md#leads"><img src="assets/vitrines/auto-leads.png" alt="Automações de leads"></a><br><b>Leads</b><br>Do anúncio ao CRM do cliente, no Brasil, nos EUA e na Austrália.</td>
<td width="50%" valign="top"><a href="agentes-ia/automacoes.md#conversas"><img src="assets/vitrines/auto-conversas.png" alt="Automações de conversas"></a><br><b>Conversas</b><br>Retomadas, retornos combinados e imóveis que combinam.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="agentes-ia/automacoes.md#agenda-e-reuniões"><img src="assets/vitrines/auto-agenda.png" alt="Automações de agenda"></a><br><b>Agenda e reuniões</b><br>Sincronização, lembretes, ata e tarefas.</td>
<td width="50%" valign="top"><a href="agentes-ia/automacoes.md#vigilância"><img src="assets/vitrines/auto-vigilancia.png" alt="Automações de vigilância"></a><br><b>Vigilância</b><br>Fluxos que conferem se os outros estão funcionando.</td>
</tr>
</table>

**[Ver todas as automações](agentes-ia/automacoes.md)** · [Como lidam com falhas](agentes-ia/confiabilidade.md)

<br>

<a href="infraestrutura/README.md"><img src="assets/telas/noc-rede.png" alt="Painel de monitoramento de rede no Grafana"></a>

### NOC e SOC criados do zero

Estruturei monitoramento, painéis, alertas e análise de logs em um ambiente corporativo.

`Zabbix` `Grafana` `Wazuh` `Docker`

**[Ver as telas e a experiência](infraestrutura/README.md)**

<br>

## Tudo se conecta

```mermaid
flowchart LR
    S["Site da Patrimóvel"] <-->|"Imóveis e leads"| C["CRM"]
    W["WhatsApp e ligações"] <--> N["Agentes de IA"]
    N <-->|"Leads e agenda"| C
    N <-->|"Alunos e conteúdo"| P["Economia do Dia"]
    R["Reuniões, anúncios e portais"] --> C
    C <-->|"Tarefas, clientes e campanhas"| E["Operação da agência"]
```

---

As telas e conversas usam dados fictícios. O código dos sistemas é proprietário e fica em repositórios privados. O que fiz em cada projeto está em [Participação](participacao.md).
