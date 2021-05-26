### Users 
## Sign Up 
> * As a new visitor/ unauthorized user, I want to be able to sign-up for the new website.
>> * When I am on the /login page:
>>> * I want to enter my email, username, password, and submit my information.
>>> * I would like to be able to be logged in successfully and a new profile created.
>> * When I do not enter information in any of the areas:
>>> * I would like the website to inform me of any validations that I missed.
>>>> * I would like to try again without needing to refill out the form.

## Log In 
> * As a returning user, I want to be able to log in to the website via a log-in form.
>> * When I am on the /login page:
>>> * I want to be able to enter my email and password on the form.
>>> * I would like to be able to be logged in successfully to access the website.
>> * When I enter invalid credentials on the log-in form:
>>> * I would like to be notified of the website’s validation that I failed and repopulate my information on the form.
>>>> * I would like to try again without needing to refill out the form.

## Demo User
> * As a new visitor / unauthorized user, I would like to see a button on the sign up and log in pages that allows me to view the site as a guest.
>> * When I’m on either the sign up or log in pages.
>>> * I can click on a demo button to log me in as if I made an account.
>>> * I will have all the functionality of a user that signed up.

## Log Out
> * As a logged in user, I want to log out via a logout button on the navigation bar.
>> * While on any page on the site
>>> * I can logout and be redirected to the home page for the most recent stories.

### Stories 

## Creating Momentum stories
> * As a logged in user, I want to be able to submit a picture, with a location, and a story about my experience there.
>> * When I am on the create new story page
>>> * I can fill out a form with a picture, a location, and a story.

## Viewing Momentum stories
> * As a logged-in or logged-out user, I want to be able to view a selection of the most recent Momentum stories. 
>> * When I am on the /stories page of a specific location: 
>>> * I can view the five most recently posted stories
>>>> * So that I can read and interact with stories about this location 
> * As a logged-in or logged-out user, I want to be able to view a specific Momentum story and it’s associated comments and likes
>> * When I am on the /stories/:id page: 
>>> * I can view the content of the stories, as well as the associated comments and likes 
>>>> * So that I can read and interact with stories about this location and read the comments and likes of other individuals 

## Liking Momentum stories
> * As a logged-in user, I want to be able to like other people’s stories as well as my own 
>> * When I’m on the /stories, /stories/:id, or /users/:id/stories pages: 
>>> * I can click a “Like” button to express my enjoyment at a story 
>>>> * So that I can show my joy at a story and increase it’s exposure


## Commenting on Momentum stories
> * As logged in user, I want to be able to comment other blogger’s post 
>> * When I’m on the /stories or /stories/:id pages: 
>>> * I can click comment icon to comment the specific post
>>> * I can click edit button to edit the comments to update my comment
>> * When I’m on the /users/:id/stories page:
>>> * I can click edit button to edit the comments to update my comment
>>> * I can click delete button to delete my own comments
>>> * If I post beyond 280 characters, I will get an alert to remind me, so I realize I shouldn’t  type too long 


## Updating Momentum Stories
> * As a logged-in user, I want to be able to edit my stories by clicking an Edit button associated with the story anywhere that story appears
>> * When I’m on the /stories, /stories/:id, or /users/:id/stories pages: 
>>> * I can click “Edit” to make permanent changes to stories I have posted
>>>> * So that I can fix any errors I make in my stories

## Deleting Momentum Stories
> * As a logged-in user, I want to be able to delete my stories by clicking a Delete button associated with the story anywhere that story appears
>> * When I’m on the /stories, /stories/:id, or /users/:id/stories pages: 
>>> * I can click “Delete” to permanently delete a story I have posted
>>>> * So that when I realize I shouldn’t have/didn’t want to post that story, I can easily remove it

