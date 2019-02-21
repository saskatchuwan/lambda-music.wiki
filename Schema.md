# Spotify Clone: Database Schema

## Key Features Set
+	Song/Playlist CRUD
+	Search
+	Continuous play while navigating site
+	Following playlists/Friending users
+	Bonus: Radio (shuffle play)
+	Bonus: Explore Page


`Users`
---

| column name        | data type       | details                    |
|---                 |---              |---                         |
| `id`                | integer         | not null, primary key      |
| username           | string          | not null, indexed          |
| email              | string          | not null, indexed, unique  |
| password_digest    | string          | not null                   |
| session_token      | string          | not null, indexed, unique  |

+ index on ``` username, unique: true ```
+ index on ``` session_token, unique: true ```
+ has_many ```playlists```

`Artists`
---
| column name        | data type       | details                        |
|---                 |---              |---                             |
| id                 | integer         | not null, primary key          |
| name               | string          | not null, indexed              |

+ has_many ```albums```
+ has_many ```tracks```


`Tracks`
---
| column name        | data type       | details                        |
|---                 |---              |---                             |
| id                 | integer         | not null, primary key          |
| title              | string          | not null, indexed              |
| ord                | integer         | not null                       |
| album_id           | integer         | not null, indexed, foreign key |

+ ```album_id``` references ```albums```
+ index on ```album_id``` and ```title```
+ belongs_to ```album```

`Albums`
---
| column name        | data type       | details                        |
|---                 |---              |---                             |
| id                 | integer         | not null, primary key          |
| title              | string          | not null, indexed              |
| artist_id          | integer         | not null, indexed, foreign key |

+ ```artist_id``` references ```artists```
+ index on ```artist_id``` and ```title```
+ belongs_to ```artist```
+ has_many ```tracks```


`Playlists`
---
| column name        | data type       | details                        |
|---                 |---              |---                             |
| id                 | integer         | not null, primary key          |
| name               | string          | not null, indexed              |
| track_id           | integer         | not null, indexed, foreign key |
| owner_id           | integer         | not null, indexed, foreign key |

+ ```owner_id``` references ```users```
+ ```track_id``` references ```tracks```
+ index on ```name```, ```track_id``` and ```owner_id```
+ belongs_to ```track```
+ belongs_to ```user```


`Friend Follows`
---
| column name        | data type       | details                        |
|---                 |---              |---                             |
| id                 | integer         | not null, primary key          |
| user_id            | integer         | not null, indexed, foreign key |
| follower_id        | integer         | not null, indexed, foreign key |

+ ```user_id``` references ```users```
+ ```follower_id``` references ```users```


`Playlist Follows`
---
| column name        | data type       | details                        |
|---                 |---              |---                             |
| id                 | integer         | not null, primary key          |
| playlist_id        | integer         | not null, indexed, foreign key |
| follower_id        | integer         | not null, indexed, foreign key |


+ ```playlist_id``` references ```playlists```
+ ```follower_id``` references ```users```

---
Questions
---
+ unique playlist id?
+ index for user_id + playlist.name?