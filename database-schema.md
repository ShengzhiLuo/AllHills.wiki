# Postgres Database Schema

## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## `trails`
| **column name**    | **data type** | **details**                    |
|--------------------|---------------|--------------------------------|
| `id`               | integer       | not null, primary key          |
| `name`             | string        | not null, indexed, unique      |
| `longitude`        | float         | not null                       |
| `latitude`         | float         | not null                       |
| `length`           | integer       | not null                       |
| `difficulty_level` | string        | not null                       |
| `elevation_gain`   | integer       | not null                       |
| `route_type`       | string        | not null                       |
| `estimated_time`   | string        | not null                       |
| `description`      | text          | not null                       |
| `country`          | string        | not null                       |
| `city`             | string        | not null                       |
| `park_id`          | integer       | not null, indexed, foreign key |
| `created_at`       | datetime      | not null                       |
| `updated_at`       | datetime      | not null                       |

* `belongs_to park`
* `has_many photos`
* `has_many tags` 
* `has_many reviews`
* index on `name unique: true`
* index on `park_id` 

## `parks`
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `name`          | string        | not null, indexed, unique |
| `acreage`       | integer       | not null                  |
| `longitude`     | float         | not null                  |
| `latitude`      | float         | not null                  |
| `contact`       | integer       | not null                  |
| `description`   | text          | not null                  |
| `country`       | string        | not null                  |
| `state`         | string        | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

* index on `name, unique: true`
* `has_many trails`
* `has_many photos`
* `has_many tags`

## `reviews`
| **column name** | **data type** | **details**                     |
|-----------------|---------------|---------------------------------|
| `id`            | integer       | not null, primary key           |
| `description`   | text          | not null                        |
| `trail_date`    | date          | not null                        |
| `rating`        | integer       | not null                        |
| `comment`       | text          | not null                        |
| `user_id`       | integer       | not null, indexed, foreign key  |
| `trail_id`      | integer       | not null, indexed, foreign key  |
| `photo_id`      | integer       | not null, indexed               |
| `created_at`    | datetime      | not null                        |
| `updated_at`    | datetime      | not null                        |

* `belongs_to user`
* `belongs_to trail`
* index on `user_id`, `photo_id` and `trail_id`


## `photos`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `trail_id`      | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |
| `content`       | string        | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `belongs_to trail`
* `belongs_to user`
* index on `trail_id` and `user_id`

## `tags`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `description`   | string        | not null                       |
| `trail_id`      | integer       | not null, indexed, foreign key |
| `park_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `belongs_to trail`
* `belongs_to park`
* index on `trail_id` and `park_id`
