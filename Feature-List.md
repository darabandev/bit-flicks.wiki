# User Auth

- Login
  - Display form to user allowing them to enter account info and register.
  - Make POST request with newly acquired info, send to DB to create new row on Users table.
  - Utilize csurf protection when making POST request.
- Logout
  - If user is logged in, display simple button allowing users to log out.
  - Delete session token that contains the info on currently logged in user.
- Demo User
  - Display "Demo User" button, sends POST request containing pre-defined info for a sample user
  - Send request to specific server route that contains hardcoded info for the pre-defined Demo User

# Lists

- Users are able to create lists with their name of choice
- Users are able to any film to any list
- Each user starts with two empty lists, a "to watch" list, and a "watched" list
- Users' films are automatically added to the "watched" list once logged

# Movies

- Users are able to search for movies via a third party API (TMDB)
- Movies can be added to any list and logged by users once watched
- Users can leave brief reviews ("thoughts") on any movie they've seen

# Thoughts

- Upon seeing a movie, users can leave a brief thought on the movie's page
- All users thoughts are visible to all users, this system can be used as a pseudo-forum for a given movie, if users wish to create a dialogue in their thoughts

# Search

- Users are able to utilize a text input to search
- The query searches a third party API to return possible movie matches
