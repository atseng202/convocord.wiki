# Frontend Routes

Our components are organized as follows:
* `Root`
    * `App`
        * (main component goes here)

The following routes, defined in `App`, will render all the main components (Priorities are `servers`, `channels`, live chat, and `privateservers` for direct messages)

* `/` 
	* `Splash` 
* `/login` - (only if no user is logged in)
	* ` SessionForm`
* ` /signup`
	* ` SessionForm`
* `/servers`  - (only if user is logged in)
	* `ServerIndex`
		* `ServerIndexItem`
* `/servers/@me` - (implement friends component later as a bonus as friends are bonus, DM can occur with any user)
        * HomeIndex - (contains links to other general home routes and user DMs that are active)
                * `DMUserIndex` - (fetchPrivateservers(state.session.userId) )
		        * `DMUserIndexItem` (user icon + username, links to servers/@me/:privateserverId
	        * `DirectionsComponent` - (deprecating likely since `/servers` route is not a navigation option and only for rendering the index of servers) 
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
* `/servers/@me/:privateserverId`  - (for private messages)
	* `MessageIndex` -  (messages of the private conversation with participating user)
		* `MessageIndexItem`

