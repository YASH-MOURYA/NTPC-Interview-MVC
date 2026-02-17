# Employee Management System - ASP.NET MVC with Entity Framework

A simple CRUD (Create, Read, Update, Delete) application for managing employee records built with ASP.NET MVC and Entity Framework.

## Technologies Used

- **ASP.NET MVC 5.2.9** - Web application framework
- **Entity Framework 6.5.1** - ORM for database operations
- **C# (.NET Framework 4.7.2)** - Programming language
- **SQL Server** - Database
- **Bootstrap 5.2.3** - Frontend styling
- **jQuery 3.7.0** - JavaScript library
- **jQuery Validation** - Client-side validation

## Database Structure

### Employee Table

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Id | int (Primary Key) | Auto-incrementing employee ID |
| Name | nvarchar(max) | Employee name (Required) |
| Email | nvarchar(max) | Employee email address |
| Department | nvarchar(max) | Department name |
| Salary | decimal(18,2) | Employee salary |

## Prerequisites

- Visual Studio 2019 or later
- SQL Server (LocalDB, Express, or Full version)
- .NET Framework 4.7.2 or higher
- IIS Express (comes with Visual Studio)

## How to Run the Project

### Step 1: Clone the Repository
```bash
git clone https://github.com/YASH-MOURYA/NTPC-Interview-MVC.git
cd NTPC-Interview-MVC
```

### Step 2: Update Connection String
Open `Web.config` and update the connection string to match your SQL Server instance:

```xml
<connectionStrings>
  <add name="EmployeeContext" 
       connectionString="Data Source=YOUR_SERVER_NAME;Initial Catalog=EmployeeDB;Integrated Security=True" 
       providerName="System.Data.SqlClient" />
</connectionStrings>
```

### Step 3: Create Database
The database will be created automatically when you run the application for the first time (Code First approach).

Alternatively, you can use Package Manager Console in Visual Studio:
```
Update-Database
```

### Step 4: Build the Solution
- Open the solution in Visual Studio
- Press `Ctrl + Shift + B` or go to **Build > Build Solution**

### Step 5: Run the Application
- Press `F5` or click the **IIS Express** button in Visual Studio
- The application will open in your default browser

### Default URLs
- HTTP: `http://localhost:62305`
- HTTPS: `https://localhost:44327`

## Features

- **View Employees** - Display all employees in a table format
- **Add Employee** - Create new employee records with validation
- **Edit Employee** - Update existing employee information
- **Delete Employee** - Remove employee records with confirmation
- **View Details** - See detailed information about a specific employee

## Project Structure

```
EmployeeEF/
├── App_Start/          # Configuration files (Routes, Bundles, Filters)
├── Controllers/        # MVC Controllers
│   ├── EmployeesController.cs
│   └── HomeController.cs
├── Models/            # Data models and DbContext
│   ├── Employee.cs
│   └── EmployeeContext.cs
├── Views/             # Razor views
│   ├── Employees/     # CRUD views for employees
│   ├── Home/          # Home page views
│   └── Shared/        # Shared layout and error pages
├── Content/           # CSS files (Bootstrap)
├── Scripts/           # JavaScript files (jQuery, Bootstrap)
└── Web.config         # Application configuration
```

## Troubleshooting

### Database Connection Issues
- Ensure SQL Server is running
- Verify the connection string in `Web.config`
- Check if the database user has proper permissions

### Build Errors
- Restore NuGet packages: Right-click solution > **Restore NuGet Packages**
- Clean and rebuild: **Build > Clean Solution**, then **Build > Rebuild Solution**

### Port Already in Use
- Change the port in `.vs/EmployeeEF.slnx/config/applicationhost.config`
- Or stop any other application using ports 62305 or 44327

## License

This project is open source and available for educational purposes.

## Author

Yash Mourya
