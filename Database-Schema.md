# **Database Schema**

![Database Diagram](https://imgur.com/gallery/CjCl0FD)

## `boards`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `sections`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| order       | integer   | not null              |
| task_id     | integer   | not null, foreign key |
| board_id    | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `task_id` references `tasks` table
* `board_id` references `boards` table

## `tasks`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| order         | integer   | not null              |
| due_date      | datetime  |                       |
| description   | text      |                       |
| user_id       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users` table

## `users`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null                       |
| email         | string    | not null                       |
| about_me      | text      |                                |
| profile_pic_url| string   |                                |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |
