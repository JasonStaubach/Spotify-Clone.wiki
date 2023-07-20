# Backend Routes

## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed songs/albums for the Search feature
* `POST /api/users` - sign up

### `artists`
* `GET /api/artists` - returns artist information for the Search feature
* `GET /api/artists/:id` -returns that artists info, songs, albums

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `playlists`
* `GET /api/playlists` - returns list of playlists, sorted by user or title slice of state in search
* `GET /api/playlists/:id` - returns that playlist
* `POST /api/playlists` - make playlist
* `PATCH /api/playlists/:id` - edit playlist
* `DELETE /api/playlists/:id` - delete playlist

### `albums`
* `GET /api/albums` - returns list of albums, sorted by artist or title slice of state in search
* `GET /api/albums/:id` - returns that album
* `POST /api/albums` - make album
* `PATCH /api/albums/:id` - edit album
* `DELETE /api/albums/:id` - delete album

### `songs`
* `GET /api/songs` - returns list of songs, sorted by artist, title, or album slice of state in search
* `GET /api/songs/:id` - returns that song
* `POST /api/songs` - make song
* `PATCH /api/songs/:id` - edit song
* `DELETE /api/songs/:id` - delete song

### `search`
custom route `GET /api/search` - returns song, album, playlists