# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Comments 
* A logged-in user may delete one of their own comments without causing a redirect/refresh
> * POST `/stories/:id/comments/:id` --- POST route to comment on specific story
> * DELETE  `/stories/:id/comments/:id` --- DELETE route to remove a user’s comment on a specific story

# Likes 
* A logged-in user may like or unlike a story or comment with visible confirmation without causing a redirect/refresh.
> * POST `/stories/:id/users/:id/likes` --- POST route to increase a specific story’s likes
> * POST `/stories/:id/comments/:id/likes` --- POST route to increase likes on a story’s specific comment
> * DELETE `/stories/:id/users/:id/likes` --- DELETE route to decrease a specific story’s likes
> * DELETE `"/stories/:id/comments/:id/likes` --- DELETE route to decrease likes on a story’s specific comment

# Follows
* A logged-in user may follow or unfollow another user with visible confirmation without causing a redirect/refresh 
> * POST `/users/:id/followers/` --- POST to add a followers’ from followers’ list (follow someone)
> * DELETE `/users/:id/followers/` --- DELETE to delete a followers’ from followers’ list (unfollow someone)