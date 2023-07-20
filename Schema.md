# Spotify Schema

## User Table

| Column Name     | Data Type | details                   |
|-----------------|-----------|---------------------------|
| userId          | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| password-digest | string    | not null                  |
| Region          | string    | not null                  |
| Profiles        | object    | not null                  |
| session-token   | string    | not null, indexed, unique |

## Profiles Table

| Column Name   | Data Type | details                                   |
|---------------|-----------|-------------------------------------------|
| ProfileId     | string    | not null, unique //is userId + char(a..d) |
| name          | string    | not null                                  |
| listenedSongs | Array     | array of songId ints                      |
| profile-img   | string    | allow null                                |
| discription   | string    | allow null     

## Songs Table

| Column Name       | Data Type | details          |
|-------------------|-----------|------------------|
| Id                | int       | not null, unique |
| Name              | string    | not null         |
| authorId          | int       | not null         |
| featuredArtistIds | array     |                  |
| songFile          | string    | not null         |
| albumId           | int       |                  |
| releaseDate       | string    | not null, date   |
| tags              | array     |                  |

## Artist Table

| Column Name       | Data Type | details          |
|-------------------|-----------|------------------|
| Id                | int       | not null, unique |
| Name              | string    | not null         |
| authorId          | int       | not null         |
| featuredArtistIds | array     |                  |
| songFile          | string    | not null         |
| albumId           | int       |                  |
| releaseDate       | string    | not null, date   |
| tags              | array     |                  |

## Playlist Table

| Column Name | Data Type | details                   |
|-------------|-----------|---------------------------|
| Id          | int       | not null, unique, indexed |
| name        | string    | not null                  |
| ownerId     | string    | not null                  |
| songIds     | array     | not null                  |
| public      | boolean   | true                      |

## Album Table

| Column Name      | Data Type | details                   |
|------------------|-----------|---------------------------|
| Id               | int       | not null, unique, indexed |
| artistId         | int       | not null                  |
| featuredArtistId | array     |                           |
| name             | string    | not null                  |
| releaseDate      | string    | date                      |
| albumCover       | string    |                           |
| albumDescription | string    |                           |

# Bonus Features

## Like Table

| Column Name | Data Type | details                                       |
|-------------|-----------|-----------------------------------------------|
| Id          | int       | not null, unique, indexed                     |
| userId      | string    | not null                                      |
| likeTypes   | string    | not null, included in {song, album, playlist} |
| likedId     | int       | not null                                      |

## Follow Table

| Column Name  | Data Type | details                              |
|--------------|-----------|--------------------------------------|
| Id           | int       | not null, unique                     |
| userId       | string    | not null                             |
| followedType | string    | not null, included in {user, artist} |
| followedId   | string    | not null                             |