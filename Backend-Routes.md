# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - retrieve list of "known associates" that `current_user` has intereacted with (e.g. signed another user's document)
+ `POST /api/users` - sign up a new user
+ `GET /api/users/:id` - retrieve information about a specific user (restricted to "known associates")
+ `PATCH /api/users/:id` - allow users to update their personal information

### `session`
+ `POST   /api/session` - sign in
+ `DELETE /api/session` - sign out

### `documents`
+ `GET    /api/documents`     - returns documents of which the user is an owner or editor
+ `POST   /api/documents`     - creates a new document
+ `GET    /api/documents/:id` - returns details of a document and attached `context_fields`
+ `PATCH  /api/documents/:id` - make a change to a document (if the user is the document owner or an editor)
+ `DELETE /api/documents/:id` - remove a document (if the user is the document owner)
+ `GET    /api/documents/:id/final` - retrieve a finalized (flattened) version of the document
+ `POST   /api/documents/:id/final` - generate a finalized (flattened) version of the document

### `content_blocks`
+ `POST   /api/content_fields/:id` - create a new `content_block`
+ `PATCH  /api/content_fields/:id` - update a specific `content_block`
+ `DELETE /api/content_fields/:id` - delete a specific `content_block`

### `signatures`
+ `GET  /api/signature_blocks/:userId` - retrieve a user's signature
+ `PATCH /api/signature_blocks/:userId` - update the `current_user`'s signature

### `sentinel_blocks`
+ `GET  /api/sentinel_blocks/:id` - retrieve a specific `sentinel_block`
+ `PATCH /api/sentinel_blocks/:id` - update a specific `sentinel_block`

### `text_blocks`
+ `GET  /api/text_blocks/:id` - retrieve a specific `text_block`
+ `PATCH /api/text_blocks/:id` - update a specific `text_block`