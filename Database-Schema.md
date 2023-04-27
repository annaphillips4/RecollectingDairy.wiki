# **Database Schema**

## `users`

| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id                | integer   | not null, primary key     |
| first_name         | string    | not null,                 |
| last_name          | string    | not null,                 |
| username          | string    | not null, unique          |
| email             | string    | not null, indexed, unique |
| hashed_password    | string    | not null,                 |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

## `lists`

| column name   | data type | details               |
|-------------  |-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| num_tasks      | integer   |                       |
| num_completed  | integer   |                       |
| notes         | string    |                       |
| owner_id       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `ownerId` references `users` table

## `tasks`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| completed     | boolean   | not null              |
| due_date       | datetime  |                       |
| start_date     | datetime  |                       |
| priority      | integer   |                       |
| repeat_period  | integer   |                       |
| repeat_type    | string    |                       |
| location      | string    |                       |
| estimate      | integer   |           default: 0  |
| tags          | string    |                       |
| notes         | string    |                       |
| list_id        | integer   | foreign key           |
| owner_id       | integer   | not null, foreign key |
| assigned_user  | integer   | foreign key           |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `list_id` references `lists` table
* `owner_id` references `users` table
* `assigned_user` references `users` table

## `subtasks`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| completed     | boolean   | not null              |
| due_date       | datetime  |                       |
| start_date     | datetime  |                       |
| priority      | integer   |                       |
| repeat_period  | integer   |                       |
| repeat_type    | string    |                       |
| location      | string    |                       |
| estimate      | integer   |           default: 0  |
| tags          | string    |                       |
| notes         | string    |                       |
| parent_task    | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `parent_task` references `tasks` table

## `user_list`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| user_id        | integer   | not null, foreign key |
| list_id        | integer   | not null, foreign key |
| edit_priv      | boolean   | not null              |

* `user_id` references `users` table
* `list_id` references `lists` table
