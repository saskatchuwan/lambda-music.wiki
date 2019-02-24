# HTML
+ `GET` `/` `StaticPagesController#root`

# API Endpoints

## `users`
+ `POST` `/api/users` - Sign Up / Creates new user
+ `GET` `/api/users/:user_id` - Returns user information (username, email)

+ `GET` `/api/users/:user_id/saved_songs` - Returns all saved songs for User
+ `GET` `/api/users/:user_id/saved_artists` - Returns all saved artists for User
+ `GET` `/api/users/:user_id/saved_albums` - Returns all saved albums for User
+ `GET` `/api/users/:user_id/saved_playlists` - Returns all saved playlists for User


## `artists`
+ `GET` `/api/artists` - returns relevant artists (filtered by data/params)
+ `GET` `/api/artists/:id` - returns an artist

+ `GET` `/api/artists/:id/songs` - returns all songs for an artist
+ `GET` `/api/artists/:id/albums` - returns all albums for an artist

## `songs`
+ `GET` `/api/songs` - returns relevant songs (filtered by data/params)
+ `GET` `/api/songs/:id` - returns a song

## `albums`
+ `GET` `/api/albums` - returns all relevant albums (filtered by data/params)
+ `GET` `/api/albums/:id` - returns an album

+ `GET` `/api/albums/:id/songs` - returns all songs for an album

## `playlists`
+ `GET` `/api/playlists` - returns relevant playlists (filtered by data/params)
+ `GET` `/api/playlists/:id` - returns a playlist
+ `POST` `/api/playlists` - creates a playlist
+ `PATCH` `/api/playlists/:id` - edit a playlist
+ `DELETE` `/api/playlists/:id` - remove/delete a playlist

+ `GET` `/api/playlists/:id/songs` - returns all songs for a playlist
+ `POST` `/api/playlists/:id/songs/:song_id` - creates new song in a playlist
+ `DELETE` `/api/playlists/:id/songs/:song_id` - removes a song from a playlist

