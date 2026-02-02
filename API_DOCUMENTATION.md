# API Documentation

## Authentication

The API uses Laravel Sanctum for authentication. After login or registration, you will receive a `token`. Include this token in the `Authorization` header for protected routes:

`Authorization: Bearer {token}`

---

## Endpoints

### 1. Register
`POST /api/register`

**Request Body:**
```json
{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password",
    "password_confirmation": "password"
}
```

**Response (201):**
```json
{
    "message": "User registered successfully",
    "user": { ... },
    "token": "..."
}
```

### 2. Login
`POST /api/login`

**Request Body:**
```json
{
    "email": "admin@example.com",
    "password": "password"
}
```

**Response (200):**
```json
{
    "message": "Login successful",
    "user": { ... },
    "token": "..."
}
```

### 3. List Users
`GET /api/users`
*(Requires Admin role)*

**Response (200):**
```json
{
    "data": [ ... ],
    "pagination": { ... }
}
```

### 4. Get User
`GET /api/users/{id}`

**Response (200):**
```json
{
    "data": { ... }
}
```

### 5. Create User
`POST /api/users`
*(Requires Admin role)*

**Request Body:**
```json
{
    "name": "New User",
    "email": "new@example.com",
    "password": "password",
    "role": "user"
}
```

### 6. Update User
`PUT /api/users/{id}`

**Request Body (Optional fields):**
```json
{
    "name": "Updated Name",
    "email": "updated@example.com",
    "password": "newpassword",
    "role": "admin"
}
```

### 7. Delete User
`DELETE /api/users/{id}`
*(Requires Admin role)*

---

## Roles
- `admin`: Full access to the system.
- `user`: Restricted access to their own data only.
