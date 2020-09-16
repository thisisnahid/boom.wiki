Components are organized as follows:
* `Root`
    * `App`
        * `NavBar`
        * (main component goes here)
        * `Footer`
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/discover`
    * `TrackIndex`(randomly ordered)
        * `TrackIndexItem`
* `/users/:userId`
    * `ProfileComponent`
    * `TrackIndex`
        * `TrackIndexItem`
    * `PlaylistIndex`
        * `PlaylistIndexItem`
* `/tracks/upload`
    * `TrackForm`
* `/tracks/:trackId/edit`
    * `TrackForm`
* `/likes/:likeId`
    * `LikeForm`
* when logged in:
    * `PlayBar`
        * `PlayBarControls`
### BONUS
* `/playlists/new`
    * `PlaylistForm`
* `/playlists/:playlistId`
    * `PlaylistShow`
* `/playlists/:plistId/edit`
    * `PlaylistForm`

