# MVP List

Convocord is a chat application inspired by Discord. Users are able to join servers and engage in chatroom conversations with fellow users in particular channels of interest.

### 1. Hosting on Heroku (06/05/2018)

### 2. Account Creation and User Authentication (2 days)
* Users can sign up, sign in, and log out
* Users can demo login for site
* Users can't use site features without being logged in (view servers, create servers, chat)

### 3. Servers (2 days)
* Logged in users can create and delete servers that they moderate
* Moderators can edit server settings
* Users can view a list of servers that they belong to
* Users can leave servers
* Users can join a server via an invite link (TBD)

Thoughts In Progress: Users table could have a randomly generated referrer url and potentially servers table has a random server url that refreshes each day. When a user joins via server link, referrer url is the server's mod by default. Need to figure out how to set up servers so a user can share the server link and become the referrer of the new user joining (perhaps name.com/:referrer_url/:server_url). 

### 4. Channels Within Servers (2 Days)
* Moderators can create and delete channels underneath categories in servers
* Moderators can edit channel name
* Users can see a list of channels for the server

### 5. Live Chat in Channels (2 Days)
* Users can create messages in channels
* Users can view the history of messages in a channel
* Users can edit and delete their own messages
* Moderators can delete messages in their channels

### 6. Direct Messages in Private Servers (2 Days)
* Users can send messages to other users
* Users can view the history of private messages with recipients
* Users can edit and delete private messages
* Users can see a list of active private messages channels

### 7. User Profile (TBD)

### 8. Production README (0.5 days)