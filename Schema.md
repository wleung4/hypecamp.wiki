# Postgres Database Schema #

## `users` ## 
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many :spots`
+ `has_many :bookings`
+ `has_many :reviews`

## `spots` ##
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `name`          | string        | not null                       |
| `address`       | string        | not null                       |
| `city`          | string        | not null                       | 
| `state`         | string        | not null                       |
| `country`       | string        | not null                       |
| `zip_code`      | string        | not null                       | 
| `longitude`     | float         | not null                       |
| `latitude`      | float         | not null                       | 
| `capacity`      | int           | not null                       |
| `price`         | float         | not null                       |
| `user_id`       | bigint        | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

+ `user_id` references `users`
+ `belongs_to :owner, foreign_key: :user_id`
+ `has_many :reviews`

## `bookings` ##
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `spot_id`       | bigint        | not null, foreign key |
| `user_id`       | bigint        | not null, foreign key |
| `num_guests`    | int           | not null              |
| `start_date`    | datetime      | not null              |
| `end_date`      | datetime      | not null              |
| `price`         | float         | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

+ `spot_id` references `spots`
+ `user_id` references `users`
+ `belongs_to :spot`
+ `belongs_to :user`

## `reviews` ##
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `spot_id`       | bigint        | not null, foreign key |
| `user_id`       | bigint        | not null, foreign key |
| `date`          | datetime      | not null              |
| `rating`        | int           | not null              |
| `body`          | text          | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

+ `spot_id` references `spots`
+ `user_id` references `users`
+ `belongs_to :user`
+ `belongs_to :spot`
