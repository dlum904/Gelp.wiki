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

## `businesses`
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

## `reviews`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `rating`      | integer   | not null                       |
| `author_id`   | integer   | not null, foreign key, indexed |
| `business_id` | integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `author_id` references `users`
* `business_id` references `business`
* index on `author_id`
* index on `business_id`
## `images`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| image_url   | string    | not null                       |
| business_id | integer   | not null, indexed, foreign key |
* `business_id` references `business`
* index on `business_id`
## `review_images`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| image_url   | string    | not null                       |
| review_id   | integer   | not null, indexed, foreign key |
| author_id   | integer   | not null, indexed, foreign key |
* `review_id` references `reviews`
* `author_id` references `users`
* index on `review_id`
* index on `author_id`