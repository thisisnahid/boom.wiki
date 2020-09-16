Components are organized as follows:
* `Root`
    * `App`
        * `NavBar`
        * (main component goes here)
        * `Footer`
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* /
    * Splash
* /login
    * SessionForm
* /signup
    * SessionForm
* /feed
    * TrackIndex
        * TrackIndexItem
* /users/:userId
    * ProfileComponent
    * TrackIndex
        * TrackIndexItem
* /tracks/new
    * TrackForm
* /tracks/:trackId
    * TrackShow
* /tracks/:trackId/edit
    * TrackForm