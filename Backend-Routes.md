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
* `GET /api/videos/:id` - returns video

### `mylist`
* `POST /api/videos/:video_id/mylist` - Adds video into MyList
* `DELETE /api/videos/:video_id/mylist`- Removes video from MyList
