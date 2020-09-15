# `users`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | not null, primary key |
| `email`  | string  | not null, indexed, unique |
| `username` | string  | not null, indexed, unique |
| `description`  | string  | optional |
| `password_digest`  | string  | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `email, unique: true`
* index on `username, unique: true`
* index on `session_token, unique: true`
* `has many tracks, comments, likes, follows, playlists`

# `tracks`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | not null, primary key |
| `title`  | string  | not null, indexed |
| `aws_url`  | string  | not null, indexed |
| `artist_id` | integer  | not null, indexed, foreign key |
| `genre_id`  | integer  | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `title`
* `artist_id` references `users`
* index on `artist_id`
* `genre_id` references `genres`
* index on `genre_id`
* `belong to a user`
* a track `has many likes, comments, has one genre`

# `genres`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | not null, primary key |
| `genre`  | string  | not null, indexed |

* index on `genre`

# `follows`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | not null, primary key |
| `follower_id` | integer  | not null, indexed, foreign key |
| `artist_id` | integer  | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `artist_id` references `users`
* index on `artist_id`
* `follower_id` references `users`
* index on `user_id`
* index on `[artist_id, :follower_id], unique: true`
* `belongs to a user`

# `comments`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | not null, primary key |
| `body`  | string  | not null |
| `track_id` | integer  | not null, indexed, foreign key |
| `user_id` | integer  | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `track_id` references `tracks`
* index on `track_id`
* `user_id` references `users`
* index on `user_id`
* `belongs to a user and track`
* a comment `has many replies`

# `playlists`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | not null, primary key |
| `title`  | string  | not null, indexed |
| `user_id` | integer  | not null, indexed, foreign key |
| `genre_id`  | integer  | not null, indexed, foreign key |
| `description`  | string  | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `title`
* `user_id` references `users`
* index on `user_id`
* `genre_id` references `genres`
* index on `genre_id`
* `belongs to a user`
* `has many tracks, follows, has one genre`

# `likes`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | not null, primary key |
| `liker_id` | integer  | not null, indexed, foreign key |
| `likable_id` | integer  | indexed, foreign key |
| `likable_type` | string  | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `liker_id` references `users`
* index on `liker_id`
* `liker` can like a `track, comment,` or `playlist`
* `belongs to a likable, polymorphic: true`
* likable types: `track, comment, playlist`