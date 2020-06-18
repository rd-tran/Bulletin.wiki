# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/posts` - returns relevant chirps (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns the post
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - remove a post

### `likes`
+ `POST /api/posts/:post_id/likes` - like a post
+ `DELETE /api/posts/:post_id/likes` - unlike a post
+ `POST /api/comments/:comment_id/likes` - like a comment
+ `DELETE /api/comment/:comment_id/likes` - unlike a comment