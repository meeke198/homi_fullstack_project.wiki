# Postgres Database Schema
## users

| Column name       | Data type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `name`            | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `birthday`        | date      | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on email, unique: true
* index on name
* index on session_token, unique: true

##  products
| Column name           | Data type | Details               |
|-----------------------|-----------|-----------------------|
| `id`                  | integer   | not null, primary key |
| `product_name`        | string    | not null, indexed     |
| `product_category`    | string    | not null, indexed     |
| `labor_estimate`      | string    | not null              |
| `image_url`           | string    | not null, indexed     |
| `product_description` | text      | not null, limit 200   |
| `created_at`          | datetime  | not null              |
| `updated_at`          | datetime  | not null              |
* index on product_name, product_category, image_url

## reviews

| Column name  | Data type | Details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `content`    | text      | not null              |
| `user_id`    | integer   | not null              |
| `product_id` | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |

* index on product_id