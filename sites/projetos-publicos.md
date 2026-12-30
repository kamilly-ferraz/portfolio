# Projetos públicos

Projetos com código aberto no GitHub. As descrições refletem o que está implementado em cada repositório.

## TaskFlow

[Repositório no GitHub](https://github.com/kamilly-ferraz/TaskFlow)

Projeto de gerenciamento de tarefas composto por uma API em Spring Boot e uma interface em Angular.

| Parte | O que está implementado |
| --- | --- |
| API | Criação, consulta, edição, exclusão e filtro de tarefas por situação |
| Persistência | Spring Data JPA com banco H2 em memória |
| Mensageria | Publicação e consumo de mensagens em uma fila RabbitMQ |
| Documentação | OpenAPI e Swagger UI |
| Interface | Lista, cadastro, edição, exclusão, totais e dois gráficos |
| Dados da interface | Armazenamento local do navegador |

```mermaid
flowchart TB
    subgraph W["Interface Angular"]
        A["Tarefas e gráficos"] --> B["Armazenamento local"]
    end
    subgraph S["API Spring Boot"]
        C["Endpoints de tarefas"] --> D["Banco H2"]
        E["Endpoint de notificação"] --> F["RabbitMQ"]
        F --> G["Consumidor"]
    end
```

**Tecnologias declaradas:** Java 17, Spring Boot 3.5.8, springdoc-openapi 2.3.0, Angular ^21.0.0, Angular Material ^21.0.0, Chart.js ^4.5.1 e TypeScript ~5.9.2.

## ETL de vendas

[Repositório no GitHub](https://github.com/kamilly-ferraz/ETL-de-vendas)

Pipeline em Python que trata dados fictícios de vendas e os disponibiliza por uma API em FastAPI.

| Parte | O que está implementado |
| --- | --- |
| Pipeline | Leitura de CSV, descarte de linhas incompletas, cálculo de totais com pandas e carga em SQLite |
| Consulta | Lista com filtro por produto e período, paginação, busca por número e resumo por produto |
| Registro | Validação com Pydantic e recusa de venda com número repetido |
| Documentação | OpenAPI e Swagger UI, gerados pelo FastAPI |
| Testes | 14 testes automatizados com pytest, em banco temporário |

A API foi feita para uso local e não tem autenticação.

[Voltar aos sites](README.md)
