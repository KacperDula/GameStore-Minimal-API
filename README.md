# GameStore API

Minimal REST API for managing video games and genres, built with ASP.NET Core 9 minimal APIs and Entity Framework Core. The service exposes CRUD endpoints, handles DTO validation, and persists data to a lightweight SQLite database—ideal as a backend for a catalogue, storefront, or portfolio showcase.

## Features

- Minimal API surface with grouped routes for games and genres.
- Entity Framework Core with SQLite storage and automatic migrations on startup.
- Record-based DTOs with data annotation validation and mapping helpers.
- Seeded genre catalogue for immediate testing.
- Developer-friendly `.http` request collections for manual exploration.

## Getting Started

### Prerequisites

- [.NET SDK 9.0](https://dotnet.microsoft.com/download)

### Setup

```bash
dotnet restore
dotnet build
```

Database migrations run automatically when the API boots. If you prefer to apply them manually, run:

```bash
dotnet ef database update --project GameStore.Api
```

### Run the API

```bash
dotnet run --project GameStore.Api
```

The app listens on the standard ASP.NET Core ports and seeds the database with reference genres at launch. Use the `games.http` and `genres.http` files in `GameStore.Api/` to issue sample requests from REST clients such as VS Code REST Client or JetBrains HTTP Client.

## Configuration

| Setting | Location | Description |
| --- | --- | --- |
| `ConnectionStrings:GameStore` | `GameStore.Api/appsettings.json` | SQLite connection string (defaults to `GameStore.db` in the project root). |
| Logging levels | `GameStore.Api/appsettings.json` | Tuned to surface API logs while silencing noisy EF Core SQL output. |

Adjust `appsettings.Development.json` if you need environment-specific overrides.

## Domain Model

- `Game` entity captures `Name`, `GenreId`, `Price`, and `ReleaseDate`.
- `Genre` entity exposes the genre catalogue.
- DTO layers (`CreateGameDto`, `UpdateGameDto`, `GameSummaryDto`, `GameDetailsDto`, `GenreDto`) shape inbound/outbound payloads and enforce validation constraints.
- Mapping extensions ensure a clean separation between persistence models and API contracts.

## API Reference

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/games` | Returns all games with genre names and pricing details. |
| `GET` | `/games/{id}` | Fetches a single game by identifier. |
| `POST` | `/games` | Creates a new game from validated DTO input. |
| `PUT` | `/games/{id}` | Updates an existing game; missing IDs return `404`. |
| `DELETE` | `/games/{id}` | Deletes the selected game. |
| `GET` | `/genres` | Lists available genres. |

### Sample Requests

```http
POST /games
Content-Type: application/json

{
  "name": "Super Kart Racer",
  "genreId": 4,
  "price": 39.99,
  "releaseDate": "2024-04-01"
}
```

```http
PUT /games/1
Content-Type: application/json

{
  "name": "World of Warcraft Classic",
  "genreId": 2,
  "price": 14.99,
  "releaseDate": "2004-11-23"
}
```

## Project Structure

```
GameStoreBackEnd/
├── GameStore.sln
└── GameStore.Api/
    ├── Data/              # EF Core DbContext, migrations, migration helper
    ├── DTOs/              # Request/response contracts with validation
    ├── Endpoints/         # Minimal API route groups
    ├── Entities/          # Persistence models
    ├── Mapping/           # Entity/DTO conversion extensions
    ├── appsettings*.json  # Configuration files
    ├── games.http         # Sample requests for games endpoints
    └── genres.http        # Sample requests for genre endpoints
```

## Tooling & Libraries

- ASP.NET Core minimal APIs targeting .NET 9.0.
- Entity Framework Core 8 with SQLite provider and design-time tooling.
- `MinimalApis.Extensions` to opt into parameter validation.

## Roadmap Ideas

- Add authentication/authorization (e.g., JWT bearer tokens).
- Implement pagination and filtering for the games catalogue.
- Introduce automated integration tests with an in-memory provider.
- Document responses via OpenAPI/Swagger.

