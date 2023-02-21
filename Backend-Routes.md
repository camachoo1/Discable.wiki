# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users` - user info 
+ `POST /api/users` - sign up for new user

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `servers`
+ `GET /api/servers` - returns servers that a member is subscribed to
+ `GET /api/servers/:server_id` - returns server by the ID
+ `POST /api/servers` - creates a server
+ `PATCH /api/servers/:server_id` - edit a server
+ `DELETE /api/servers/:server_id` - delete a server

### `channels`
+ `GET /api/channels` - returns channels that a member is subscribed to
+ `GET /api/channels/:channel_id` - returns channel by the ID
+ `POST /api/channels` - creates a channel
+ `PATCH /api/channels/:channel_id` - edit a channel
+ `DELETE /api/channels/:channel_id` - delete a channel

### `messages`
+ `POST /api/messages` - create message
+ `PATCH /api/messages/:message_id` - edit current message
+ `DELETE /api/messages/:message_id` - delete current message

### `server_subscriptions`
+ `POST /api/server_subscriptions` - creates a new server subscription
+ `DELETE /api/server_subscriptions/:id` - deletes an existing server subscription

### `channel_subscriptions`
+ `POST /api/channel_subscriptions` - creates a new channel subscription
+ `DELETE /api/channel_subscriptions/:id` - deletes an existing channel subscription

### `friends`
+ `POST /api/friends` - create a new friend connection (add a friend)
+ `DELETE /api/friends/:id` - delete an existing friend