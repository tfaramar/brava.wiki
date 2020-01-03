## Backend Routes
HTML
* GET /StaticPagesController#root

API endpoints

users
* GET /api/users - returns user information
* POST /api/users - sign up

session
* POST /api/session - log in
* DELETE /api/session - log out

routes
* GET /api/routes - returns all routes
* POST /api/routes - create new route

activities
* GET /api/activities/:activity_id - returns activity information
* POST /api/activities - create new activity *should user id be part of endpoint?
* DELETE /api/activities/:activity_id - delete activity

kudos
* POST /api/activities/:activity_id/kudos
* DELETE /api/activities/:activity_id/kudos

## Frontend Routes

/ - landing page

/login

/signup

/athletes/:user_id - users profile

/dashboard - users workout feed

/routes

/routes/new

/routes/:route_id

/activities/:activity_id