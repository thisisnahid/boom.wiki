Components are organized as follows:
* `Root`
    * `App`
        * `NavBar`
        * (main component goes here)
        * `Footer`
        * `Playbar`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
    * `Splash`
* `/discover`
    * `TrackIndex`(randomly ordered)
        * `TrackIndexItem`
* `/users/:userId`
    * `ProfileComponent`
    * `TrackIndex`
        * `TrackIndexItem`
    * `FollowersIndex`
        * `FollowersIndexItem`
    * `FollowingsIndex`
        * `FollowingsIndexItem`
* `/tracks/:trackId`
    * `TrackShow`
        * `CommentIndex`
            * `CommentIndexItem`
* `/tracks/upload`
    * `TrackForm`
* `/tracks/:trackId/edit`
    * `TrackForm`

### BONUS
* `/playlists/new`
    * `PlaylistForm`
* `/playlists/:playlistId`
    * `PlaylistShow`
* `/playlists/:plistId/edit`
    * `PlaylistForm`

