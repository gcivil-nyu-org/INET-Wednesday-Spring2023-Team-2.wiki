![High Level Context Analysis Diagram](https://user-images.githubusercontent.com/71586096/218332316-1777dc3b-b789-43e6-acb0-46d953f0dc74.jpeg)

# User Personas
## User
Users are people who enjoy browsing on social media and participate in forums/discussions. They can register an account and manage their account information. With an account, users will be able to vote on polls, leave comments under the poll, and report inappropriate polls. They will be able to view their own activities and other users’ activities in profile pages. Users will also be able to contribute by submitting their own polls, where they’ll have the ability to set tags and set the reveal timer. Users can also interact with other users on a 1:1 chat. 
## Administrator
The administrator will be a moderator for user activities, meaning they will moderate posts submitted and comments posted by users. The administrator will have the power to delete polls and comments and send warning messages to the offending user.
The administrator will need to manage accounts created on the website. If a user is continuously abusing the website by posting inappropriate polls or showing inappropriate aggression towards other users in the comments section, then the administrator will have the ability to deactivate an account.
Since users can report polls, administrators will also need to review reports and take the appropriate action based on the contents of the poll.

# Epics
## User - Account Registration & Management
Users will be able to register for Show of Hands by providing a username and password. Passwords can be reset if the password is forgotten. Users can log into their account with the username and password combo affiliated with their account. They can also edit their profile information and include other optional account details (i.e. profile photo, location,..). Also, users can add other users as connections.
* As a user, I want to be able to create an account by providing an email, username, password, and location. 
* As a user, I want to be able to log into my account using my username and password.
* As a user, I want to be able to reset my password via email if forgotten.
* As a user, I want to be able to create, edit, and update my account profile.
* As a user, I want to be able to deactivate my account by double confirmation.

## User - Interact with Polls
Users will be able to vote on user created polls and participate in the comment section for polls they have interacted with. They will also be able to report any inappropriate language used in a poll or in its comment section. Users will be able to select categories of polls to be shown instead of all topics.
* As a user, I want to be able to see polls posted by other users.
* As a user, I want to be able to see other polls by clicking on the left or right arrows.
* As a user, I want to be able to see the time left until the poll is revealed.
* As a user, I want to be able to vote on polls on the homepage.
* As a user, I want to be able to comment on polls I have voted on.
* As a user, I want to be able to comment on comments for polls I have voted on.
* As a user, I want to be able to report polls with inappropriate content or an inappropriate comment section.
* As a user, I want to be able to select the categories of polls that will appear on my homepage.
* As a user, I want to be able to quickly differentiate different users by their poll selection.
* As a user, I want to be able to search for polls via a search bar with a timeframe filter.
* As a user, I want to be able to decide if I want to see polls based on newest, randomized, or most popular.

## User - Create Polls
Users are able to produce their own polls to be posted on the homepage. Users can decide how many options their poll will contain as well as what categories their poll falls under. Also, users can decide whether or not they want their poll results to be delayed, and if so for how long.
* As a user, I want to be able to use a suggested prefix or create my own custom question for creating my own polls.
* As a user, I want to be able to have a minimum of two options and up to four options for my polls.
* As a user, I want to be able to select what category(ies) my poll is relevant to.
* As a user, I want to select how long my results will be delayed.

## User - Interact with Profile Page
Users are able to interact with their own profile page and review their past activities and comments, and a list of friends. Users will also be able to interact with other users’ profile pages and view that user’s past activities and comments and send a friend request.
* As a user, I want to be able to see the past polls I’ve participated in.
* As a user, I want to be able to see my past comments.
* As a user, I want to be able to see any interaction another user might have had on my comments.
* As a user, I want to be able to see my list of friends.
* As a user, I want to be able to upload an image to use as my profile picture.
* As a user, I want to be able to see other users’ past activities.
* As a user, I want to be able to see other users’ past comments.
* As a user, I want to be able to accept or deny a friend request.
* As a user, I want to be able to send a friend request to another user.
* As a user, I want to be able to block another user.

## User - Chat with Others
Users can have private conversations with their connected friends. 
* As a user, I want to be able to start and continue a private conversation with other users.

## Administrator - User Account Management
Administrators can see what profiles have been doing on the website. Administrators can block or warn users that have misused the website.
* As an admin, I want to be able to view all users’ accounts and their activity on the website.
* As an admin, I want to be able to deactivate accounts that have used inappropriate language or abused other users.
* As an admin, I want to be able to send a warning to an account that has participated in inappropriate behavior on the website.

## Administrator - Moderate Submissions & Poll Activities
Administrators can see what polls have been reported by other users. Administrators can also delete polls or comments that are deemed inappropriate.
* As an admin, I want to be able to see the collection of polls that have been reported.
* As an admin, I want to be able to delete polls or comments with inappropriate content.
