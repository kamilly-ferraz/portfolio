# Cursos e conteúdos

Módulo que organiza o que o aluno assiste, lê e ouve. O acesso é decidido no servidor, conforme o plano ativo ou o conteúdo já liberado com tokens.

![Página do curso com módulos, aulas e progresso](../assets/telas/ed-curso.png)

*Página do curso com módulos, aulas e progresso. Dados fictícios.*

## Funcionalidades

| Funcionalidade | O que faz | Por que existe |
| --- | --- |---|
| Cursos | Agrupa aulas em módulos, com progresso por curso | Dar ordem ao conteúdo e mostrar o quanto falta |
| Trilhas de certificação | Reúne os simulados de cada certificação | Cada prova tem conteúdo e regras próprias |
| Videoaulas | Reproduz vídeos incorporados ou arquivos diretos e retoma do ponto anterior | Retomar o estudo sem procurar o minuto em que parou |
| Materiais | Entrega apostilas, slides, planilhas, PDFs e links de cada aula ou curso | O apoio fica junto da aula a que pertence |
| Áudio | Reproduz o gabarito comentado das questões | Revisar questões longe da tela |
| Artigos | Publica textos com capa, tags e vídeo | Atrair e apoiar quem ainda não é aluno |
| Busca global | Localiza conteúdo da área do aluno a partir de um campo único | Chegar ao conteúdo sem conhecer a estrutura |

## Como funciona

### Cursos e trilhas

A área do aluno separa os cursos incluídos no plano dos demais. Cursos incluídos mostram progresso e validade do acesso. Nos outros, é possível abrir aulas avulsas com tokens, e o conteúdo já liberado não é cobrado novamente.

O curso e a trilha de simulados de uma mesma certificação podem ser vinculados. Nesse caso, ligar ou desligar um no painel atualiza o outro. Quando a certificação sai do ar, o site público também deixa de oferecê-la.

### Videoaulas

Os vídeos vêm de serviços de incorporação, como VEED, YouTube e Vimeo, ou de arquivo direto. O endereço só é enviado ao navegador depois da verificação de acesso, e o código de incorporação passa por uma etapa de sanitização.

A posição do vídeo é gravada na conta. O aluno continua a aula em outro dispositivo a partir do mesmo ponto. A conclusão é registrada quando a reprodução chega perto do fim ou quando o aluno marca a aula manualmente.

### Apostilas e materiais

Os arquivos restritos ficam em armazenamento privado e são baixados por links assinados com validade curta. A apostila do curso é entregue apenas a quem tem acesso a ele.

### Áudio

O comentário em áudio de cada questão pode vir de um arquivo enviado pelo painel ou de um player incorporado do SoundCloud. A tela distingue três situações: áudio disponível, áudio reservado a assinantes e áudio temporariamente indisponível.

### Artigos

Os artigos são mantidos no painel e lidos do banco. A listagem oferece filtro por tag e tempo estimado de leitura. A página do artigo inclui barra de progresso, vídeo opcional, compartilhamento e sugestões de leitura. Os endereços do site anterior foram preservados por reescritas e redirecionamentos.

## Fluxo de utilização

```mermaid
flowchart TD
    A["Aluno abre a aula"] --> B{"Acesso válido?"}
    B -->|"Sim"| C["Servidor entrega vídeo e materiais"]
    B -->|"Não"| D["Tokens ou planos disponíveis"]
    D --> C
    C --> E["Reprodução a partir do último ponto"]
    E --> F["Progresso gravado na conta"]
    F --> G["Curso e programação atualizados"]
```

1. O aluno escolhe um curso e abre uma aula.
2. O servidor confere o acesso antes de entregar o vídeo.
3. O progresso é gravado durante a reprodução.
4. A conclusão atualiza o percentual do curso e a programação de estudos.

[Voltar à Economia do Dia](README.md)
