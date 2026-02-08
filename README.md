# dotnet-orders-sample

Minimal .NET 8 Web API sample (HTTPS + Swagger) meant as a portfolio repo.

## Tech
- .NET 8
- ASP.NET Core Web API
- Swagger / OpenAPI
- HTTPS development profile

## Run (Visual Studio)
Open `OrdersSample.sln` and run the `https` profile.

## Run (CLI)
```powershell
dotnet run --project .\Orders.Api

## Roadmap (next steps)
- [ ] EF Core (Code First) + SQL Server integration
- [ ] Migrations + seed data
- [ ] Docker Compose (API + SQL Server)
- [ ] Basic Clean Architecture layering (Domain/Application/Infrastructure)
- [ ] (Optional) Second service (Catalog) to demonstrate microservice communication
