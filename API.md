
# 📘 API Documentation

Welcome to the API documentation for your authentication service. This API includes user and admin registration, login, profile fetching, and password management features.

---

## 🔐 Authentication

Some routes require authentication via **Bearer Token**.

**Header Format:**
```http
Authorization: Bearer <your_token>
```

---

## 📋 Endpoints

### 🧍‍♂️ User Registration

**`POST /api/register`**

Registers a new user.

#### Request Body:
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "yourpassword"
}
```

#### Responses:
- `201 Created`: User created successfully.
- `200 OK`: User already exists or validation failed.
- `500 Internal Server Error`: Server error.

---

### 🔓 User Login

**`POST /api/login`**

Logs in a user if credentials are valid and email is verified.

#### Request Body:
```json
{
  "email": "john@example.com",
  "password": "yourpassword"
}
```

#### Responses:
- `201 Created`: Returns user info and token.
- `200 OK`: Incorrect password or email not verified.
- `404 Not Found`: User doesn’t exist.
- `500 Internal Server Error`: Server error.

---

### 👨‍💻 Admin Login

**`POST /api/admin/login`**

Logs in an admin using email and password.

#### Request Body:
```json
{
  "email": "admin@example.com",
  "password": "adminpassword"
}
```

#### Responses:
- `201 Created`: Token returned.
- `200 OK`: Incorrect password.
- `404 Not Found`: Invalid credentials.
- `500 Internal Server Error`: Server error.

---

### 🔐 Admin: Change Password

**`PUT /api/admin/change-password`**

Changes admin password (requires authentication).

#### Headers:
```http
Authorization: Bearer <admin_token>
```

#### Request Body:
```json
{
  "currentPassword": "oldpassword",
  "newPassword": "newsecurepassword"
}
```

#### Responses:
- `200 OK`: Password changed.
- `400 Bad Request`: Invalid admin ID.
- `401 Unauthorized`: Wrong current password.
- `500 Internal Server Error`: Server error.

---

### 👤 Get User Info

**`GET /api/user/info`**

Fetches basic user profile (name, email).

#### Headers:
```http
Authorization: Bearer <user_token>
```

#### Responses:
- `200 OK`: User profile returned.
- `404 Not Found`: User not found.
- `500 Internal Server Error`: Server error.

---

### 🛠 Create Default Admin

**`INTERNAL`**

This function is run internally on server start to create a default admin using environment variables:

```env
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=yourpassword
```

---

## ❌ Error Codes

| Code | Description               |
|------|---------------------------|
| 200  | Request successful but validation failed |
| 201  | Resource created          |
| 400  | Invalid input / ID        |
| 401  | Unauthorized              |
| 404  | Not found                 |
| 500  | Server error              |
