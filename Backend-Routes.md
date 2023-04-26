# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users

* A user can sign in to use the website's features

  * `POST /api/login`

* A user can sign up to be able to use the website's features

  * `POST /api/signup`

* A logged in user can also view other collaborator's tasks

  * `GET /api/user/:id`

## Tasks

* A logged in user can full CRUD all their tasks, filter by due date, or tasks given to others

  * `GET /api/tasks`
  * `POST /api/tasks`
  * `PUT /api/tasks`
  * `DEL /api/tasks`

  * `GET /api/tasks/today`
  * `POST /api/tasks/today`
  * `PUT /api/tasks/today`
  * `DEL /api/tasks/today`

  * `GET /api/tasks/tomorrow`
  * `POST /api/tasks/tomorrow`
  * `PUT /api/tasks/tomorrow`
  * `DEL /api/tasks/tomorrow`

  * `GET /api/tasks/week`
  * `POST /api/tasks/week`
  * `PUT /api/tasks/week`
  * `DEL /api/tasks/week`

  * `GET /api/tasks/given`
  * `POST /api/tasks/given`
  * `PUT /api/tasks/given`
  * `DEL /api/tasks/given`

## Lists

* A logged in user can create lists to organize their tasks and subtasks. Lists shared with other collaborators are also viewed here.

  * `GET /api/lists`
  * `POST /api/lists`
  * `PUT /api/lists`
  * `DEL /api/lists`

## Users

* A logged in user can view other collaborators and assign them tasks

  * `GET /api/contacts/:id`
  * `POST /api/contacts/:id`
  * `PUT /api/contacts/:id`
  * `DEL /api/contacts/:id`

