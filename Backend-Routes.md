# HTML
+ `GET` `/` `StaticPagesController#root`

# API Endpoints

## `users`
User creation / information fetching:
+ `POST` `/api/users` - Sign Up / Creates new user
+ `GET` `/api/users/:user_id` - Returns user information (id, username)

Routes to fetch User's saved content (for use in `Library`):

+ `GET` `/api/users/:user_id/saved_songs` - Returns all of User's saved songs
+ `GET` `/api/users/:user_id/saved_artists` - Returns all of User's saved artists
+ `GET` `/api/users/:user_id/saved_albums` - Returns all of User's saved albums
+ `GET` `/api/users/:user_id/saved_playlists` - Returns all of User's saved playlists

## `session`
+ `POST` `/api/session` - log in
+ `DELETE` `/api/session` - log out


---

## `artists`
+ `GET` `/api/artists` - returns relevant artists (filtered by data/params)
+ `GET` `/api/artists/:id` - returns an artist (with all associated data - songs, albums, etc)
+ `GET` `/api/artists/:artist_id/songs` - returns all songs for an artist
+ `GET` `/api/artists/:artist_id/albums` - returns all albums for an artist
---

## `songs`
+ `GET` `/api/songs` - returns all relevant songs (filtered by data/params)
+ `GET` `/api/songs/:id` - returns a song
---

## `albums`
+ `GET` `/api/albums` - returns all relevant albums (filtered by data/params)
+ `GET` `/api/albums/:id` - returns an album (with all associated data - artist, songs, etc)

+ `GET` `/api/albums/:album_id/songs` - returns all songs for an album

---

## `playlists`
+ `GET` `/api/playlists` - returns relevant playlists (filtered by data/params)
+ `GET` `/api/playlists/:id` - returns a playlist
+ `POST` `/api/playlists` - creates a playlist
+ `PATCH` `/api/playlists/:id` - edit a playlist
+ `DELETE` `/api/playlists/:id` - remove/delete a playlist

+ `GET` `/api/playlists/:playlist_id/songs` - returns all songs for a playlist
---

## `playlist_songs`
+ `POST` `/api/playlist_songs` - adds a new song to a playlist
+ `DELETE` `/api/playlists_songs/:playlist_songs_id` - removes a song from a playlist

---
## `playlist_saves`
+ `POST` `/api/playlist_saves` - creates a new user-to-playlist following (user adds/saves a playlist to their library)
+ `DELETE` `/api/playlist_saves/:playlist_saves_id` - deletes a user-to-playlist following (user unsaves a playlist from their library)
---

## `song_saves`
+ `POST` `/api/song_saves` - creates a new user-to-song following (user adds/saves a song to their library)
+ `DELETE` `/api/song_saves/:song_saves_id` - deletes a user-to-song following (user unsaves a song from their library)
---

## `artist_saves`
+ `POST` `/api/artist_saves` - creates a new user-to-artist following (user adds/saves an artist to their library)
+ `DELETE` `/api/artist_saves/:artist_saves_id` - deletes a user-to-artist following (user unsaves a artist from their library)
---

## `album_saves`
+ `POST` `/api/album_saves` - creates a new user-to-album following (user adds/saves an album to their library)
+ `DELETE` `/api/album_saves/:album_saves_id` - deletes a user-to-album following (user unsaves a album from their library)
---