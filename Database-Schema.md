<img src="Capture.PNG">

## Breakdown of Tables

In order to maintain a streamlined user experience, this app utilizes a minimalist schema to keep things simple.

When a user signs up for a new account, a new row is created on the Users table.

Creating a new account also triggers two new List items (a list for movies the user would like to watch and another for movies they've seen). Users will then be able to create new lists at their leisure.

Thoughts are analogous to reviews. Users can leave their thoughts on a movie directly on the movie's page. Each thought a user leaves a movie creates a new row on the Thoughts tables.

Other than the small selection of movies that have been manually seeded, rows on the Movies table are generated when a user navigates to a movie's page. Movies are originally pulled from a third party database prior to being created on this database.
