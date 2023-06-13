# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `workspaces`
+ `GET /api/workspaces` - return a user's workspaces
+ `POST /api/workspaces` - create a workspace
+ `PATCH /api/workspaces` - edit a workspace
+ `DELETE /api/workspaces` - delete a workspace (if current user is owner)

### `messages`
+ `GET /api/messages` - return messages of current channel or direct message
+ `POST /api/messages` - create a message
+ `PATCH /api/messages` - edit a message (if current user is author)
+ `DELETE /api/messages` - delete a message (if current user is author)

### `direct_messages`
+ `GET /api/direct_messages` - return direct messages in workspace
+ `POST /api/direct_messages` - create a new direct message in workspace

### `channels`
+ `GET /api/channels` - return channels in workspace
+ `POST /api/channels` - create a new channel
+ `PATCH /api/channels` - edit a channel (if current user is owner)
