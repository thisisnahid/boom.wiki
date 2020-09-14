# `users`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | integer not null, primary key |
| `email`  | string  | not null, indexed, unique |
| `username` | string  | not null, indexed, unique |
| `password_digest`  | string  | not null |
|`session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `email, unique: true`
* index on `username, unique: true`
* index on `session_token, unique: true`

# `tracks`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | integer not null, primary key |
| `title`  | string  | not null, indexed |
| `artist_id` | integer  | not null, indexed, foreign key |
| `genre_id`  | integer  | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `title`
* `artist_id` references `users`
* index on `artist_id`
* `genre_id` references `genres`
* index on `genre_id`

# `genres`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | integer not null, primary key |
| `genre`  | string  | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `genre`

# `follows`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | integer not null, primary key |
| `user_id` | integer  | not null, indexed, foreign key |
| `artist_id` | integer  | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `artist_id` references `users`
* index on `artist_id`
* `user_id` references `users`
* index on `user_id`
* index on `[artist_id, :user_id], unique: true`

# `comments`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | integer not null, primary key |
| `body`  | string  | not null |
| `track_id` | integer  | not null, indexed, foreign key |
| `user_id` | integer  | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `track_id` references `tracks`
* index on `track_id`
* `user_id` references `users`
* index on `user_id`

# `playlists`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | integer not null, primary key |
| `title`  | string  | not null, indexed |
| `user_id` | integer  | not null, indexed, foreign key |
| `genre`  | string  | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `title`
* `user_id` references `users`
* index on `user_id`

# `likes`

| column name  | data type | details |
| :------------- | :-------------: | ------------- |
| `id`  | integer  | integer not null, primary key |
| `user_id` | integer  | not null, indexed, foreign key |
| `track_id` | integer  | indexed, foreign key |
| `playlist_id` | integer  | indexed, foreign key |
| `comment_id` | integer  | indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `user_id` references `users`
* `track_id` references `tracks`
* `playlist_id` references `playlists`
* `comment_id` references `comments`
* index on `[:track_id, :user_id], unique: true`
* index on `[:playlist_id, :user_id], unique: true`
* index on `[:comment_id, :user_id], unique: true`