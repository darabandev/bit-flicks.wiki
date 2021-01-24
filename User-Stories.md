# Login

As an unauthorized user, I want to be able to login to the website so that I can access my movies, lists, and thoughts.

## Questions

- What information do I need to login?
  - Users need a username and password to login.
- What routes should I use to login?
  - Users can login via user/login route.
- Where will I be redirected after login?
  - Users are redirected to home page after logging in.
- Can I use OAuth authentication via a third party?
  - Maybe in the future.
- What will happen if I try to login without an account?
  - Users receive a login failed message.
- What happens if I enter the wrong password?
  - Users receive a login failed message.
- Can I change or reset my password?
  - Maybe in the future.
- Will Ienter a username or an email address to login as a demo user?
  - User can click a "Login as Demo" button that will enter predefined credentials for a demo user

## Login Acceptance Criteria

**Given** that I'm a logged-out user:

1. **When** I'm on the /login route
   - **Then** there will be a form with fields for me to enter my username and passowrd, and a login button.
2. **When** I try to fill out the form with an invalid email and password combination and press enter or press the login button
   - **Then** at the top of the form, I will see a message that I entered an incorrect username or password.
3. **When** I try to fill out the form with a username that doesn't exist and press enter or press the login button
   - **Then** at the top of the form, I will see a message that I entered an incorrect username or password.
4. **When** I try to fill out the form with a valid email and password and press enter or the login button
   - **Then** I will be redirected to the home page.
5. **When** I refresh the homepage at the "/" route
   - **Then** I will still be logged in.

# Signup

As an unauthorized user, I want to be able to create an account, so that I can access Bit Flicks.

## Signup Questions

- What information do I need to provide for an account?
  - Users need to provide a username, email, and password.
- What kind of characters need to be in a password?
  - The password must contain upper and lower case letters, at least one number, and a special character.
- How long of a password do users need to provide?
  - Users need to choose a password at least 8 characters long.
- What route does the user signup at?
  - Users can use the "user/signup" route
- Are users automatically logged in after registering?
  - Users are logged in and redirected to the home page.
- What happens if a user tries to sign up with a username or email that is already in use?
  - The user is displayed a list of errors explaining the situation.
- What happens if the confirmed password does not match?
  - The user is displayed a message that says their passwords do not match.

## Signup Acceptance Critera

**Given** that I'm user who has not signed up yet:

1. **When** I'm on the "/signup" route
   - **Then** there will be a signup form with email, username, and password fields and a signup button to sign up for the app.
2. **When** I try to fill out the form with an email or username that already exists
   - **Then** I will see a message that a user with that email or username already exists.
3. **When** I try to fill out a password that is shorter than 8 characters
   - **Then** I will see a message that my password needs to be longer than 8 characters.
4. **When** If I try to choose a password that does not have uppercase characters, numbers, or special characters
   - **Then** I will see a message that describes the password rules for cased characters, numbers, and special characters.

**Given** that I am a user that just signed up:

1. **When** I first sign up
   - **Then** I will be redirected to the home page as a logged-in user.

# Logout

As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.

## Logout Questions

- How does the user log out?
  - By clicking a logout button.
- Where is the user redirected after logging out?
  - Redirected to the login page as an unauthorized user.

## Logout Acceptance Criteria

**Given** that I'm a logged in user:

1. **When** I hit the logout button
   - **Then** the server will activate the '/logout' path and redirect me to the home page as unauthorized user

# Lists

As a logged-in user, I want to be able to create lists, add movies to them, and delete them.

## Lists Questions

- How can users create lists?
  - There will be a button in the side bar to create a list, which will bring up a text input to type out a name and a button to confirm the list creation.
- How can users add movies to lists?
  - Users can open the movie's page which shows a dropdown of all the user's lists. The user can then select which list(s) to add the movie to.
- How many movies can be added to one list?
  - There is currently no limit to the number of movies a user can add to their lists
- How can users view their lists?
  - Users can click the "My Lists" button on the navbar to bring up a page with their lists and all the movies within them
- How can users delete their lists?
  - On the lists page, there will be a button next to each list allowing users to delete it

## Lists Acceptance Criteria

**Given** that I'm a logged-in user:

1. **When** I want to create a list
   - **Then** I'll click the "New List" button, give my new list a name, and confirm that I want to create it via a button
2. **When** I want to add a movie to my list
   - **Then** I will navigate to that movie's page and add it to the list I want it to appear on
3. **When** I want to delete a list
   - **Then** I will navigate to my lists page and click the delete button next to the list I wish to get rid of

# Thoughts

As a logged-in user, I want to be able to create and posts my thoughts on movies and delete them if I no longer want them.

## Thoughts Questions

- How can I leave my thoughts on a specific movie?
  - Users can navigate to the specific movie's page and a click the "What Did You Think?" button to create a new thought
- How can I delete a specific thought?
  - Once a thought exists for a movie, it will be displayed on that movie's page. Thoughts that belong to the logged in user will have a small delete button on them that will allow them to be removed from the page/database.
- How can I see other users thoughts on a movie?
  - Users can navigate to the movie's page to see a list of all the thoughts other users had on the given movie
- How long of a thought can I leave on a movie?
  - The idea of the app is to showcase many users' brief thoughts on a movie so each thought is limited to 300 characters. Users can leave multiple thoughts if they wish to respond to one another's comments.
- Can I edit one of my existing thoughts?
  - Not at the moment.

## Thoughts Acceptance Criteria

**Given** that I'm a logged-in user:

1. **When** I want to create a new thought
   - **Then** I'll go to the page for the movie I want to leave my thoughts on and click the button that allows me to create a new thought
2. **When** I want to see what thoughts other users had on a movie
   - **Then** I will navigate to that movie's page and add simply read all the thoughts other users have published
3. **When** I want to delete my thoughts on a movie
   - **Then** I will navigate to that movie's page and click the delete button next to the thought I wish to get rid of

# Movies

As a logged-in user, I want to be able to find movies, add them to my lists, and leave my thoughts on them.

## Movies Questions

- How can I find a movie I'm interested in?
  - Users can utilize the straightforward search feature, details below in "Search" section
- How can I add a movie to one of my lists?
  - Users can navigate to a movie's page for the option to add to one of their lists, details above in "Lists" section
- How can I leave my thoughts on a movie?
  - User can leave their thoughts on a movie on the movie's respective page, details above in the "Thoughts" section

## Movies Acceptance Criteria

**Given** that I'm a logged-in user:

1. **When** I want to find a specific movie
   - **Then** I'll search for the movie's title in the navbar and navigate to that movie's page
2. **When** I want to leave my thoughts on a movie
   - **Then** I'll go to the page for the movie I want to leave my thoughts on and click the button that allows me to create a new thought
3. **When** I want to add a movie to one of my lists
   - **Then** I will navigate to that movie's page and add it to the list I want it to appear on

# Search

As a logged-in user, I want to be able to search for movies so I can add them to lists and leave my thoughts on them.

## Search Questions

- How can I use the search feature?
  - The navbar, visible on every page, will have a text input I can use to search
- What will happen when I hit the search button?
  - The app will display a list of the top ten movies that match the search query

## Search Acceptance Criteria

**Given** that I'm a logged in user:

1. **When** I want to find a movie
   - **Then** I'll type that movie's title into the searchbar and be redirected to a page that shows the 10 best results for my search
2. **When** I want to see more detail on a movie on the search page
   - **Then** I will simply click on the movie's image to be redirected to that movie's page
