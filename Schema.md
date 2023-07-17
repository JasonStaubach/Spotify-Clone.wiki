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