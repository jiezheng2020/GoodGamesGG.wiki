# Frontend Routes

## /

### Home Page (Unauthorized)

This page displays the default home screen to not logged in users with nav bar to different links such as games, a login page, and a sign up page.

* `GET /`

## /authorized

### Home Page (Authorized)

This page displays the default home screen to not logged in users with nav bar to different links such as games and a sign up page.

* `GET /authorized`

## /home-page/user

### Home Page (logged in)

This page will render the default home screen along with game specific information relevant to the user 

* `GET /home-page/:id`
* `POST /home-page/:id`


## /sign-up

### Sign Up page

This page will render a form for a user to create an account

* `GET /sign-up`
* `POST /sign-up`



## /myGames

### My Games Page

This page will render all of the games the user has added to their library (played, wants to play, currently playing)

* `GET /myGames`
* `POST /myGames`
* `PUT /myGames`
* `DELETE /myGames`



## /accountInfo

### Accounts page

This page will render personal info specific to the user, name, username, email, etc.

* `GET /accountInfo`
* `POST /accountInfo`
* `PUT /accountInfo`
* `DELETE /accountInfo`


## /game/:id

### Game Page

This page will render info specific to a certain game and allow users to leave a review or rating as well as add that game to their library

* `GET /game/:id`



## /notFound

### Errors Page

This page will render a not found error when a user tries to access information not available to our site

* `GET /notFound`
