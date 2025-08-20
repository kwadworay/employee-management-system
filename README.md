# Leave Management System

A web-based application that automates employee leave requests, approvals, and tracking. 
Built for efficient HR management and workflow automation.

## Features
- Employee leave requests and approvals
- Role-based access (Admin, Employee)
- Leave balance tracking
- Reports and history logs

## Technologies
- Frontend: HTML, CSS, JS
- Backend: PHP
- Database: MySQL

## Installation
1. Clone the repo:
   ```bash
   git clone https://github.com/<kwadworay>/leave-management-system.git

   Move project files to your local server (e.g., htdocs for XAMPP, or www for WAMP).

Create a MySQL database

Open phpMyAdmin

Create a new database (e.g., leave_system)

Import the provided SQL file (if included in the repo).

Configure database connection

Update config.php (or similar file) with your database details:
$servername = "localhost";
$username   = "root";     // or your MySQL username
$password   = "";         // your MySQL password
$dbname     = "leave_system";

Run the project

Start Apache & MySQL from XAMPP/WAMP

Open in browser:
http://localhost/leave-management-system/

