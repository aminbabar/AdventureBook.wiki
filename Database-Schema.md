# Schema

## `users`
| column          | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `birthday`        | date      | not null                  |
| `city`            | string    |                           |
| `work`            | string    |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
- index on `email, unique: true`
- index on `session_token, unique: true`


## `posts`
| column     | data type | details               |
|------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`  | integer   | not null, indexed     |
| `body`       | text      | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
- index on `user_id`
- `user_id` is foreign key for the users table


## `comments`
| column     | data type | details               |
|------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `post_id`    | integer   | not null, indexed     |
| `user_id`    | integer   | not null, indexed     |
| `body`       | text      | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
- index on `post_id`
- `post_id` is foreign key for `posts` table
- `user_id` is foreign key for `users` table


## `likes`
| column     | data type | details               |
|------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `post_id`    | integer   | not null, indexed     |
| `user_id`    | integer   | indexed               |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
- index on `post_id`
- index on `user_id`
- `post_id` is foreign key for `posts` table
- `user_id` is foreign key for `users` table

- (can i just have one table for comment and body likes?)


## `friends`
| column     | data type | details               |
|------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `friend_id`  | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
- index on `user_id`
- index on `friend_id`
- `friend_id` is foreign key for `users` table
- `user_id` is foreign key for `users` table


## `friend_requests`
| column     | data type | details               |
|------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `friend_id`  | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
- index on `user_id`
- index on `friend_id`
- `friend_id` is foreign key for `users` table
- `user_id` is foreign key for `users` table