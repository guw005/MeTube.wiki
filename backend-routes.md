# Backend Routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information
* `GET /api/users/:id` - returns the single user information
* `POST /api/users` - create a new user
### `session`
* `POST /api/sessoin` - log in
* `DELETE /api/session` - log out
### `videos`
* `GET /api/videos` - return all the video information
* `GET /api/videos/:id` - return one single video information
* `POST /api/videos` - create a video
* `PATCH /api/videos/:id` - update a video
* `DELETE /api/videos/:id` - delete a video
### `comments`
* `GET /api/videos/:video_id/comments` - return all the comments of a particular video
* `POST /api/comments` - leave a comment under a video if logged in
* `PATCH /api/comments/:id` - edit a user's comment if logged in
* `DELETE /api/comments/:id` - delete a user's comment if logged in
### `video_likes`
* `POST /api/videos/:video_id/likes` - like a video
* `DELETE /api/videos/:video_id/likes` - unlike a video
### `comment_likes`
* `POST /api/comments/:comment_id/likes` - like a comment
* `DELETE /api/comments/:comment_id/likes` - unlike a comment
### `subscribes`
* `GET /api/users/:users_id/subscribes` - return all all the channels the user subscribed
* `POST /api/users/:users_id/subscribes` - subscribe a channel
* `DELETE /api/users/:users_id/subscribes/:id` - unsubscribe a channel