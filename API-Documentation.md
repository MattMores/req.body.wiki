# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like-feel for the user to utilize specific features.

## Tasks/Todo

* a logged-in user may add/edit/delete their own tasks/todos, removing it from the list of visible tasks without causing a refresh/redirect.
  * `POST /api/tasks/`
  * `DELETE /api/tasks/:id`

## Generate Random Task

* A logged-in user may request a randomly generated task from their own tasks/tasks available with the (true) public attribute without causing a refresh/redirect.
  * `GET /api/tasks/:id`
  * `POST /api/tasks/`

## Followers/following (Bonus)

* A logged in user can follow/unfollow a user without having caused a refresh/redirect
  * `PUT /api/users/:id`

## Profile (Bonus)

* a logged-in user can edit/(delete) their profile page without causing a refresh/redirect
  * `PUT /api/users/:id`
  * `DELETE /api/users/:id`