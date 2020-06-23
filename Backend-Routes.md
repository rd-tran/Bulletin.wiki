# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns limited data
  + Refer to users 2 and 3 from the [state](Sample-State)
+ `GET /api/users/:username` - returns the corresponding user's information
  + Refer to user 1 from the [state](Sample-State)
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - edit user information

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/posts/` - returns relevant posts including their comments (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns the post
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - remove a post

### `comments`
+ `POST /api/posts/:id/comments` - creates a comment on the corresponding post
+ `PATCH /api/posts/:id/comments` - updates a comment on the corresponding post
+ `DELETE /api/posts/:id/comments` - deletes a comment on the corresponding post

### `likes`
+ `POST /api/posts/:post_id/likes` - like a post
+ `DELETE /api/posts/:post_id/likes` - unlike a post
+ `POST /api/comments/:comment_id/likes` - like a comment
+ `DELETE /api/comment/:comment_id/likes` - unlike a comment