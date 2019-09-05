### Frontend Routes
Our components are organized as follows:

*```Root```
  * App  
The following routes will happen AFTER ```App``` renders
* ```/```
  * Splash
* ```/login```
  * SessionForm
* ```/signup```
  * SessionForm
* ```/browse```
  * Renders main App page (home page)
    * ```PlaylistIndexItem```
    * ```ArtistIndexItem```
/users/:userId
ProfileComponent
ChirpIndex
ChirpIndexItem
/chirps/new
ChirpForm
/chirps/:chirpId
ChirpShow
/chirps/:chirpId/edit
ChirpForm