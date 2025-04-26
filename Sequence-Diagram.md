This page collects all the **sequence diagrams** for the core functionalities of the system. Each sequence diagram represents the timeline of an interaction between actors (users/admins) and the system.

---

## 📎 Index of Sequence Diagrams

- [Authentication](#-authentication)
- [Forum & Posts](#-forum--posts)
- [Profile Management](#-profile-management)
- [Tips System](#-tips-system)
- [Achievements & Reports](#-achievements--reports)
- [Challenge System](#%EF%B8%8F-challenge-system)
- [Waste Tracking](#-waste-tracking)
- [Admin Moderation](#%EF%B8%8F-admin-use-cases)
- [Admin Challenge Management](#%EF%B8%8F-admin-challenge-management)
- [User Challenge Management](#-user-challenge-management)

---

## 👤 Actors

- **Regular User**
- **Admin**

---

## 📌 User Use Cases

### 🔐 Authentication

- `Create Account`
This shows the user registering, the controller delegating to the user‐service, and the database persisting the new record.

```plantuml
@startuml
actor User
participant "Web UI" as UI
participant "AuthController" as AC
participant "UserService" as US
database Database

== User submits registration ==
User -> UI: fill in signup form\nand click “Sign Up”
UI -> AC: POST /auth/register\n(formData)
AC -> US: createUser(formData)
US -> Database: INSERT INTO users\n(formData)
Database --> US: success
US --> AC: userCreatedResult
AC -> UI: show “Registration Successful”\nor display errors
@enduml
```
<img width="762" alt="create_account" src="https://github.com/user-attachments/assets/e2ef36e9-61b9-4191-9705-59e2677acd02" />

- `Login`
This captures credential submission, password check, token generation, and response.

```plantuml
@startuml
actor User
participant "Web UI" as UI
participant "AuthController" as AC
participant "AuthService" as AS
participant "TokenService" as TS
database Database

== User attempts login ==
User -> UI: enter username/password\nand click “Login”
UI -> AC: POST /auth/login\n(credentials)
AC -> AS: authenticate(username, password)
AS -> Database: SELECT * FROM users\nWHERE username=?
Database --> AS: userRecord
AS -> AS: verifyPasswordHash(password, userRecord.hash)

alt credentials valid
  AS -> TS: generateToken(userRecord.id)
  TS --> AS: jwtToken
  AS --> AC: authSuccess(jwtToken)
  AC -> UI: set auth cookie\nredirect to Dashboard
else invalid credentials
  AS --> AC: authFailure
  AC -> UI: show “Invalid username or password”
end
@enduml
```

<img width="1267" alt="login" src="https://github.com/user-attachments/assets/6917ab96-354a-45de-b0cd-916fa0140526" />


### 🌱 Forum & Posts
- `Open another users profile`
![openAnotherUser](https://github.com/user-attachments/assets/6ef8401b-5b91-4951-a821-18454064f495)
```plantuml
@startuml
actor User
participant "UI" as UI
participant "ProfileController" as Controller
participant "ProfileService" as Service
database "User Database" as DB
User -> UI : Clicks on another user's profile
UI -> Controller : requestViewProfile(userId)
Controller -> Service : getUserProfile(userId)
Service -> DB : fetchUserData(userId)
DB --> Service : userData
Service --> Controller : userProfile
Controller --> UI : displayProfile(userProfile)
@enduml
```

- `Enter into own profile`
![enterIntoOwnProfile](https://github.com/user-attachments/assets/984475d2-805d-43a3-9973-f054b48d07fe)
```plantuml
@startuml
actor User
participant "UI" as UI
participant "ProfileController" as Controller
participant "ProfileService" as Service
database "User Database" as DB

User -> UI : Clicks on "My Profile"
UI -> Controller : requestOwnProfile()
Controller -> Service : getOwnProfile(sessionUserId)
Service -> DB : fetchUserData(sessionUserId)
DB --> Service : userData
Service --> Controller : userProfile
Controller --> UI : displayOwnProfile(userProfile)
@enduml
```

- `Follow a user`
![followUser](https://github.com/user-attachments/assets/e64670ae-b5e3-4d38-9564-985dc9f0f0c6)
```plantuml
@startuml
actor User
participant "UI" as UI
participant "FollowController" as Controller
participant "FollowService" as Service
database "Follow Database" as FollowDB

User -> UI : Clicks "Follow" on another user's profile
UI -> Controller : followUser(targetUserId)
Controller -> Service : followUser(sessionUserId, targetUserId)
Service -> FollowDB : addFollow(sessionUserId, targetUserId)
FollowDB --> Service : followConfirmed
Service --> Controller : followSuccess
Controller --> UI : showFollowedState()
@enduml
```

- `Enter into forum`
- `Create post`
- `Open a post`
- `Save post`
- `Like post`
- `Comment to post`

### 📄 Profile Management
- `Upload profile picture`

![update_profile_picture](https://github.com/user-attachments/assets/06de233a-3389-4f4f-af58-87c8fe97f5b1)
```plantuml
@startuml
title Upload Profile Picture

actor User
participant "Web UI" as UI
participant UserManagementSystem as UMS
participant Profile
participant StorageService as SS
participant DatabaseHandler as DB

User -> UI : Click "Upload Profile Picture"
activate UI

UI -> UMS : uploadProfilePicture(file)
activate UMS

alt valid file
    UMS -> Profile : setProfileImage(file)
    activate Profile

    Profile -> SS : storeImage(file)
    activate SS
    SS --> Profile : imageURL
    deactivate SS

    Profile -> DB : sendQuery("UPDATE Profile\nSET profileImage = imageURL\nWHERE id = …")
    activate DB

    alt update succeeds
        DB --> Profile : success
        deactivate DB

        Profile --> UMS : updateSuccess
        deactivate Profile

        UMS --> UI : showSuccess("Profile picture uploaded")
    else update fails
        DB --> Profile : error
        deactivate DB

        Profile --> UMS : updateError("DB error")
        deactivate Profile

        UMS --> UI : showError("Could not save profile picture")
    end

else invalid file
    UMS --> UI : showError("Invalid file format or size")
end

deactivate UMS
UI --> User : Display result
deactivate UI

@enduml

```

- `Upload new profile picture`

![upload_new_profile_picture](https://github.com/user-attachments/assets/4d855d1a-5041-4989-9029-96f518f39148)
```plantuml
@startuml
title Upload New Profile Picture

actor User
participant "Web UI" as UI
participant UserManagementSystem as UMS
participant Profile
participant StorageService as SS
participant DatabaseHandler as DB

User -> UI : Click "Change Profile Picture"
activate UI

UI -> UMS : uploadNewProfilePicture(newFile)
activate UMS

alt valid file
    UMS -> Profile : getProfileImage()
    activate Profile
    Profile --> UMS : oldImageURL
    deactivate Profile

    UMS -> Profile : removeOldImage(oldImageURL)
    activate Profile
    Profile -> SS : deleteImage(oldImageURL)
    activate SS

    alt deletion succeeds
        SS --> Profile : deletionSuccess
        deactivate SS
        Profile --> UMS : deletionSuccess
        deactivate Profile
    else deletion fails
        SS --> Profile : deletionError
        deactivate SS
        Profile --> UMS : deletionError("Could not remove old image")
        deactivate Profile
        UMS --> UI : showWarning("Old image not found or already deleted")
    end

    UMS -> Profile : setProfileImage(newFile)
    activate Profile

    Profile -> SS : storeImage(newFile)
    activate SS
    SS --> Profile : newImageURL
    deactivate SS

    Profile -> DB : sendQuery("UPDATE Profile\nSET profileImage = newImageURL\nWHERE id = …")
    activate DB

    alt update succeeds
        DB --> Profile : success
        deactivate DB
        Profile --> UMS : updateSuccess
        deactivate Profile
        UMS --> UI : showSuccess("Profile picture updated")
    else update fails
        DB --> Profile : error
        deactivate DB
        Profile --> UMS : updateError("DB error")
        deactivate Profile
        UMS --> UI : showError("Could not update profile picture")
    end

else invalid file
    UMS --> UI : showError("Invalid file format or size")
end

deactivate UMS
UI --> User : Display result
deactivate UI
@enduml
```

### 🧠 Tips System
- `Enter into tips section`

![enter_into_tips_section](https://github.com/user-attachments/assets/fe7b049a-f90f-4282-9fcd-32f88e27d00e)
```plantuml
@startuml
title Enter Into Tips Section

actor User
participant "Web UI" as UI
participant Tips
participant DatabaseHandler as DB

User -> UI : Click "Tips" menu
activate UI

UI -> Tips : listTips()
activate Tips

Tips -> DB : sendQuery("SELECT * FROM Tips")
activate DB

alt query succeeds
    DB --> Tips : tipsList
    deactivate DB

    Tips --> UI : tipsList
    deactivate Tips

    UI --> User : Render tips list
else query fails
    DB --> Tips : error
    deactivate DB

    Tips --> UI : showError("Could not load tips")
    deactivate Tips

    UI --> User : Display error message
end

deactivate UI
@enduml

```

- `Submit a tip`

![submitTipSeqDiagram1](https://github.com/user-attachments/assets/848fae7c-108c-41b5-97e5-6034ff966bd2)
```plantuml
@startuml
actor User
boundary "Tip Submit View" as View
entity   "TipService"       as TipService
entity   "Tip"              as Tip
database "TipsTable"        as DB

User        -> View        : enter title & description\nclick "Submit"
View        -> TipService  : addTip(title, description)
TipService  -> Tip         : new(title, description)
Tip         --> TipService
TipService  -> DB          : INSERT Tip

alt insert succeeded
    DB          --> TipService : OK
    TipService  --> View       : success
    View        --> User       : "Tip added successfully"
else insert failed
    DB          --> TipService : error
    TipService  --> View       : failure
    View        --> User       : "Failed to add tip"
end
@enduml
```
- `Comment on a tip`

![commentOnATipSeqDiagram1](https://github.com/user-attachments/assets/dcb4708c-252e-44c0-94a4-7d3b73d30a6e)
```plantuml
@startuml
actor User
boundary "Tip Detail View" as View
entity   "TipService"       as TipService
entity   "TipComment"       as TipComment
database "TipsTable"        as DB

User       -> View        : enter comment text\nclick "Comment"
View       -> TipService  : addTipComment(tipId, content, userId)
TipService -> TipComment  : new(content, userId)
TipComment --> TipService
TipService -> DB          : INSERT TipComment

alt insert succeeded
    DB          --> TipService : OK
    TipService  --> View       : success
    View        --> User       : "Comment added successfully"
else insert failed
    DB          --> TipService : error
    TipService  --> View       : failure
    View        --> User       : "Failed to add comment"
end
@enduml
```

- `Like a tip`

![likeATipSeqDiagram1](https://github.com/user-attachments/assets/161b9666-725b-4170-abb7-f6a51632edc3)
```plantuml
@startuml
actor User
boundary "Tip List View" as View
entity   "TipService"    as TipService
database "TipsTable"     as DB

User       -> View        : click "Like"
View       -> TipService  : likeTip(tipId, userId)
TipService -> DB          : UPDATE Tip SET likeCount = likeCount + 1\nWHERE id = tipId

alt update succeeded
    DB          --> TipService : OK
    TipService  --> View       : success
    View        --> User       : "Like registered"
else update failed
    DB          --> TipService : error
    TipService  --> View       : failure
    View        --> User       : "Failed to like tip"
end
@enduml
```

- `Dislike a tip`

![dislikeATipSeqDiagram1](https://github.com/user-attachments/assets/fdbac928-518f-47fa-a803-7275df0dd221)
```plantuml
@startuml
actor User
boundary "Tip List View" as View
entity   "TipService"    as TipService
database "TipsTable"     as DB

User       -> View        : click "Dislike"
View       -> TipService  : dislikeTip(tipId, userId)
TipService -> DB          : UPDATE Tip SET dislikeCount = dislikeCount + 1\nWHERE id = tipId

alt update succeeded
    DB          --> TipService : OK
    TipService  --> View       : success
    View        --> User       : "Dislike registered"
else update failed
    DB          --> TipService : error
    TipService  --> View       : failure
    View        --> User       : "Failed to dislike tip"
end
@enduml
```

### 🏆 Achievements & Reports
- `Enter into the achievement page`

![swe_13131](https://github.com/user-attachments/assets/5880a7d0-72a6-458e-89cb-45a98b79f5ce)

```
@startuml
title Enter into the achievement page (using getAchievementById)

    actor User
    participant "AchievementPage (UI)" as UI
    participant "ManagementSystem (MS)" as MS
    participant "UserManagementSystem (UMS)" as UMS
    participant "DatabaseHandler (DBH)" as DBH
    participant AchievementClass as Ach

    User -> UI : click "View Achievements"
    UI -> MS : userManagementSystem.getUserById(userId)
    MS -> UMS : getUserById(userId)
    UMS -> DBH : sendQuery("SELECT id\n FROM UserAchievements\n WHERE userId = ?")

    alt [DB_query_succeeds]
        DBH --> UMS : QueryReturn(idRows)

        alt [has_achievements]
            loop for each idRow in idRows
                UMS -> Ach : getAchievementById(idRow.id)
                Ach -> DBH : sendQuery("SELECT *\n FROM Achievements\n WHERE id = ?")
                DBH --> Ach : QueryReturn(fullRow)
                Ach -> Ach : set fields from fullRow
                Ach --> UMS : Achievement instance
            end
            UMS --> MS : return User (with populated achievements)
            MS --> UI : User
            UI -> UI : render User.profile.achievements
            UI --> User : display achievements page

        else [no_achievements]
            UMS --> MS : return User (with empty achievements)
            MS --> UI : User
            UI -> UI : render "No achievements yet"
            UI --> User : display empty state
        end

    else [error]
        DBH --> UMS : error (e.g. SQL exception)
        UMS --> MS : propagate error
        MS --> UI : 500 Internal Server Error
        UI --> User : show error message
    end
@enduml
```
- `Open discussion section`
![swe123](https://github.com/user-attachments/assets/546b576c-0c62-4532-9ec3-6fe0166c9a62)

```
@startuml
title Open discussion section with Pagination

actor User
participant "DiscussionPage (UI)" as UI
participant "ManagementSystem (MS)" as MS
participant "PostManagementSystem (PMS)" as PMS
participant "DatabaseHandler (DBH)" as DBH
database "Post DB" as DB
participant Post
participant Comment

User -> UI : click "Open Discussion"
UI -> MS : postManagementSystem.loadPosts(pageNumber, postPerPage)
MS -> PMS : loadPosts(pageNumber, postPerPage)

PMS -> DBH : getPosts(pageNumber, postPerPage)
DBH -> DB : executeQuery("SELECT *\nFROM Posts\nLIMIT ? OFFSET ?")
DB --> DBH : resultSet(postRows)

alt [posts loaded]
    DBH --> PMS : List<Post>(postRows)
    loop for each postRow in postRows
        PMS -> Post : new Post(postRow)
        PMS -> DBH : getCommentsByPostId(postRow.id)
        DBH -> DB : executeQuery("SELECT *\nFROM Comments\nWHERE postId = ?")
        DB --> DBH : resultSet(commentRows)
        DBH --> PMS : List<Comment>(commentRows)
        loop for each commentRow in commentRows
            PMS -> Comment : new Comment(commentRow)
            PMS -> Post : addComment(Comment)
        end
    end
    PMS --> MS : return List<Post>
    MS --> UI : posts
    UI -> UI : render posts with nested comments
    UI --> User : display discussion section

else [no posts]
    DBH --> PMS : List<Post>(empty)
    PMS --> MS : return empty List<Post>
    MS --> UI : posts (empty)
    UI -> UI : render "No posts yet"
    UI --> User : display empty state

else [DB error]
    DB -> DBH : error (e.g. SQL exception)
    DBH --> PMS : propagate error
    PMS --> MS : propagate error
    MS --> UI : 500 Internal Server Error
    UI --> User : show error message
end
@enduml
```
- `Create summary reports`

![image](https://github.com/user-attachments/assets/f14dfb8f-87ae-40e0-a450-092a5d545fab)

```plantuml
@startuml
title Create Summary Report

actor User
participant "App UI" as UI
participant "ManagementSystem (MS)" as MS
participant "PostManagementSystem (PMS)" as PMS
participant "DatabaseHandler (DBH)" as DBH
database "Post DB" as DB

User -> UI : click "Generate Summary"\n(interval: startDate, endDate)
UI -> MS : postManagementSystem.loadPosts()
MS -> PMS : loadPosts()
PMS -> DBH : sendQuery("SELECT *\n" + "FROM Posts\n" + "WHERE date >= ? AND date <= ?")
DBH -> DB : executeQuery(query)
DB --> DBH : resultSet(postRows)

alt [query succeeds]
  DBH --> PMS : QueryReturn(postRows)
  PMS -> PMS : instantiate Post objects
  PMS --> MS : true
  MS --> UI : 200 OK

  UI -> PMS : listAllPosts()
  PMS --> UI : List<Post>

  alt [posts in interval]
    UI -> UI : filter posts by date interval
    UI -> UI : compute summary metrics\n(total posts, comments, likes, ...)
    UI --> User : display summary report
  else [no posts]
    UI --> User : display "No posts in interval"
  end

else [DB error]
  DB --> DBH : error
  DBH --> PMS : propagate error
  PMS --> MS : false / error
  MS --> UI : 500 Internal Server Error
  UI --> User : show error message
end
@enduml

```

### 🗓️ Challenge System
- `Evaluate Progress`
- `Customize Visualization by Time/Metric`
- `Create challenge`
- `Edit challenge`
- `Delete challenge`
- `Track challenge`

### 📘 Waste Tracking
- `Log waste entry`

---
## Post Use Cases

### Post Operations (e.g save,like,comment)

#### User saves Post
![userSavePost2](https://github.com/user-attachments/assets/3b4ac329-836a-4f44-b61d-a2ffdfb4fea1)

```plantuml
 @startuml
      title User saves a post 
      actor User
      participant "User Class" as userClass
      database UserDB as UserDB

      User -> userClass : savePost(Post)
      userClass -> UserDB : addToSavedPost(Post)
      alt not found / db error
          UserDB --> userClass : databaseError
          userClass --> User : "Post could not be saved"
  
      else saved
          UserDB-->userClass: DatabaseSuccess
          userClass-->User:"Post saved"
      end
      @enduml
```

#### User likes a post
![user_like](https://github.com/user-attachments/assets/9d80ff7a-2a22-4858-846b-bcf16d3d32f9)

```plantuml
 @startuml User_Likes_Post
      title User likes a post 
      actor User
      participant "Post Class" as post
      database PostDB as db

      User -> post : incrementLike()
      post -> db : addLike(user_id,post_id)
      alt not found / db error
          db --> post : databaseError
          post --> User : "Like couldn't saved"
  
      else saved
          db-->post: DatabaseSuccess
          post-->User:"Like saved"
      end
      @enduml
```
#### User comments on a post
![comment](https://github.com/user-attachments/assets/a310933c-4582-4c0b-93cc-951bc19ffec7)

```plantuml
 @startuml User_Comment_Post
      title User comments a post 
      actor User
      participant "Post Class" as post
      database PostDB as db

      User -> post : commentPost(comment,user)
      post -> db : addComment(post_id,comment,user)
      alt not found / db error
          db --> post : databaseError
          post --> User : "Comment couldn't saved"
  
      else saved
          db-->post: DatabaseSuccess
          post-->User:"Comment saved"
      end
      @enduml
```

## 🛠️ Admin Use Cases

### Authorization
#### `Admin Login`
![admin_login_sequence](https://github.com/user-attachments/assets/4d8ad7be-2963-4947-8b40-949302ed25b3)
```plantuml
@startuml Admin_Login
title Admin logs in through shared Auth service
actor Admin
participant "Admin UI" as UI
participant "Auth Service" as Auth
database "User DB" as DB

Admin -> UI : enter credentials
UI -> Auth : POST /login {username, password}
Auth -> DB : verifyUser()
alt success
    DB --> Auth : user, hashedPw, roles
    Auth --> UI : 200 OK {JWT / session}
    UI --> Admin : show dashboard
else invalid‑creds
    DB --> Auth : not‑found / pw‑mismatch
    Auth --> UI : 401 Unauthorized
    UI --> Admin : show error ("Invalid credentials")
end
@enduml
```

### 🔧 Moderation

#### `Change user role`
![admin_change_user_role_sequence](https://github.com/user-attachments/assets/9796f2ea-5615-46e6-bead-1768b14cc00c)
```plantuml

      @startuml Admin_Change_User_Role
      title Admin changes a user's role (e.g., promote to moderator)
      actor Admin
      participant "Admin UI" as UI
      participant "User Svc" as User
      participant "Notification Svc" as Notify
      database "User DB" as UDB

      Admin -> UI : select user, newRole
      UI -> User : PATCH /users/{id} {role=newRole}
      User -> UDB : UPDATE user.role = newRole
      alt success
          UDB --> User : OK
          User -> Notify : POST /notify(user, "Your role was changed to {newRole}")
          Notify --> Notify : push/email
          Notify --> User : 202
          User --> UI : 200 OK
          UI --> Admin : toast "Role updated"
      else invalidRole / dbError
          UDB --> User : error
          User --> UI : error
          UI --> Admin : show error msg
      end
      @enduml
```
#### `Delete post`:
![admin_post_delete_sequence](https://github.com/user-attachments/assets/8af1f3fb-6abd-4344-adde-7fe8b277c83d)
```plantuml
      @startuml Admin_Delete_Post
      title Admin deletes a post (hard delete, notify author, pin strike)
      actor Admin
      participant "Admin UI" as UI
      participant "Post Svc" as Post
      participant "Notification Svc" as Notify
      participant "User Svc" as User
      database "Post DB" as PDB
      database "User DB" as UDB

      Admin -> UI : click "Delete Post"
      UI -> Post : DELETE /posts/{postId}
      Post -> PDB : DELETE post(row)
      alt not found / db error
          PDB --> Post : 404 / error
          Post --> UI : error
          UI --> Admin : show failure msg
      else deleted
          PDB --> Post : 204
          Post -> User : GET /users/{authorId}
          User -> UDB : SELECT user
          UDB --> User : userRow
          User --> Post : userData
          Post -> Notify : POST /notify(author, "Your post was removed by Admin")
          Notify --> Notify : send email/push
          Notify --> Post : 202
          Post -> User : PATCH /users/{authorId} {moderationStrike +=1}
          User -> UDB : UPDATE strikes
          UDB --> User : OK
          User --> Post : OK
          Post --> UI : 204
          UI --> Admin : toast "Post deleted & author notified"
      end
      @enduml
```
#### `Delete comment`
![admin_comment_delete_sequence](https://github.com/user-attachments/assets/447561b2-944c-4a92-a091-5da8caa49368)
```plantuml

      @startuml Admin_Delete_Comment
      title Admin deletes a comment (hard delete, notify author, pin strike)
      actor Admin
      participant "Admin UI" as UI
      participant "Comment Svc" as Comment
      participant "Notification Svc" as Notify
      participant "User Svc" as User
      database "Comment DB" as CDB
      database "User DB" as UDB

      Admin -> UI : click "Delete Comment"
      UI -> Comment : DELETE /comments/{id}
      Comment -> CDB : DELETE comment(row)
      alt error
          CDB --> Comment : 404 / error
          Comment --> UI : error
          UI --> Admin : failure msg
      else deleted
          CDB --> Comment : 204
          Comment -> User : GET /users/{authorId}
          User -> UDB : SELECT user
          UDB --> User : userRow
          User --> Comment : userData
          Comment -> Notify : POST /notify(author, "Your comment was removed by Admin")
          Notify --> Notify : push/email
          Notify --> Comment : 202
          Comment -> User : PATCH /users/{authorId} {moderationStrike +=1}
          User -> UDB : UPDATE strikes
          UDB --> User : OK
          User --> Comment : OK
          Comment --> UI : 204
          UI --> Admin : toast "Comment deleted & author notified"
      end
      @enduml
```
#### `Delete post` and `Delete comment`:
![image](https://github.com/user-attachments/assets/e7ac7b9f-f0c1-496e-95d3-cbfe239d5f11)
```plantuml
@startuml
title System Administrator Moderates Posts (with Success & Error Handling)

actor SystemAdministrator
participant ManagementSystem
participant PostManagementSystem as PMS
participant Post
participant Comment

SystemAdministrator -> ManagementSystem : getPostManagementSystem()
ManagementSystem --> SystemAdministrator : PMS

SystemAdministrator -> PMS : getPostById(postId)

loop for each post in posts
    PMS -> PMS : check post.id == postId
end

alt Post Found
    PMS --> SystemAdministrator : Post
    
    alt Delete Post
        SystemAdministrator -> PMS : deletePost(post)
        PMS --> SystemAdministrator : void
        note over PMS : Post successfully deleted.
    else Delete Comment
        SystemAdministrator -> PMS : getCommentById(commentId)

        loop for each comment in post.comments
            PMS -> PMS : check comment.id == commentId
        end

        alt Comment Found
            PMS --> SystemAdministrator : Comment
            SystemAdministrator -> PMS : deleteComment(post, comment)
            PMS --> SystemAdministrator : void
            note over PMS : Comment successfully deleted.
        else Comment Not Found
            PMS --> SystemAdministrator : null
            note over PMS : Comment not found. Cannot delete.
        end
    end

else Post Not Found
    PMS --> SystemAdministrator : null
    note over PMS : Post not found. Cannot proceed.
end

@enduml
```
### ⚙️ Admin Challenge Management

#### `Change challenge reward`
![admin_change_challenge_reward](https://github.com/user-attachments/assets/e33a5ee2-24fa-41f3-abb8-dfa82baae88d)
```plantuml
      @startuml Admin_Change_Challenge_Reward
      title Admin changes the reward of a challenge
      actor Admin
      participant "Admin UI" as UI
      participant "Challenge Svc" as Challenge
      participant "Notification Svc" as Notify
      database "Challenge DB" as CDB

      Admin -> UI : set new reward value
      UI -> Challenge : PATCH /challenges/{id} {reward=…}
      Challenge -> CDB : UPDATE reward
      alt success
          CDB --> Challenge : 200 OK
          Challenge -> Notify : POST /bulkNotify(affectedUsers, "Challenge reward updated")
          Notify --> Notify : push/email
          Notify --> Challenge : 202 Accepted
          Challenge --> UI : 200 OK
          UI --> Admin : toast "Reward updated"
      else validation / db error
          CDB --> Challenge : 400|409|500
          Challenge --> UI : error payload
          UI --> Admin : show error msg
      end
      @enduml
```

#### `Delete challenge`
![admin_challenge_delete_sequence](https://github.com/user-attachments/assets/667312c8-3172-4a48-b91f-75e8ae6b777d)
```plantuml
      @startuml Admin_Delete_Challenge
      title Admin deletes a sustainability challenge (cascade → progress, notify users)
      actor Admin
      participant "Admin UI" as UI
      participant "Challenge Svc" as Challenge
      participant "Progress Svc" as Progress
      participant "Notification Svc" as Notify
      database "Challenge DB" as CDB
      database "Progress DB" as PDB

      Admin -> UI : click "Delete Challenge"
      UI -> Challenge : DELETE /challenges/{id}
      Challenge -> CDB : DELETE challenge(id)
      alt DB error
          CDB --> Challenge : SQLException
          Challenge --> UI : 500 Error
          UI --> Admin : show "Delete failed"
      else Deleted
          CDB --> Challenge : 204 No Content
          Challenge -> Progress : DELETE /progress?challengeId={id}
          Progress -> PDB : deleteAllRows(challengeId)
          alt cascade error
              PDB --> Progress : error
              Progress --> Challenge : 500
              Challenge --> UI : 500 (partial failure)
              UI --> Admin : show "Progress cleanup failed"
          else Progress cleared
              PDB --> Progress : 204
              Progress --> Challenge : OK
              Challenge -> Notify : POST /bulkNotify(affectedUsers, "Challenge deleted")
              Notify --> Notify : send push / email
              Notify --> Challenge : 202 Accepted
              Challenge --> UI : 204
              UI --> Admin : toast "Challenge deleted"
          end
      end
      @enduml
```

### 📘 User Challenge Management

#### `Create a Challenge`
![create_challenge_seq](https://github.com/user-attachments/assets/3e3bd8a9-a195-43ad-983a-74482a665925)

```plantuml
 @startuml Create_Challenge_User
     title User Creates a Challenge

     actor User as user
     participant "Challenge" as challenge
     participant "ChallengeManagementSystem" as challengeMgr
     participant "Profile" as profile
     database "Challenge DB" as db

     user -> challenge : new Challenge(title, targetAmount, ...)

     challenge -> challengeMgr : createChallenge(challenge)

     challengeMgr -> db : insertChallenge(challenge)

     alt DB error
         db --> challengeMgr : SQLException
         challengeMgr --> user : "Challenge creation failed"
     else Success
         db --> challengeMgr : 204 No Content
         challengeMgr --> user : "Challenge successfully created"

         ' update progress in user's profile
         user -> profile : updateProgress(challenge)

         alt progress update fails
             profile --> user : error
             note right of user
                  Challenge created, but progress not initialized.
                  Consider retrying or logging the issue.
             end note
        else progress updated
             profile --> user : OK
             note right of user : Challenge and progress successfully created
        end
     end

@enduml

```

#### `Delete challenge`
![delete_challenge_seq](https://github.com/user-attachments/assets/92a958fc-d25c-4097-84a9-59228996dfa2)

```plantuml
@startuml User_Delete_Challenge
title User deletes a challenge (cascade → progress, update profile)

actor User
participant "Challenge Service" as Challenge
participant "Progress Service" as Progress
participant "Profile Service" as Profile
database "Challenge DB" as CDB
database "Progress DB" as PDB

User -> Challenge : getChallenge(id)
Challenge -> CDB : deleteChallenge(id)

alt DB error
    CDB --> Challenge : SQLException
    Challenge --> User : "Challenge deletion failed"
else Challenge deleted
    CDB --> Challenge : 204 No Content
    Challenge --> User : "Challenge deleted"

    Challenge -> Progress : deleteProgress(challengeId)
    Progress -> PDB : deleteAllRows(challengeId)

    alt Progress deletion error
        PDB --> Progress : error
        Progress --> Challenge : error
        Challenge --> User : "Progress cleanup failed"
    else Progress deleted
        PDB --> Progress : 204 No Content
        Progress --> Challenge : OK

        Challenge -> Profile : removeChallenge(challengeId)
        alt Profile update error
            Profile --> Challenge : error
            Challenge --> User : "Challenge and progress deleted, but profile update failed"
        else Profile updated
            Profile --> Challenge : OK
            Challenge --> User : "Challenge, progress, and profile successfully deleted"
        end
    end
end

@enduml

```
---

## 🔄 Update Policy

This page is maintained by the development team. If new features are introduced or existing use cases evolve, corresponding sequence diagrams must be added or updated.