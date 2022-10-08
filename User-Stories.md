#### 1 - Login
As a user, I want to log in to my account.

Priority: Critical
Risks: This is the first story, so larger than typical because it involves setting up the stack. Main risk is that this one story consumes a disproportionate amount of time in the sprint.
Points: 8

Tasks:

* Add migrations to create user table
* Add endpoint to create user
* Add endpoint to authenticate username + password
* Configure Express session on successful auth
* Add endpoint to logout
* Add login screen
* Add a placeholder successful login page / dashboard.

#### 2 - Timeline
As a user, I want my posts to be displayed as a timeline on my profile page.

Priority: High
Risks: The risk is that this story may be more complex than estimated.
Points: 4

#### 3 - New Post
As a user, I want to be able to create a new post on my timeline.

Priority: Critical
Risks: Transferring new data to be saved to the db has multiple points of failure in the transactions. 
Points: 4

#### 4 - Edit Post
As a user, I want to write a status message when creating a new post.

Priority: Medium
Risks: Modifying existing data is inherently risky. Involves multiple trips to the database to pull the record and then save the changes.
Points: 4

#### 5 - Search
As a user, I should be able to search for other users in the system so that I can find people I know.

Priority: High
Risks: Low risk. No privileged data access, only doing read access on db.
Points: 2

Task
* Add endpoint to return a list of users
* Add search page with search field, list of results

#### 6 - Friend Request 
As a user, I should be able to send a friend request to people I know.

Priority: Critical
Risks: Low risk. The request does not grant any access or create or modify any critical data. Only risk is that the request is not created or delivered to the other user in a timely fashion.
Points: 1

Tasks:

* Add migration to add tables friend_requests, friends
* Add endpoint to create friend request
* add endpoint to retrieve friend requests
* Update user search with isFriend field
* Add button to user search list "Add Friend"

#### 7 - Accept Request
As a user, I should be able to accept a friend request.

Priority: Critical
Risks: Low risk. The only risk is the request not being marked as accepted or the view access not being granted to both users.
Points: 1

Tasks:

* Add endpoint to accept a friend request
* Add screen to list and accept or reject friend requests

#### 8 - Visibility
As a user, I want to see a list of friends on my dashboard in order to navigate to their timeline.

Priority: High
Risks: The main risk is seeing non-friends on the dashboard. The secondary risk is being able to access a non-friend's page.
Points: 1

#### 9 - Like Status
As a user, I want to like my friend's status.

Priority: Low
Risks: The main risk is the "like" data not being saved.
Points: 1

#### 10 - Comment on Status
As a user, I want to comment on my friend's status.

Priority: Low
Risks: The main risk is the "comment" data not being saved correctly.
Points: 2

#### 11 - Share Status
As a user, I want to share my friend's status to my timeline.

Priority: Low
Risks: This functionality can prove to be a bit on the complex side, so there's risk that it will take too much time to develop compared to other features. The complexity points are in how to save and retrieve the data. For example, if a status is `status_id|user_id|content|date_created`, then a shared status needs to preserve that data through the share. The shared status would, naively, be `status_id|sharing_user_id|shared_status_id|creator_user_id|content|date_created|date_shared`. This story will present very real issues with db design, for both create and retrieve. We can assume edit is not an available action.