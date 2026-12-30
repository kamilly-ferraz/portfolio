<img src="../assets/vitrines/sorria.png" alt="SorrIA: agenda da clínica e odontograma">

*Imagem com dados fictícios.*

# SorrIA: gestão para clínicas odontológicas

O SorrIA reúne agenda, pacientes, prontuário, odontograma e relatórios de clínicas odontológicas. O mesmo sistema pode atender várias clínicas, com os dados de cada uma separados. O projeto inclui também um atendimento por WhatsApp com IA.

**Desenvolvimento do sistema:** Kamilly Ferraz

<table>
<tr>
<td width="50%" valign="top"><img src="../assets/telas/sorria-agenda.png" alt="Agenda semanal com consultas por situação"><br><b>Agenda</b><br>Dia, semana e mês, com oito situações de consulta.<br><br><b>Por quê:</b> saber quem confirmou, quem chegou e quem está em atendimento.</td>
<td width="50%" valign="top"><img src="../assets/telas/sorria-odontograma.png" alt="Odontograma com numeração FDI"><br><b>Odontograma</b><br>32 dentes na numeração FDI, com sete diagnósticos.<br><br><b>Por quê:</b> enxergar a boca inteira sem ler o prontuário todo.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="../assets/telas/sorria-prontuario.png" alt="Prontuário com registros clínicos fictícios"><br><b>Prontuário</b><br>Queixa, histórico, diagnóstico e conduta em cada registro.<br><br><b>Por quê:</b> manter a sequência do tratamento, mesmo com mudança de dentista.</td>
<td width="50%" valign="top"><img src="../assets/telas/sorria-painel.png" alt="Painel da clínica com indicadores"><br><b>Painel</b><br>Consultas do dia, faltas, tempo médio e procedimentos.<br><br><b>Por quê:</b> perceber cedo o que saiu do normal.</td>
</tr>
</table>

*Telas com dados fictícios.*

| Item | Descrição |
|---|---|
| Desenvolvimento do sistema | Kamilly Ferraz |
| Público | Administração da clínica, dentistas e administração da plataforma |
| Interface | React 18, TypeScript, Tailwind CSS e shadcn/ui |
| Servidor | Supabase, com PostgreSQL, autenticação, arquivos e quatro funções |
| Integrações | Google Calendar e n8n |
| Testes | Vitest e Playwright |

## Um dia na clínica com o SorrIA

*Exemplo de uso com uma clínica fictícia.*

| Momento | O que acontece no sistema |
|---|---|
| **Abertura** | A administração vê no painel as consultas do dia e quem já confirmou |
| **Paciente novo** | O cadastro registra o consentimento e define o dentista responsável |
| **Chegada** | A consulta passa para check-in e depois para a espera |
| **Atendimento** | O dentista abre o prontuário, consulta o histórico e marca o diagnóstico no odontograma |
| **Exame** | O arquivo entra na ficha do paciente e abre por link temporário |
| **Encaixe** | A agenda mostra os horários do consultório e avisa se houver conflito |
| **Fechamento** | Os relatórios mostram consultas concluídas, faltas e procedimentos |

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Agenda por consultório | Impede data passada e avisa sobre conflito de horário | Não marcar dois pacientes no mesmo lugar |
| Situação da consulta | Vai de agendado a concluído, com chegada, espera, falta e cancelamento | Acompanhar o dia sem perguntar à recepção |
| Google Calendar | Conecta a agenda da clínica | O dentista vê o compromisso onde já olha |
| Cadastro com consentimento | Exige a autorização de uso dos dados | Atender à LGPD desde o primeiro contato |
| Ficha do paciente | Reúne dados, agenda, prontuário, odontograma, anexos e histórico | Encontrar tudo em um lugar |
| Anexos | Guarda PDF e imagens, abertos por link temporário | Exames protegidos, sem endereço público |
| Procedimentos | Define duração, preço e cor | A agenda reserva o tempo certo |
| Relatórios | Consultas por situação, procedimento, dia e profissional, com exportação | Conhecer faltas e procura por serviço |
| Auditoria | Registra quem fez o quê e quando | Rastrear o acesso a dados de saúde |
| Equipe e solicitações | Cadastra dentistas e aprova pedidos de acesso | Controlar quem entra |
| Várias clínicas | Cria, ativa e desativa clínicas | Uma instalação atende todas |

## Telas

