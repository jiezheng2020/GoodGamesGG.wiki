# **Database Schema**

## `users`

| column name    | data type | details               |   |   |
|----------------|-----------|-----------------------|---|---|
| id             | integer   | not null, primary key |   |   |
| name           | string    | not null              |   |   |
| email          | string    | not null, unique      |   |   |
| hashedPassword | string    | not null              |   |   |
| ps4            | boolean   |                       |   |   |
| xbox           | boolean   |                       |   |   |
| pc             | boolean   |                       |   |   |

## `games`

| column name   | data type | details               |   |   |
|---------------|-----------|-----------------------|---|---|
| id            | integer   | not null, primary key |   |   |
| title         | string    | not null              |   |   |
| publisher     | string    |                       |   |   |
| developer     | string    |                       |   |   |
| release date  | date      |                       |   |   |
| description   | text      |                       |   |   |
| overallRating | decimal   |                       |   |   |
| imageHref     | string    |                       |   |   |
| ps4           | boolean   |                       |   |   |
| xbox          | boolean   |                       |   |   |
| pc            | boolean   |                       |   |   |

## `library`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| name        | string    | not null              |   |   |
| played      | integer   | not null              |   |   |
| userId      | int       | not null, foreign key |   |   |
| gameId      | int       | not null, foreign key |   |   |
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