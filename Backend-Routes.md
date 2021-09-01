# Backend Routes

## HTML

- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

`POST /api/users` - create a user (sign up)  
`DELETE /api/users/:id` - delete a user  
`PATCH /api/users/:id` - edit a user  

### `session`

`POST /api/session` - login  
`DELETE /api/session` - logout  


### `posts`
`GET /api/posts` - all posts  
`POST /api/posts` - create a post  
`DELETE /api/posts/:id` - deletes a particular post  
`PATCH /api/posts/:id` - edit a particular post  


### `likes`
`POST /api/likes` - like a post  
`DELETE /api/likes/:id` - rmeove like from a post  


### `comments`
`POST /api/comments` - create a comment on a particular post  
`DELETE /api/comments/:id` - delete a particular comment  
`PATCH /api/comments/:id` - edit a particular comment  


### `friends`
`POST /api/friends` - add the user to friends list  
`DELETE /api/friends/:id` - delete the user as a friend from the friends list


### `friends_requests`
`GET /api/posts` - get a list of all the friend requests
`POST /api/friend_requests` - create a friend request  
`DELETE /api/friend_requests/:id` - delete a friend request  

