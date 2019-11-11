# Backend Routes

## HTML
* `GET / StaticPagesController#root`


## API Endpoints

### `users`
* `GET api/users` - returns user info for current user, matched users, displayed users
* `POST api/users` - signing up new user

### `session`
* `POST /api/session` - login user
* `DELETE /api/session` - logout user

### `matches` 
* `GET /api/matches/` - returns all users matched with the current user
* `GET /api/matches/:matchId` - returns a specific matched user's info 
* `POST /api/matches` - creates a match between current user and another user
* `DELETE /api/matches/:matchId` - deletes match between current user and other user

### `profiles`
* `GET /api/profiles` - returns relevant profiles (either randomized or filtered)
* `GET /api/profiles/:id` - returns specific user's profile and details
* `PATCH /api/profiles/:currentUserId` - creating/editing current user's own profile

### `messages` 
* `GET /api/messages` - returns all of the current user's most recent messages with each user`
* `GET /api/messages/:matchId` - returns all of the current user's messages with one user
* `POST /api/messages/:matchId` - creating a message to be shared with one user
* `DELETE /api/messages/:matchId/:messageId` - deleting a specific message sent by the current user
