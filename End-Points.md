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

### 5. Get Most Recent 3 Tips
- **URL**: `/api/tips`
- **Method**: `GET`
- **Description**: Gets the most recent 3 tips from database
- **Success Response** (200 OK):
```json
{
	"message": "Recent tips retrieved successfully",
	"data": [
		{
			"id": 5,
			"text": "Fix and repair items when possible instead of replacing them.",
			"like_count": 0,
			"dislike_count": 0
		},
		{
			"id": 4,
			"text": "Donate or sell items you no longer need instead of throwing them away.",
			"like_count": 0,
			"dislike_count": 0
		},
		{
			"id": 3,
			"text": "Choose products with minimal packaging or recyclable packaging when shopping.",
			"like_count": 0,
			"dislike_count": 0
		}
	]
}
```
- **Error Response** (500 Internal Server Error):

### 6. Create waste
- **URL**: `/api/waste/`
- **Method**: `POST`
- **Description**: Creates a waste entry for the user
- **Headers Required**: 
```
Authorization: Bearer <access_token>
```
- **Request Body**:
```json
{
    "waste_type": "PLASTIC",
    "amount": "2"
}
```
- **Success Response** (200 OK):
```json
{
	"message": "Waste recorded successfully",
	"data": {
		"id": 1,
		"type": "PLASTIC",
		"amount": 2,
		"date": "2025-05-08T15:49:23.366204Z" // Current date should be here
	}
}
}
```
- **Error Response** (401 Unauthorized):
- **Error Response** (500 Internal Server Error):


### 7. Get Wastes for chart
- **URL**: `/api/waste/get`
- **Method**: `Get`
- **Description**: Gets the total recycled waste for user
- **Success Response** (200 OK):
```json
{
	"message": "User wastes retrieved successfully",
	"data": [
		{
			"waste_type": "PLASTIC",
			"total_amount": 2,
		},
		{
			"waste_type": "PAPER",
			"total_amount": 0,
		},
		{
			"waste_type": "GLASS",
			"total_amount": 0,
		},
		{
			"waste_type": "METAL",
			"total_amount": 0,
		}
	]
}
```
- **Error Response** (401 Unauthorized):
- **Error Response** (500 Internal Server Error)

## Notes
- All tokens are JWT tokens with a 100-year lifespan
- User info end point is temporary, it is created only to check whether jwt tokens work.
- Only `/signup/`, `/login/`, and `/status/` endpoints are publicly accessible