## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at `     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `business`
| column name    | datatype | details               |
|----------------|----------|-----------------------|
| `id`             | integer  | not null, primary key |
| `name`           | string   | not null              |
| `city`           | string   | not null              |
| `state`          | string   | not null              |
| `zip_code`       | integer  | not null              |
| `category`       | string   | not null              |
| `phone`          | integer  | not null              |
| `website`        | string   |                       |
| `street_address` | string   |                       |
| `your_email`     | string   | not null, unique      |
| `owner_id`        | integer  | not null, indexed foreign key|
* `owner_id` references `users`
* index on `owner_id`
