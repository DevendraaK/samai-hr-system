# Samai HR System

A modern, full-stack Human Resource Management System built with **ASP.NET Core 8** and **Angular 17**. Designed to streamline HR operations including employee management, leave tracking, payroll, and attendance management.

## 🎯 Features

- **Employee Management**: Complete employee CRUD operations with detailed profiles
- **Leave Management**: Streamlined leave request and approval workflow
- **Attendance Tracking**: Real-time attendance monitoring and reports
- **Payroll Integration**: Automated salary calculation and payroll processing
- **Dashboard & Analytics**: Comprehensive HR insights and KPI tracking
- **Role-Based Access Control**: Secure authentication with JWT/OAuth2
- **RESTful API**: Scalable backend architecture with clean separation of concerns

## 🛠️ Tech Stack

### Backend
- **Framework**: ASP.NET Core 8
- **Language**: C#
- **Database**: SQL Server
- **ORM**: Entity Framework Core
- **Authentication**: JWT/OAuth2
- **API**: RESTful Web API

### Frontend
- **Framework**: Angular 17 (Standalone)
- **Language**: TypeScript
- **UI Library**: Bootstrap 5
- **HTTP Client**: Angular HttpClient
- **State Management**: RxJS Observables

## 📁 Project Structure

```
samai-angular/
├── SamaiBackend/              # ASP.NET Core 8 API
│   ├── Controllers/
│   ├── Services/
│   ├── Models/
│   ├── Data/
│   ├── appsettings.json
│   └── Program.cs
│
└── SamaiFrontend/             # Angular 17 Application
    ├── src/
    │   ├── app/
    │   │   ├── components/
    │   │   ├── services/
    │   │   ├── models/
    │   │   └── app.component.ts
    │   └── index.html
    └── angular.json
```

## 🚀 Getting Started

### Prerequisites
- .NET 8 SDK or higher
- Node.js 18+ & npm
- SQL Server (local or remote)
- Git

### Backend Setup

1. Navigate to backend folder:
   ```bash
   cd SamaiBackend
   ```

2. Restore dependencies:
   ```bash
   dotnet restore
   ```

3. Update `appsettings.json` with your SQL Server connection string:
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Server=YOUR_SERVER;Database=SamaiDB;Trusted_Connection=true;"
   }
   ```

4. Apply database migrations:
   ```bash
   dotnet ef database update
   ```

5. Run the backend:
   ```bash
   dotnet run
   ```
   Backend will run on `https://localhost:5001`

### Frontend Setup

1. Navigate to frontend folder:
   ```bash
   cd SamaiFrontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   ng serve
   ```
   or
   ```bash
   npm start
   ```

4. Open browser and navigate to `http://localhost:4200`

## 📚 API Documentation

### Base URL
```
https://localhost:5001/api
```

### Key Endpoints

**Employees**
- `GET /api/employees` - List all employees
- `GET /api/employees/{id}` - Get employee details
- `POST /api/employees` - Create new employee
- `PUT /api/employees/{id}` - Update employee
- `DELETE /api/employees/{id}` - Delete employee

**Leave Requests**
- `GET /api/leave-requests` - List leave requests
- `POST /api/leave-requests` - Submit leave request
- `PUT /api/leave-requests/{id}/approve` - Approve leave
- `PUT /api/leave-requests/{id}/reject` - Reject leave

**Attendance**
- `GET /api/attendance` - Get attendance records
- `POST /api/attendance/checkin` - Mark check-in
- `POST /api/attendance/checkout` - Mark check-out

## 🔐 Authentication

The application uses JWT-based authentication:

1. Login endpoint: `POST /api/auth/login`
2. Token returned in response
3. Include token in Authorization header: `Bearer <token>`

## 📖 Database Schema

Key tables:
- `Employees` - Employee records
- `LeaveRequests` - Leave request history
- `Attendance` - Attendance records
- `Users` - User accounts and roles
- `Departments` - Department information

## 🎨 UI Components

- Responsive Bootstrap 5 design
- Mobile-friendly interfaces
- Data tables with pagination
- Modal dialogs for forms
- Toast notifications
- Loading spinners

## 🧪 Testing

### Backend
```bash
cd SamaiBackend
dotnet test
```

### Frontend
```bash
cd SamaiFrontend
ng test
```

## 📦 Build for Production

### Backend
```bash
cd SamaiBackend
dotnet publish -c Release
```

### Frontend
```bash
cd SamaiFrontend
ng build --configuration production
```

## 🐛 Common Issues & Solutions

### SQL Server Connection Failed
- Verify SQL Server is running
- Check connection string in `appsettings.json`
- Ensure database exists or migrations have been applied

### Angular Port Already in Use
```bash
ng serve --port 4300
```

### CORS Issues
- Verify CORS is configured in `Program.cs`
- Check that API URL matches in Angular environment files

## 🔄 Development Workflow

1. Create feature branch: `git checkout -b feature/your-feature`
2. Make changes and commit: `git commit -m "Add feature"`
3. Push to branch: `git push origin feature/your-feature`
4. Open Pull Request

## 📝 License

This project is part of a full-stack portfolio demonstrating ASP.NET Core and Angular proficiency.

## 👨‍💻 Author

**Devendra Kumar** - Full Stack .NET Developer  
GitHub: [@DevendraaK](https://github.com/DevendraaK)

## 📧 Contact

For queries or feedback, reach out at devendraksp28@gmail.com

---

**Last Updated**: May 2026  
**Version**: 1.0.0
