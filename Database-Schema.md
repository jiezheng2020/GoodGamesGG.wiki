# **Database Schema**

## `users`

| column name    | data type | details                |   |   |
|----------------|-----------|------------------------|---|---|
| id             | integer   | not null, primary key  |   |   |
| name           | string    | not null               |   |   |
| userName       | string    | not null               |   |   |
| email          | string    | not null, unique       |   |   |
| hashedPassword | string    | not null               |   |   |
| ps4            | boolean   | not null, default true |   |   |
| xbox           | boolean   | not null, default true |   |   |
| pc             | boolean   | not null, default true |   |   |

## `games`

| column name   | data type | details                           |   |   |
|---------------|-----------|-----------------------------------|---|---|
| id            | integer   | not null, primary key             |   |   |
| title         | string    | not null                          |   |   |
| publisher     | string    | not null                          |   |   |
| developer     | string    | not null                          |   |   |
| releaseDate   | date      | not null                          |   |   |
| description   | text      | not null                          |   |   |
| Genre         | string    | not null                          |   |   |
| overallRating | decimal   |                                   |   |   |
| imageHref     | string    | not null, default image not found |   |   |
| ps4           | boolean   | not null, default false           |   |   |
| xbox          | boolean   | not null, default false           |   |   |
| pc            | boolean   | not null, default false           |   |   |

## `libraries`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| name        | string    | not null              |   |   |
| userId      | integer   | not null, foreign key |   |   |
| gameId      | integer   | not null, foreign key |   |   |
* `userId` references `users` table
* `gameId` references `games` table

## `mygames`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| played      | integer   | not null              |   |   |
| userId      | integer   | not null              |   |   |
| gameId      | integer   | not null              |   |   |
* `userId` references `users` table
* `gameId` references `games` table

## `reviews`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| body        | text      | not null              |   |   |
| userId      | integer   | not null, foreign key |   |   |
| gameId      | integer   | not null, foreign key |   |   |
* `userId` references `users` table
* `gameId` references `games` table

## `ratings`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| body        | text      | not null              |   |   |
| userId      | integer   | not null, foreign key |   |   |
| gameId      | integer   | not null, foreign key |   |   |
* `userId` references `users` table
* `gameId` references `games` table