# This is a layout of the API routes which will be used for CRUD functionality with the database.

## Users
##### `GET /api/user/:id` -- Returns user data
##### `GET /api/user/:id/friends` -- Returns a users friends
##### `POST /api/users/login` -- Login user with provided credentials
  * Body: user login data
##### `POST /api/users/signup` -- Generates a new user object and creates a new session
  * Body: initial user data
##### `POST /api/user/:id/friends` -- Add friends
  * Body: friend user object
##### `PUT /api/users/:id` -- Edit user data
  * Body: updated data
##### `DELETE /api/users/logout` -- Logout user and delete session
##### `DELETE /api/users/:id/friends/:id` -- Remove a friend

## Servers
##### `GET /api/server/:id` -- Used to get the main server page (general channel)
##### `POST /api/server` -- Creates a new server instance
  * Body: initial server data
##### `PUT /api/server/:id` -- Allows editing of server name
  * Body: updated server name
##### `DELETE /api/server/:id` -- Permanently deletes a server 

## Channels
##### `GET /api/channel/:id` -- Used to get the specific channel
##### `POST /api/channel` -- Creates a new channel instance in a server
  * Body: initial server data
##### `PUT /api/channel/:id` -- Allows editing of channel name
  * Body: updated channel name
##### `DELETE /api/channel/:id` -- Permanently deletes a channel

## Messages
##### `POST /api/messages` -- Used to create a new message
  * Body: initial message data
##### `PUT /api/messages/:id` -- Allows editing of a message
  * Body: updated message body
##### `DELETE /api/messages/:id` --Permanently deletes a message

## Private Messages
##### `GET /api/private-message` -- Returns private messages
##### `POST /api/private-message` -- Creates a private message
  * Body: initial message data
##### `PUT /api/private-message/:id` -- Edit a private message
  * Body: updated message body
##### `DELETE /api/private-message/:id` -- Delete a private message

