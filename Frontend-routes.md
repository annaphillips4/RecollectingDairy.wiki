# User-facing routes

## Log in page

### `/login`

This page displays a log in form

  * `GET /login`
  * `POST /login`

## Sign up page

### `/signup`

This page displays a signup form.

  * `GET /signup`
  * `POST /signup`

## Landing page

### `/`

This page displays the home page, which contains an introduction detailing what the website is about and sign in/up links for new users.

  * `GET /`

## Tasks page

### `/tasks`

This page displays all of the user's tasks

  * `GET /tasks`
  * `POST /tasks`
  * `PUT /tasks`
  * `DEL /tasks`

### `/today`

This page displays all of the user's tasks that are due by today

  * `GET /today`
  * `POST /today`
  * `PUT /today`
  * `DEL /today`

### `/tomorrow`

This page displays all of the user's tasks that are due by tomorrow

  * `GET /tomorrow`
  * `POST /tomorrow`
  * `PUT /tomorrow`
  * `DEL /tomorrow`

### `/week`

This page displays all of the user's tasks that are due by week's end

  * `GET /week`
  * `POST /week`
  * `PUT /week`
  * `DEL /week`

### `/given`

This page displays all tasks that are given to other collaborators

  * `GET /given`
  * `POST /given`
  * `PUT /given`
  * `DEL /given`

## Lists

### `/lists`

This page displays all lists created by the user and lists shared with other collaborators

  * `GET /lists`
  * `POST /lists`
  * `PUT /lists`
  * `DEL /lists`

## Contacts

### `/contacts/:id`

This page displays collaborators and their tasks

  * `GET /contacts/:id`
  * `POST /contacts/:id`
  * `PUT /contacts/:id`
  * `DEL /contacts/:id`
