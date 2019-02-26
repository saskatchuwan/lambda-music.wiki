## Component hierarchy
The components are organized as follows:
+ `Root`
  + `App`
    + `LeftSideNavBar`
    + Main component goes here
    + `BottomMusicPlayer`

## Frontend Routes
The following routes will be defined in `App`. Their corresponding components will be rendered above `BottomMusicPlayer` and to the right of `LeftSideNavBar` (exceptions: splash page and signup/login page).


### Splash Page & Frontend User Auth
Described below will be the routes & components associated with splash & frontend user signup/login:

+ `/`
  + `Splash`
---
+ `/login`
  + `SessionForm`
  + Redirect to `/library/playlists` once logged in
+ `/signup`
  + `SessionForm`
  + Redirect to `/library/playlists` once signed up & logged in


### Main Navigational Routes
Described below will be the routes & components associated with the main navigational routes (as dictated by the NavLinks showcased in the `LeftSideNavBar` -  Home, Library, Search):

+ `/library/playlists` (navigated from `Library` nav link - should be default page once user logs in)
  + `LibraryPlaylistContainer`
    + `LibraryPlaylistIndex`
      + `LibraryPlaylistIndexItem`
+ `/library/songs`
  + `LibrarySongsContainer`
    + `LibrarySongsIndex`
      + `LibrarySongsIndexItem`
+ `/library/artists`
  + `LibraryArtistsContainer`
    + `LibraryArtistsIndex`
      + `LibraryArtistsIndexItem`
+ `/library/albums`
  + `LibraryAlbumsContainer`
    + `LibraryAlbumsIndex`
      + `LibraryAlbumsIndexItem`

---

+ `/search` (navigated from `Search` nav link)
  + `SearchPlacecard` (will render a welcome message or "no results found" message)
  + `Searchbar` (**persistent component on all `/search` routes**)
+ `/search/results/:searchTerm`
  + `SearchResultsContainer`
    + `SearchResults`
      + `SearchResultsCollectionSection` (Songs, Artists, Albums, etc)
        + `SearchResultsItem`
---

(Bonus feature: `Browse` section that allows User to see artists, songs, playlists that they are not (necessarily) following)
+ `/browse/featured` (navigated from `Home` nav link - default)
  + `FeaturedContainer`
    + `Featured`
      + `FeaturedCollectionSection` (Made for Kathryn, Recently Played, More like XYZ, etc)
        + `FeaturedItem` (Each square/cirle represents an album/playlist or artist)

+ `/browse/newreleases`
  + `NewReleasesContainer`
    + `NewReleases`
      + `NewReleasesCollectionSection` (The best new releases, New albums)
        + `NewReleasesItem`

+ `/browse/genres` (and moods)
  + `GenresContainer`
    + `Genres`
      + `GenresCollectionSection` (Chill, Rock, Mood, Workout)
        + `GenresItem`


### More specific, "spotlight" routes
Described below will be the routes & components associated with the spotlight routes that users could get to by clicking on an album/artist/playlist tile element:


+ `/playlist/:playlistId` (navigated from clicking on a playlist item)
  + `PlaylistContainer`
    + `PlaylistSidebar` (contains cover art, title, play button, remove from library button)
    + `PlaylistSongsIndex`
        + `PlaylistSongsIndexItem`
---
+ `/album/:albumId` (navigated from clicking on an album item)
  + `AlbumContainer`
    + `AlbumSidebar` (contains cover art, title, play button, remove from library button)
    + `AlbumSongsIndex`
        + `AlbumSongsIndexItem`
---
+ `/artist/:artistId` (navigated from clicking on an artist item)
  + `ArtistContainer`
    + `ArtistHeroHeader` (Background image, artist name, play button and save to library button)
    + `ArtistSectionContainer` (Artist's songs, Artist's albums, etc)
        + `ArtistSectionIndex`
          + `ArtistSectionIndexItem`