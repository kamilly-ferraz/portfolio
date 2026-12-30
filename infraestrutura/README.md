<img src="../assets/telas/noc-rede.png" alt="Painel do Grafana com switches, pontos de acesso e um equipamento fora do ar em vermelho">

*Tela real de janeiro de 2026. Os nomes dos equipamentos e setores foram trocados por nomes genéricos.*

# NOC e SOC criados do zero

Planejei, criei e implementei o centro de operações de rede (NOC) e o de segurança (SOC) de um ambiente corporativo, com Zabbix, Grafana e Wazuh.

**Para que serve:** saber que um equipamento caiu, que um site parou de responder ou que há um evento de segurança sem depender de alguém reclamar.

| Cargo | Período | Atuação |
|---|---|---|
| Administrador de infraestrutura | fev. de 2025 a mar. de 2026 | Criação do NOC e do SOC, métricas, painéis, alertas, análise de logs e resposta a incidentes |
| Analista de infraestrutura | fev. de 2025 a set. de 2025 | Redes, servidores e sistemas corporativos, diagnóstico de incidentes, configuração de equipamentos e suporte a usuários |

## O que era acompanhado

| Área | O que o painel mostra |
|---|---|
| Rede | Disponibilidade e tempo de resposta de switches, pontos de acesso e roteador |
| Servidores | Memória, processador, disco e tráfego de rede |
| Sites | Código de resposta, falha por etapa e tempo de resposta |
| Controle de acesso | Disponibilidade e tempo de resposta dos equipamentos da Control iD |
| Armazenamento | Disponibilidade e latência do servidor de arquivos |

## As telas

### Rede

Cada bloco é um equipamento. O vermelho na imagem do topo é um ponto de acesso fora do ar naquele momento.

### Servidor

<img src="../assets/telas/noc-servidor.png" alt="Painel do Grafana com memória, processador, rede e disco de um servidor">

### Controle de acesso

Cada bloco é um equipamento da Control iD.

<img src="../assets/telas/noc-acesso.png" alt="Painel do Grafana com disponibilidade e tempo de resposta de cinco equipamentos de controle de acesso">

## Como as partes se dividem

```mermaid
flowchart LR
    A["Rede, servidores e sites"] --> Z["Zabbix"]
    Z --> G["Painéis no Grafana"]
    L["Logs e eventos de segurança"] --> W["Wazuh"]
    Z --> E["Alertas"]
    W --> E
    E --> R["Diagnóstico e resposta"]
```

| Ferramenta | Função |
|---|---|
| Zabbix | Coleta de métricas e verificação de disponibilidade |
| Grafana | Painéis para acompanhamento contínuo |
| Wazuh | Análise de logs e eventos de segurança |
| Docker | Contêineres em que rodavam o Zabbix e o Grafana |

## Chamados, telefonia e controle de acesso

| Ferramenta | O que eu fazia |
|---|---|
| Jira | Atendimento de chamados, organização das tarefas da equipe e configuração do sistema |
| TW VoIP | Instalação de ramais, configuração da central e suporte |
| Control iD | Instalação dos equipamentos, cadastro de pessoas e integração com outro sistema |

Os equipamentos da Control iD também entraram no monitoramento, no painel de [controle de acesso](#controle-de-acesso).

## O que levei para os agentes de IA

As automações deste portfólio seguem a mesma ideia: há fluxos que [conferem se os outros estão funcionando](../agentes-ia/confiabilidade.md) e avisam a equipe quando algo falha.

As telas publicadas são do monitoramento no Grafana. O Wazuh e o Docker não aparecem nelas.

[Voltar ao início](../README.md)
