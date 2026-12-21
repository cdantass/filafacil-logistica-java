# FilaFácil Logística

API REST para gerenciar janelas de coleta (data, horário, capacidade e status), com pipeline de CI/CD.

## Stack

Java 21 · Spring Boot 4 · Spring Data JPA · PostgreSQL 17 · Flyway · Docker · GitHub Actions

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| POST | `/api/v1/janelas` | Cria uma janela |
| GET | `/api/v1/janelas` | Lista as janelas |
| GET | `/api/v1/janelas/{id}` | Busca por id |
| PUT | `/api/v1/janelas/{id}` | Atualiza |
| DELETE | `/api/v1/janelas/{id}` | Exclui |
| GET | `/api/v2/janelas` | Lista com percentual de ocupação |
| GET | `/api/v2/janelas/{id}` | Busca com percentual de ocupação |
| GET | `/health` | Status da aplicação e do banco |

## Como rodar com Docker

Crie um arquivo `.env` na raiz:

```properties
POSTGRES_DB=filafacil
POSTGRES_USER=postgres
POSTGRES_PASSWORD=troque-esta-senha
DB_URL=jdbc:postgresql://postgres:5432/filafacil
DB_USER=postgres
DB_PASSWORD=troque-esta-senha
```

```bash
docker compose up --build
```

A API fica em `http://localhost:8080`.

## CI/CD

A cada push ou pull request nas branches configuradas, o GitHub Actions roda os testes, gera o JAR e publica a imagem no Docker Hub.
