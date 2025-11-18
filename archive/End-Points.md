

# API Endpoints Documentation

**Base URL:**  
```  
https://209-38-114-201.sslip.io/
```

# Admin User For Test
We will use this admin user for testing our application
```json
  {
      "email": "admin@example.com",
      "password": "admin123"
  }
  ```


## 📋 Authentication Endpoints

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
- **Error Responses** (400 Bad Request):
  ```json
  {
      "username": ["Email already exists."]
  }
  ```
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
          "refresh": "your_refresh_token_here",
          "isAdmin": "True or False"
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
      "id": 2,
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

## Upload Profile Picture

**Endpoint**

```
POST /api/profile/profile-picture/
```

**Permissions**  
Any authenticated user.

**Headers**

```http
Authorization: Token <your_token>
Content-Type: multipart/form-data
```

**Request**

| Field | Type | Required | Description              |
| ----- | ---- | -------- | ------------------------ |
| image | file | yes      | JPEG/PNG image to upload |

**Success Response**

* **Status**: `200 OK`  
* **Body**:
  ```json
  {
    "message": "Profile picture uploaded successfully.",
    "url": "/media/users/123/profile.jpg"
  }
  ```

**Error Responses**

* `400 Bad Request` – missing file or invalid type
  ```json
  { "error": "No image file provided" }
  ```
  ```json
  { "error": "Invalid file type. Only JPEG and PNG files are allowed." }
  ```

## Get or Update User Bio

### GET user bio

**Endpoint**

```
GET /api/profile/<username>/bio/
```

**Permissions**  
Public.

**Response**

* **Status**: `200 OK`  
* **Body**:
  ```json
  {
    "username": "johndoe",
    "bio": "Lifelong learner and backend dev."
  }
  ```
* **404 Not Found**
  ```json
  { "error": "User not found." }
  ```

### PUT update bio

**Endpoint**

```
PUT /api/profile/<username>/bio/
```

**Permissions**  
Must be the authenticated owner.

**Headers**

```http
Authorization: Token <your_token>
Content-Type: application/json
```

**Request Body**

```json
{
  "bio": "New bio text goes here."
}
```

**Success Response**

* **Status**: `200 OK`  
* **Body**:
  ```json
  {
    "message": "Bio updated successfully.",
    "bio": "New bio text goes here."
  }
  ```

**Error Responses**

* `401 Unauthorized`
  ```json
  { "error": "Authentication required." }
  ```
* `403 Forbidden`
  ```json
  { "error": "Permission denied." }
  ```
* `400 Bad Request`
  ```json
  { "error": "No bio provided." }
  ```
* `404 Not Found`
  ```json
  { "error": "User not found." }
  ```

## Download Public Profile Picture

**Endpoint**

```
GET /api/profile/<username>/picture/
```

**Permissions**  
Public.

**Response**

* **Status**: `200 OK`  
* **Headers**:
  * `Content-Type: image/jpeg`
  * `Content-Disposition: attachment; filename="profile.jpg"`

* **404 Not Found**
  ```json
  { "error": "User not found." }
  ```
  ```json
  { "error": "No profile picture found." }
  ```
  ```json
  { "error": "Profile picture not found on server." }
  ```

## 👤 User Profile Endpoints

### 1. Get or Update User Bio
- **URL**  
  - `GET  /api/profile/<username>/bio/`  
  - `PUT  /api/profile/<username>/bio/`
- **Permissions**  
  - `GET`: Public  
  - `PUT`: Owner only  
- **Headers (for PUT only)**
  ```http
  Authorization: Bearer <access_token>
  ```
- **Path Parameters**

  | Name      | Type   | Description                        |
  |-----------|--------|------------------------------------|
  | `username`| string | The username whose bio to fetch or update |

- **Request Body (PUT)**
  ```json
  {
      "bio": "Your new bio text here"
  }
  ```

- **Success Responses**

  * **GET** (200 OK)
    ```json
    {
      "username": "alice",
      "bio": "Loves hiking and Python."
    }
    ```
  * **PUT** (200 OK)
    ```json
    {
      "message": "Bio updated successfully.",
      "bio": "Loves hiking and Python."
    }
    ```

- **Error Responses**

  * 400 Bad Request
    ```json
    { "error": "No bio provided." }
    ```
  * 401 Unauthorized
    ```json
    { "error": "Authentication required." }
    ```
  * 403 Forbidden
    ```json
    { "error": "Permission denied." }
    ```
  * 404 Not Found
    ```json
    { "error": "User not found." }
    ```

