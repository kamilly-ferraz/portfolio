# Economia do Dia: site público

## Objetivo

Apresentar os cursos e simulados da Economia do Dia, publicar artigos sobre o mercado financeiro e conduzir a compra de planos. Esta página cobre somente a parte pública. A área do aluno e o painel estão em [Economia do Dia: plataforma educacional](../economia-do-dia/README.md).

## Estrutura e páginas

| Página | Função |
| --- | --- |
| Início | Proposta, cursos, depoimentos, corpo docente e método |
| Curso | Certificação, público indicado, módulos, aulas e simulados |
| Artigos | Listagem com destaque, capas e filtro por tag |
| Artigo | Leitura, vídeo, compartilhamento e textos relacionados |
| Página de conteúdo | Textos institucionais mantidos no painel |
| Checkout | Dados, pagamento, cupom e acompanhamento do pedido |
| Entrada e senha | Cadastro, acesso e recuperação de senha |

## Funcionalidades

### Vitrine administrada pelo painel

Cursos, planos e links acompanham a situação definida no painel. Quando uma certificação é desligada, ela deixa de aparecer nos menus e cartões. Se o banco não responder a tempo, a página mostra o conteúdo estático de reserva.

### Artigos

O conteúdo vem do banco e mantém os endereços do site anterior. A leitura tem barra de progresso e estimativa de tempo. O artigo também pode mostrar vídeo, planos à venda e botões de compartilhamento.

### Checkout

O carrinho reúne os planos escolhidos. O checkout valida os dados, aplica cupom e recalcula o total conforme Pix, boleto ou cartão. No Pix, mostra QR Code e código para copiar. No boleto, a linha digitável e o arquivo. No cartão, encaminha à página segura do ASAAS.

A tela acompanha a confirmação e informa quando o acesso foi liberado. Se a pessoa recarregar a página, a cobrança existente pode ser retomada.

### Popups

A equipe define página, gatilho e frequência. Os gatilhos disponíveis são entrada, tempo, rolagem e intenção de saída.

## Fluxo de compra

```mermaid
flowchart TD
    A["Início, curso ou artigo"] --> B["Carrinho"]
    B --> C["Entrada ou cadastro"]
    C --> D["Dados e cupom"]
    D --> E{"Forma de pagamento"}
    E --> F["Pix"]
    E --> G["Boleto"]
    E --> H["Cartão na página do ASAAS"]
    F --> I["Confirmação do pagamento"]
    G --> I
    H --> I
    I --> J["Acesso à plataforma"]
```

## Tecnologias

| Tecnologia | Versão | Uso |
| --- | --- | --- |
| HTML, CSS e JavaScript | Sem framework ou build | Páginas e módulos compartilhados |
| Supabase | Serviço gerenciado | Conteúdo, contas e pedidos |
| Vercel | Serviço gerenciado | Hospedagem e regras de endereço |

## Integrações

- Supabase: catálogo, artigos, autenticação, pedidos e funções de servidor.
- ASAAS: Pix, boleto e cartão.
- YouTube: vídeos nos artigos.
- WhatsApp: botão de atendimento.

## Responsividade

Grades, menus e cartões têm regras para computador, tablet e celular. O checkout reorganiza formulário e resumo em telas menores.

## Experiência do usuário

O visitante pode alternar entre tema claro e escuro, e a preferência é mantida. O cadastro sugere correção para domínios de e-mail digitados com erro. Depois do acesso, a pessoa volta à página que pretendia abrir. Máscaras e mensagens por campo orientam o preenchimento do checkout.

## SEO

- Títulos próprios, com atualização dinâmica em cursos, artigos e páginas de conteúdo.
- Título e descrição da página inicial editáveis pelo painel.
- Preservação de endereços anteriores por reescritas e redirecionamentos.
- Páginas de checkout e senha fora da indexação.
- Idioma da página declarado como português do Brasil.

O conteúdo dos artigos é carregado no navegador.

## Características técnicas

- Módulos JavaScript compartilhados entre páginas, sem etapa de compilação.
- Cálculo de preço e desconto feito no servidor.
- Sanitização do conteúdo formatado.
- Cabeçalhos de segurança definidos na hospedagem.
- Manifesto web e ícones para instalação da área do aluno.

[Voltar aos sites](README.md)
