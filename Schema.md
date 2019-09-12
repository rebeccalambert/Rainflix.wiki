# Database Schema

## **`users`**

| column name      | data type | details                   |
|------------------|:---------:|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

* index on `username, unique: true`
* index on `session_token, unique: true`
* `has_many` saved videos

## **`videos`**

| column name    | data type | details               |
|----------------|:---------:|-----------------------|
| `id`           | integer   | not null, primary key |
| `title`        | string    | not null, indexed     |
| `length`       | integer   | not null              |
| `category`     | text      | not null, indexed     |
| `overview`     | text      | not null              |
| `rating`       | string    | not null              |
| `year`         | string    | not null              |
| `starring`     | string    | not null              |
| `thumbnail_url`| string    | not null              |
| `video_url`    | string    | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

* index on `title`
* index on `category`
* `category` is a string of all relevant tags
* `has_many` saved by user 
* `length` in minutes

## **`my_list`**

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| `id`        |  integer  | not null, primary key          |
| `profile_id`|  integer  | not null, foreign key, indexed |
| `video_id`  |  integer  | not null, foreign key, indexed |
| `created_at`|  datetime | not null                       |
| `updated_at`|  datetime | not null                       |

* `profile_id` references `users`
* index on `profile_id`
* `video_id` references `videos`
* index on `video_id` 
* `belongs_to` user 
* `belongs_to` video
