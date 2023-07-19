`Users`
* `GET /api/users` - returns the user information of displayed songs/albums for the Search feature
* `POST /api/users` - sign up

`Artists`
* `GET /api/artists` - returns artist information for the Search feature
* `GET /api/artists/:artistId` -returns that artists info, songs, albums

`Session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`Playlists`
* `GET /api/playlists` - returns list of playlists, sorted by user or title slice of state in search
* `GET /api/playlists/:playlistId` - returns that playlist
* `POST /api/playlists` - make playlist
* `PATCH /api/playlists/:playlistId` - edit playlist
* `DELETE /api/playlists/:playlistId` - delete playlist

`Albums`
* `GET /api/albums` - returns list of albums, sorted by artist or title slice of state in search
* `GET /api/albums/:albumId` - returns that album
* `POST /api/albums` - make album
* `PATCH /api/albums/:albumId` - edit album
* `DELETE /api/albums/:albumId` - delete album

`Songs`
* `GET /api/songs` - returns list of songs, sorted by artist, title, or album slice of state in search
* `GET /api/songs/:songId` - returns that song
* `POST /api/songs` - make song
* `PATCH /api/songs/:songId` - edit song
* `DELETE /api/songs/:songId` - delete song