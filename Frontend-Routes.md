# User-facing Routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page displays the splash page for the application, and has buttons to either log in or sign up. This page displays info about the application and a search bar to allow users not logged in to search for events.

* `GET /`

## `/users/:userId`

This page will be a user's home page, and will show upcoming events that the user has joined, and groups the user is a member of.

* `GET /users/:userId`

## `/events`

This page will display all upcoming events available.

* `GET /events`
* `POST /events`

## `/events/:eventId`

This page is the individual page for a given event's id.

* `GET /events/:eventId`
* `DELETE /events/:eventId`
* `PUT /events/:eventId`

## `/groups`

This page will list all groups available to be joined by the user.

* `GET /groups`
* `POST /groups`

## `/groups/:groupId`

This page displays an individual group's information, events, members, and event calendar

* `GET /groups/:groupId`
* `DELETE /groups/:groupId`
* `PUT /groups/:groupId`
