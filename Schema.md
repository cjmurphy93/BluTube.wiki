# Postgres Database Schema

## `users`

| **Column Name** | **Data Type** | **Details** |
|:---------------:|:-------------:|:--------:|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `videos`

| **Column Name** | **Data Type** | **Details** |
|:---------------:|:-------------:|:--------:|
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed|
| `uploader_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `uploader_id` references `users`
* index on `uploader_id`
* index on `title`

## `likes`

| **Column Name** | **Data Type** | **Details** |
|:---------------:|:-------------:|:--------:|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `video_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `user_id` references `users`
* `video_id` references `videos`
* index on `[:user_id, :video_id], unique: true`

