# E-commerce backend (.NET)

The API behind a multi-branch shop: catalogues, branches, orders, discounts and notifications, with a back-office login.

Built with ASP.NET Core on .NET 8, Entity Framework Core and PostgreSQL, split into four projects so the domain does not depend on the web layer.

## Layout

```
API/              controllers, middleware, extensions, Program.cs
Application/      services, DTOs, pagination and filtering, exceptions
Domain/           entities, interfaces
Infrastructure/   EF Core context, repositories, unit of work
```

## What it covers

- **Auth** — JWT bearer tokens, issued by `AuthController`.
- **Catalogue** — products and categories, with image upload (size and extension are validated server-side).
- **Branches** — every branch-scoped entity implements `IBranchEntity`, so queries filter by branch instead of trusting the client.
- **Orders** — order creation and lookup.
- **Discounts** — discount rules applied at order time.
- **Notifications** — per-user notifications.
- **Generic endpoints** — `GenericController` gives paged, filtered and sorted reads for each entity, so list screens share one implementation.

Cross-cutting pieces: a global exception middleware that maps SQL and validation errors to one response shape, request logging middleware, Serilog to console and rotating files, and CORS limited to the configured origins.

## Running it

You need the .NET 8 SDK and PostgreSQL.

```bash
cd API
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Database=...;Username=...;Password=..."
dotnet user-secrets set "JWT:Key" "<a long random string>"
dotnet run
```

Configuration is read from `appsettings.json` plus user-secrets or environment variables. Do not commit real connection strings or JWT keys — this repository did, and they have been removed.

## What is not finished

- No test project.
- The two `.rar` files in the root are old archives and should be deleted.
- Swagger is on in development only; there is no published API reference.
