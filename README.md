# Auth Service C#

Microsserviço responsável por cadastro, login e emissão de token JWT.

## Tecnologias

- ASP.NET Core Web API (.NET 8)
- Entity Framework Core
- SQLite
- JWT Bearer
- BCrypt para hash de senha

## Responsabilidade

Este serviço não acessa o back-end Python. Ele apenas gerencia usuários e emite tokens JWT para o front-end.

## Variáveis de ambiente

Crie um arquivo `.env` ou configure no terminal:

```env
JWT_SECRET=banana-super-secret-key-change-me
```

A mesma chave deve ser usada no serviço Python.

## Rodar localmente

```bash
dotnet restore
dotnet run
```

API sugerida em:

```txt
http://localhost:5001
```

Caso queira fixar a porta:

```bash
dotnet run --urls http://localhost:5001
```

## Endpoints

### POST /register

```json
{
  "email": "teste@banana.com",
  "password": "123456"
}
```

### POST /login

```json
{
  "email": "teste@banana.com",
  "password": "123456"
}
```

Retorno:

```json
{
  "token": "jwt...",
  "user": {
    "id": 1,
    "email": "teste@banana.com"
  }
}
```
