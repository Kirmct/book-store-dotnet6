# Book Store API

REST API for books, authors and publishing companies, built with .NET 6 in a layered architecture.

## Stack

- C# and .NET 6, ASP.NET Core Web API
- Entity Framework Core with PostgreSQL
- Repository pattern and dependency injection
- Swagger

## Architecture

```
BookStoreApp.Api             controllers
BookStoreApp.Application     services and DTOs
BookStoreApp.Domain          entities (Book, Author, PublishingCompany) and repository contracts
BookStoreApp.Infra.Data      EF Core context and repositories
BookStoreApp.Infra.Data.Ioc  dependency injection
```

## Endpoints

| Route | Description |
|---|---|
| /api/book | List, get, create and update books |
| /api/author | List, get and create authors |
| /api/company | List, get and create publishing companies |

## How to run

1. Set the connection string with an environment variable (the config file only holds the placeholder `YOUR_PASSWORD`):

```bash
export ConnectionStrings__Default="Server=127.0.0.1;Port=5433;Database=dbbooks;User Id=postgres;Password=<your password>;"
```

2. Create the database and start the API:

```bash
dotnet ef migrations add Initial --project BookStoreApp.Infra.Data --startup-project BookStoreApp.Api
dotnet ef database update --project BookStoreApp.Infra.Data --startup-project BookStoreApp.Api
dotnet run --project BookStoreApp.Api
```

Swagger is available at `https://localhost:7154/swagger`.
