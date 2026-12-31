# NordicStock AI

Inventory and warehouse management application built as a modular monolith.

## Run the API

Install the .NET 10 SDK and run these commands from the repository root.

```sh
dotnet build NordicStockAI.slnx
dotnet run --project src/NordicStock.Api --launch-profile http
```

Open http://localhost:5041/weatherforecast to check the starter endpoint.

## Project layout

- src/NordicStock.Api hosts the ASP.NET Core Minimal API.
- src/Modules and src/Shared are reserved for business modules and shared code.
- tests will contain unit and integration tests.
- client will contain the React and TypeScript frontend.
