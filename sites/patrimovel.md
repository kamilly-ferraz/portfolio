# Patrimóvel: site imobiliário

![Página inicial do site da Patrimóvel](../assets/telas/site-inicio.jpg)

*Página inicial do site da Patrimóvel. Dados fictícios.*

## Objetivo

Site da administradora de imóveis Patrimóvel, disponível em [patrimoveladm.com.br](https://patrimoveladm.com.br). Permite buscar imóveis para alugar ou comprar, solicitar visitas, conhecer os serviços e anunciar um imóvel. A vitrine e os contatos são integrados ao CRM.

## Estrutura e páginas

| Área | Páginas |
| --- | --- |
| Imóveis | Início, aluguel, compra, busca por bairro, ficha do imóvel e favoritos |
| Regiões | Lista de bairros e página de cada bairro |
| Serviços | Administração, venda, área do cliente e contato |
| Lançamentos | Lista e páginas de empreendimentos |
| Conteúdo | Blog, categorias, artigos e página institucional |
| Conta do anunciante | Entrada, perfil, imóveis anunciados, termos e formulário de anúncio |
| Apoio | Privacidade, termos de uso e página não encontrada |

## Funcionalidades

![Busca de imóveis com filtros](../assets/telas/site-busca.png)

*Busca de imóveis com filtros. Dados fictícios.*

### Busca

Os filtros incluem texto ou código, bairro, tipo, uso, preço, quartos, vagas e área. Eles ficam no endereço da página, o que permite compartilhar ou recarregar a mesma busca. A ordenação considera data, preço, área e, no aluguel, a soma mensal de aluguel, condomínio e IPTU.

![Ficha do imóvel](../assets/telas/site-imovel.png)

*Ficha do imóvel. Dados fictícios.*

### Ficha do imóvel

Reúne galeria, vídeo, tour, ficha técnica, características e imóveis parecidos. O visitante pode pedir uma visita, enviar uma dúvida ou abrir o WhatsApp com o código do imóvel na mensagem. O endereço amigável não informa rua nem condomínio.

### Conta do anunciante

O proprietário cria uma conta com confirmação de e-mail e cadastra o imóvel em um formulário de oito etapas. O processo inclui busca de endereço por CEP, posição no mapa, fotos com ordenação e escolha da capa, além do termo de autorização com validade e renovação.

O anúncio entra no CRM para aprovação da equipe. A situação volta ao site, e anúncios com termo vencido são retirados por rotina automática.

### Contatos e interesse

Os formulários criam ou atualizam o contato no CRM. Quem já existe não perde a etapa atual. Com o aceite do visitante, os imóveis vistos e favoritados também podem ser associados ao contato que ele enviar.

## Fluxo de integração

```mermaid
flowchart TD
    A["CRM"] -->|"Imóveis disponíveis"| B["Vitrine do site"]
    B --> C["Busca e ficha"]
    C -->|"Visita ou dúvida"| D["Formulário"]
    D --> A
    E["Conta do proprietário"] --> F["Anúncio em oito etapas"]
    F -->|"Em aprovação"| A
    A -->|"Situação do anúncio"| E
    A --> G["Feed para portal imobiliário"]
```

## Tecnologias

| Tecnologia | Versão | Uso |
| --- | --- | --- |
| React | 18.3.1 | Interface |
| React Router | 6.28.0 | Rotas |
| TypeScript | 5.6.3 | Tipagem |
| Vite | 5.4.11 | Desenvolvimento e build |
| Tailwind CSS | 3.4.17 | Estilos |
| Supabase JS | 2.45.4 | Autenticação, dados e fotos |
| Leaflet | 1.9.4 | Mapa do cadastro |

## Integrações

- CRM: vitrine, contatos, visitas às fichas e aprovação de anúncios.
- Supabase: autenticação, banco, fotos e funções de servidor.
- ViaCEP e OpenStreetMap: endereço e mapa no cadastro.
- Canal Pro: repasse do feed de imóveis no formato esperado pelo portal.
- WhatsApp: mensagem preenchida com o contexto da página.
- Google Tag Manager: carregamento e eventos somente após o aceite de cookies.

## Responsividade

<p>
  <img src="../assets/telas/site-celular-inicio.jpg" width="30%" alt="Página inicial no celular">
  <img src="../assets/telas/site-celular-busca.png" width="30%" alt="Busca no celular">
  <img src="../assets/telas/site-celular-imovel.png" width="30%" alt="Ficha do imóvel no celular">
</p>

*Início, busca e ficha do imóvel no celular. Dados fictícios.*

Em telas grandes, os filtros ficam fixos ao lado dos resultados. No celular, abrem em um painel na parte inferior, com contador de filtros e de imóveis. A imagem principal tem versões diferentes para celular e computador.

## Experiência do usuário

Favoritos funcionam sem login e ficam no navegador. Buscas vazias oferecem a limpeza dos filtros, e falhas de carregamento mostram uma mensagem específica. Os campos têm rótulos, e a contagem de resultados é anunciada para leitores de tela.

## SEO

- Título, descrição, Open Graph e endereço canônico por página.
- Dados estruturados em JSON-LD na imobiliária, nos imóveis, nos lançamentos e no blog.
- Prévia do imóvel gerada no servidor, com título, texto e foto para compartilhamento.
- Endereços descritivos e redirecionamentos das estruturas anteriores do site.
- Recuperação de links antigos pelo código do imóvel e registro dos endereços não encontrados.

O conteúdo principal é renderizado no navegador. A prévia do servidor cobre os metadados da ficha, não a página inteira.

## Características técnicas

- Rotas secundárias carregadas sob demanda.
- Fotos reduzidas e convertidas no navegador antes do envio.
- Cache das prévias com atualização em segundo plano.
- Testes em Deno para a leitura e a consolidação dos contatos recebidos.

[Voltar aos sites](README.md)
