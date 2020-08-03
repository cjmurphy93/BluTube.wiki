# Postgres Database Schema

## `users`

| **Column Name** | **Data Type** | **Details** |
|:---------------:|:-------------:|:--------:|
| `id` | integer | not null, primary key |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `email` | string | not null, index, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, index, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `videos`

| **Column Name** | **Data Type** | **Details** |
|:---------------:|:-------------:|:--------:|
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed|
| `description` | string | not null |
| `creator_id` | integer | not null, index, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `creator_id` references `users`

## `likes`

| **Column Name** | **Data Type** | **Details** |
|:---------------:|:-------------:|:--------:|
| `id` | integer | not null, primary key |
| `dislike` | boolean | not null |
| `liker_id` | integer | not null, index, foreign key |
| `video_id` | integer | not null, index, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `liker_id` references `users`
* `video_id` references `videos`
* index on `[:liker_id, :video_id], unique: true`

## `comments`

| **Column Name** | **Data Type** | **Details** |
|:---------------:|:-------------:|:--------:|
| `id` | integer | not null, primary key |
| `body` | string | not null|
| `author_id` | integer | not null, index, foreign key |
| `video_id` | integer | not null, index, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `author_id` references `users`
* `video_id` references `videos`