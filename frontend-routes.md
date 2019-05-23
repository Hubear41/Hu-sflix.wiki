## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `UserForm`
+ `/home`
  + `VideoIndex`
    + `VideoIndexItem`
    + `VideoDetails`
  + `ContinueWatchingIndex`
  + `RecommendationIndex`
+ `/users/:userId/profiles`
  + `ProfileIndex`
     + `ProfileForm`
+ `/movie/:movie_id`
  + `MovieShow`
  + `MovieDetails`
+ `/series/:series_id`
  + `SeriesShow`
  + `SeriesItemIndex`
  + `SeriesDetails`
