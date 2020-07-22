# Postgres Database Schema

## `users`

| **Column Name** | **Data Type** | **Details** |
|:---------------:|:-------------:|:--------:|
| `id` | integer | not null, primary key |
| `username` | string | not null, index, unique |
| `email` | string | not null, index, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, index, unique |
| `created_at` | timestamps | not null |
| `updated_at` | timestamps | not null |

## `videos`

| **Column Name** | **Data Type** | **Details** |
|:---------------:|:-------------:|:--------:|
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed|
| `description` | string | not null |
| `creator_id` | integer | not null, index, foreign key |
| `created_at` | timestamps | not null |
| `updated_at` | timestamps | not null |

* `creator_id` references `users`

## `likes`

| **Column Name** | **Data Type** | **Details** |
|:---------------:|:-------------:|:--------:|
| `id` | integer | not null, primary key |
| `liker_id` | integer | not null, index, foreign key |
| `video_id` | integer | not null, index, foreign key |
| `created_at` | timestamps | not null |
| `updated_at` | timestamps | not null |

* `liker_id` references `users`
* `video_id` references `videos`
* index on `[:liker_id, :video_id], unique: true`

## `dislikes`

| **Column Name** | **Data Type** | **Details** |
|:---------------:|:-------------:|:--------:|
| `id` | integer | not null, primary key |
| `disliker_id` | integer | not null, index, foreign key |
| `video_id` | integer | not null, index, foreign key |
| `created_at` | timestamps | not null |
| `updated_at` | timestamps | not null |

* `disliker_id` references `users`
* `video_id` references `videos`
* index on `[:disliker_id, :video_id], unique: true`

## `comments`

| **Column Name** | **Data Type** | **Details** |
|:---------------:|:-------------:|:--------:|
| `id` | integer | not null, primary key |
| `body` | string | not null|
| `author_id` | integer | not null, index, foreign key |
| `video_id` | integer | not null, index, foreign key |
| `created_at` | timestamps | not null |
| `updated_at` | timestamps | not null |

* `author_id` references `users`
* `video_id` references `videos`