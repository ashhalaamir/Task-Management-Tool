 # Task Management Tool

## 📋 Overview
A full-stack task management web application built with ASP.NET Core and React.js. It enables users to organize, track, and manage their tasks with role-based access control.

## 🚀 Features
- **User Authentication & Authorization** (JWT-based)
- **Task CRUD Operations** with status, priority, and categories
- **Role-based Access Control** (Admin & Regular User)
- **Dashboard** with task statistics
- **Interactive UI** built with React.js
- **Structured Logging** using Serilog
- **Unit Testing** with xUnit
- **Code Quality** analysis with SonarQube

## 🛠️ Tech Stack

### Backend
- ASP.NET Core 8.0
- Entity Framework Core
- SQL Server
- Serilog
- xUnit
- SonarQube

### Frontend
- React.js
- React Router
- Axios

## 📁 Project Structure
Task-Management-Tool/
├── backend/
│ ├── TaskManagement.API/ # Controllers, Middleware
│ ├── TaskManagement.Core/ # Domain Models, Interfaces
│ ├── TaskManagement.Infrastructure/ # Data Access, Repositories
│ └── TaskManagement.Tests/ # Unit & Integration Tests
├── frontend/
│ └── task-management-ui/ # React Application
├── docs/
│ └── DatabaseSchema.md # Database design documentation
└── README.md


## 🚦 Getting Started

### Prerequisites
- .NET 8.0 SDK
- Node.js (v18 or later)
- SQL Server (LocalDB or full instance)
- Git

### Backend Setup
```bash
cd backend
dotnet restore
dotnet build
dotnet run --project TaskManagement.API

Frontend Setup
bash
cd frontend/task-management-ui
npm install
npm start
Running Tests
bash
cd backend
dotnet test
📊 Database Schema
See DatabaseSchema.md for the complete database design.

👤 Author
Ashhal Aamir
