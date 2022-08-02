# Users
### Sign Up
* As an unregistered user, I want to be able to sign up for the website so I can log in as an authorized user of the website.

   Acceptance Criteria:
   * There should be a form on the `/signup` page that allows me to enter a username, email, and password.
   * The sign-up form should display any errors upon submission if any form validations fail.
   * User should be logged into the website after completion of the sign-up form. 

### Log in
* As a registered user, I want to be able to log in to the website with my username so I can access the entire website's functionality.

   Acceptance Criteria:
   * There should be a form on the `/login` page that allows me to enter username and password.
   * The log in form should display any errors upon submission if any form validations fail.
   * User should be logged into the website after correct completion of the log in form. 

### Demo User
* As an unregistered user, I want to be able to log in as a guest so I can access the entire website's functionality.

   Acceptance Criteria:
   * There should be a `Demo User` button on the `/signup` and `/login` page.
   * The demo user should have access to all the website's features without needing any further credentials.

### Log out
* As a logged in user, I want to be able to log out on any page of the site so I can keep my information secure.

   Acceptance Criteria:
   * There should be a `Logout` button on the nav bar whenever the user is logged in. 
   * The user should be redirected to the home page upon logout.

# Calendars
### Create
* As a logged in user, I want to be able to create a new calendar with a title and description.

   Acceptance Criteria:
   * There should be an `Add` button on the nav bar whenever the user is logged in.
   * There should be a form that allows a user to enter a title and a description.
   * The form should display any errors upon submission if any form validations fail.

### View
* As a logged in or I want to be able to view a list of calendars which can be selected to show on a calendar display.

   Acceptance Criteria:
   * There should be a list of calendars to select whenever the user is logged in.
   * When selected, the calendar's events will be shown on screen.

### Edit
* As a logged in user, I want to be able to edit the title and description of my calendar.

   Acceptance Criteria:
   * There should be an `Edit` button when logged in and selecting a specific calendar.
   * There should be a form that contains the calendar's title and description thats being edited.

### Delete
* As a logged in user, I want to be able to delete any calendar I've created so I can permanently remove them.

   Acceptance Criteria:
   * There should be a `Delete` button when logged in and selecting a specific calendar.
   * The user should be redirected to the home page upon form submission.

# Events
### Create
* As a logged in user, I want to be able to create and add events to selected calendars.

   Acceptance Criteria:
   * There should be a form that allows a user to add a title, description, start date/time, and end date/time.
   * The form should display any errors upon submission if any form validations fail.

### View
* I want to be able to view all events on associated calendars.

   Acceptance Criteria:
   * There should be a list of events shown when specific calendars are selected.

### Edit
* As a logged in user, I want to be able to edit events.

   Acceptance Criteria:
   * There should be an `Edit` button when viewing a specific calendar event.
   * There should be a form that allows the event's title, description, start date/time, and end date/time to be modified.

### Delete
* I want to be able to delete any events I've made so I can permanently remove them from the website.

   Acceptance Criteria:
   * There should be a `Delete` button when viewing an event written by the user.

# Sports Events
* I want to be able to select specific sports events and add them to a calendar.

   Acceptance Criteria:
   * There should be a different sports that can be selected that automatically fetch the event information.
   * There should be an option to add these events to a specific calendar.

