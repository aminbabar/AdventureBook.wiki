# Schema

## `users`
| column          | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, unique          |
| `email`           | string    | not null, unique          |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## `posts`
| column     | data type | details               |
|------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `author_id`  | integer   | not null, indexed     |
| `body`       | text      | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |


## `comments`
| column     | data type | details               |
|------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `post_id`    | integer   | not null, indexed     |
| `author_id`  | integer   | indexed               |
| `body`       | text      | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |


## `likes`
| column     | data type | details               |
|------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `post_id`    | integer   | not null, indexed     |
| `user_id`    | integer   | indexed               |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |


- (can i just have one table for comment and body likes?)


## `friends`
| column     | data type | details               |
|------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `friend_id`  | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |


## `friend_requests`
| column     | data type | details               |
|------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `friend_id`  | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |