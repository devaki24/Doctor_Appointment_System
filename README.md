# Doctor Appointment Booking System

A comprehensive full-stack web application for booking doctor appointments with separate dashboards for patients and doctors using ASP.NET Core Web API and vanilla HTML/CSS/JavaScript.

## 🏗️ Project Structure

```
DoctorAppoint/
├── Controllers/
│   ├── DoctorsController.cs
│   ├── AppointmentsController.cs
│   ├── AuthController.cs
│   └── UsersController.cs
├── Data/
│   └── ApplicationDbContext.cs
├── Models/
│   ├── User.cs
│   ├── Doctor.cs
│   └── Appointment.cs
├── wwwroot/
│   ├── index.html          # Welcome page
│   ├── login.html          # Login page
│   ├── patient.html        # Patient dashboard
│   ├── doctor.html         # Doctor dashboard
│   ├── style.css          # Global styles
│   ├── script.js          # Original functionality
│   ├── login.js           # Login functionality
│   ├── patient.js         # Patient dashboard
│   └── doctor.js          # Doctor dashboard
├── DoctorAppoint.csproj
├── Program.cs
├── appsettings.json
└── README.md
```

## 🚀 Features

### Backend (ASP.NET Core Web API)
- **Entity Framework Core** with MySQL database
- **4 Database Tables**: Users, Doctors, Appointments
- **Authentication system** with role-based access
- **RESTful API endpoints** for doctors, appointments, and users
- **CORS enabled** for frontend integration
- **Automatic database seeding** with sample doctors and users

### Frontend (HTML/CSS/JavaScript)
- **Separate dashboards** for patients and doctors
- **Role-based authentication** and session management
- **Responsive design** with clean card layout
- **Doctor search** by name and specialization
- **Appointment booking** form
- **Appointment management** (view, update status, delete)
- **Real-time updates** using fetch API

### User Roles & Features

#### 👤 Patient Dashboard
- **Browse available doctors** with search functionality
- **Book appointments** with preferred doctors
- **View personal appointments** with status tracking
- **Cancel pending appointments**
- **Clean, intuitive interface** for easy navigation

#### 👨‍⚕️ Doctor Dashboard  
- **View personal information** (specialization, experience, availability)
- **Manage appointment requests** from patients
- **Accept or reject** booking requests
- **Filter appointments** by status (All, Pending, Accepted, Rejected)
- **Professional interface** for efficient workflow

#### 🔐 Authentication System
- **Role-based login** (Patient/Doctor)
- **Session management** for secure access
- **Automatic redirects** based on user role
- **Logout functionality**

## 📋 Database Schema

### Users Table
- `Id` (Primary Key)
- `Name` (string)
- `Email` (string)
- `Password` (string)
- `Role` (string: "Patient" or "Doctor")

### Doctors Table
- `Id` (Primary Key)
- `Name` (string)
- `Specialization` (string)
- `Experience` (int)
- `AvailableSlots` (string)

### Appointments Table
- `Id` (Primary Key)
- `PatientName` (string)
- `DoctorId` (Foreign Key)
- `Date` (DateTime)
- `Status` (string: "Pending", "Accepted", "Rejected")

## 🔧 API Endpoints

### Doctors
- `GET /api/doctors` - Get all doctors
- `GET /api/doctors/search?name={name}&specialization={specialization}` - Search doctors

### Appointments
- `POST /api/appointments/book` - Book new appointment
- `GET /api/appointments` - Get all appointments
- `PUT /api/appointments/{id}/status` - Update appointment status
- `DELETE /api/appointments/{id}` - Delete appointment

## 🛠️ Setup Instructions

### Prerequisites
- **.NET 8.0 SDK** or later
- **MySQL Server** installed and running
- **Visual Studio 2022** or **VS Code** (optional)

### Step 1: Configure MySQL Connection

1. Open `appsettings.json`
2. Replace `YOUR_ROOT_PASSWORD` with your actual MySQL root password:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;User=root;Password=YOUR_ACTUAL_PASSWORD;Database=doctor_db;"
  }
}
```

### Step 2: Create Database

1. Open MySQL Command Line Client or MySQL Workbench
2. Run the following SQL command:

```sql
CREATE DATABASE doctor_db;
```

### Step 3: Run the Application

#### Using Command Line:
```bash
# Navigate to project directory
cd DoctorAppoint

# Restore dependencies
dotnet restore

# Run the application
dotnet run
```

#### Using Visual Studio:
1. Open `DoctorAppoint.csproj`
2. Press `F5` or click "Start Debugging"

### Step 4: Access the Application

1. **Backend API**: `https://localhost:7001` (or `http://localhost:5000`)
2. **Frontend**: `https://localhost:7001/index.html`
3. **Swagger Documentation**: `https://localhost:7001/swagger`

## 🎯 How to Use

### For Patients:
1. **Browse Doctors**: View all available doctors with their specializations
2. **Search Doctors**: Filter doctors by name or specialization
3. **Book Appointment**: Select a doctor and fill the booking form
4. **View Appointments**: See all your appointments with status

