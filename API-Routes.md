# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Likes 
* A logged-in user may like or unlike a story or comment with visible confirmation without causing a redirect/refresh.
> * POST `/api/stories/:id/users/:id/likes` --- POST route to increase a specific story’s likes
> * POST `/api/stories/:id/comments/:id/likes` --- POST route to increase likes on a story’s specific comment
> * DELETE `/api/stories/:id/users/:id/likes` --- DELETE route to decrease a specific story’s likes
> * DELETE `/api/stories/:id/comments/:id/likes` --- DELETE route to decrease likes on a story’s specific comment

# Follows
* A logged-in user may follow or unfollow another user with visible confirmation without causing a redirect/refresh 
> * POST `/api/users/:id/followers/` --- POST to add a followers’ from followers’ list (follow someone)
> * DELETE `/api/users/:id/followers/` --- DELETE to delete a followers’ from followers’ list (unfollow someone)