# Laravel Web Application

## Setup Instructions

### Prerequisites
- PHP 8.2 or higher
- Composer
- Node.js and npm
- MySQL database
- XAMPP (or similar local server)

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Laravel-Web-Application
   ```

2. **Install PHP dependencies**
   ```bash
   composer install
   ```

3. **Install Node.js dependencies**
   ```bash
   npm install
   ```

4. **Environment Setup**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Configure Database**
   
   Update the `.env` file with your database credentials:
   ```
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=laravel_web_application
   DB_USERNAME=root
   DB_PASSWORD=
   ```

6. **Run Migrations**
   ```bash
   php artisan migrate
   ```

7. **Seed the Database**
   ```bash
   php artisan db:seed --class=UserSeeder
   ```

8. **Build Frontend Assets**
   ```bash
   npm run build
   ```

9. **Start the Development Server**
   ```bash
   php artisan serve
   ```

   The application will be available at `http://localhost:8000`

---
## Screenshots

### Login Page
![Login Page](screenshots/login.png)

### Dashboard
![Dashboard](screenshots/dashboard.png)

---
## Sample Login Credentials

### Admin User
| Field    | Value              |
|----------|--------------------|
| Email    | admin@gmail.com    |
| Password | password           |

### Regular Users
The seeder creates 100 users with the following pattern:

| Username | Email               | Password |
|----------|---------------------|----------|
| user1    | user1@gmail.com     | password |
| user2    | user2@gmail.com     | password |
| user3    | user3@gmail.com     | password |
| ...      | ...                 | ...      |
| user100  | user100@gmail.com   | password |

**Example credentials:**
- Email: `user1@gmail.com` / Password: `password`
- Email: `user50@gmail.com` / Password: `password`
- Email: `user100@gmail.com` / Password: `password`

---

## Features
- User authentication (login/register)
- User profile management
- Dashboard

## Tech Stack
- Laravel 11
- Tailwind CSS
- Vite
- MySQL
