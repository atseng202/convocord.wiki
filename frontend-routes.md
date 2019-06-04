# Frontend Routes

Our components are organized as follows:
* `Root`
    * `App`
        * (main component goes here)

The following routes, defined in `App`, will render all the main components (Priorities are `servers`, `channels`, live chat, and `privateservers` for direct messages)

* `/welcome` - (Redirects here if no user logged in)
	* `Splash` 
* `/login`
	* ` SessionForm`
* ` /signup`
	* ` SessionForm`
* `/`  - (Redirect here if user is logged in)
	* `ServerIndex`
		* `ServerIndexItem`
	* `Dashboard` - (exact path)
	* `DMUserIndex` - (fetchPrivateservers(state.session.userId) )
		* `DMUserIndexItem` (user icon + username, links to /privateservers/:privateserverId
	* `DirectionsComponent` - (occupies space of main content) 
* `/server/@me` - (implement later as a bonus as friends are bonus, DM can occur with any user)
	* `FriendsComponent` - (header with links to Add Friend or see All Friends)
		* `FriendsIndex` -  (if selecting All Friends)
		* `FriendForm` -  (if selecting Add Friend)
* `/servers/:serverId/categories/:categoryId/channels/:channelId` 
	* `ServerDetail` -  (in place of Dashboard, Categories and Link to channels)
	* `MessageIndex` - (messages of the specific channel)
		* `MessageIndexItem` - (user thumbnail, name, content, updated_at, content 
			* `UserModal` - modal to message a user
	* `ServerMembersIndex `
* `/servers/new`
	* `ServerForm`
* `/privateservers/:privateserverId`  - (for private messages)
	* `MessageIndex` -  (messages of the private conversation with participating user)
		* `MessageIndexItem`



