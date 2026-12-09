# OmniStore — Projeto NoSQL

## Sobre o projeto
Projeto acadêmico desenvolvido para a disciplina de **Banco de Dados e Novas Tecnologias**, com o objetivo de praticar a modelagem e implementação de um banco de dados NoSQL utilizando MongoDB.

O cenário representa uma loja virtual (marketplace), com armazenamento de informações sobre produtos, usuários e pedidos.

## Tecnologias utilizadas
- MongoDB 8
- Docker Desktop
- Docker Compose
- MongoDB Shell (mongosh)
- Git e GitHub

## Estrutura do banco de dados

Banco: `omnistore_db`

| Coleção | Documentos |
|---|---:|
| produtos | 7 |
| usuarios | 4 |
| pedidos | 4 |

## Funcionalidades desenvolvidas
- Criação do banco de dados e das coleções.
- Inserção e consulta de documentos.
- Atualização e remoção de informações.
- Manipulação de produtos e avaliações.
- Persistência dos dados utilizando volumes Docker.

## Como executar

1. Configure o arquivo `.env` com a senha do MongoDB:
   ```env
   MONGO_ROOT_PASSWORD=sua_senha
   ```
2. Inicie o ambiente:
   ```powershell
   docker compose up -d
   ```
3. Acesse o MongoDB:
   ```powershell
   docker exec -it omnistore_mongodb mongosh -u admin -p --authenticationDatabase admin
   ```

## Evidências
A pasta `evidencias` contém capturas de tela das atividades realizadas e dos resultados obtidos durante a implementação.

## Objetivo final
Aplicar na prática os conceitos de bancos de dados NoSQL, gerenciamento de containers, persistência de dados e versionamento de projetos.

---
**Projeto acadêmico — Banco de Dados e Novas Tecnologias.**
