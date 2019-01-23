# Database Schema

## `Users`

| column name         | data type | details                   |
|:--------------------|:---------:|:--------------------------|
| `id`                | integer   | not null, primary key     |
| `alias`             | string    | not null, indexed         |
| `salt`              | integer   | not null, indexed         |
| `email`             | string    | not null, indexed, unique |         
| `password_digest`   | string    | not null                  |
| `session_token`     | string    | not null, indexed, unique |
| `image_url`         | string    | optional                  |
| `created_at`        | datetime  | not null                  |
| `updated_at`        | datetime  | not null                  |
  
+ index on `[alias, salt]`

## `ServerMemberships`

Joins table between members and servers.

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `member_id`          | integer   | not null, foreign key          |
| `server_id`          | integer   | not null, foreign key          |
| `notifications`      | integer   | optional                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `member_id` references `Users`
+ `server_id` references `Servers`
+ index on `[member_id, server_id] unique: true`
  
## `Servers`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `admin_id`           | integer   | not null, foreign key          |
| `server_name`        | string    | not null, indexed              |
| `path`               | string    | not null                       |           
| `image_url`          | string    | optional                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `admin_id` references `Users` 

## `ChatChannels`

| column name    | data type | details               |
|:---------------|:----------|:----------------------|
| `id`           | integer   | not null, primary key |
| `channel_name` | string    | not null, indexed     |
| `server_id`    | integer   | not null, foreign key |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

+ `server_id` references `Servers`

## `ChannelMessages`

Messages inside channels.

| column name  | data type | details               |
|:-------------|:----------|:----------------------|
| `id`         | integer   | not null, primary key |
| `body`       | string    | not null              |
| `author_id`  | integer   | not null, foreign key |
| `channel_id` | integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

+`author_id` references `Users`
+`channel_id` references `ChatChannels`

## `DirectMessages`

Messages between two people.

| column name  | data type | details               |
|:-------------|:----------|:----------------------|
|`id`          | integer   | not null, primary key |
|`body`        | string    | not null              |
|`sender_id`   | integer   | not null, foreign key |
|`receiver_id` | integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

+ index on `[sender_id, receiver_id] unique: true`

# Bonus Stage

## `VoiceChannels`

| column name          | data type | details               |
|:---------------------|:----------|:----------------------|
|`id`                  | integer   | not null, primary key |
|`channel_name`        | string    | not null              |
|`server_id`           | integer   | not null              |
| `created_at`         | datetime  | not null              |
| `updated_at`         | datetime  | not null              |

+ `server_id` references `Servers`

## `Friends`

| column name  | data type | details               |
|:-------------|:----------|:----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null              |
| `friend_id`  | integer   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

+ `user_id` references `Users`
+ `friend_id` references `Users`

## `Roles`

Join table of roles of members of servers

| column name | data type | details |
|:-|:-|:-|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null|
|`server_id`|integer|not null|
|`role`|integer|not null|
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `Users`
+ `server_id` references `Servers`

## `Reactions`

| column name | data type | details |
|:-|:-|:-|
|`id`|integer|not null, primary key|
|`author_id`|integer|not null|
|`message_id`|integer|not null|
|`emoji`|string|not null|

+ `author_id` references `Users`
+ May need to incorporate separate reaction tables for the channel messages and direct messages