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
| `user_id`       | bigint        | not null, indexed, foreign key |
| `name`          | string        | not null                       |
| `address`       | string        | not null                       |
| `city`          | string        | not null                       | 
| `state`         | string        | not null                       |
| `country`       | string        | not null                       |
| `zip_code`      | int           | not null                       | 
| `longitude`     | float         | not null                       |
| `latitude`      | float         | not null                       | 
| `capacity`      | int           | not null                       |
| `price`         | float         | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

+ `user_id` references `users`
+ `belongs_to :owner, foreign_key: :user_id`
+ `has_many :reviews`
+ `has_many :spot_amenities`

## `bookings` ##
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `spot_id`       | bigint        | not null, foreign key |
| `user_id`       | bigint        | not null, foreign key |
| `num_guests`    | int           | not null              |
| `price`         | float         | not null              |
| `start_date`    | datetime      | not null              |
| `end_date`      | datetime      | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

+ `spot_id` references `spots`
+ `user_id` references `users`
+ `belongs_to :spot`
+ `belongs_to :user`
+ `has_many :spot_amenities`
+ `has_many :amenities through: :spot_amenities source: :spot`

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

## spot_amenities ## 

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `spot_id`       | bigint        | not null, indexed, foreign key |
| `amenities_id`  | bigint        | not null, indexed, foreign key |

+ `spot_id` references `spots`
+ `amenities_id` references `amenities`
+ `belongs_to :spot`
+ `belongs_to :amenity`

## amenities ## 

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `name`          | string        | not null              |

+ `has_many :spot_amenities`
+ `has_many :spots through: :spot_amenities source: :spot`
