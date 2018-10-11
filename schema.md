# Database Schema
## users
| column name    | Data type  | details                   |
| -------------- |:----------:| -------------------------:|
| `id`             | integer    | not null, primary key     |
| username       | string     | not null, indexed         |
| email          | string     | not null, indexed, unique |
| img_url        | string     | not null                  |
| password_digest| string     | not null                  |
| session_token  | string     | not null, indexed, unique |
| created_at     | datetime   | not null                  |
| updated_at     | datetime   | not null                  |

## messages (polymorphic)
| column name    | Data type  | details                   |
| -------------- |:----------:| -------------------------:|
| id             | integer    | not null, primary key     |
| content        | text       | not null                  |
| author_id      | integer    | not null, indexed         |
| chat_room_id   | integer    | not null, indexed         |
| chat_room_type | string     | not null, indexed         |
| created_at     | datetime   | not null                  |
| updated_at     | datetime   | not null                  |
* chat_room_type references channels or direct conversations
* chat_room_id references channels or direct conversations

## workspaces(teams)
| column name    | Data type  | details                   |
| -------------- |:----------:| -------------------------:|
| id             | integer    | not null, primary key     |
| name           | string     | not null, indexed         |
| img_url        | string     | not null                  |
| created_at     | datetime   | not null                  |
| updated_at     | datetime   | not null                  |

## workspace_memberships
| column name    | Data type  | details                   |
| -------------- |:----------:| -------------------------:|
| id             | integer    | not null, primary key     |
| user_id        | integer    | not null, indexed         |
| workspace_id   | integer    | not null, indexed         |
| created_at     | datetime   | not null                  |
| updated_at     | datetime   | not null                  |
* Users and workspaces have a many-to-many relationship

## channels
| column name    | Data type  | details                   |
| -------------- |:----------:| -------------------------:|
| id             | integer    | not null, primary key     |
| name           | string     | not null, indexed         |
| workspace_id   | integer    | not null, indexed         |
| purpose        | string     | optional                  |
| public         | boolean    | not null, default true    |
| created_at     | datetime   | not null                  |
| updated_at     | datetime   | not null                  |
* Each channel belongs to a workspace

## channel_subscriptions
| column name    | Data type  | details                   |
| -------------- |:----------:| -------------------------:|
| id             | integer    | not null, primary key     |
| channel_id     | integer    | not null, indexed         |
| user_id        | integer    | not null, indexed         |
| created_at     | datetime   | not null                  |
| updated_at     | datetime   | not null                  |
* Users and channels have a many-to-many relationship

## direct-conversations
| column name    | Data type  | details                   |
| -------------- |:----------:| -------------------------:|
| id             | integer    | not null, primary key     |
| workspace_id   | integer    | not null, indexed         |
| created_at     | datetime   | not null                  |
| updated_at     | datetime   | not null                  |
* Each direct conversation belongs to a workspace

## direct-subscriptions
| column name    | Data type  | details                   |
| -------------- |:----------:| -------------------------:|
| id             | integer    | not null, primary key     |
| conversation_id| integer    | not null, indexed         |
| user_id        | integer    | not null, indexed         |
| created_at     | datetime   | not null                  |
| updated_at     | datetime   | not null                  |
* Users and direct conversations have a many-to-many relationship