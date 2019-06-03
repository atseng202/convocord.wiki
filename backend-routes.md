# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/servers/:server_id/users` - returns user information for a particular server
* `POST /api/users` - sign up

### `privateservers`
* `GET /api/users/:user_id/privateservers` -includes the user’s correspondent users via has many through association
* `POST /api/privateservers` - creates a new PrivateServer (for Direct Messages)

### `session`
* POST /api/session - log in
* DELETE /api/session - log out

### `servers` 
* `GET /api/servers` - returns relevant servers (filtered by UsersServers of the current logged in user)
* `GET /api/servers/:id` - returns server (includes categories and channels of categories and messages for server)
* `POST /api/servers` - creates a new server
* `PATCH /api/servers/:id`  - edits a server
* `DELETE /api/servers/:id` - removes a server 

### `categories`
* `POST /api/categories` - creates a new category for a server
* `DELETE /api/categories/:id` - removes a category

### `channels`
* `POST /api/channels` - creates a new channel for a category
* `DELETE /api/channels/:id` - removes a channel

Note: categories and channels do not include a `GET` route because their respective API information will be rendered in `api/servers/show.json.jbuilder` view. 