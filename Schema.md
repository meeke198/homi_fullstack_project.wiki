# Postgres Database Schema
## `users`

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
* index on session_token, unique: true
* association: has_one cart
* association: has_many products_listings
* association: has_many reviews
* association: has_many cart_items

##  `products`
| Column name           | Data type | Details                             |
|-----------------------|-----------|-------------------------------------|
| `id`                  | integer   | not null, primary key               |
| `product_name`        | string    | not null                            |
| `category_id`         | integer   | not null, indexed, foreign key      |
| `labor_estimate`      | string    | not null                            |
| `price`               | integer   | not null                            |
| `image_url`           | string    | not null, indexed                   |
| `description`         | text      | not null, limit 300                 |
| `seller_id`           | integer   | not null,indexed,unique, foreign key|
| `created_at`          | datetime  | not null                            |
| `updated_at`          | datetime  | not null                            |
* index on: category_id, unique: true
* index on: seller_id, unique: true
* `category_id` references `categories`
* `seller_id` references `users`
* association: belongs_to seller
* association: has_many reviews

## `categories`
| Column name     | Data type | Details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `category_name` | string    | not null              |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

* association: has_many products

## `carts`
| Column name | Data type | Details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `user_id`   | integer   | not null, indexed, foreign key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |

* index on: user_id
* `user_id` references `users`
* association: has_many cart_items
* association: belongs_to user

## `cart_items`

| Column name | Data type| Details                                |
|-------------|----------|----------------------------------------|
| `id`        | integer  | not null, primary key                  |
| `cart_id`   | integer  | not null, unique, indexed, foreign key |
| `product_id`| integer  | not null, unique, indexed, foreign key |
| `quantity`  | integer  | not null                               |
| `created_at`| datetime | not null                               |
| `updated_at`| datetime | not null                               |

* index on: cart_id, unique: true
* index on: product_id, unique: true
* `cart_id` references `carts`
* `product_id` references `products`
* association: belongs_to product
* association: has_one cart


## `reviews`

| Column name   | Data type | Details                                |
|---------------|-----------|----------------------------------------|
| `id`          | integer   | not null, primary key                  |
| `reviewer_id` | integer   | not null, unique, indexed, foreign key |
| `product_id`  | integer   | not null, unique, indexed, foreign key |
| `content`     | text      | not null                               |
| `rating`      | integer   | not null                               |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |

* index on: product_id, unique: true
* index on: reviewer_id, unique: true
* `product_id` references `products`
* `reviewer_id` references `users`
* association: belongs_to reviewer
* association: belongs_to product