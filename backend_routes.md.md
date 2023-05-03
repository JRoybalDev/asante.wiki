# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

* `/Boards`

   * `GET /boards`
   * `POST /boards`
   * `GET /boards/{board_id}`
   * `DELETE /boards/{board_id}`
   * `GET /boards/{board_id}/sections`
   * `POST /boards/{board_id}/sections`

* `/Sections`

   * `GET /sections/{section_id}`
   * `PUT /sections/{section_id}`
   * `DELETE /sections/{section_id}`

* `/Tasks`

   * `GET /tasks`
   * `POST /tasks`
   * `GET /tasks/{task_id}`
   * `PUT /tasks/{task_id}`
   * `DELETE /tasks/{task_id}`

* `/Profile`

   * `GET /profile`
   * `PUT /profile`
   * `DELETE /profile`