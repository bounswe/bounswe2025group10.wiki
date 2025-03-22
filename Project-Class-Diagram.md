Here's the completed class diagram for our project, finalised in [Meeting 7](https://github.com/bounswe/bounswe2025group10/wiki/Meeting-7-Notes)

![our_final_class_diagram](https://github.com/user-attachments/assets/41cdc746-298e-47bd-9228-6463a039612a)

And the code for the diagram:

```
@startuml
top to bottom direction

' =========================
' Management Systems on Top
' =========================

class ManagementSystem {

userManagementSystem: UserManagementSystem
postManagementSystem: PostManagementSystem
challengeManagementSystem: ChallengeManagementSystem
loadData(): void
saveData(): void
}
class UserManagementSystem {

users: List<User>
deleteUser(user: User): void
addAchievement(user: User, achievement: Achievement): void
deleteAchievement(user: User, achievement: Achievement): void
loadUsers(): void
getUserById(id: int): User
maxUsers: int
listAllUsers(): List<User>
}
class PostManagementSystem {

posts: List<Post>
deletePost(post: Post): void
deleteComment(post: Post, comment: Comment): void
getPostCreator(post: Post): User
loadPosts(): void
getPostById(id: int): Post
listAllPosts(): List<Post>
}
class ChallengeManagementSystem {

challenges: List<Challenge>
createChallenge(challenge: Challenge): void
deleteChallenge(challenge: Challenge): void
changeChallengeReward(challenge: Challenge, reward: Achievement): void
loadChallenges(): void
getChallengeById(id: int): Challenge
maxChallenges: int
}
' ================================
' SystemAdministrator as a User
' ================================
class SystemAdministrator {

id: int
username: String
password: String
managementSystem: ManagementSystem
getInstance(): SystemAdministrator
queryDatabase(query: String): Result
resetUserPassword(user: User): void
}
class User {

id: int
profile: Profile
login(username: String, password: String): boolean
}
class Profile {

id: int
achievements: List<Achievement>
profileImage: String
updateBio(newBio: String): void
logWaste(recycledWaste: Waste): void
}
class Waste{
type: String
possibleTypes: List<String>
}
class Achievement {

id: int
title: String
description: String
getAchievementById(id: int): Achievement
setTitle(newTitle: String): void
}
static class DatabaseHandler {
instance: DatabaseHandler

DatabaseHandler()
getInstance(): DatabaseHandler
sendQuery(query: String): QueryReturn
}
class Post {

id: int
comments: List<Comment>
creator: User
editText(newText: String): void
reportPost(reportDescription: String): void
getCommentById(commentId: int): Comment
}
class Comment {

id: int
content: String
author: User
editComment(newContent: String): void
}
class Challenge {

id: int
title: String
description: String
targetAmount: int
currentProgress: float
reward: Achievement
setDescription(newDesc: String): void
updateProgress(newRecycle: Waste): void
reportChallenge(reportDescription: String): void
}
' ===========================
' Tips and Tip (unchanged)
' ===========================
class Tips {

tips: List<Tip>
refreshTips(): void
listTips(): List<Tip>
addTip(tip: Tip): void
removeTip(tip: Tip): void
}
class Tip {

textTip: String
likeCount: int
dislikeCount: int
}
' ==================
' Relationships
' ==================

' Management relationships remain the same
ManagementSystem --> UserManagementSystem : has a
ManagementSystem --> PostManagementSystem : has a
ManagementSystem --> ChallengeManagementSystem : has a
SystemAdministrator --|> User : extends

User --> Profile : has >
Profile --> Achievement : contains >

Post --> Comment : contains >

Tips --> Tip : contains >

UserManagementSystem --> User : "controls"

User --> Post : "creates/edits/deletes"
User --> Comment : "writes"
User --> Challenge : "initiates"

Post --> PostManagementSystem : "requests management"
Comment --> PostManagementSystem : "requests comment storage"
Challenge --> ChallengeManagementSystem : "requests processing"
Profile --> Challenge : "Update Challenge Progress"
@enduml
```