### For Administrators:
1. **Manage Appointments**: Update appointment status (Pending/Accepted/Rejected)
2. **Delete Appointments**: Remove unwanted appointments
3. **View All Data**: See all doctors and appointments

## 🔒 Security Notes

- This is a **demo application** with no authentication
- **No password hashing** implemented
- **CORS is set to allow all origins** (not recommended for production)
- **SQL injection protection** via Entity Framework parameterized queries

## 📦 Dependencies

### Backend NuGet Packages:
- `Microsoft.EntityFrameworkCore` (8.0.8)
- `Microsoft.EntityFrameworkCore.Design` (8.0.8)
- `Microsoft.EntityFrameworkCore.Tools` (8.0.8)
- `Pomelo.EntityFrameworkCore.MySql` (8.0.2)
- `Microsoft.AspNetCore.OpenApi` (8.0.8)
- `Swashbuckle.AspNetCore` (6.6.2)

### Frontend:
- Vanilla HTML5, CSS3, JavaScript (ES6+)
- No external frameworks or libraries
- Responsive design with CSS Grid and Flexbox

## 🐛 Troubleshooting

### Common Issues:

1. **Database Connection Error**:
   - Verify MySQL is running
   - Check password in `appsettings.json`
   - Ensure `doctor_db` database exists

2. **CORS Issues**:
   - Backend runs on HTTPS by default
   - Make sure frontend URL is correct in browser

3. **Port Conflicts**:
   - Change port in `launchSettings.json` if needed
   - Default ports: 7001 (HTTPS), 5000 (HTTP)

4. **Entity Framework Errors**:
   - Run `dotnet ef database update` if migrations exist
   - Delete and recreate database if schema issues occur

## 🔄 Database Migration (Optional)

If you want to use Entity Framework migrations instead of automatic database creation:

```bash
# Install EF tools (if not already installed)
dotnet tool install --global dotnet-ef

# Create initial migration
dotnet ef migrations add InitialCreate

# Apply migration to database
dotnet ef database update
```

## 📝 Sample Data

The application automatically seeds 5 sample doctors:

1. **Dr. John Smith** - Cardiologist (10 years experience)
2. **Dr. Sarah Johnson** - Dermatologist (8 years experience)
3. **Dr. Michael Brown** - Pediatrician (15 years experience)
4. **Dr. Emily Davis** - Orthopedic (12 years experience)
5. **Dr. Robert Wilson** - Neurologist (20 years experience)

## 🎨 UI Features

- **Modern card-based design** with hover effects
- **Responsive layout** for mobile and desktop
- **Color-coded appointment status** badges
- **Modal dialogs** for status updates
- **Loading states** and error messages
- **Form validation** and user feedback

## 🧪 Testing Guide

### Sample Login Credentials

The system comes with pre-configured test accounts:

#### � Patient Accounts
- **Email**: `john@patient.com` | **Password**: `password123`
- **Email**: `sarah@patient.com` | **Password**: `password123`

#### 👨‍⚕️ Doctor Accounts  
- **Email**: `drjohn@doctor.com` | **Password**: `password123` (Dr. John Smith - Cardiologist)
- **Email**: `drsarah@doctor.com` | **Password**: `password123` (Dr. Sarah Johnson - Dermatologist)
- **Email**: `drmichael@doctor.com` | **Password**: `password123` (Dr. Michael Brown - Pediatrician)

### Testing Workflow

#### 1. Patient Testing
1. Go to `http://localhost:5000/index.html`
2. Click "Get Started" → Login page
3. Select "Patient" role
4. Login with patient credentials
5. Browse doctors and book an appointment
6. View your appointments

#### 2. Doctor Testing
1. Go to `http://localhost:5000/index.html`
2. Click "Get Started" → Login page
3. Select "Doctor" role
4. Login with doctor credentials
5. View appointment requests
6. Accept or reject appointments

#### 3. New User Registration
1. Go to login page
2. Select role (Patient/Doctor)
3. Enter any email and password
4. System will auto-register new user
5. Redirect to appropriate dashboard

### API Endpoints Testing
Use Swagger UI at `http://localhost:5000/swagger` to test:
- `POST /api/auth/login` - User authentication
- `POST /api/users/register` - User registration
- `GET /api/doctors` - Get all doctors
- `POST /api/appointments/book` - Book appointment
- `PUT /api/appointments/{id}/status` - Update appointment status

## �🚀 Deployment Notes

For production deployment:

1. **Change CORS policy** to specific origins
2. **Implement proper authentication** (JWT)
3. **Add password hashing** for security
4. **Add input validation** and sanitization
5. **Use environment variables** for connection strings
6. **Enable HTTPS** with proper certificates
7. **Add logging** and monitoring
8. **Implement proper error handling**

## 📞 Support

This project is designed for educational purposes. For issues or questions:

1. Check the troubleshooting section above
2. Verify all prerequisites are installed
3. Ensure MySQL is properly configured
4. Test API endpoints using Swagger UI
5. Try the sample login credentials provided above

---

**Happy Coding! 🎉**
