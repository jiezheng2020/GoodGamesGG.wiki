# Frontend Routes

## /

### Home Page (Unauthorized)

This page displays the default home screen to not logged in users with nav bar to different links such as games, a login page, and a sign up page

* `GET /`

## /authorized

### Home Page (Authorized)

This page displays the default home screen to logged in users with nav bar to different links such as games, my games, and a log out button

* `GET /authorized`

## /signup

### Sign Up page

This page will render a form for a user to create an account

* `GET /signup`
* `POST /signup`

## /login

### Sign Up page

This page will render a form for a user to log into an existing account

* `GET /login`
* `POST /login`

## /games

### All Games Page

This page will render all games in database and allow users to filter and order through specified options. 

* `GET /games/:id`
## /games/:id

### Game Page

This page will render info specific to a certain game and allow users to leave a review or rating as well as add that game to their library.

* `GET /games/:id`

## /mygames

### My Games Page

This page will render all of the games the user has added to their library (played, wants to play, currently playing)

* `GET /mygames`
* `POST /mygames`
* `PUT /mygames`
* `DELETE /mygames`

## /notFound

### Errors Page

This page will render a not found error when a user tries to access information not available to our site

* `GET /notFound`
