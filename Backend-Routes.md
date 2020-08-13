# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up a new user

### `session`
+ `POST   /api/session` - sign in
+ `DELETE /api/session` - sign out

### `documents`
+ `GET    /api/documents`     - returns documents of which the user is an owner or editor
+ `GET    /api/documents/:id` - returns a document and attached `context_fields`
+ `POST   /api/documents`     - creates a document
+ `PATCH  /api/documents/:id` - make a change to a document (if the user is the document owner or an editor)
+ `DELETE /api/documents/:id` - remove a document (if the user is the document owner)

### `signatures`
+ `GET  /api/users/:user_id/signatures` - view the user's signature
+ `POST /api/users/:user_id/signatures` - update the user's signature