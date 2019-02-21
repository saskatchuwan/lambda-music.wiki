# Sample State
```js
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "saskatchuwan",
        followerIds: [25]
      },
      25: {
        id: 25,
        username: "grandmahoopla",
        followerIds: [],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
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
    tracks: {
      1: {
        id: 1,
        title: "a good song",
        ord: 1,
        albumId: 1,
        songUrl: "https://cdn.com/song/1"
      },
      2: {
        id: 2,
        title: "a really good song",
        ord: 3,
        albumId: 2,
        songUrl: "https://cdn.com/song/234"
      },
      3: {
        id: 3,
        title: "the best song",
        ord: 5,
        albumId: 1,
        songUrl: "https://cdn.com/song/1122"
      }
    },
    albums: {
      1: {
        id: 1,
        title: "Vespertine",
        imgUrl: "https://cdn.com/pic/1"
      },
      2: {
        id: 2,
        title: "Horizon",
        artistId: 2,
        imgUrl: "https://cdn.com/pic/234"
      },
      3: {
        id: 3,
        title: "The Ugly Organ",
        artistId: 3,
        imgUrl: "https://cdn.com/pic/11122"
      }
    },
    playlists: {
      1: {
        id: 1,
        name: "Best Playlist Ever 2019",
        trackId: 2
      },
      2: {
        id: 2,
        title: "OK playlist 2004",
        trackId: 3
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
  session: { currentUserId: 11 }
}
```