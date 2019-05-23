# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user's account information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `profiles`
+ `GET /api/profiles` - returns the all created profiles
+ `GET /api/profiles/:profile_id` - return the account information on mylist, watched videos, and recommendations
+ `POST /api/profiles/` - creates a new profile for the user
+ `DELETE /api/profiles/:profile_id` - delete a profile

### `videos`
+ `GET /api/chirps/:id` - returns video
+ `POST /api/chirps` - creates a video
+ `PATCH /api/chirps/:id` - edit a video

### `movies`
+ `GET /api/movies/:movie_id` - show movie's information
+ `DELETE /api/chirps/:chirp_id/likes` - unlike a chirp

### `series`
+ `GET /api/chirps/:chirp_id/likes` - show series' information and episode list
+ `DELETE /api/chirps/:chirp_id/likes` - unlike a chirp

### `ratings`
+ `POST /api/profiles/:profile_id/videos/:video_id` - assign a rating

### `genres`
+ `GET /api/genres/:genre_id` - get genre information

Note: likes does not include a `GET` route because we will have these routes render the `api/chirps/show.json.jbuilder` view. See [Sample State](sample-state).