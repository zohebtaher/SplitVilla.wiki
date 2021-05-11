##  HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` -Create User

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
* `GET /api/session`

### `bills`
* `POST /api/bills` - create bill
* `DELETE /api/bills/:id` - remove bill
* `PATCH /api/bills/:id` - edit bill
* `GET /api/bills/:id` - display bill 

### `friends`
* `POST /api/friends/:id` -create a friend
* `DELETE /api/friends/:id` -delete a friend
* `GET /api/friends/:id` -display friend

### `comments`
* `POST /api/comments` - creates a comment
* `GET /api/comments` - display comments
