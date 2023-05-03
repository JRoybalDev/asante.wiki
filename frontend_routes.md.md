# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`


## `/signup`

### Sign up page

This page displays a signup form.

* `GET /signup`
* `POST /signup`



## `/`

### Landing page

This page displays the landing page where users can login/signup and see a preview of what the site is when logged in.

* `GET /`


## `/home`

### User home page

This page displays all boards and tasks the user has.

* `GET /home`


## `/boards`

### User boards

This page displays all User boards, and displays a "create new board" button

* `GET /boards`
* `POST /boards`


## `/boards/{board_id}`

### Single Board

This page displays a single board, and displays a delete button.

* `GET /boards/{board_id}`
* `DELETE /boards/{board_id}`


## `/tasks`

### User Tasks

This page displays all User Tasks

* `GET /tasks`
* `POST /tasks`


## `/tasks/{task_id}`

### Single Task

This page displays the information of a single task, also displaying an update and delete button.

* `GET /tasks/{task_id}`
* `PUT /tasks/{task_id}`
* `DELETE /tasks/{task_id}`