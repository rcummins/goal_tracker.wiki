# Routes

### `session`

* `GET /session/new` = returns the log in form
* `POST /session` = log in
* `DELETE /session` = log out

### `users`

* `GET /users/new` = returns the sign up form
* `POST /users` = creates a new user
* `GET /users` = returns a list of all users and each user's total number of goals and completed goals
* `GET /users/:id` = returns a list of the user's goals

### `goals`

* `GET /users/:user_id/goals/new` = returns a form for creating a new goal
* `POST /goals` = creates a new goal
* `GET /goals/:id` = returns the details for a goal
* `GET /goals/:id/edit` = returns a form for updating a goal
* `PATCH /goals/:id` = updates a goal
* `DELETE /goals/:id` = destroys a goal

### `comments`

* `POST /comments` = creates a new comment