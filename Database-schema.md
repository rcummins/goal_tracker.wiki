# Database schema

## `users`

| column name       | data type | details |
| -----------       | --------- | ------- |
| `id`              | integer   | not null, primary key |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null |
| `session_token`   | string    | not null, indexed, unique |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `goals`

| column name   | data type | details |
| -----------   | --------- | ------- |
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed, foreign key |
| `title`       | string    | not null |
| `description` | text      | |
| `due_date`    | date      | |
| `privacy`     | string    | not null, indexed |
| `completion`  | string    | not null, indexed |

* `user_id` references `users`
* index on `[user_id, completion]`
* index on `[user_id, privacy, completion]`

## `comments`

| column name        | data type | details |
| -----------        | --------- | ------- |
| `id`               | integer   | not null, primary key |
| `commentable_id`   | integer   | not null, indexed, polymorphic foreign key |
| `commentable_type` | string    | not null, indexed, polymorphic type |
| `author_id`        | integer   | not null, foreign key |
| `comment_text`     | text      | not null |

* `author_id` references `users`
* index on `[commentable_type, commentable_id]`