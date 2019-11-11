# Database Schema

***

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on `username, unique: true`
* index on `session_token, unique: true`



## `matches` 
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| user_id         | integer   | not null, indexed, foreign key |
| matched_user_id | integer   | not null, indexed, foreign key |
| is_matched      | boolean   | not null, default: false       |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |
* `user_id` references users
* `matched_user_id` references users 
* index on `[:user_id, :matched_user_id], unique: true`



## `messages`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign key |
| recipient_id | integer   | not null, indexed, foreign key |
| match_id     | integer   | not null, indexed, foreign key |
| body         | text      | not null                       |
| read         | boolean   | not null, default: false       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* `user_id` references `users`
* `recipient_id` references `users`
* `match_id` references `matches`
* index on `[:user_id, :recipient_id]`



## `profiles`
| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| id                    | integer   | not null, primary key          |
| user_id               | integer   | not null, indexed, foreign key |
| fname                 | string    | not null, indexed              |
| location              | string    | not null, indexed              |
| bio                   | text      | not null                       |
| identify_as           | string    | not null, indexed              |
| looking_for           | string    | not null, indexed              |
| compatibility_answers | string    | not null                       |
| created_at            | datetime  | not null                       |
| updated_at            | datetime  | not null                       |
* `user_id` references `users` 
* index on `looking_for`
* index on `location`
* index on `identify_as`



## `images`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| image_url   | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `user_id` references `users` 