Hour components will be organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/home`
  * `VideoIndex`
* `search/:query`
  * `SearchVideoIndex`
* `/home/:videoId`
  * `VideoIndexItem`
* `/video/:id`
  * `VideoShowPage`
* `/users/:userId/my-list`
  * User's saved `VideoIndex`


