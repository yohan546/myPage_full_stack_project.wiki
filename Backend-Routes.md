# Backend Routes 

## `users `
* `GET /api/users` - returns the user profile page 
* `GET /api/users/:id` - returns a specified user profile page
* `POST /api/users` - sign up page 
* `PATCH /api/users/edit` - edit users info 

## `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out

## `posts`
* `GET /api/posts` - returns all relevant posts that are filtered by `data/params`
* `GET /api/posts/id` - return a specified post
* `POST /api/posts` - create a post
* `PATCH /api/posts/:id` - edit a post 
* `DELETE /api/posts/:id` - delete a post

## `comments`
* `GET /api/comments` - returns all relevent comments that are filtered by `data/params`
* `GET /api/coemments/id` - return a specified comment
* `POST /api/comment` - create a comment 
* `PATCH /api/comments/:id` - edit a comment 
* `DELETE /api/comments/:id` - delete a comment 

## BONUS 
## `likes`
* `POST /api/likes` - like a comment/post
* `DELETE /api/likes/:id` - unlike a comment/post
