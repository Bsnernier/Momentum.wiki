# User-facing routes

## `/login`
### Login page
This page displays a login form
* `GET /`
* `POST /`

## `/signup`
### Sign up page
This page displays a signup form
* `GET /`
* `POST /`

## `/`
### Home page
This page displays a couple cards with countries’ names, and logged in users can click the card to navigate to the stories page.
* `GET /`

## `/stories`
### Stories page( get the stories by category )
This page can display stories by category for a logged in user, as well as a navigation bar with login/signup or logout buttons. And the logged in user can like the stories, unlike the stories, edit his/her comments, delete his/her comments, like the others’ comments, unlike other’s comments, unfollow the person and refollow the person. 
* `GET /`
* `POST /:id/likes/:id`
* `DELETE /:id/likes/:id`
* `PUT /:id/comments/:id`
* `DELETE /:id/comments/:id`
* `POST /:id/comments/:id/likes`
* `DELETE /:id/comments/:id/likes`
* `DELETE /followers/:id`
* `POST /followers/:id`

## `/stories/:id/users/:id`
### Personal stories page
This page displays the user’s own personal stories, and the logged in user can edit and delete  his/her stories, as well as can delete the other users’ comments on his/her stories.
* `GET /`
* `PUT /`
* `PUT /comments/:id`
* `DELETE /`
* `DELETE /comments/:id`

## `/user/followers/stories`
### Following stories page
The page displays the stories belonging to the people the user followed, and the logged in user can like the stories, unlike the stories, edit his/her comments, delete his/her comments, like the others’ comments, unlike other’s comments, unfollow the person and refollow the person. 
* `GET /`
* `POST /users/:id/likes/:id`
* `DELETE /users/:id/likes/:id`
* `PUT /users/:id/comments/:id`
* `DELETE /users/:id/comments/:id`
* `POST /users/:id/comments/:id/likes`
* `DELETE /users/:id/followers/:id`
* `POST /users/:id/followers/:id`

## `/comments`
### Comment page
This page displays a form and a logged in user can post a new comment for a specific story.
* `GET /` --- this is how we get all the comments
* `GET /new/` --- this is how we get to new comment creation
* `POST /new/` --- this will post and redirect to all comments, but we see this comment at the top

## `/post`
### Post stories page
This page displays a form and logged in users can post their own stories, pictures and place name.
* `GET /new/` --- this is how we get to new post creation
* `POST /new`