### 2. Download Public Profile Picture
- **URL**
  ```
  GET  /api/profile/<username>/picture/
  ```
- **Permissions**
  Public
- **Path Parameters**

  | Name       | Type   | Description                            |
  | ---------- | ------ | -------------------------------------- |
  | `username` | string | The username whose picture to download |

- **Success Response** (200 OK)  
  Streams back the image file with headers:
  ```
  Content-Type: <image mime-type>
  Content-Disposition: attachment; filename="<original_filename>"
  ```

- **Error Responses**

  * 404 Not Found
    ```json
    { "error": "User not found." }
    ```
    ```json
    { "error": "No profile picture found." }
    ```
    ```json
    { "error": "Profile picture not found on server." }
    ```

## 🔧 Tips & Waste Endpoints

### 1. Get Most Recent 3 Tips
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
              "dislike_count": 0,
              "is_user_liked": false,
              "is_user_disliked": false
          },
          {
              "id": 4,
              "text": "Donate or sell items you no longer need instead of throwing them away.",
              "like_count": 0,
              "dislike_count": 0,
              "is_user_liked": false,
              "is_user_disliked": false
          },
          {
              "id": 3,
              "text": "Choose products with minimal packaging or recyclable packaging when shopping.",
              "like_count": 0,
              "dislike_count": 0,
              "is_user_liked": false,
              "is_user_disliked": false
          }
      ]
  }
  ```
- **Error Response** (500 Internal Server Error)

### 2. Create Waste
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
          "date": "2025-05-08T15:49:23.366204Z"
      }
  }
  ```
- **Error Responses**  
  - 401 Unauthorized  
  - 500 Internal Server Error  

### 3. Get Wastes for Chart
- **URL**: `/api/waste/get`  
- **Method**: `GET`  
- **Description**: Gets the total recycled waste for user  
- **Success Response** (200 OK):
  ```json
  {
      "message": "User wastes retrieved successfully",
      "data": [
          {
              "waste_type": "PLASTIC",
              "total_amount": 2
          },
          {
              "waste_type": "PAPER",
              "total_amount": 0
          },
          {
              "waste_type": "GLASS",
              "total_amount": 0
          },
          {
              "waste_type": "METAL",
              "total_amount": 0
          }
      ]

  ```
- **Error Responses**  
  - 401 Unauthorized  
  - 500 Internal Server Error  

### 4. Get Waste Leaderboard
- **URL**: `/api/waste/leaderboard/`  
- **Method**: `GET`  
- **Description**: Retrieve top 10 users with the most points  
- **Success Response** (200 OK):
  ```json
  {
      "message": "Leaderboard retrieved successfully",
      "data": [
          {
              "username": "user1",
              "points": 150
          },
          {
              "username": "user2",
              "points": 140
          }
          // … up to 10 users
      ]
  }
  ```
  
- **Error Responses**  
- - 400 Bad Request
  - 401 Unauthorized  
  - 500 Internal Server Error  
- **Error Response** (500 Internal Server Error)

### 5. Get All Tips
- **URL**: `api/tips/all/`  
- **Method**: `GET`  
- **Description**: Retreive all tips  and if the current user liked or disliked the tips
- **Success Response** (200 OK):
  ```json
  {
      'message': 'Tips retrieved successfully',
      "data": [
	{
			"id": 2,
			"title": "Water Conservation",
			"description": "Turn off the tap while brushing your teeth. This simple action can save up to 8 gallons of water per day!",
			"like_count": 38,
			"dislike_count": 1,
			"is_user_liked": true,
			"is_user_disliked": false
			
		},
		{
			"id": 1,
			"title": "Reusable Shopping Bags",
			"description": "Bring your own reusable bags when shopping to reduce plastic waste. Keep them in your car or by the door so you don't forget them!",
			"like_count": 42,
			"dislike_count": 2
			"is_user_liked": false,
			"is_user_disliked": true
		}
	] 
  }
  ```

### 6. Create Tip
- **URL**: `/api/tips/create/`  
- **Method**: `POST`  
- **Description**: A user creates a tip
- **Headers Required**:
```
Authorization: Bearer <access_token>
```
- **Request Body**:
  ```json
  {
    "title": "Eco-friendly Transportation",
    "description": "Use public transportation, bike, or walk whenever possible to reduce carbon emissions."
}
  ```
- **Success Response** (200 OK):
  ```json
  {
    "message": "Tip created successfully",
    "data": {
        "id": 6,
        "title": "Eco-friendly Transportation",
        "description": "Use public transportation, bike, or walk whenever possible to reduce carbon emissions.",
        "like_count": 0,
        "dislike_count": 0
    }
}
  ```
