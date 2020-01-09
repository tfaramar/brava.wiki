## Backend Routes
HTML
* GET /StaticPagesController#root

API endpoints

users
* GET /api/users/:id - returns user information
* PATCH /api/users/:id - edit user information
* POST /api/users - sign up

session
* POST /api/session - log in
* DELETE /api/session - log out

routes
* GET /api/:user_id/routes - returns all routes created by specified user
* GET /api/route/:id - return route
* POST /api/routes - create new route
* PATCH /api/routes/:id - edit route

activities
* GET /api/activities/:activity_id - returns activity information
* POST /api/activities - create new activity
* PATCH /api/activities/:activity_id - edit activity
* DELETE /api/activities/:activity_id - delete activity

kudos
* POST /api/activities/:activity_id/kudos
* DELETE /api/activities/:activity_id/kudos

## Frontend Routes

* / - splash page if logged out
* / - dashboard if logged in

* /login
* /signup

* /athletes/:user_id - users profile

* /routes
* /routes/new
* /routes/:route_id

* /activities/new
* /activities/:activity_id