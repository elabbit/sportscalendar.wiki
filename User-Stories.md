## Users
### Sign Up
* As an unregistered user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
        * There should be a styled form allowing me to input my email, name, username, and password.
        * The website should log me in upon successful registration.
    * When I enter invalid data on the sign-up form:
        * The website should inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try resubmit valid inputs conveniently.

Acceptance Criteria:
* Upon clicking the `Sign Up` button, the user should be redirected to the sign up page.
    * The sign-up form should only appear and be accessible to users not currently logged in.
* If the form is submitted with invalid data, the form should re-render with error messages.
* There should be a `Log in` Navlink under the form that redirects the user to the Log in page.
* The website should log the user in after successfully submitting a sign up form, and redirect them to their personal feed.


### Demo Login
* As an unregistered user, I would like to be able to log in as a guest to explore the website and all its functionality.
    * When I'm on the `/signup` or `/login` page:
        * I can click on a Demo User button to log me in as a guest user.
            * So that I can test the site's features and functionality without needing any credentials.

Acceptance Criteria:
* There should be a `Demo Login` button accessible on the sign up and log in page.
* The website should log the user in as a default guest user, and redirect the user to its personal feed.

### Log Out
* As a logged-in user, I want to be able to log out via a log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to the home page.
            * So that I can easily log out and keep my information secure.

Acceptance Criteria:
* There should be a `Logout` button on the navigation bar.
* When users click the `Logout` button, log the user out and redirect them to the home page.

## Posts
### Creating a Post
* As a logged in user, I can upload new posts to my profile...
    * So that I can share details about myself or anything I want to show to others.

Acceptance Criteria:
* There should be a `Create a Post` button in the navigation bar allowing a logged in user to create a new post.
* The user can input details including the photo they want to post and its caption.
* If the form is submitted with invalid data or file types, the form should re-render with error messages.
* If the form is submitted correctly, the user should be redirected to their profile page.

### Viewing Posts
* As a logged in user, I want to be able to browse, like, or comment on other peoples posts...
    * So that I can interact with the instaspam community.
* As a logged out user, I will not be able to view or interact with any content on the site unless I register...
    * So I have an incentive to register and be part of the community.

Acceptance Criteria:
* There should be a gallery of posts available on my personal feed populated by those which I follow (and ads).
* The user should be able to select a specific post and have it become enlarged via a modal.
* A user's profile page should display all of their posts.
* The logged in user should be able to like and comment on any post.
* The logged out user should not be able to interact or view any post.

### Editing a Post
* As a logged in user, I want to be able to edit my posts...
    * So that I can fix any mistakes and modify any photos or details on my caption.

Acceptance Criteria:
* There should be a button that only appears on the corresponding user's post, allowing them to edit that post.
* There should be a `Cancel` and `Done` button on the form that disregards all changes and saves all changes respectively.

### Deleting a Post
* As a logged in user, I want to be able to delete my post by clicking a `Delete` button associated with a specific post...
    * So that I can remove unwanted posts from my profile.

Acceptance Criteria:
* Clicking the `Delete` button should prompt the user with a confirmation button.
* When the delete is confirmed, the post should be permanently removed from the user's profile page and be unavailable on the website.
* The `Delete` button should only be available to the post owner.

## Comments 

### Create Comments
* As a logged in user, I can post comments on a user's post...
    * So that I can interact with the content other users post.

Acceptance Criteria:
* An input field to create a comment should be under any post, with a post button present as well.
* When clicking this field, the user can type their comment and post new post information.
* Once the information is filled out, the user can submit the new post by clicking the post button and it will show up under the post.  
* If the user decides not to create a comment, they can delete the input.

### Viewing Comments
* As a logged in user, I can view comments on a user's post...
    * So that I can view what other people think of my posts or what people think about other people's posts.

Acceptance Criteria:
* The user can visit any post and view the comments under that post. 
* When the user is viewing a post, there is a a few comments visible under it with a link/button to view all comments.
* Once the user clicks the view all comments button, they can view all comments related to that post.


### Updating comments
* As a logged in user, I can edit any comments that I have posted...
    * So that if I change my mind on what I wrote, I can go ahead and update it.

Acceptance Criteria:
* There should be an edit button next to any comments the user has made on any post.
* When the user visits a specific post and clicks the edit button on a comment they made, a form will pop up with a submit and a cancel button.
* The user can edit the information for the comment and click the submit button.
* Then the comment should update with the new edit in real time.
* If the user changes their mind and does not want to edit the comment any longer, they can click the cancel button and the form will go away.

### Deleting Comments
* As a logged in user, I can delete any comments that I have posted...
    * So that, if I change my mind, I can take down what I said.

Acceptance Criteria:
* When the user is viewing comments on a specific post, there is a remove button next to all comments the user has made.
* When the user clicks the remove button on their comment, it will be deleted.
* If the user decides they don't want to delete the comment anymore, they can cancel.

## Likes

### Adding Likes
* As a logged-in user, you will be able to click on a like icon that will add one like to the post.

Acceptance Criteria:
* The like icon will only implement its functionality or display when the user is logged in
* When a post receives a like the count of likes on the post will update dynamically
* Each post will keep count of the amount of likes its received

### Removing Likes
* As a logged-in user, you will be able to click on the same like icon that will also remove the like from the post.

Acceptance Criteria:
* The like icon will only implement its functionality or display when the user is logged in
* When a post has a like removed the count of likes on the post will update dynamically
* Each post will keep count of the amount of likes its received

### Viewing Likes
* The amount of likes will display under each post.

Acceptance Criteria:
* The user has to click on the individual post to see the amount of likes associated with the post

## Follows and Feed
### Following a User
* As a logged in user, I want to be able to follow another user on the site...
    * So that I can establish a connection with them and see their posts on my feed.

Acceptance Criteria:
* If I am not currently following a user, there should be a `Follow` button next to the user's username on their posts and profile page.
* If I am currently following a user, the `Follow` button should be replaced with an icon indicating that user is being followed.
* A users feed on the home page should be populated with posts from users they follow.

### Viewing Followers/Following
* As a logged in user, I want to be able to see who a user follows and who follows that user...
    * So that I can manage my followers/following and view the followers/following of another user.

Acceptance Criteria:
* There should be a `Followers` and `Following` label on a users profile page.
* When clicking on a label, a modal should appear with a list of all the users followers or following respectively.

### Deleting a Follow
* As a logged in user, I want to be able to unfollow a user...
    * So that I am no longer connected to the user and can no longer see that users post on my feed.

Acceptance Criteria:
* When clicking on the following icon, a modal should appear which gives the user to `Unfollow` a user or `Cancel`.
* When unfollowing a user is successful, the icon should be replaced with a `Follow` button.
