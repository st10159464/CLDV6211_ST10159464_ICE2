# Kias Kar Kompany

ASP.NET Core MVC application for managing vehicles and manufacturers with Entity Framework Core and SQL Server LocalDB.

## Features

- Full CRUD for manufacturers
- Full CRUD for vehicles
- SQL Server EF Core context registration in startup
- Connection string in `appsettings.json`

## Tech Stack

- .NET 10
- ASP.NET Core MVC
- Entity Framework Core
- SQL Server LocalDB

## Prerequisites

- .NET 10 SDK
- SQL Server LocalDB (or update connection string for your SQL Server instance)

## Configuration

Connection string is configured in:

- `Kias_Kar_Kompany/appsettings.json`

Default value:

```json
"ConnectionStrings": {
  "Kias_Kar_KompanyContext": "Server=(localdb)\\mssqllocaldb;Database=Kias_Kar_Kompany;Trusted_Connection=True;MultipleActiveResultSets=true"
}
```

## Run Locally

From the repository root:

```powershell
dotnet run --project .\Kias_Kar_Kompany\Kias_Kar_Kompany.csproj
```

Observed local URL:

- `http://localhost:5143`

## Build

```powershell
dotnet build .\Kias_Kar_Kompany\Kias_Kar_Kompany.csproj
```

## Notes

- App services are configured in `Kias_Kar_Kompany/Program.cs`:
  - `AddDbContext<Kias_Kar_KompanyContext>(...)`
  - `AddControllersWithViews()`
