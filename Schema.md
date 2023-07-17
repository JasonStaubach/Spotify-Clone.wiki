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