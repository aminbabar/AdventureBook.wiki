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



