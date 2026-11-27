# Todo REST API – ASP.NET Core 8

A clean, layered **REST API** for managing tasks (todos), built with **ASP.NET Core 8**, **Entity Framework Core** and **SQL Server**. It shows a simple but professional API structure: controllers → service layer → data layer, with **DTOs**, **FluentValidation** and **global exception handling middleware**.

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?logo=swagger&logoColor=black)

---

## ✨ Features

- ✅ Full **CRUD** for todos (create, read, update, delete)
- 🧩 **Service layer** with interfaces and dependency injection
- 📦 **DTOs** to keep API contracts separate from database entities
- 🛂 **FluentValidation** for request validation with clear error messages
- 🚨 **Custom exception middleware** that returns consistent JSON errors
- 🗄️ **EF Core Code-First** with migrations
- 📖 **Swagger / OpenAPI** documentation

---

## 🧱 Tech Stack

ASP.NET Core 8 Web API · C# · Entity Framework Core 8 · SQL Server · FluentValidation · Swagger

---

## 📁 Project Structure

```
TodosApi/
├── Controllers/     # TodoController – HTTP endpoints
├── Service/         # ITodoService – service contract
├── Container/       # TodoService – business logic + validation
├── Data/            # ApplicationDbContext (EF Core)
├── Models/          # Todo entity
├── DTO/             # TodoDTO + FluentValidation rules
├── Middleware/      # Global exception handling
├── Helper/          # API response and error models
└── Migrations/      # EF Core migrations
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/Todo/GetAllTodos` | Get all todos |
| GET | `/api/Todo/GetTodoById/{id}` | Get a todo by id |
| POST | `/api/Todo/AddTodo` | Create a new todo |
| PUT | `/api/Todo/UpdateTodo?id=1` | Update a todo |
| DELETE | `/api/Todo/DeleteTodo?id=1` | Delete a todo |

**Example request – create a todo**

```json
POST /api/Todo/AddTodo
{
  "id": 0,
  "title": "Prepare client demo",
  "description": "Finish the API demo and share the Swagger link",
  "isCompleted": false,
  "createdDate": "01/12/2026",
  "dueDate": "05/12/2026",
  "priority": "High"
}
```

> Dates use the `dd/MM/yyyy` format.

---

## 🚀 Getting Started

**Requirements:** .NET 8 SDK, SQL Server (or SQL Server Express / LocalDB)

1. Update the connection string in `TodosApi/appsettings.json` (`ConnectionStrings:LocalConnectionString`).
2. Create the database from the migrations:
   ```bash
   dotnet tool install --global dotnet-ef
   dotnet ef database update --project TodosApi
   ```
3. Run the API:
   ```bash
   dotnet run --project TodosApi
   ```
4. Open Swagger at `https://localhost:7214/swagger`.

---

## 🔭 Possible Improvements

- Add pagination, filtering and sorting
- Add authentication (JWT) and per-user todos
- Add unit and integration tests

---

## 👤 Author

**Syed Mubeen Hussain** – ASP.NET Core Backend Developer
[LinkedIn](https://www.linkedin.com/in/aiwithmubeen/) · [GitHub](https://github.com/aiwithmubeen)
