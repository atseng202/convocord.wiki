# Database Schema

## `users`
|  column name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | data type | details &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;             |
| ------------------------------------------------------------- |:---------:| ---------------------------------------------------------------------------------------- |
| `id`              | integer     | not null, primary key       |
| `username`        | string      | not null, indexed, unique   |
| `email`           | string      | not null, indexed, unique   | 
| `password_digest` | string      | not null                    |
| `session_token`   | string      | not null, indexed, unique   |
| `created_at`      | datetime    | not null                    |
| `updated_at`      | datetime    | not null                    |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `servers`
|  column name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | data type | details &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;             |
| ------------------------------------------------------------- |:---------:| ---------------------------------------------------------------------------------------- |
| `id`              | integer     | not null, primary key       |
| `moderator_id`    | integer     | not null, indexed           |
| `name`            | string      | not null, indexed, unique   | 
| `created_at`      | datetime    | not null                    |
| `updated_at`      | datetime    | not null                    |
* `moderator_id` references `users`
* index on `moderator_id`
* index on `name, unique: true`

## `categories`
|  column name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | data type | details &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;             |
| ------------------------------------------------------------- |:---------:| ---------------------------------------------------------------------------------------- |
| `id`              | integer     | not null, primary key       |
| `server_id`       | integer     | not null, indexed           |
| `name`            | string      | not null, indexed, unique   | 
| `created_at`      | datetime    | not null                    |
| `updated_at`      | datetime    | not null                    |
* `server_id` references `servers`
* index on `server_id`
* index on `name, unique: true`

## `channels`
|  column name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | data type | details &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;             |
| ------------------------------------------------------------- |:---------:| ---------------------------------------------------------------------------------------- |
| `id`              | integer     | not null, primary key       |
| `category_id`     | integer     | not null, indexed           |
| `name`            | string      | not null, indexed, unique   | 
| `created_at`      | datetime    | not null                    |
| `updated_at`      | datetime    | not null                    |
* `category_id` references `categories`
* index on `category_id`
* index on `name, unique: true`

## `users_servers`
|  column name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | data type | details &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;             |
| ------------------------------------------------------------- |:---------:| ---------------------------------------------------------------------------------------- |
| `id`              | integer     | not null, primary key       |
| `user_id`         | integer     | not null, indexed           |
| `server_id`       | integer     | not null, indexed           |
| `created_at`      | datetime    | not null                    |
| `updated_at`      | datetime    | not null                    |
* `server_id` references `servers`
* `user_id` references `users`
* index on `[:user_id, :server_id], unique: true`

## `messages`
|  column name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | data type | details &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;             |
| ------------------------------------------------------------- |:---------:| ---------------------------------------------------------------------------------------- |
| `id`               | integer     | not null, primary key       |
| `content`          | string      | not null                    |
| `messageable_id`   | integer     | not null, indexed           | 
| `messageable_type` | string      | not null, indexed           | 
| `author_id`        | integer     | not null, indexed           | 
| `created_at`       | datetime    | not null                    |
| `updated_at`       | datetime    | not null                    |
* `messageable_id` references `channels` or `privateservers`
* `author_id` references `users`
* index on `author_id`
* index on `[:messageable_type, :messageable_id]`

## `privateservers`
|  column name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | data type | details &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;             |
| ------------------------------------------------------------- |:---------:| ---------------------------------------------------------------------------------------- |
| `id`              | integer     | not null, primary key       |
| `member1_id`      | integer     | not null, indexed           |
| `member2_id`      | integer     | not null, indexed           |
| `created_at`      | datetime    | not null                    |
| `updated_at`      | datetime    | not null                    |
* `member1_id` references `users`
* `member2_id` references `users`
* index on `[:member1_id, :member2_id], unique: true`



## `friends`
|  column name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | data type | details &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;             |
| ------------------------------------------------------------- |:---------:| ---------------------------------------------------------------------------------------- |
| `id`              | integer     | not null, primary key       |
| `user1_id`        | integer     | not null, indexed           |
| `user2_id`        | integer     | not null, indexed           |
| `created_at`      | datetime    | not null                    |
| `updated_at`      | datetime    | not null                    |
* `user1_id` references `users`
* `user2_id` references `users`
* index on `[:user1_id, :user2_id], unique: true`
* index on `[:user2_id, :user1_id]`

 Note: Bidirectional indexing added to allow for efficient querying of `user1_id` friends or `user2_id` friends.
