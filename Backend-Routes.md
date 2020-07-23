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
