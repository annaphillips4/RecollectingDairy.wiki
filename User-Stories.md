# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a landing page.
      * So that I can easily log out to keep my information secure.

## Tasks

### Creating a Task

* As a logged in user, I want to be able to create new tasks.
  * When I'm on the `/app` page:
    * I can add a task by clicking in a field labeled 'Add a task' and add tags to the task such as date due, estimate time to complete, if the task should repeat, and who to assign the task to.
      * So that I can keep track of what I need to complete and any details associated with the task.

### Viewing Tasks

* As a logged in user, I want to be able to view my tasks.
  * When I'm on the `/app` page:
    * I can view all of my tasks I need to complete.
      * So that I can keep track of what still needs to be done.

* As a logged in user, I want to be able to view the details of a task.
  * When I'm on the `/tasks/:id` page:
    * I can view a summary of a task.
      * So that I can read the info I've added to a task.

### Updating Tasks

* As a logged in user, I want to be able to edit my tasks by clicking on the task and editting the fields in the task details form.
  * When I'm on the `/tasks/:id` page:
    * I can click an "Edit" button to make permanent changes to tasks I have made.
      * So that I can fix any errors I make in my tasks.

### Deleting Tasks

* As a logged in user, I want to be able to delete my tasks by selecting the task and clicking a Delete button.
  * When I'm on the `/tasks/:id` page:
    * I can click "Delete" to permanently delete a task I have made.
      * So that when I realize a task is unnecessary I can delete it permenantly.

## Lists

### Creating a List

* As a logged in user, I want to be able to create new lists.
  * When I'm on the `/app` page:
    * I can add a list by clicking a 'Add list' button next to my Lists in the sidebar.
      * So that I can organize my tasks into my areas of responsibility.

### Adding Tasks to a List

* As a logged in user, I want to be able to add tasks to my lists.
  * When I'm on the `/lists/:id` page:
    * I can add a new task to the list by clicking in a field labeled 'Add a task' and add tags to the task such as date due, estimate time to complete, if the task should repeat, and who to assign the task to.

### Deleting Lists

* As a logged in user, I want to be able to delete my lists.
  * When I'm on the `/app` page:
    * I can select 'Remove list' from a drop down next to the list in the sidebar.
      * So that I can delete lists permenantly.

## List Summary

 * As a logged in user, I want to view the details of my lists.
  * When I'm on the `/lists/:id` page:
    * I want to view the summarized details of my list, including the total estimated time to complete all tasks in the list, the number of tasks in the list, and the number of completed tasks in the list

## Search

* As a logged in user, I want to be able to search and filter my tasks.
  * When I am on the `/app` pagw:
    * I can sort my tasks by clicking on a settings drop down menu and sorting by 'task name', 'priority', and 'due date'.