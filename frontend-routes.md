## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `UserForm`
+ `/browse`
  + `VideoGalleryIndex`
    + `VideoRows`
      + `VideoRowItem`
+ `/watch/:show_id/:video_id`
  + `VideoShow`
+ `/profiles/manage`
  + `ProfilesIndex`
    + `ProfileComponent`
+ `/browse/genre/:genre_id`
  + `GenreIndex`
    + `VideoRows`
      + `VideoRowItem`
+ `/search`
  + `SearchIndex`
    + `VideoRows`
      + `VideoRowItem`