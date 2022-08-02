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
* As a logged in or logged out user, I want to be able to view a list of articles so I can easily browse the most recent activity on the website.
* As a logged in user, I want to be able to view a list of articles from users I've followed so I can easily browse a curated feed of articles.

   Acceptance Criteria:
   * There should be a list of article previews for in chronological order for anyone on the website.
   * There should be a `Feed` button on the nav bar whenever the user is logged in.
   * When logged in and on the `/feed` page, it should show articles written by followed users.

### Edit
* As a logged in user, I want to be able to edit any articles I've written so I can make permanent changes to the article anywhere it appears.

   Acceptance Criteria:
   * There should be an `Edit` button when logged in and viewing an article written by the user.
   * There should be a form that contains the article's title and body information thats being edited.
   * The user should be redirected to the article page upon form submission.

### Delete
* As a logged in user, I want to be able to delete any articles I've written so I can permanently remove them from the website.

   Acceptance Criteria:
   * There should be a `Delete` button when logged in and viewing an article written by the user.
   * The user should be redirected to the home page upon form submission.

# Comments
### Create
* As a logged in user, I want to be able to write and submit comments on a specific article so I can share my opinion.

   Acceptance Criteria:
   * There should be a `Comment` button when viewing an article when the user is logged in.
   * There should be a form that allows a user to a body.
   * The form should display any errors upon submission if any form validations fail.
   * The user should be redirected to the specific article page upon submission.

### View
* As a logged in or logged out user, I want to be able to view all associated comments on a specific article so I can browse user feedback.

   Acceptance Criteria:
   * There should be a list of comments underneath when viewing a specific article.

### Edit
* As a logged in user, I want to be able to edit any comments I've written so I can make permanent changes to the comment  regarding the specific article.

   Acceptance Criteria:
   * There should be an `Edit` button when logged in and viewing a comment written by the user.
   * There should be a form that contains the comment's information thats being edited.
   * The user should be redirected to the article page upon form submission.

### Delete
* As a logged in user, I want to be able to delete any comments I've written so I can permanently remove them from the website.

   Acceptance Criteria:
   * There should be a `Delete` button when logged in and viewing a comment written by the user.
   * The user should be redirected to the article page upon form submission.


# Likes
### View
* As a logged in or logged out user, I want to be able to see how many likes an article has so I can be informed of how an article is rated.
* As a logged in or logged out user, I want to be able to see how many likes a comment has so I can be informed of how a comment is rated.

   Acceptance Criteria:
   * The number of likes should be displayed under each specific article.
   * The number of likes should be displayed under each specific comment.

### Add/Remove
* As a logged in user, I want to be able to add and remove a like on a specific article so I can signal approval.
* As a logged in user, I want to be able to add and remove a like on a specific comment so I can signal approval.

   Acceptance Criteria:
   * There should be a `Like` button when logged in and viewing an article or comment.
   * The like number should go up when the button is clicked.
   * The like number should go down when the button is clicked again.
   * The user should not be redirected when the like is submitted.


# Tags
### View
* As a logged in or logged out user, I want to see article tags so I can quickly know what topic the article is about.

   Acceptance Criteria:
   * A logged in user can click a `Tag` when viewing an article to redirect to a page with all 
articles containing that `Tag`.

### Add/Remove
* As a logged in user, I want to be able to add and remove different tags to articles I've written so they can be grouped into different categories and more accessible on the website.

   Acceptance Criteria:
   * A logged in user can add and remove `Tags` when creating or editing an article.

# Bookmarks
### View
* As a logged in user, I want to access all my bookmarks so I can quickly access saved articles.

   Acceptance Criteria:
   * A logged in user can click a `Bookmarks` button on the nav bar and it will redirect to a page containing a list of articles that have been bookmarked.

### Add/Remove
* As a logged in user, I want to be able to add or remove articles to a bookmarked list so I can easily refer back to specific articles or ones I haven't finished reading.

   Acceptance Criteria:
   * A logged in user can `Add Bookmark` when viewing a specific article.
   * A logged in user can `Remove Bookmark` when viewing a bookmarked article.