<table>
<tr>
<td width="50%" valign="top"><img src="../assets/telas/sorria-dente.png" alt="Registro do diagnóstico de um dente"><br><b>Registro por dente</b><br>Diagnóstico e observação clínica.</td>
<td width="50%" valign="top"><img src="../assets/telas/sorria-novo-paciente.png" alt="Cadastro de paciente com termo LGPD"><br><b>Novo paciente</b><br>Termo de consentimento no próprio cadastro.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="../assets/telas/sorria-paciente.png" alt="Resumo do paciente"><br><b>Resumo do paciente</b><br>Consultas e procedimentos no período.</td>
<td width="50%" valign="top"><img src="../assets/telas/sorria-mes.png" alt="Agenda mensal"><br><b>Agenda do mês</b><br>Volume de cada dia em uma visão.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="../assets/telas/sorria-relatorios.png" alt="Relatórios da clínica"><br><b>Relatórios</b><br>Indicadores e exportação.</td>
<td width="50%" valign="top"><img src="../assets/telas/sorria-auditoria.png" alt="Registro de auditoria"><br><b>Auditoria</b><br>Filtros por ação e tipo de registro.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="../assets/telas/sorria-dentista.png" alt="Painel do dentista"><br><b>Visão do dentista</b><br>Menu e indicadores próprios.</td>
<td width="50%" valign="top"><img src="../assets/telas/sorria-clinicas.png" alt="Administração de clínicas"><br><b>Administração da plataforma</b><br>Clínicas, administradores e dentistas.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="../assets/telas/sorria-pacientes.png" alt="Lista de pacientes fictícios"><br><b>Pacientes</b><br>Busca por nome ou telefone.</td>
<td width="50%" valign="top"><img src="../assets/telas/sorria-equipe.png" alt="Equipe de dentistas"><br><b>Equipe</b><br>Dentistas, usuários e solicitações.</td>
</tr>
</table>

*Telas com dados fictícios.*

## Perfis de acesso

| Perfil | O que acessa |
|---|---|
| Dentista | Próprio painel, agenda, pacientes e procedimentos |
| Administração da clínica | Toda a clínica, com consultórios, relatórios, auditoria e configurações |
| Administração da plataforma | Clínicas, administradores e dentistas |

## Privacidade

- O prontuário avisa que contém dados sensíveis e registra o acesso.
- O cadastro do paciente só é salvo com o consentimento marcado.
- As regras de acesso ficam também no banco de dados, linha a linha.
- O link de um anexo expira em cinco minutos.
- A chave usada pelo WhatsApp é guardada apenas em formato irreversível.

## Bia, a recepcionista virtual

<img src="../assets/vitrines/agente-bia.png" alt="Bia em uma conversa fictícia de agendamento">

*Ilustração com dados fictícios.*

**Para que serve:** marcar, remarcar e cancelar consultas pelo WhatsApp, com os horários reais da clínica.

| O que pode fazer | Como funciona |
|---|---|
| Reconhecer o paciente | Procura pelo telefone antes de pedir dados |
| Pedir consentimento | Só cadastra depois do aceite do termo de privacidade |
| Agendar | Consulta horários livres e oferece duas ou três opções |
| Remarcar, cancelar e listar | Trabalha com as consultas do próprio paciente |
| Tirar dúvidas | Usa as informações da clínica e não inventa valores |
| Tratar urgência | Reconhece o caso e segue por um caminho próprio |
| Chamar uma pessoa | Transfere quando o paciente pede |

**Diferenciais:** a intenção é classificada antes da resposta, e cada assunto segue para o agente certo. A conversa fica gravada no sistema, e o dentista vê somente a dos próprios pacientes.

```mermaid
flowchart TD
    A["Mensagem no WhatsApp"] --> B{"Paciente conhecido?"}
    B -->|"Não"| C["Termo de privacidade e cadastro"]
    B -->|"Sim"| D["Classifica a intenção"]
    C --> D
    D --> E["Agente de atendimento"]
    D --> F["Agente de agendamento"]
    D --> G["Urgência"]
    D --> H["Atendimento humano"]
    F <--> I["API do SorrIA"]
    E <--> I
    I --> J["Agenda e auditoria"]
```

## Arquitetura

```mermaid
flowchart LR
    A["Telas em React"] --> B["Controladores e serviços"]
    B --> C["Regras de domínio"]
    B --> D["Repositórios"]
    D --> E["Supabase"]
    F["Fluxo no n8n"] --> G["API com chave por clínica"]
    G --> E
    A --> H["Google Calendar"]
```

A separação em camadas deixa as regras da clínica, como transições de situação, fora das telas.

## Testes

O projeto tem testes unitários das regras, dos serviços e dos controladores, e testes de ponta a ponta que percorrem as telas no navegador.

## Limites conhecidos

- O sistema não emite cobrança nem nota fiscal.

[Voltar ao início](../README.md)
