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


## `profiles`
| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| id                    | integer   | not null, primary key          |
| user_id               | integer   | not null, indexed, foreign key |
| fname                 | string    | not null, indexed              |
| zipcode               | integer   | not null, indexed              |
| bio                   | text      | not null                       |
| identify_as           | string    | not null, indexed              |
| looking_for           | string    | not null, indexed              |
| compatibility_answers | string    | not null                       |
| created_at            | datetime  | not null                       |
| updated_at            | datetime  | not null                       |
* `user_id` references `users` 
* index on `looking_for`
* index on `zipcode`
* index on `identify_as`


## `matches` 
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| user_id           | integer   | not null, indexed, foreign key |
| requested_user_id | integer   | not null, indexed, foreign key |
| is_matched        | boolean   | default: false                 |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |
* `user_id` references users
* `requested_user_id` references users 
* index on `[:user_id, :requested_user_id], unique: true`


## `conversations`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| sender_id       | integer   | not null, indexed, foreign key |
| recipient_id    | integer   | not null, indexed, foreign key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |
* `sender_id` references `users`
* `recipient_id` references `users`
* index on `[:sender_id, :recipient_id], unique: true`



## `messages`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| user_id         | integer   | not null, indexed, foreign key |
| conversation_id | integer   | not null, indexed, foreign key |
| body            | text      | not null                       |
| read            | boolean   | default: false                 |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |
* `user_id` references `users`
* `conversation_id` references `conversations`
* index on `:user_id`
* index on `:conversation_id`
