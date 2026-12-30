<img src="../assets/vitrines/sites.png" alt="Sites e aplicações web: portais, páginas institucionais e sistemas">

*Imagem com dados fictícios.*

# Sites e aplicações web

Três projetos web com objetivos diferentes: captação e consulta de imóveis, apresentação de serviços e venda de cursos. Cada página descreve estrutura, funcionalidades, integrações e decisões técnicas.

| Aspecto | [Patrimóvel](patrimovel.md) | [Funil Faixa Preta](funil-faixa-preta.md) | [Economia do Dia](economia-do-dia.md) |
| --- | --- | --- | --- |
| Objetivo | Buscar, divulgar e administrar imóveis | Apresentar serviços e captar contatos | Apresentar cursos, publicar artigos e vender planos |
| Interface | React 18 e Vite 5 | React 19 e TanStack Start | HTML, CSS e JavaScript |
| Linguagem | TypeScript | TypeScript | JavaScript |
| Estilo | Tailwind CSS 3 | Tailwind CSS 4 | CSS próprio |
| Renderização | No navegador, com prévia de imóvel no servidor | No servidor, com uma página pré-renderizada | Páginas estáticas com conteúdo do banco |
| Dados | CRM e Supabase | Formulários enviados ao CRM | Supabase |
| Conta de usuário | Proprietários anunciantes | Não possui | Alunos |
| Idiomas | Português | Português e inglês | Português |
| Hospedagem configurada | Vercel | Cloudflare | Vercel |

```mermaid
flowchart LR
    A["Site Patrimóvel"] --> D["CRM Funil Faixa Preta"]
    B["Site Funil Faixa Preta"] --> D
    C["Site Economia do Dia"] --> E["Plataforma educacional"]
    D -->|"Vitrine de imóveis"| A
    E -->|"Cursos, planos e artigos"| C
```

## Projetos públicos

O TaskFlow e o ETL de vendas têm código aberto e estão resumidos em [Projetos públicos](projetos-publicos.md).

[Voltar ao portfólio](../README.md)
