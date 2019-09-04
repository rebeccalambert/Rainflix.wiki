## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - Sign up

### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `videos`
* `GET /api/videos` - Gets videos for VideoIndex
* `GET /api/videos/:id` - Gets a video

### `mylist`
* `POST /api/videos/:video_id/mylist` - Adds a video into MyList
* `DELETE /api/videos/:video_id/mylist`- Removes a video from MyList
