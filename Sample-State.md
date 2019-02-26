# Sample State
```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "saskatchuwan",
        followerIds: [25, 36],
        followeeIds: [12, 22]
      }
    },
    artists: {
      1: {
        id: 1,
        name: "Bjork"
      },
      2: {
        id: 2,
        name: "Tycho"
      },
      3: {
        id: 3,
        name: "Cursive"
      }
    },
    songs: {
      1: {
        id: 1,
        title: "a good song",
        duration: 129,
        albumId: 1,
        artistId: 3,
        songUrl: "https://cdn.com/song/1"
      },
      2: {
        id: 2,
        title: "a really good song",
        duration: 333,
        albumId: 2,
        artistId: 2,
        songUrl: "https://cdn.com/song/234"
      },
      3: {
        id: 3,
        title: "the best song",
        duration: 201,
        albumId: 1,
        artistId: 1,
        songUrl: "https://cdn.com/song/1122"
      }
    },
    albums: {
      1: {
        id: 1,
        title: "Vespertine",
        artistId: 1,
        genre: "Art Pop",
        imgUrl: "https://cdn.com/pic/1"
      },
      2: {
        id: 2,
        title: "Horizon",
        artistId: 2,
        genre: "Chillwave",
        imgUrl: "https://cdn.com/pic/234"
      },
      3: {
        id: 3,
        title: "The Ugly Organ",
        artistId: 3,
        genre: "Indie Rock",
        imgUrl: "https://cdn.com/pic/11122"
      }
    },
    playlists: {
      1: {
        id: 1,
        name: "Best Playlist Ever 2019",
        ownerId: 1
      },
      2: {
        id: 2,
        title: "OK playlist 2004",
        ownerId: 24
      }
    },
    playlistSongs: {
      1: {
        id: 1,
        playlistId: 3,
        songId: 27
      },
      2: {
        id: 2,
        playlistId: 32,
        songId: 4
      }
      3: {
        id: 3,
        playlistId: 3,
        songId: 22
      }
    },
    playlistSaves: {
      1: {
        id: 1,
        playlistId: 3,
        userId: 27
      },
      2: {
        id: 2,
        playlistId: 32,
        userId: 4
      }
      3: {
        id: 3,
        playlistId: 3,
        userId: 22
      }
    },
    songSaves: {
      1: {
        id: 1,
        userId: 3,
        songId: 27
      },
      2: {
        id: 2,
        userId: 32,
        songId: 4
      }
      3: {
        id: 3,
        userId: 3,
        songId: 22
      }
    },
    artistSaves: {
      1: {
        id: 1,
        artistId: 3,
        userId: 27
      },
      2: {
        id: 2,
        artistId: 32,
        userId: 4
      }
      3: {
        id: 3,
        artistId: 3,
        userId: 22
      }
    },
    albumSaves: {
      1: {
        id: 1,
        albumId: 3,
        userId: 27
      },
      2: {
        id: 2,
        albumId: 32,
        userId: 4
      }
      3: {
        id: 3,
        albumId: 3,
        userId: 22
      }
    },
    friendFollows: {
      1: {
        id: 1,
        followeeId: 3,
        followerId: 27
      },
      2: {
        id: 2,
        followeeId: 32,
        followerId: 4
      }
      3: {
        id: 3,
        followeeId: 3,
        followerId: 22
      }
    },

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signUp: ["Username already taken"]
  },
  session: { currentUserId: 1 }
}
```