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
  * When I enter invalid data on the log-in form:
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
    * I can log out of my account and be redirected to a page displaying the splash page.
      * So that I can easily log out to keep my information secure.

## Groups and Joining Groups

### Create Groups

* As a logged in user, I want to be able to create new Groups.
  * When I'm on the `/new-group` page:
    * I can create a new group so that my friends and other people can post food related events.

### Viewing Groups

* As a logged in _or_ logged out user, I want to be able to view available groups that can be joined.
  * When I'm on the `/groups` page:
    * I can view the ten most popular groups.
      * So that I can look at which group I might like to join.

* As a logged in _or_ logged out user, I want to be able to view a specific Group and its associated information and events.
  * When I'm on the `/groups/:id` page:
    * I can view the content of the Group, as well as the associated events.
      * So that I can read and interact with upcoming events within the group.

### Updating Groups

* As a logged in user, I want to be able to edit my Group by clicking an Edit button on the Group's page associated with the Group.
  * When I'm on the `/groups/:id`, or `/users/:id/groups` pages:
    * I can click "Edit" to make permanent changes to Groups I have created.
      * So that I can fix any errors I make in my Groups.

### Deleting Groups

* As a logged in user, I want to be able to delete my Groups by clicking a Delete button on the Group's page associated with the Group.
  * When I'm on the `/groups/:id`, or `/users/:id/groups` pages:
    * I can click "Delete" to permanently delete a Group I have created.
      * So that when I realize nobody is interested in my group anymore I can get rid of it.

## Events and RSVPs

### Create Event

* As a logged in user, I want to be able to post new events.
  * When I'm on the `/new-event` page:
    * I can write and submit a new Event to a group.
      * So that I can meetup with my friends and new people for some good food.

### Viewing Events & RSVP

* As a logged in _or_ logged out user, I want to be able to view a selection of available Events.
  * When I'm on the `/events` page:
    * I can view all upcoming events.
      * So that I can join my friends for good food.

* As a logged in _or_ logged out user, I want to be able to view a specific Event and its associated information.
  * When I'm on the `/events/:id` page:
    * I can view the content of the Event, as well as a list of attendees.
      * So that I can join my friends for good food.

* As a logged in user, I want to be able to RSVP to events that I'm interested in.
  * When I'm on the `/events/:id` page:
    * I can view the content of the Event, as well as a list of attendees and click a button to join the event.
      * So that I can join my friends for good food.

### Updating Events

* As a logged in user, I want to be able to edit my Events by clicking an Edit button associated with the Event anywhere that Event appears.
  * When I'm on the `/events/:id`, or `/users/:id/events` pages:
    * I can click "Edit" to make permanent changes to Event I have posted.
      * So that I can fix any errors I make in my Event.

### Deleting Events & Un-joining an Event

* As a logged in user, I want to be able to delete my Events by clicking a Delete button associated with the Event anywhere that Event appears and un-join an event that I can no longer attend.
  * When I'm on the `/events/:id`, or `/users/:id/events` pages:
    * I can click "Delete" to permanently delete an Event I have posted.
      * So that when I realize nobody will come to my event, I can get rid of it.
    * I can click a "Cancel RSVP" button to remove my RSVP for an event
      * So that I can let people know I can no longer attend the event.

## Calendar (on group page)

### Viewing events by calendar date

* As a logged in _or_ logged out user, I can view the calendar on a group's page that shows all events for a selected Month, and can change the current month as well.
  * So that I can plan my schedule to include those events with my friends.

## Search by location and group info (name, description)

### Searching for events

* As a logged in _or_ logged out user, I can search for upcoming events by its location or group info
  * At the top of the page, I can use a search bar to search for events
    * So that finding event will be much easier.