# User-facing routes
# `/login`
## Log in page
This page displays a log in form
* GET /login
* POST /login

# `/signup`
This page displays a signup form.
## Sign up page
* GET /signup
* POST /signup

# `/mytasks`
This page displays your tasks for the day (in order) as well as a navigation bar with a search function and logout buttons. Display user tasks for the day, create new tasks, edit tasks, delete tasks
* GET /mytasks
* POST /mytasks
* PUT /mytasks/:id
* DELETE /mytasks/:id


# `/lists`
This page displays a lists of your lists (categories). If you click on a list, you can see the tasks associated with that list.
* GET /lists
* GET /lists/:id
* POST /lists/:id
* PUT /lists/:id
* DELETE /lists/:id

# `/profile`
This page will display information about the user, such as completed tasks, followers/following, (bio), username, (recently completed tasks?)
* GET /profile/:id
* PUT /profile/:id
* GET /profile/followers
* GET /profile/following
* PUT /profile/followers
* PUT /profile/following

# `/tasks`
This page will display public tasks from strangers or people you're following. You can also click on a particular task to view the single task.
* GET /tasks
* GET /tasks/:id 







