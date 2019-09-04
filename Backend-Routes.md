## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `videos`
* `GET /api/videos` - returns videos
* `GET /api/videos/:id` - returns a video

### `mylist`
* `POST /api/videos/:video_id/mylist` - Adds a video into MyList
* `DELETE /api/videos/:video_id/mylist`- Removes a video from MyList
