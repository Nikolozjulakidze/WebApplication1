# Films API

A REST API for managing **films**, **directors** and **users**, built with **ASP.NET Core 8**, **Entity Framework Core** and **SQL Server**. Most endpoints require a JWT token.

## Tech stack

| Area | Technology |
|---|---|
| Framework | ASP.NET Core 8 Web API |
| Data access | Entity Framework Core 9 (code-first, migrations) |
| Database | SQL Server |
| Validation | FluentValidation |
| Authentication | JWT Bearer tokens |
| API docs | Swagger / OpenAPI (with JWT "Authorize" button) |
| Deployment | Docker |

## Architecture

The solution is split into four projects, following a layered (Clean Architecture-style) approach:

```
WebApplication1            → API layer: controllers, error-handling middleware, DI setup (Program.cs)
FilmsApi.Application       → business logic: services, DTOs, validators, repository interfaces
FilmsApi.Infrastructure    → data access: AppDbContext, repositories, EF Core migrations
FilmsApi.Core              → domain: entities (Film, Director, User), custom exceptions
```

A request flows **Controller → Service → Repository → AppDbContext → SQL Server**.

Key points:
- **Repository and service patterns** with dependency injection (`AddScoped`)
- **DTOs** keep entities out of API contracts
- **FluentValidation** validates incoming DTOs automatically
- **Global error middleware** turns exceptions into JSON responses (`400` validation, `404` not found, `500` unexpected)
- **JWT authentication**: tokens carry the user's id, email and role, and controllers are protected with `[Authorize]`

## Endpoints

| Method | Route | Auth | Description |
|---|---|---|---|
| POST | `/users` | – | Register a user |
| POST | `/users/auth` | – | Log in and receive a JWT |
| GET / PUT / DELETE | `/users/{id}` | ✔ | Get, update or delete a user |
| GET | `/films?filmCount=10` | ✔ | List films |
| GET | `/films/{id}` | ✔ | Get a film |
| POST | `/films` | ✔ | Create a film |
| PUT / DELETE | `/films/{id}` | ✔ | Update or delete a film |
| GET | `/directors` | ✔ | List directors |
| GET | `/directors/{id}` | ✔ | Get a director |
| POST | `/directors` | ✔ | Create a director |
| PUT / DELETE | `/directors/{id}` | ✔ | Update or delete a director |

## Running locally

Requirements: .NET 8 SDK and a SQL Server instance.

1. Set the connection string and JWT settings in `WebApplication1/appsettings.json` (or with user secrets).
2. Apply the migrations:
   ```bash
   dotnet ef database update --project FilmsApi.Infrastructure --startup-project WebApplication1
   ```
3. Run the API:
   ```bash
   dotnet run --project WebApplication1
   ```
4. Open `/swagger`, register with `POST /users`, log in with `POST /users/auth`, then paste the token into **Authorize**.

### With Docker

```bash
docker build -t films-api .
docker run -p 8080:8080 -e ConnectionStrings__DefaultConnection="<your connection string>" films-api
```

## Planned improvements

- Hash passwords (BCrypt or ASP.NET Core `PasswordHasher`) instead of storing them as plain text
- Make the data access fully asynchronous (`async`/`await`, `SaveChangesAsync`, `FirstOrDefaultAsync`)
- Move secrets (JWT key, connection string) out of `appsettings.json` into user secrets or environment variables
- Add unit tests for services and integration tests for controllers
- Add pagination and filtering to list endpoints
