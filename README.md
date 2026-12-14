# DotNet Todo Api

A simple RESTful Web API built with **ASP.NET Core 10** and **Entity Framework Core 10** for managing Todo items using PostgreSQL.

The project demonstrates CRUD operations, asynchronous database access, controller-based API development, and interactive API documentation with Swagger.

## Technologies

- C#
- ASP.NET Core 10
- Entity Framework Core 10
- PostgreSQL
- Npgsql
- Swagger / OpenAPI

## Features

- Create, retrieve, update, and delete Todo items.
- RESTful API endpoints using ASP.NET Core MVC Controllers.
- Asynchronous database operations with Entity Framework Core.
- PostgreSQL integration using Npgsql.
- Interactive API documentation with Swagger UI.
- Optional InMemory database configuration for testing.

## Project Structure

```text
DotNet-Todo-Api/
├── Contexts/
│   └── TodoContext.cs
├── Controllers/
│   └── TodoItemsController.cs
├── Models/
│   └── TodoItem.cs
├── Properties/
│   └── launchSettings.json
├── Program.cs
├── appsettings.json
└── TodoApi.csproj
```

## Getting Started

### Prerequisites

- .NET 10 SDK
- PostgreSQL
- Visual Studio, Visual Studio Code, or another compatible IDE

### Configuration

The PostgreSQL connection string is defined in `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "TodoAPIConnectionString": "User ID=postgres;Password=;Server=localhost;Port=5432;Database=ToDoAPI_Database;Integrated Security=true;Pooling=true;"
  }
}
```

Update the connection string with your PostgreSQL credentials and database configuration.

### Terminal Commands

- To install ef cli `dotnet tool install --global dotnet-ef`
- Restore the dependencies using `dotnet restore`
- To create a database migrations `dotnet ef migrations add "Migration_Name"`
- Apply the database migrations using `dotnet ef database update`
- Run the project using `dotnet run`

## API Endpoints

Base route: `/api/todoitems`

| HTTP Method | Endpoint              | Description                  |
| ----------- | --------------------- | ---------------------------- |
| GET         | `/api/todoitems`      | Retrieve all Todo items      |
| GET         | `/api/todoitems/{id}` | Retrieve a Todo item by ID   |
| POST        | `/api/todoitems`      | Create a new Todo item       |
| PUT         | `/api/todoitems/{id}` | Update an existing Todo item |
| DELETE      | `/api/todoitems/{id}` | Delete a Todo item           |

### Example Request

Create a new Todo item:

```http
POST /api/todoitems
Content-Type: application/json
```

```json
{
  "name": "Learn ASP.NET Core",
  "isComplete": false
}
```

### Example Response

```json
{
  "id": 1,
  "name": "Learn ASP.NET Core",
  "isComplete": false
}
```

## API Documentation

Swagger UI is enabled in the Development environment.

After running the application, open:

```text
http://localhost:5089/swagger
```

You can also use Postman to send requests and test the API endpoints.

## Database Configuration

The project uses PostgreSQL as its primary database provider through Npgsql and Entity Framework Core.

An InMemory database configuration is also included in `Program.cs` as an optional testing alternative.

## License

This project is distributed under the MIT License.

## Author

**Sobhan Eyvazipour**

- GitHub: [@SobhanEyvazipourKDZ](https://github.com/SobhanEyvazipourKDZ)
