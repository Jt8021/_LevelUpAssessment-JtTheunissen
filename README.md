# LevelUp Graduates Project

This repository contains a **full-stack application** consisting of:

* **Front-End**: React (Node.js)
* **Back-End**: ASP.NET Core Web API (.NET 8)
* **Database**: PostgreSQL (created via SQL script using pgAdmin)

---

## Project Structure

```
LEVELUPASSESSMENT-JT/
│
├── Front-End/        # React application
├── Back-End/         # ASP.NET Core Web API
│   └── LevelUpGraduatesApi/
│
└── README.md
```

---

## Prerequisites

Make sure the following tools are installed before setup:

### General

* **Git**
* **Visual Studio 2022** (with ASP.NET & web development workload)
* **Node.js** (v18 or later recommended)
* **npm** (comes with Node.js)
* **PostgreSQL** (v14 or later)
* **pgAdmin 4**

---

## Back-End Setup (ASP.NET Core API)

### 1. Open the Backend

Open the solution file in Visual Studio:

```
Back-End/LevelUpGraduatesApi/LevelUpGraduatesApi.sln
```

### 2. Required NuGet Packages

Ensure the following **NuGet packages** are installed (versions shown are tested):

| Package                                | Version |
| -------------------------------------- | ------- |
| Microsoft.EntityFrameworkCore          | 8.0.x   |
| Microsoft.EntityFrameworkCore.InMemory | 8.0.x   |
| Microsoft.EntityFrameworkCore.Tools    | 8.0.x   |
| Npgsql.EntityFrameworkCore.PostgreSQL  | 8.0.x   |
| Swashbuckle.AspNetCore                 | 6.5.x   |

> You can verify or install these via:
> **Right-click project → Manage NuGet Packages**

---

### 3. Database Setup (PostgreSQL)

#### Create the Database

1. Open **pgAdmin 4**
2. Connect to your PostgreSQL server
3. Create a new database (example):

```
levelup_graduates_db
```

#### Run SQL Script

1. Navigate to the **DB folder** in this repository
2. Open the `.sql` file
3. In pgAdmin:

   * Select the created database
   * Open **Query Tool**
   * Paste the SQL script
   * Click **Execute**

This will create the required tables and schema.

---

### 4. Configure Connection String

Edit **appsettings.Development.json**:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=levelup_graduates_db;Username=postgres;Password=YOUR_PASSWORD"
  }
}
```

Replace `YOUR_PASSWORD` with your PostgreSQL password.

---

### 5. Run the Backend

In Visual Studio:

* Set **LevelUpGraduatesApi** as Startup Project
* Click **Run** (▶)

The API will start at:

```
https://localhost:7252
```

Swagger UI:

```
https://localhost:7252/swagger
```

---

## Front-End Setup (React)

### 1. Navigate to Front-End

```
cd Front-End
```

### 2. Install Dependencies

```
npm install
```

### 3. Start the Front-End

```
npm start
```

The app will run at:

```
http://localhost:3000
```

---

## Environment Notes

* Ensure **Backend is running first** before using the Front-End
* API base URL is configured as:

```
https://localhost:7252/api/graduates
```

---

## Git Ignore Notes

The repository includes `.gitignore` files to exclude:

* `node_modules/`
* `bin/`, `obj/`, `.vs/`
* Environment files
* Build outputs

The database itself is **NOT committed**. Use the provided SQL script to recreate it.

---

## Common Issues

* **Failed to fetch** → Ensure backend is running & HTTPS certificate trusted
* **CORS errors** → Confirm backend CORS configuration
* **DB connection issues** → Verify PostgreSQL is running & credentials are correct

---

## Team Collaboration

To share with a co-worker:

1. Clone the repository
2. Run the SQL script in pgAdmin
3. Configure `appsettings.Development.json`
4. Run backend
5. Run frontend

---

## Author

LevelUp Graduates Assessment Project

---

✅ You are now ready to run the full project locally.
# _LevelUpAssessment-JtTheunissen
