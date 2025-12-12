# Library Management System - ASP.NET Core Web API

A simple Library Management System built with ASP.NET Core Web API and Entity Framework Core.

## Features

- CRUD operations for Books
- Entity Framework Core with SQL Server
- RESTful API endpoints
- Swagger UI for API testing

## Setup Instructions

### 1. Prerequisites
- .NET 8.0 SDK or later
- SQL Server (LocalDB or SQL Server Express)

### 2. Database Setup

Update the connection string in `appsettings.json` if needed:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=LibraryManagementDB;Trusted_Connection=true;TrustServerCertificate=true"
}
```

### 3. Run Migrations

Open Package Manager Console in Visual Studio or use .NET CLI:

**Package Manager Console:**
```
Add-Migration InitialCreate
Update-Database
```

**Or using .NET CLI:**
```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

### 4. Run the Application

```bash
dotnet run
```

The API will be available at:
- HTTP: `http://localhost:5000`
- HTTPS: `https://localhost:5001`
- Swagger UI: `https://localhost:5001/swagger`

## API Endpoints

### Books Controller

- **GET** `/api/books` - Get all books
- **GET** `/api/books/{id}` - Get book by ID
- **POST** `/api/books` - Create a new book
- **PUT** `/api/books/{id}` - Update a book
- **DELETE** `/api/books/{id}` - Delete a book

### Example Request (POST)

```json
{
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "year": 1925
}
```

## Project Structure

```
LibraryManagementSystem/
├── Controllers/
│   └── BooksController.cs
├── Data/
│   └── LibraryContext.cs
├── Models/
│   └── Book.cs
├── Properties/
│   └── launchSettings.json
├── appsettings.json
├── appsettings.Development.json
└── Program.cs
```


