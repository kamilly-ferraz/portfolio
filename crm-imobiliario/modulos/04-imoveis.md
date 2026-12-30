# Imóveis

O módulo guarda a carteira da imobiliária e serve de base para três consumidores: a equipe, a agente de IA e os portais. Um cadastro incompleto ou desatualizado afeta os três, por isso a tela combina cadastro com revisão, pendências e histórico.

![Carteira de imóveis com situação e canais de publicação](../../assets/telas/crm-imoveis.png)

*Carteira de imóveis com situação e canais de publicação. Dados fictícios.*

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
|---|---|---|
| Carteira | Lista os imóveis com busca, filtros, ordenação e cartões de resumo. | Responder rápido o que existe disponível |
| Busca por frase | Converte um texto comum em filtros de bairro, tipo, valor, quartos e metragem. | Pesquisar do jeito que o cliente fala |
| Cadastro | Reúne identificação, localização, condomínio, valores, características, mídia e portais. | Site, portais e IA dependem do mesmo cadastro |
| Fotos | Permite enviar, ordenar e definir a capa. | A capa e a ordem definem a primeira impressão do anúncio |
| Documentos | Guarda arquivos do imóvel em área privada. | Matrícula e contratos não podem ficar em pasta pública |
| Raio-x do imóvel | Consolida cadastro, leads, propostas, chaves e histórico. | Preparar uma conversa com o proprietário em uma única tela |
| Ficha para impressão | Gera uma apresentação sem endereço exato nem proprietário. | Enviar o imóvel sem expor endereço nem dono |
| Conferência | Registra o que o proprietário confirmou ou mudou. | Evitar oferecer imóvel já alugado ou com preço antigo |
| Quadro de chaves | Controla retirada, previsão e devolução. | Saber com quem está a chave antes da visita |
| Desempenho | Compara leads, visitas, propostas e fechamentos por imóvel. | Mostrar quais anúncios atraem e quais precisam de ajuste |
| Arredores | Calcula a distância até serviços e pontos próximos. | Responder sobre escola, praia ou comércio com distância calculada |
| Referência de preço | Usa dados públicos de ITBI do Rio de Janeiro por bairro e rua. | Conversar sobre preço com base em transações registradas |

## Como funciona

![Ficha do imóvel para envio ao cliente](../../assets/telas/crm-ficha-imovel.png)

*Ficha pronta para enviar, sem endereço exato nem proprietário. Dados fictícios.*

### Carteira e busca

A mesma busca vale para todas as abas. Ela aceita código, vários códigos colados de uma vez, endereço, condomínio, bairro e, para quem tem permissão, proprietário. Se algum código colado não existir, a tela informa quais. Frases como "apartamento em Ipanema até 2,5 milhões" são interpretadas por regras e viram filtros visíveis.

Os cartões de resumo funcionam como atalhos para situações que pedem ação: mídia incompleta, imóvel sem revisão há mais de 30 dias, rua ou condomínio fora do anúncio, unidade não informada e dados que os portais pedem. O resultado pode ser exportado em CSV.

### Cadastro

O formulário é dividido em seções e preenche o endereço a partir do CEP. O condomínio pode ser escolhido entre os já cadastrados. O sistema sugere o próximo código livre, recusa código repetido e permite duplicar um cadastro parecido.

O endereço completo é tratado como dado reservado. A busca usada pela agente de IA não devolve o endereço. Os portais recebem o endereço para validar o cadastro, com a instrução de exibir ao público somente a rua, sem número nem unidade. O texto do anúncio também pode citar a rua ou o condomínio: quando a equipe preenche esse dado e o texto ainda não o menciona, o sistema acrescenta a linha conforme a região. O nome de um prédio isolado fica reservado, e a rua é usada no lugar. O proprietário é um dado confidencial, visível somente para quem cadastra imóveis.

Tirar um imóvel da carteira exige motivo, por exemplo negócio fechado pela imobiliária, fechado por terceiros ou desistência do proprietário. O motivo fica no histórico. O formulário só fecha por ação explícita, o que evita perder dados por um clique fora da janela.

### Fotos e documentos

As fotos podem ser enviadas por arquivo ou por link e reordenadas por arraste. A primeira é a capa. O sistema considera a mídia incompleta quando há menos de 10 fotos ou nenhum vídeo, e sinaliza à parte os anúncios com menos de 20 fotos, quantidade de referência para os portais. Documentos do imóvel ficam separados das fotos, em armazenamento privado.

### Raio-x, histórico e desempenho

O raio-x mostra os leads ligados ao imóvel e como cada um chegou até ele: anúncio de origem, apresentação pela agente, visita ao site ou portal. Também reúne propostas, chaves e alterações, com autor, campo, valor anterior e valor novo.

A aba de desempenho compara os imóveis em um período. Um imóvel com muitos leads e nenhuma visita, por exemplo, pode indicar problema de preço ou de anúncio.

### Conferência com o proprietário

A conferência registra o contato periódico com o dono. "Tudo certo" renova a data de revisão. "Houve mudança" pede o tipo, como novo preço, saída da carteira ou troca de informação, e gera um alerta para a equipe no [painel inicial](01-painel-inicial.md).

### Quadro de chaves

Cada chave tem uma posição e uma situação: disponível, emprestada, atrasada ou vaga. A retirada é associada a um lead e tem previsão de devolução. A operação também pode ser feita pela ficha do lead, no momento de preparar a visita.

### Arredores

Uma rotina calcula escolas, parques, praia, mercados, saúde, shoppings, academias e farmácias próximos, com distância em linha reta e estimativa a pé. Quando a localização do imóvel só tem precisão de bairro, o sistema não informa distância em metros. As respostas não revelam o endereço.

## Fluxo de utilização

```mermaid
flowchart LR
    A["Cadastro do imóvel"] --> B["Fotos, valores e características"]
    B --> C{"Há pendências?"}
    C -->|"Sim"| D["Cartões de resumo e alertas"]
    D --> B
    C -->|"Não"| E["Imóvel ativo na carteira"]
    E --> F["Equipe"]
    E --> G["Agente de IA"]
    E --> H["Site e portais"]
    E --> I["Conferência com o proprietário"]
    I -->|"Tudo certo"| E
    I -->|"Houve mudança"| J["Alerta para a equipe"]
    J --> B
```

1. A equipe cadastra o imóvel e completa a mídia.
2. O sistema aponta o que falta para o anúncio.
3. O imóvel ativo passa a ser consultado pela equipe, pela agente e pelos canais de divulgação.
4. A conferência periódica mantém preço e disponibilidade atualizados.

## Automações e integrações

- Sincronização de hora em hora com a Arbo, da Superlógica, enquanto essa integração estiver ligada na operação. Detalhes em [Portais e site](08-portais-e-site.md).
- Preenchimento de endereço por CEP.
- Dados de localização do OpenStreetMap para os arredores.
- Atualização mensal da referência de preço com dados públicos da Prefeitura do Rio de Janeiro.

## Inteligência artificial

A agente Fernanda consulta a carteira para sugerir imóveis compatíveis e responder sobre a região. Ela recebe apenas os dados liberados para divulgação. A busca por frase, por sua vez, não usa modelo de linguagem: é uma interpretação por regras.

## Benefícios

| Público | O que o módulo permite |
|---|---|
| Imobiliária | Manter uma base única para equipe, agente e anúncios. |
| Gestores | Localizar cadastros vencidos e comparar o desempenho dos imóveis. |
| Corretores | Encontrar opções por frase e controlar chaves sem planilha. |
| Clientes | Receber informações de imóveis e da região a partir da mesma base. |

[Voltar ao CRM](../README.md)
