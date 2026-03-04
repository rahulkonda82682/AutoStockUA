# AutoStockUA — Full Stack (Frontend + Backend)

This bundle contains:
- `backend/` — ASP.NET Core API solution (`AutoStockUA.sln`, API/BLL/DAL/TestProject)
- `frontend/` — React app (`auto-stock-ua/`)

## Prereqs
- .NET SDK (project targets **net6.0**)
- Node.js + npm (for React)
- A SQL Server instance for the `AutoStock` database (see Connection String below)

## Run Backend (API)
```bash
cd backend
dotnet restore AutoStockUA.sln
dotnet run --project AutoStockUA.API/AutoStockUA.API.csproj
```

The API will print the URL it is listening on (check the console output).

### Database connection
The default connection string in `backend/AutoStockUA.API/appsettings.json` is Windows/SQLExpress:

`Initial catalog=AutoStock; Integrated Security=true; ... Data Source=DESKTOP-...\SQLEXPRESS`

On macOS, you’ll want to point this to a SQL Server you can reach (common option: SQL Server in Docker)
and use SQL auth, for example:

`Server=localhost,1433;Database=AutoStock;User Id=sa;Password=<YOUR_PASSWORD>;TrustServerCertificate=True;`

Update:
- `backend/AutoStockUA.API/appsettings.json` (and/or `appsettings.Development.json`)

## Run Frontend (React)
```bash
cd frontend/auto-stock-ua
npm install
npm start
```

If the frontend expects a specific API base URL, update it in the React source (search for `localhost` or `API`).
