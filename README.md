# Auth Service

Microsserviço de autenticação desenvolvido em Java com Spring Boot.

## Tecnologias

- Java 21
- Spring Boot
- Spring Security
- JWT
- MySQL
- Maven

## Funcionalidades

### Cadastro de usuário

POST /auth/register

```json
{
  "nome": "João",
  "email": "joao@email.com",
  "senha": "123456"
}
```

### Login

POST /auth/login

```json
{
  "email": "joao@email.com",
  "senha": "123456"
}
```

Retorna:

```json
{
  "token": "jwt-token"
}
```

### Endpoint USER

GET /user

Necessita token JWT.

### Endpoint ADMIN

GET /admin

Necessita token JWT com perfil ADMIN.

## Banco de Dados

MySQL

Tabela:

- users

Campos:

- id
- nome
- email
- senha
- role

## Segurança

- Autenticação JWT
- Spring Security
- Controle de acesso por perfil (USER e ADMIN)

## Autor

Victor Andrey e equipe
