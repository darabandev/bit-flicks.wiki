<img src="Capture.PNG">

In order to maintain a streamlined user experience, this app utilizes a minimalist schema to keep things simple.

## Users

When a user signs up for a new account, a new row is created on the Users table. For security purposes, the raw password itself is not saved to the database. When creating an account, a user's password is hashed through the Bcrypt NPM package.

Upon subsequent login attempts, the raw password will again be run through Bcrypt to ensure the hashed value matches what was originally stored.

## Lists

When creating a new user account, the database will automatically create two lists for the user: a watchlist (movies a user would like to watch in the future) and a list for the user to store movies they've already seen.

After account creation, the user is free to create any number of lists at their leisure.

## Movies

This is where things get a little interesting. This database starts out with 0 seeded movies. All movie info is initially grabbed from the OMDb API. Once a user navigates to a specific movie's page, the database will grab all the pertinent info from the 3rd party API and store it locally. After the movie has been stored in the DB, users can start interacting with the movie in terms of adding it to their lists and leaving their thoughts on it.

## MovieLists

A simple through-table to allow for a many-to-many relationship between movies and lists.

## Thoughts

Thoughts are analogous to brief reviews. Users can leave their thoughts on a movie directly on the movie's page. Each time a user leaves a new thought on a movie, the database creates a new row on the Thoughts table.
