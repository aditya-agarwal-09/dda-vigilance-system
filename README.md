# DDA Vigilance System

A complaint management system for Delhi Development Authority (DDA) with registration and login functionality.

## Features
- User Registration
- Secure Login (password hashing)
- User Dashboard
- MySQL Database Integration

## Technologies Used
- **Frontend**: HTML, CSS, JavaScript
- **Backend**: PHP / ASP.NET Core
- **Database**: MySQL
- **Security**: BCrypt password hashing

## Setup Instructions

### PHP Version

1. Install XAMPP or similar (Apache + MySQL + PHP)
2. Create database:
```sql
   CREATE DATABASE dda_vigilance;
```
3. Import database structure (use MySQL Workbench)
4. Update database credentials in `submit_complaint.php` and `login_db.php`
5. Start Apache and MySQL
6. Access: `http://localhost/dda-vigilance-system/`

### ASP.NET Version

1. Install .NET 8 SDK
2. Run:
```bash
   dotnet restore
   dotnet ef database update
   dotnet run
```
3. Access: `https://localhost:7000/swagger`

## Project Structure
```
├── VigilanceCreation.html    # Registration form
├── login.html                 # Login page
├── dashboard.html            # User dashboard
├── submit_complaint.php      # Registration handler
├── login_db.php              # Login handler
└── logout.php                # Logout handler
```

## Security Features
- Password hashing with BCrypt
- SQL injection prevention (prepared statements)
- Session management
- Input validation

## Author
Your Name

## License
MIT License
