# Spotify Schema

## User Table

| Column Name     | Data Type | details                   |
|-----------------|-----------|---------------------------|
| user_id          | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| password_digest | string    | not null                  |
| region          | string    | not null                  |
| profiles        | object    | not null                  |
| session_token   | string    | not null, indexed, unique |


* index on username
* index on email
* index on session token
* has_many profiles

## Profiles Table

| Column Name   | Data Type | details                                   |
|---------------|-----------|-------------------------------------------|
| profile_id     | string    | not null, unique //is userId + char(a..d) |
| name          | string    | not null                                  |
| listened_songs | Array     | array of songId ints                      |
| profile_img   | string    | allow null                                |
| description   | string    | allow null     

* has_many playlists
* has_many likes
* index on porfile_id
* belongs_to user

## Songs Table

| Column Name       | Data Type | details          |
|-------------------|-----------|------------------|
| id                | int       | not null, unique |
| Name              | string    | not null         |
| author_id          | int       | not null         |
| featured_artist_ids | array     |                  |
| song_file          | string    | not null         |
| album_id           | int       |                  |
| release_date       | string    | not null, date   |
| tags              | array     |                  |

* belongs_to artists
* has_many featured_artists
* belongs_to albums
* (bonus) has_many likes

## Artist Table

| Column Name       | Data Type | details          |
|-------------------|-----------|------------------|
| id                | int       | not null, unique |
| Name              | string    | not null         |
| author_id          | int       | not null         |
| featured_artist_ids | array     |                  |
| song_file          | string    | not null         |
| album_id           | int       |                  |
| birth_date       | string    | not null, date   |
| tags              | array     |                  |

* index on author_id
* has_many albums
* has_many songs

## Playlist Table

| Column Name | Data Type | details                   |
|-------------|-----------|---------------------------|
| id          | int       | not null, unique, indexed |
| name        | string    | not null                  |
| owner_id     | string    | not null                  |
| song_ids     | array     | not null                  |
| public      | boolean   | true                      |

* index on id
* references on owners_id to users
* references on songs_id to song

## Album Table

| Column Name      | Data Type | details                   |
|------------------|-----------|---------------------------|
| id               | int       | not null, unique, indexed |
| artist_id         | int       | not null                  |
| featured_artist_id | array     |                           |
| name             | string    | not null                  |
| release_date      | string    | date                      |
| album-cover       | string    |                           |
| album_description | string    |                           |

* index on id
* references on artist_id to artists
* references on featured_artist_id to artists

# Bonus Features

## Like Table

| Column Name | Data Type | details                                       |
|-------------|-----------|-----------------------------------------------|
| id          | int       | not null, unique, indexed                     |
| user_id      | string    | not null                                      |
| like_types   | string    | not null, included in {song, album, playlist} |
| liked_id     | int       | not null                                      |

## Follow Table

| Column Name  | Data Type | details                              |
|--------------|-----------|--------------------------------------|
| id           | int       | not null, unique                     |
| user_id       | string    | not null                             |
| followed_type | string    | not null, included in {user, artist} |
| followed_id   | string    | not null                             |