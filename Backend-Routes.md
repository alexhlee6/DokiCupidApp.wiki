# Backend Routes

## HTML
* `GET / StaticPagesController#root`


## API Endpoints

### `users`
* `GET api/users` - returns user info for current user, matched users, displayed users
* `POST api/users` - signing up new user
* `GET api/users/:userId` - returns a specific user's info

### `session`
* `POST /api/session` - login user
* `DELETE /api/session` - logout user

### `matches` 
* `GET /api/matches/` - returns all users matched with the current user, users who "liked" current user, and users who the current user "liked" 
* `POST /api/matches` - if match already exists in database, set `is_matched` to `true` and return the match; if no match exists yet, creates a match between current user and another user with `is_matched` defaulting to `false`
* `DELETE /api/matches/:matchId` - destroys match between current user and other user

### `profiles`
* `GET /api/profiles` - returns relevant profiles as an array or object
* `GET /api/profiles/:id` - returns specific user's profile and details
* `POST /api/profiles` - create a user's profile
* `PATCH /api/profiles/:currentUserId` - editing current user's own profile
* `DELETE /api/profiles/:currentUserId` - delete user's own profile (can create a new one) 

### `photos` 
* `DELETE /api/photos/:photoId` - find current user's ActiveStorage photo attachment by photoId and call `.purge`, then return the current user's updated profile (without deleted photo)

### `conversations` 
* `GET /api/conversations` - returns all of the current user's conversations and their respective matched users`
* `GET /api/conversations/:conversationId` - returns one of the current user's conversations and all of the current user's messages with the other user 
* `POST /api/conversations` - create/start a conversation with a matched user