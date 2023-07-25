# Spotify Schema

## Users

| Column Name     | Data Type | details                   |
|-----------------|-----------|---------------------------|
|id          | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| password_digest | string    | not null                  |  
| session_token   | string    | not null, indexed, unique |
|email           | string | not null, check if email, index, unique|
|birthday       | Date| not null |


* index on username
* index on email
* index on session token
* has_many profiles

## Profiles

| Column Name   | Data Type | details                                   |
|---------------|-----------|-------------------------------------------|
| user_id     | string    | not null, unique  |
| name          | string    | not null                                  |
| listened_songs | Array     | array of songId ints                      |


* has_many playlists
* has_many likes
* index on profile_id
* belongs_to user

## Songs

| Column Name       | Data Type | details          |
|-------------------|-----------|------------------|
| id                | int       | not null, unique |
| Name              | string    | not null         |
| author_id          | int       | not null         |
| featured_artist_ids | array     |                  |
| album_id           | int       |                  |
| release_date       | date | not null     |
| tags              | reference |  bonus feature            |

* belongs_to artists
* has_many featured_artists
* belongs_to albums
* (bonus) has_many likes

## Artists

| Column Name       | Data Type | details          |
|-------------------|-----------|------------------|
| id                | int       | not null, unique |
| Name              | string    | not null         |
| tags              | array     |                  |

* index on author_id
* has_many albums
* has_many songs

## Playlists

| Column Name | Data Type | details                   |
|-------------|-----------|---------------------------|
| id          | int       | not null, unique, indexed |
| name        | string    | not null                  |
| owner_id     | string    | not null                  |
| public      | boolean   | true                      |

* index on id
* references on owners_id to users
* references on songs_id to song

## PlaylistJoins


| Column Name      | Data Type | details                   |
|------------------|-----------|---------------------------|
| id               | int       | not null, unique, indexed |
| playlistId | int | not null|
| songId | int | not null|

* has_many playlists
*has_many songs

## Albums

| Column Name      | Data Type | details                   |
|------------------|-----------|---------------------------|
| id               | int       | not null, unique, indexed |
| artist_id         | int       | not null                  |
| featured_artist_id | array     |                           |
| name             | string    | not null                  |
| release_date      | date    | not null                     |
| description | string    |                           |

* index on id
* references on artist_id to artists
* references on featured_artist_id to artists

# Bonus Features

## Likes

| Column Name | Data Type | details                                       |
|-------------|-----------|-----------------------------------------------|
| id          | int       | not null, unique, indexed                     |
| user_id      | string    | not null                                      |
| like_types   | string    | not null, included in {song, album, playlist} |
| liked_id     | int       | not null                                      |

## Follows

| Column Name  | Data Type | details                              |
|--------------|-----------|--------------------------------------|
| id           | int       | not null, unique                     |
| user_id       | string    | not null                             |
| followed_type | string    | not null, included in {user, artist} |
| followed_id   | string    | not null                             |