# **Database Schema**

## `users`

| column name    | data type | details               |   |   |
|----------------|-----------|-----------------------|---|---|
| id             | integer   | not null, primary key |   |   |
| firstName      | string    | not null              |   |   |
| lastName       | string    | not null              |   |   |
| userName       | string    | not null, unique      |   |   |
| email          | string    | not null, unique      |   |   |
| hashedPassword | string    | not null              |   |   |

## `games`

| column name   | data type | details                           |   |   |
|---------------|-----------|-----------------------------------|---|---|
| id            | integer   | not null, primary key             |   |   |
| title         | string    | not null                          |   |   |
| publisher     | string    | not null                          |   |   |
| developer     | string    | not null                          |   |   |
| releaseDate   | date      | not null                          |   |   |
| description   | text      | not null                          |   |   |
| overallRating | decimal   | not null                          |   |   |
| imageHref     | string    | not null, default image not found |   |   |

## `consoles`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| name        | string    | not null              |   |   |

## `user_consoles`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| userId      | integer   | not null              |   |   |
| consoleId   | integer   | not null              |   |   |
* `userId` references `users` table
* `consoleId` references `consoles` table

## `game_consoles`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| gameId      | integer   | not null              |   |   |
| consoleId   | integer   | not null              |   |   |
* `gameId` references `games` table
* `consoleId references `console` table

## `libraries`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| name        | string    | not null              |   |   |
| userId      | integer   | not null, foreign key |   |   |
* `userId` references `users` table

## `library_games`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| gameId      | integer   | not null              |   |   |
| libraryId   | integer   | not null              |   |   |
* `gameId` references `games` table
* `libraryId` references `libraries` table

## `my_games`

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
| overall     | decimal   | not null              |   |   |
| userId      | integer   | not null              |   |   |
| gameId      | integer   | not null              |   |   |
* `userId` references `users` table
* `gameId` references `games` table