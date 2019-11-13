## Frontend Routes

The components are organized as follows: 

* `Root`
  * `App`
    * `NavBar`
    * `(Main Component)`
    * `Footer`

The following routes are defined in the `(Main Component)` within App:

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/home (or /doubletake)`
  * `DoubleTakeIndex`
    * `DoubleTakeHeader`
      * `DoubleTakeHeaderItem`
    * `DoubleTakeProfile`
* `/users/:userId`
  * `ProfileShow`
* `/explore`
  * `ExploreIndex`
    * `ExploreIndexItem`
* `/search`
  * `SearchIndex`
    * `SearchIndexItem`
* `/likes`
  * `WhoYouLikeIndex`
    * `WhoYouLikeIndexItem`
  * `WhoLikesYouIndex (locked)`
    * `WhoLikesYouIndexItem`
* `/messages`
  * `MessageIndex`
    * `MessageIndexItem`
    * `MessageIndexForm`
* `/profiles/:profileId`
  * `ProfileShow`
* `/profiles/{ currentUserProfileId }/edit`
  * `ProfileForm`
