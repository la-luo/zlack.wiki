# Backend Routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### users
* `POST /api/users` - sign up
### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### workspaces
* `GET /api/workspaces/:id` - obtain a specific workspace
* `POST /api/workspaces` - create a workspace
* `PATCH /api/workspaces/:id` - edit a workspace
### channels
* `GET /api/workspaces/:workspace_id/channels` - obtain all channels in a specific workspace
* `POST /api/workspaces/:workspace_id/channels` - create a channel in a specific workspace
* `PATCH /api/channels/:channels_id` - edit a channel
* `GET /api/channels/:channel_id/messages` - obtain all messages in a specific channel
* `POST /api/channels/:channel_id/messages` - create a new message in a specific channel
### direct conversations
* `GET /api/workspaces/:workspace_id/conversations` - obtain all conversations in a specific workspace
* `POST /api/workspaces/:workspace_id/conversations` - create a conversation in a specific workspace
* `DELETE /api/conversations/:conversation_id` - delete a conversation
* `GET /api/conversations/:conversation_id/messages` - obtain all messages in a specific conversation
* `POST /api/conversations/:conversation_id/messages` - create a new message in a specific channel