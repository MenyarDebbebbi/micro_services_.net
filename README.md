# MicroServices Architecture

A .NET 8 microservices application implementing an API Gateway pattern with multiple microservices.

## Architecture

This solution consists of three main components:

### 1. API Gateway (`ApiGateway`)
- Built with **Ocelot** API Gateway
- Routes client requests to appropriate microservices
- Provides a single entry point for all API calls
- Port: Configured via `launchSettings.json`

### 2. Products API (`ProductsAPI`)
- Manages product catalog
- Entity Framework Core with SQL Server
- Port: `7099` (HTTPS)
- Endpoints:
  - `/api/Products` - Get all products, Create product, Update product
  - `/api/Products/{id}` - Get product by ID, Operations by ID

### 3. Orders API (`OrdersAPI`)
- Manages order processing
- Entity Framework Core with SQL Server
- Port: `7065` (HTTPS)
- Endpoints:
  - `/api/Orders` - Get all orders, Create order, Update order
  - `/api/Orders/{id}` - Get order by ID, Operations by ID

## Prerequisites

- .NET 8 SDK
- SQL Server (for database connections)
- Visual Studio 2022 or VS Code

## Configuration

### Database Connection Strings

Configure connection strings in `appsettings.json` for each service:

- `ProductsAPI/appsettings.json` - `ProductsAPIContext`
- `OrdersAPI/appsettings.json` - `OrdersAPIContext`

### API Gateway Routes

Routes are configured in `ApiGateway/Ocelot.json`:
- `/apigateway/Products` → Products API
- `/apigateway/Orders` → Orders API

## Running the Solution

1. Configure database connection strings in `appsettings.json` files
2. Run database migrations:
   ```bash
   cd ProductsAPI
   dotnet ef database update
   
   cd ../OrdersAPI
   dotnet ef database update
   ```
3. Start all services (using Visual Studio multi-startup or run each separately):
   - ApiGateway
   - ProductsAPI
   - OrdersAPI

## API Gateway Endpoints

All requests should go through the API Gateway:

- `https://localhost:{gateway-port}/apigateway/Products` - Products operations
- `https://localhost:{gateway-port}/apigateway/Orders` - Orders operations

## Technologies

- .NET 8
- ASP.NET Core Web API
- Entity Framework Core
- Ocelot API Gateway
- SQL Server
- Swagger/OpenAPI