- **Error Responses**:
 * 401 Unauthorized
 * 400 Bad Request
 * 500 Internal Server Error

### 7. Like Tip
- **URL**: `api/tips/<int:tip_id>/like/`  
- **Method**: `POST`  
- **Description**: A user likes a tip
- **Headers Required**:
```
Authorization: Bearer <access_token>
```
- **Success Response** (200 OK):
  ```json
  {
    "message": "Tip liked successfully",
    "data": {
        "id": 5,
        "title": "Repair Items",
        "description": "Fix and repair items when possible instead of replacing them.",
        "like_count": 1,
        "dislike_count": 0,
        "is_user_liked": true,
		"is_user_disliked": false,
    }
}
  ```
- **Error Responses**:
 * 401 Unauthorized
 * 400 Bad Request
 * 500 Internal Server Error
  ```
- **Error Responses**:
 * 401 Unauthorized
 * 400 Bad Request
 * 500 Internal Server Error

### 8. Dislike Tip
- **URL**: `api/tips/<int:tip_id>/dislike/`  
- **Method**: `POST`  
- **Description**: A user dislikes a tip
- **Headers Required**:
```
Authorization: Bearer <access_token>
```
- **Success Response** (200 OK):
  ```json
  {
    "message": "Tip disliked successfully",
    "data": {
        "id": 5,
        "title": "Repair Items",
        "description": "Fix and repair items when possible instead of replacing them.",
        "like_count": 0,
        "dislike_count": 1,
        "is_user_liked": false,
		"is_user_disliked": true
    }
}
  ```
- **Error Responses**:
 * 401 Unauthorized
 * 400 Bad Request
 * 500 Internal Server Error


## Report System: Posting and Moderation API

> **Authentication required:** All users can post reports, but post moderation endpoints require admin privileges.  
> Use `Authorization: Bearer <access_token>` in the request headers for admin endpoints.

### POST `/api/<string:content_type>/<int:object_id>/report/`

- **Description:** Submit a report for a specific media item (post, comment, challenge, or tip).  
- **Authentication required:** No. All users can submit reports.  
- **Path Parameters**:
  - `content_type` (string): Type of the content to report. Valid values: `post`, `comment`, `challenge`, `tip`
  - `object_id` (int): ID of the specific media item to report

- **Request Body**:
  ```json
  {
      "reason": "INAPPROPRIATE",  // or "SPAM", "HARASSMENT", etc.
      "description": "This content violates community guidelines."
  }
  ```

- **Fields**:
  - `reason` (string, required): Predefined reason for reporting. Allowed values: `SPAM`, `INAPPROPRIATE`, `OTHER`
  - `description` (string, optional): Additional information or context provided by the user

- **Success Response** (201 Created):
  ```json
  {
      "detail": "Report submitted successfully.",
      "report_id": 15
  }
  ```

- **Error Responses**:
  - (400 Bad Request):
    ```json
    {
        "detail": "Invalid content type."
    }
    ```
  - (404 Not Found):
    ```json
    {
        "detail": "Content not found."
    }
    ```

### GET `/api/admin/reports/`
- **Description:** Retrieve a paginated list of all reported media (posts, comments, challenges, tips).  
- **Query Parameters**:
  - `type` (string): Filter by media type: `post`, `comment`, `challenge`, `tip`  
  - `reporter_id` (int): Filter by the user ID of the reporter  
  - `page` (int): Page number for pagination  
  - `page_size` (int): Number of results per page (max: 100)  
- **Response** (200 OK):
  ```json
  {
      "count": 2,
      "results": [
          {
              "id": 1,
              "reporter": "username1",
              "reason": "INAPPROPRIATE",
              "description": "This post is offensive",
              "date_reported": "2025-05-09T14:23:00Z",
              "content_type": "posts",
              "object_id": 42,
              "content": {
                  "id": 42,
                  "text": "Sample post text",
                  "image": null,
                  "creator_id": 10,
                  "date": "2025-05-08T10:00:00Z"
              }
          }
      ]
  }
  ```

### GET `/api/admin/reports/<int:pk>/`
- **Description:** Retrieve a specific report by its ID.  
- **Path Parameters**:
  - `pk` (int): ID of the report  
- **Response** (200 OK):
  ```json
  {
      "id": 1,
      "reporter": "username1",
      "reason": "SPAM",
      "description": "Looks like spam",
      "date_reported": "2025-05-09T14:23:00Z",
      "content_type": "comments",
      "object_id": 88,
      "content": {
          "id": 88,
          "content": "Click here to win!",
          "author_id": 13,
          "post_id": 21,
          "date": "2025-05-08T12:00:00Z"
      }
  }
  ```

### POST `/api/admin/reports/<int:pk>/moderate/`
- **Description:** Take moderation action on a reported media item or its creator.  
- **Path Parameters**:
  - `pk` (int): ID of the report  
- **Request Body**:
  ```json
  {
      "action": "delete_media"  // or "ban_user", or "ignore"
  }
  ```
- **Available Actions**:
  | Action         | Effect                                                           |
  |----------------|------------------------------------------------------------------|
  | `delete_media` | Deletes the reported content (post, comment, tip, or challenge)  |
  | `ban_user`     | Deactivates the user who created the content                     |
  | `ignore`       | Marks the report as resolved with no action taken                |
- **Success Responses** (200 OK):
  ```json
  { "detail": "Media deleted." }
  ```
  ```json
  { "detail": "User 13 deactivated." }
  ```
  ```json
  { "detail": "Report marked as resolved – no action taken." }
  ```
- **Error Response** (400 Bad Request):
  ```json
  {
      "detail": "Unable to determine media owner."
  }
  ```

---

## 🚩 Challenges API Endpoints

### 1. List and Create Challenges
- **Endpoint**: `/api/challenges/`  
- **Methods**: `GET`, `POST`

#### GET `/api/challenges/`
- **Description**: Retrieve a list of challenges.  
- **Permissions**:
  - Unauthenticated users: Can view only public challenges.  
  - Authenticated users: Can view public challenges and their own private challenges.  
- **Response**:
  ```json
  [
      {
          "id": 1,
          "title": "Public Challenge",
          "description": "This is a public challenge.",
          "target_amount": null,
          "current_progress": null,
          "is_public": true,
          "reward": null,
          "creator": 1
      },
      {
          "id": 2,
          "title": "Private Challenge",
          "description": "This is a private challenge.",
          "target_amount": null,
          "current_progress": null,
          "is_public": false,
          "reward": null,
          "creator": 1
      }
  ]
  ```

#### POST `/api/challenges/`
- **Description**: Create a new challenge.  
- **Permissions**: Only authenticated users can create challenges.  
- **Request Body**:
  ```json
  {
      "title": "New Challenge",
      "description": "This is a new challenge.",
      "target_amount": "120.89",
      "is_public": true
  }
  ```
- **Response**:
  ```json
  {
      "id": 3,
      "title": "New Challenge",
      "description": "This is a new challenge.",
      "target_amount": 120.89,
      "current_progress": null,
      "is_public": true,
      "creator": 1
  }
  ```

### 2. Update a Challenge
- **Endpoint**: `/api/challenges/<id>/update/`  
- **Method**: `PUT`  
- **Description**: Update an existing challenge.  
- **Permissions**:
  - Public challenges: Can only be updated by admins.  
  - Private challenges: Can only be updated by their creator.  
- **Request Body**:
  ```json
  {
      "title": "Updated Challenge Title"
  }
  ```
- **Response**:
  ```json
  {
      "id": 1,
      "title": "Updated Challenge Title",
      "description": "This is a public challenge.",
      "target_amount": null,
      "current_progress": null,
      "is_public": true,
      "reward": null,
      "creator": 1
  }
  ```

### 3. Delete a Challenge
- **Endpoint**: `/api/challenges/<id>/delete/`  
- **Method**: `DELETE`  
- **Description**: Delete an existing challenge.  
- **Permissions**:
  - Public challenges: Can only be deleted by admins.  
  - Private challenges: Can only be deleted by their creator.  

### 4. Participate in a Challenge
- **Endpoint**: `/api/challenges/participate/`  
- **Method**: `POST`  
- **Description**: Allow a user to participate in a challenge.
- **Permissions**:
  - Only authenticated users can participate in challenges.
  - Users can only join public challenges or their own private challenges.
- **Request Body**:
  ```json
  {
    "challenge": 1
  }
  ```
- **Response**:
  ```json
  {
    "challenge": 1,
    "joined_date": "2025-05-12T12:34:56Z"
  }
  ```
- **Error Responses**:
  - `400 Bad Request`: If the user tries to join a private challenge they don't own or if they are already participating.
  - `403 Forbidden`: If the user is not authenticated.

### 5. View Enrolled Challenges
- **Endpoint**: `/api/challenges/enrolled/`  
- **Method**: `GET`  
- **Description**: Retrieve a list of challenges the user is currently enrolled in.
- **Permissions**:
  - Only authenticated users can view their enrolled challenges.
- **Response**:
  ```json
  [
    {
      "challenge": 1,
      "joined_date": "2025-05-12T12:34:56Z"
    }
  ]
  ```
- **Error Responses**:
  - `403 Forbidden`: If the user is not authenticated.


## 📩 Posts and Comments Endpoints

### 1. Create Post
- **URL**: `/api/posts/create/`  
- **Method**: `POST`  
- **Description**: A user creates a post  
- **Headers Required**:
    ```
    Authorization: Bearer <access_token>
    ```
- **Request Body**:
    ```json
    {
      "text": "This is my first post about recycling!",
      "image": "base64_encoded_image_or_url"
    }
    ```
- **Success Response** (200 OK):
    ```json
    {
      "message": "Post created successfully",
      "data": {
        "id": 1,
        "text": "This is my first post about recycling!",
        "image": "path_to_image.jpg",
        "date": "2025-05-13T14:22:31.123456Z",
        "like_count": 0,
        "dislike_count": 0
      }
    }
    ```
- **Error Responses**:
  - 401 Unauthorized  
  - 400 Bad Request  
  - 500 Internal Server Error  

### 2. Get All Posts
- **URL**: `/api/posts/all/`  
- **Method**: `GET`  
- **Description**: Retrieve all posts  
- **Success Response** (200 OK):
    ```json
    {
      "message": "Posts retrieved successfully",
      "data": [
        {
          "id": 3,
          "text": "Just recycled 5kg of paper today!",
          "image": null,
          "date": "2025-05-13T16:30:45.123456Z",
          "like_count": 5,
          "dislike_count": 0,
          "creator": "username2",
          'is_user_liked': true,
          'is_user_disliked':false
        },
        {
          "id": 2,
          "text": "Check out my recycling project",
          "image": "path_to_image.jpg",
          "date": "2025-05-13T15:20:10.123456Z",
          "like_count": 10,
          "dislike_count": 2,
          "creator": "username1"
          'is_user_liked': true,
          'is_user_disliked':false
        }
      ]
    }
    ```
- **Error Responses**:
  - 500 Internal Server Error  

### 3. Get Post Detail
- **URL**: `/api/posts/<int:post_id>/`  
- **Method**: `GET`  
- **Description**: Retrieve all data of a post  
- **Success Response** (200 OK):
    ```json
    {
      "message": "Post retrieved successfully",
      "data": {
        "id": 2,
        "text": "Check out my recycling project",
        "image": "path_to_image.jpg",
        "date": "2025-05-13T15:20:10.123456Z",
        "like_count": 10,
        "dislike_count": 2,
        "creator": "username1",
        "comments": [
          {
            "id": 1,
            "content": "Great project!",
            "author": "username3",
            "date": "2025-05-13T15:25:10.123456Z"
          }
        ],
        "user_reaction": "LIKE"
      }
    }
    ```
- **Error Responses**:
  - 500 Internal Server Error  

### 4. Get Current User’s Posts
- **URL**: `/api/posts/user/`  
- **Method**: `GET`  
- **Description**: Retrieve all posts by the current user  
- **Headers Required**:
    ```
    Authorization: Bearer <access_token>
    ```
- **Success Response** (200 OK):
    ```json
    {
      "message": "User posts retrieved successfully",
      "data": [
        {
          "id": 2,
          "text": "Check out my recycling project",
          "image": "path_to_image.jpg",
          "date": "2025-05-13T15:20:10.123456Z",
          "like_count": 10,
          "dislike_count": 2,
        }
      ]
    }
    ```
- **Error Responses**:
  - 401 Unauthorized  
  - 500 Internal Server Error  

### 5. Like Post
- **URL**: `/api/posts/<int:post_id>/like/`  
- **Method**: `POST`  
- **Description**: A user likes a post  
- **Headers Required**:
    ```
    Authorization: Bearer <access_token>
    ```
- **Success Response** (200 OK):
    ```json
    {
      "message": "Post liked successfully",
      "data": {
        "post_id": 2,
        "like_count": 11
      }
    }
    ```
- **Error Responses**:
  - 401 Unauthorized  
  - 500 Internal Server Error  


### 5. Get the top 5 most liked posts
- **URL**: `/api/posts/top-liked/`  
- **Method**: `GET`  
- **Description**:Gives the top liked 5 posts  
- **Headers Required**:
    ```
    Authorization: Bearer <access_token>
    ```
- **Success Response** (200 OK):
    ```json
    {
      "message": "Top liked posts retrieved successfully",
      "data": {
        "post_id": 2,
        "like_count": 11
      }
      ... 
    }
    ```
- **Error Responses**:
  - 401 Unauthorized  
  - 500 Internal Server Error  


### 6. Dislike Post
- **URL**: `/api/posts/<int:post_id>/dislike/`  
- **Method**: `POST`  
- **Description**: A user dislikes a post  
- **Headers Required**:
    ```
    Authorization: Bearer <access_token>
    ```
- **Success Response** (200 OK):
    ```json
    {
      "message": "Post disliked successfully",
      "data": {
        "post_id": 2,
        "dislike_count": 1
      }
    }
    ```
- **Error Responses**:
  - 401 Unauthorized  
  - 500 Internal Server Error  

### 7. Get User Reaction
- **URL**: `/api/posts/<int:post_id>/reaction/`  
- **Method**: `GET`  
- **Description**: Get a user's reaction to a post  
- **Headers Required**:
    ```
    Authorization: Bearer <access_token>
    ```
- **Success Response** (200 OK):
    ```json
    {
      "message": "User reaction retrieved successfully",
      "data": {
        "reaction_type": "LIKE"
      }
    }
    ```
- **Error Responses**:
  - 401 Unauthorized  
  - 500 Internal Server Error  

### 8. Save Post
- **URL**: `/api/posts/<int:post_id>/save/`  
- **Method**: `POST`  
- **Description**: A user saves a post  
- **Headers Required**:
    ```
    Authorization: Bearer <access_token>
    ```
- **Success Response** (200 OK):
    ```json
    {
      "message": "Post saved successfully",
      "data": {
        "post_id": 2,
        "date_saved": "2025-05-13T16:45:22.123456Z"
      }
    }
    ```
- **Error Responses**:
  - 401 Unauthorized  
  - 500 Internal Server Error  

### 9. Unsave Post
- **URL**: `/api/posts/<int:post_id>/unsave/`  
- **Method**: `POST`  
- **Description**: A user unsaves a post  
- **Headers Required**:
    ```
    Authorization: Bearer <access_token>
    ```
- **Success Response** (200 OK):
    ```json
    {
      "message": "Post removed from saved posts",
      "data": {
        "post_id": 2
      }
    }
    ```
- **Error Responses**:
  - 401 Unauthorized  
  - 500 Internal Server Error  

### 10. Get Saved Posts
- **URL**: `/api/posts/saved/`  
- **Method**: `GET`  
- **Description**: Get saved posts of a user  
- **Headers Required**:
    ```
    Authorization: Bearer <access_token>
    ```
- **Success Response** (200 OK):
    ```json
    {
      "message": "Saved posts retrieved successfully",
      "data": [
        {
          "id": 3,
          "text": "Just recycled 5kg of paper today!",
          "image": null,
          "date": "2025-05-13T16:30:45.123456Z",
          "like_count": 5,
          "dislike_count": 0,
          "creator": "username2",
          "date_saved": "2025-05-13T16:35:12.123456Z"
        }
      ]
    }
    ```
- **Error Responses**:
  - 401 Unauthorized  
  - 500 Internal Server Error  

### 11. Get Post Comments
- **URL**: `/api/posts/<int:post_id>/comments/`  
- **Method**: `GET`  
- **Description**: Get a specific post's comments  
- **Success Response** (200 OK):
    ```json
    {
      "message": "Comments retrieved successfully",
      "data": [
        {
          "id": 1,
          "content": "Great project!",
          "author": "username3",
          "date": "2025-05-13T15:25:10.123456Z"
        },
        {
          "id": 2,
          "content": "I'm inspired to start recycling too!",
          "author": "username4",
          "date": "2025-05-13T15:30:22.123456Z"
        }
      ]
    }
    ```
- **Error Responses**:
  - 500 Internal Server Error  

### 12. Create Comment
- **URL**: `/api/posts/<int:post_id>/comments/create/`  
- **Method**: `POST`  
- **Description**: A user creates a comment on a post  
- **Headers Required**:
    ```
    Authorization: Bearer <access_token>
    ```
- **Request Body**:
    ```json
    {
      "content": "This is my comment on your post!"
    }
    ```
- **Success Response** (200 OK):
    ```json
    {
      "message": "Comment created successfully",
      "data": {
        "id": 3,
        "content": "This is my comment on your post!",
        "post": 2,
        "author": "username5",
        "date": "2025-05-13T17:05:30.123456Z"
      }
    }
    ```
- **Error Responses**:
  - 400 Bad Request  
  - 401 Unauthorized  
  - 500 Internal Server Error  

## Achievement End Points
 
### 1. Get Current User's Achievements
- **URL**: `api/achievements/`  
- **Method**: `GET`  
- **Description**: Get current user's achievements  
- **Headers Required**:
    ```
    Authorization: Bearer <access_token>
    ```
- **Success Response** (200 OK):
    ```json
    {
  "message": "User achievements retrieved successfully",
  "data": {
    "username": "current_username",
    "achievements": [
      {
        "id": 1,
        "achievement": {
          "id": 1,
          "title": "Recycling Champion",
          "description": "Recycled over 10kg of waste",
          "icon": "recycling_icon.png"
        },
        "earned_at": "2025-05-14T22:26:20Z"
      },
      {
        "id": 2,
        "achievement": {
          "id": 2,
          "title": "Earth Saver",
          "description": "Completed first challenge",
          "icon": "earth_icon.png"
        },
        "earned_at": "2025-05-10T15:30:45Z"
      }
    ]
  }
}
    ```
- **Error Responses**:
  - 400 Bad Request  
  - 401 Unauthorized  
  - 500 Internal Server Error 

### 2. Get a Specific User's Achievements
- **URL**: `api/achievements/<str:username>/`  
- **Method**: `GET`  
- **Description**: Get a user's achievements  
- **Headers Required**:
    ```
    Authorization: Bearer <access_token>
    ```
- **Success Response** (200 OK):
    ```json
    {
  "message": "User achievements retrieved successfully",
  "data": {
    "username": "requested_username",
    "achievements": [
      {
        "id": 3,
        "achievement": {
          "id": 3,
          "title": "Paper Saver",
          "description": "Recycled over 5kg of paper",
          "icon": "paper_icon.png"
        },
        "earned_at": "2025-05-12T14:20:10Z"
      }
    ]
  }
}
    ```
- **Error Responses**:
  - 400 Bad Request  
  - 401 Unauthorized  
  - 500 Internal Server Error 

## 🎯 Trivia API

### 1. Get a Random Trivia Question
- **URL**: `/trivia/`  
- **Method**: `GET`  
- **Description**: Fetches a random trivia question from the Open Trivia DB and returns it to the frontend.

- **Headers Required**:
  ```
  Authorization: Bearer <access_token>
  ```

- **Success Response** (200 OK):
  ```
  {
      "question": "What does CPU stand for?",
      "correct_answer": "Central Processing Unit",
      "incorrect_answers": [
          "Central Process Unit",
          "Computer Personal Unit",
          "Central Processor Unit"
      ],
      "category": "Science: Computers",
      "difficulty": "easy"
  }
  ```

- **Error Response** (503 Service Unavailable):
  ```
  {
      "error": "Failed to fetch trivia question."
  }
  ```

## 🎯 Activity Event API

### 1. Get Activity Events
- **URL**: `/api/activity-events/`  
- **Method**: `GET`  
- **Description**: Retrieves a list of activity events recorded within the system.  
  By default, it returns **all events**. If the user wants a **paginated response**, they can include the `page` query parameter.  
  Each event follows the **Activity Streams 2.0** standard and is represented in the `as2_json` field for consistency and interoperability.

- **Query Parameters**:
  | Parameter | Type | Description |
  |------------|------|-------------|
  | `page` | integer (optional) | Specifies the page number for paginated results. If omitted, all events are returned. |

- **Headers Required**:
  ```
  Authorization: Bearer <access_token>
  ```
- **Example Requests**:
- Get all events (non-paginated):
  ```
  GET /api/activity-events/
  ```
- Get paginated events:
  ```
  GET /api/activity-events/?page=2
  ```


- **Success Response** (200 OK)
  ```json
  {
    "@context": "https://www.w3.org/ns/activitystreams",
    "type": "Collection",
    "totalItems": 42,
    "items": [
      {
        "id": 21,
        "type": "Create",
        "actor_id": 7,
        "object_type": "Post",
        "object_id": "45",
        "community_id": null,
        "visibility": "public",
        "summary": "user123 created a post",
        "published_at": "2025-10-20T18:24:00Z",
        "as2_json": {
          "@context": "https://www.w3.org/ns/activitystreams",
          "type": "Create",
          "actor": { "type": "Person", "id": 7 },
          "object": { "type": "Post", "id": "45" },
          "published": "2025-10-20T18:24:00Z"
        }
      }
    ]
  

- **Error Responses**
- **400 Bad Request**
  ```
  { "error": "Invalid filter, date format, or ordering parameter." }
  ```
- **403 Forbidden**
  ```
  { "error": "You do not have permission to perform this action." }
  ```


## 🟩 Carbon Estimate API

**POST** `/carbon/estimate/`

Send a list of items with their counts and receive the calculated CO₂ emission total.

### Request Example
```json
{
  "items": [
    { "item_name": "bottle", "count": 2 },
    { "item_name": "can", "count": 3 }
  ]
}
```
### Success response
```json
{
  "items": [
    {
      "item_name": "bottle",
      "matched_factor_key": "pet_bottle_500ml",
      "count": 2.0,
      "factor_kgco2e_per_unit": 0.04,
      "subtotal_kgco2e": 0.08
    }
  ],
  "total_kgco2e": 0.08
}

```

### 📦 Possible Item Names

You can send any of the following item names.  
Each one is automatically mapped to the correct internal carbon factor.

| Input Name        | Canonical Factor Key        | Description |
|-------------------|-----------------------------|-------------|
| `bottle`          | `pet_bottle_500ml`          | 500ml PET plastic bottle |
| `pet_bottle`      | `pet_bottle_500ml`          | Alias for PET bottle |
| `pet_bottle_500ml`| `pet_bottle_500ml`          | Exact factor key |

| `can`             | `aluminum_can_12oz`         | Standard 12oz aluminum can |
| `aluminum_can`    | `aluminum_can_12oz`         | Alias |
| `aluminium_can`   | `aluminum_can_12oz`         | British spelling |
| `aluminum_can_12oz` | `aluminum_can_12oz`       | Exact factor key |

| `glass_bottle`        | `glass_beer_bottle_12oz` | Glass beer bottle (12oz) |
| `beer_bottle`         | `glass_beer_bottle_12oz` | Alias |
| `glass_beer_bottle_12oz` | `glass_beer_bottle_12oz` | Exact factor key |

If an item name is not found in this list or in your configured `CARBON_FACTORS`,  
it will appear under `"unmatched"` in the response.

# 🗑️ Waste Reporting API Endpoints

This document describes the API endpoints for reporting suspicious waste and retrieving suspicious waste reports (admin-only).

---

## 📤 1. Report Suspicious Waste

**URL:**  
```
POST /api/waste/report_suspicious/
```

**Purpose:**  
Submit a suspicious waste report including waste type, amount, date, and an image (photo evidence).

**Content-Type:**  
`multipart/form-data`

**Authentication:**  
🔒 **Required** — Authenticated user  
Each report is tied to the user making the request.

---

### 📝 Request Fields

| Field       | Type             | Required | Description |
|-------------|------------------|----------|-------------|
| `waste`     | integer (FK)     | Yes      | ID of an existing `Waste` object (e.g. PLASTIC, GLASS, etc.) |
| `amount`    | float            | Yes      | Amount of waste |
| `date`      | string (ISO)     | Optional | Defaults to *now* if not provided |
| `photo`     | image file       | Yes      | Photo evidence (JPG/PNG) |

---

### 📦 Example Request (Multipart)

```
POST /api/waste/report_suspicious/
Content-Type: multipart/form-data
Authorization: Bearer <token>
waste=1
amount=500000
date=2024-10-10
photo=@/path/to/image.jpg

```

# 🗂️ Get Suspicious Waste Reports (Admin Only)

Retrieve all suspicious waste reports submitted by users, including metadata such as user profile pictures, waste type, and uploaded waste photos.

---

## 📥 Endpoint

**URL:**

```
GET /api/waste/suspicious/list/

```

## 📦 Response Structure

### ✅ **Success (200 OK)**

```json
{
  "message": "Suspicious waste reports retrieved successfully",
  "data": [
    {
      "id": 14,
      "username": "john_doe",
      "amount": 500000,
      "waste_type": "PLASTIC",
      "profile_picture": "https://yourdomain.com/media/profile_images/user1.jpg",
      "photo_url": "https://yourdomain.com/media/suspicious_waste_photos/photo123.jpg",
      "reported_at": "2024-10-10T12:45:00Z"
    }
  ]
}

```





### ❗ Notes
- You can call this endpoint periodically to display a rotating trivia card in the UI.
- The data is fetched live from [Open Trivia DB](https://opentdb.com/).
- In the future, user interaction (answer selection, scoring) may be added.




## 📝 Notes
- All tokens are JWT tokens with a 100-year lifespan.  
- The user info endpoint is temporary; it exists only to verify that JWT tokens work.  
- Only `/signup/`, `/login/`, and `/status/` endpoints are publicly accessible.  
