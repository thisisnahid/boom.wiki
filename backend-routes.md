## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed tracks and playlists, and for the search feature
* `PATCH /api/users/:id` - edits a user profile
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `tracks`
* `GET /api/tracks` - returns relevant tracks (filtered by params) and for the search feature
* `GET /api/tracks/:id` - returns a track
* `POST /api/tracks` - creates a track
* `PATCH /api/tracks/:id` - edits a track
* `DELETE /api/tracks/:id` - removes a track
### `follows`
* `POST /api/user/:artist_id/follows` - follow a user
* `DELETE /api/user/:artist_id/follows` - unfollow a user
### `comments`
* `GET /api/tracks/:track_id/comments` - returns relevant comments (filtered by params)
* `GET /api/tracks/:track_id/comments/:id` - returns a comment
* `POST /api/tracks/:track_id/comments` - creates a comment
* `PATCH /api/tracks/:track_id/comments/:id` - edits a comment
* `DELETE /api/tracks/:track_id/comments/:id` - removes a comment
### `playlists`
* `GET /api/playlists` - returns relevant playlists (filtered by params) and for the search feature
* `GET /api/playlists/:id` - returns a playlist
* `POST /api/playlists` - creates a playlist
* `PATCH /api/playlists/:id` - edits a playlist
* `DELETE /api/playlists/:id` - removes a playlist
### `likes`
* `POST /api/track/:track_id/likes` - likes a track
* `DELETE /api/track/:track_id/likes` - unlikes a track
* `POST /api/track/:track_id/comment/:comment_id/likes` - likes a comment
* `DELETE /api/track/:track_id/comment/:comment_id/likes` - unlikes a comment
* `POST /api/playlist/:playlist_id/likes` - likes a playlist
* `DELETE /api/playlist/:playlist_id/likes` - unlikes a playlist