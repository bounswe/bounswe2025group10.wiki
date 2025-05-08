# API Endpoints Documentation

Base URL: `https://134-209-253-215.sslip.io`

## Authentication Endpoints

### 1. Sign Up
- **URL**: `/signup/`
- **Method**: `POST`
- **Description**: Register a new user
- **Request Body**:
```json
{
    "email": "test_user@gmail.com",
    "username": "test",
    "password": "123456789"
}
```
- **Success Response** (201 Created):
```json
{
    "message": "User created successfully.",
     "data": {
	"email": "test_user@gmail.com",
	"username": "test"
	}
}
```
- **Error Response** (400 Bad Request):
```json
{
    "username": ["Email already exists."]
}

```

- **Error Response** (400 Bad Request):
```json
{
    "email": ["Username already exists"]
}

```



### 2. Login
- **URL**: `/login/`
- **Method**: `POST`
- **Description**: Authenticate user and get tokens
- **Request Body**:
```json
{
    "email": "test_user@gmail.com",
    "password": "123456789"
}
```
- **Success Response** (200 OK):
```json
{
    "message": "Login successful.",
    "token": {
        "access": "your_access_token_here",
        "refresh": "your_refresh_token_here"
        "isAdmin": True or False   // True is user is admin
    }
}
```
- **Error Response** (401 Unauthorized):
```json
{
    "error": "Invalid credentials!"
}
```

### 3. Server Status
- **URL**: `/status/`
- **Method**: `GET`
- **Description**: Check if server is running
- **No Request Body Required**
- **Success Response** (200 OK):
```json
{
    "status": "Server is running"
}
```

### 4. User Info (Protected)
- **URL**: `/me/`
- **Method**: `GET`
- **Description**: Get authenticated user information
- **Headers Required**: 
```
Authorization: Bearer <access_token>
```
- **Success Response** (200 OK):
```json
{
    "username": "testuser",
    "is_authenticated": true
}
```
- **Error Response** (401 Unauthorized):
```json
{
    "detail": "Authentication credentials were not provided."
}
```

## Notes
- All tokens are JWT tokens with a 100-year lifespan
- User info end point is temporary, it is created only to check whether jwt tokens work.
- Only `/signup/`, `/login/`, and `/status/` endpoints are publicly accessible