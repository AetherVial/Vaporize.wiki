### Frontend Routes
Our components are organized as follows:

*`Root`
  * ```App``` 
The following routes will happen AFTER `App` renders
* `/`
  * Splash - protected from logged in users
  * Nav - stays on the page after login
  * Footer - stays on the page after login
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `/browse`
  * Renders main App page (home page) after login
    * `PlaylistIndexItem`
    * `ArtistIndexItem`
* `/users/:userId`
  * ProfileComponent
    * PlaylistIndex
      * PlaylistIndexItem
* `/artists/:artistId`
  * ArtistComponent
    * AlbumIndex
      * AlbumIndexItem
    * SongIndex
      * SongIndexItem
* `/albums/:albumId`
  * AlbumComponent
    * SongIndex
      * SongIndexItem
* `/playlists/new`
  * PlaylistForm
* `/playlists/edit`
  * PlaylistForm
* `/playlists/:playlistId`
  * TrackIndex
    * TrackIndexItems
