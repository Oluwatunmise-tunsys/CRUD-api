# Laravel Users CRUD API

A production-ready RESTful API for User Management built with Laravel 11 and Sanctum. This project demonstrates backend best practices, including authentication, role-based authorization, and clean architecture.

## Features

- **Authentication**: Secure login and registration using Laravel Sanctum.
- **Authorization**: Role-based access control (Admin vs. User).
- **CRUD Operations**: Complete user management (Create, Read, Update, Delete).
- **Validation**: Robust input validation using Form Requests.
- **Pagination**: Paginated user listings for performance.
- **Security**: Password hashing and token-based security.

## Tech Stack

- **Framework**: Laravel 11
- **Authentication**: Laravel Sanctum
- **Database**: SQLite (default)
- **Language**: PHP 8.2+

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/laravel-users-crud-api.git
   cd laravel-users-crud-api
   ```

2. **Install dependencies**:
   ```bash
   composer install
   ```

3. **Setup environment**:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Run migrations and seeders**:
   ```bash
   touch database/database.sqlite
   php artisan migrate --seed
   ```

5. **Start the server**:
   ```bash
   php artisan serve
   ```

## API Endpoints

### Auth
- `POST /api/register`: Register a new user.
- `POST /api/login`: Login and receive an API token.
- `POST /api/logout`: Revoke the current API token.

### Users
- `GET /api/users`: List all users (Admin only).
- `GET /api/users/{id}`: View a user profile.
- `POST /api/users`: Create a new user (Admin only).
- `PUT /api/users/{id}`: Update a user profile.
- `DELETE /api/users/{id}`: Delete a user (Admin only).

## Authorization Rules

- **Admins**: Can perform all actions on all users.
- **Users**: Can only view and update their own profiles. They cannot list all users or delete accounts.

## License

MIT
