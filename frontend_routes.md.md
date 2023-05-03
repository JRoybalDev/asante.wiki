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

This page displays all User boards

* `GET /boards`
* `POST /boards`


## `/boards/{board_id}`

### User board by id

This page displays the Board at the specified id

* `GET /boards/{board_id}`
* ``

GET /boards
POST /boards
GET /boards/{board_id}
DELETE /boards/{board_id}

GET /sections/{board_id}
POST /sections/{board_id}
GET /sections/{section_id}
PUT /sections/{section_id}
DELETE /sections/{section_id}

GET /tasks
POST /tasks
GET /tasks/{task_id}
PUT /tasks/{task_id}
DELETE /tasks/{task_id}

GET /profile
PUT /profile
DELETE /profile