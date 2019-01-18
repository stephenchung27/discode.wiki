# HTML
* `GET /` StaticPagesController#root

# API Endpoints
## `users`
* `GET /api/users` - returns the user information for messages, server member list, and user search feature
* `POST /api/users` - register an account
* `PATCH /api/users/:id` - edit user information including alias and avatar
## `session`
* `POST /api/session` - log in
* `DESTROY /api/session` - log out
## `servers`
* `GET /api/servers` - returns servers that the user is subscribed to
* `POST /api/servers` - creates a server
* `PATCH /api/servers/:id` - edits a server's name
* `DELETE /api/servers/:id` - deletes a server
## `channels`
* `GET /api/servers/channels` - returns the list of channels for a server
* `POST /api/servers/channels` - creates a channel
* `PATCH /api/channels/:id` - edits a channel's name
* `DELETE /api/channels/:id` - deletes a channel
## `messages`
* `GET /api/servers/channels/messages` - returns the messages on a channel
* `POST /api/servers/channels/messages` - posts a message on a channel
* `PATCH /api/messages/:id` - edits a message
* `DELETE /api/messages/:id` - deletes a message
## `direct_messages`
* `GET /api/direct_messages` - returns direct messages between two people
* `POST /api/direct_messages` - sends a direct message between two people
* `PATCH /api/direct_messages/:id` - edits a direct message
* `DELETE /api/direct_messages/:id` - deletes a direct message
