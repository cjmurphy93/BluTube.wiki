# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
**`session`**
* `POST /api/session` - Sign In
* `DELETE /api/session` - Sign Out

**`users`**
* `GET /api/users/:user_id` - Get a single user
* `POST /api/users` - Sign Up

**`videos`**
* `GET /api/videos` - Get all videos
* `GET /api/videos/:video_id` - Get a single video
* `POST /api/videos` - Create video
* `PATCH /api/videos/:video_id` - Edit video
* `DELETE /api/videos/:video_id` - Delete video

**`comments`** - need some clarification
* `GET /api/comments` - Get all comments for video (specified by params)
* `POST /api/comments` - Create a comment for video (specified by params)
* `PATCH /api/comments/:comment_id` - Edit a comment
* `DELET /api/comments/:comment_id` - Delete a comment


**`likes`** -also need some clarification
* `POST /api/videos/:video_id/likes` - Likes or dislikes a video (specified in params)
* `DELETE /api/videos/:video_id/likes` - Unlikes or un-dislikes a video (specified in params)