# Study Planner

## Description
Study Planner is a web application that helps students manage their subjects, tasks, and profile information.

## Technologies Used
- HTML
- CSS
- JavaScript
- AJAX
- PHP
- MySQL
- InfinityFree
- phpMyAdmin

## Features
- User registration
- User login and logout
- Dashboard with study statistics
- Add and delete subjects
- Add, complete, and delete tasks
- Update profile information
- Upload profile picture

## Main Pages
- `index.php` - Login page
- `register.php` - Registration page
- `dashboard.php` - Dashboard page
- `subjects.php` - Subjects page
- `tasks.php` - Tasks page
- `profile.php` - Profile page

## Database Setup
The project uses a MySQL database.
The database connection is in `config.php`.

## How to Run the Project Online
1. Upload the project files to the `htdocs` folder in InfinityFree.
2. Import `database.sql` into the MySQL database using phpMyAdmin.
3. Make sure `config.php` contains the correct database connection.
4. Open the project link in the browser:
http://studyplanner.infinityfree.me/

## How to Run Locally
1. Install XAMPP.
2. Start Apache and MySQL.
3. Copy the project folder to the `htdocs` folder.
4. Import `database.sql`.
5. Update `config.php` with local database settings.
6. Open the project in the browser.

Example:
http://localhost/study_planner_project/index.php

## Dependencies
No external packages are required.

The project needs:
- PHP server
- MySQL database
- phpMyAdmin
- Web browser