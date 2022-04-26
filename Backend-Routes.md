# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Events

* All users can view a list of available events to attend.

    * `GET /api/events`

* All users can view an events details based on eventId

    * `GET /api/events/:eventId`

* Logged in users can create/update/delete their own events

    * `POST /api/events`
    * `PUT /api/events/:eventId`
    * `DELETE /api/events/:eventId`

* Logged in users can join or un-join an event

    * `POST /api/events/:eventId/join`
    * `DELETE /api/events/:eventId/join`

## Groups

* All users can view a list of available groups to join.

    * `GET /api/groups`

* All users can view a group's details based on groupId

    * `GET /api/groups/:groupId`

* Logged in users can create/update/delete their own groups

    * `POST /api/groups`
    * `PUT /api/groups/:groupId`
    * `DELETE /api/groups/:groupId`
