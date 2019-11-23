## Frontend Routes

The components are organized as follows: 

* `Root`
  * `App`
    * `NavBar`
    * `(Main Component)`
    * `Footer`

The following routes are defined in the `(Main Component)` within App:

* **`/`**
  * `Splash`
* **`/login`**
  * `SessionForm`
* **`/signup`**
  * `SessionForm`
* **`/home`**
  * `DoubleTake`
* **`/profiles/:profileId`**
  * `ProfileShow`
    * `/profiles/new`
      * `ProfileForm`
    * `/profiles/{currentUserProfileId}/edit`
      * `ProfileForm`
* **`/explore`**
  * `ProfileIndex`
* **`/search`**
  * `Search`
    * `SearchResults`
* **`/matches`**
  * `MatchIndex`
    * `/my-matches`
    * `/who-likes-you`
    * `/who-you-liked`
* **`/messages`**
  * `MessageIndex`
    * `/:conversationId` 
      * `MessageShow`
