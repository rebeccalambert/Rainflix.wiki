# Database Schema

## **`users`**

| column name      | data type | details                   |
|------------------|:---------:|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`       | string    | not null                  |
| `email`          | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many` saved videos

## **`videos`**

| column name    | data type | details               |
|----------------|:---------:|-----------------------|
| `id`           | integer   | not null, primary key |
| `title`        | string    | not null, indexed     |
| `video_url`    | string    | not null, unique      |
| `length`       | integer   | not null              |
| `category`     | string    | not null, indexed     |
| `overview`     | string    | not null              |
| `thumbnail_pic`| string    | not null              |
| `type`         | string    | not null              |

* index on `title`
* `video_url, unique: true`
* index on `category`; category is either: preview or video
* `has_many` saved

## **`my_list`**

| column name | data type | details               |
|-------------|:---------:|-----------------------|
| `id`        |  integer  | not null, primary key |
| `profile_id`|  integer  | not null, indexed     |
| `video_id`  |  integer  | not null, indexed     |

* index on `profile_id` (users)
* index on `video_id` (videos)
* `belongs_to` user 
* `belongs_to` video
