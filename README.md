# api-varejo

API REST para gestão de um **varejo/supermercado**, cobrindo o cadastro das principais entidades do negócio: clientes, produtos, funcionários, fornecedores e cargos.

## 🧰 Stack

- Java 8
- Spring Boot 2.2
- Spring Data JPA / Hibernate
- MySQL
- springfox-swagger 2.7
- Lombok
- Maven

## 🏗️ Domínio

```
models/       → Cargo · Cliente · Produto · Funcionario · Fornecedor
repository/   → repositórios JPA de cada entidade
controller/   → *Resource (endpoints REST)
config/       → SwaggerConfig
```

## ▶️ Como rodar

1. MySQL rodando — o banco `api` é criado automaticamente:

   ```
   jdbc:mysql://localhost/api?createDatabaseIfNotExist=true
   ```

2. Ajuste credenciais em `src/main/resources/application.properties`.

3. Suba a aplicação:

   ```bash
   mvn spring-boot:run
   ```

Swagger UI: `http://localhost:8080/swagger-ui.html`

## 📍 Endpoints

Base: `/api`. Cada entidade segue o mesmo padrão CRUD, por exemplo **cliente**:

| Método | Rota                  | Descrição                |
|--------|-----------------------|--------------------------|
| GET    | `/api/cliente`        | Lista clientes           |
| GET    | `/api/cliente/{id}`   | Busca cliente por id     |
| POST   | `/api/cliente`        | Cadastra cliente         |
| PUT    | `/api/cliente`        | Atualiza cliente         |
| DELETE | `/api/cliente`        | Remove cliente           |

O mesmo conjunto existe para `/cargo`, `/produto` (listagem em `/produtos`), `/funcionario` e `/fornecedor`.

## 💡 Objetivo

Modelagem de um domínio de varejo com **múltiplas entidades relacionadas** e API documentada.
