# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Rating

* A logged in user may add, edit, or delete a rating they have made to a game and see it update without having to refresh the page.

  * `POST /api/game/:id/rating`
  * `PUT /api/game/:id/rating`
  * `DELETE /api/game/:id/rating`

## Review

* A logged in user may add, edit, or delete a review they have made to a game and see it update without having to refresh the page.
  
  * `POST /api/game/:id/review`
  * `PUT /api/game/:id/review`
  * `DELETE /api/game/:id/review`

## Adding to My Games

* A logged in user may add a game to their games list on the game's page or update the play status, and see either confirmed without having to refresh the page.

  * `POST /api/my-games/:id`
  * `PUT /api/my-games/:id`
  * `DELETE /api/my-games/:id`