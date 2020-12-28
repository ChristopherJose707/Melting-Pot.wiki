# Backend Routes
### `session`
*  `POST /api/login` - login
### `user`
*  `GET /api/users/:id` - show user
*  `POST /api/signup` - signup
### `recipe`
*  `GET /api/recipes` - show all recipes
*  `Get /api/recipes/user/:id` - show all recipes of the current user
*  `GET /api/recipes/:id` - show a recipe
*  `POST /api/recipes/new` - create recipe
*  `PATCH /api/recipes/:id/edit` - edit recipe
*  `DELETE /api/recipes/:id` - delete recipe
### `event`
*  `GET /api/events` - show all events
*  `GET /api/events/:id` - show event
*  `POST /api/events/new` - create event
*  `PATCH /api/events/:id/edit` - edit event
*  `DELETE /api/events/:id` - delete event
### `comment`
*  `POST /api/comments/new` - create comment
*  `PATCH /api/comments/:id/edit` - edit comment
*  `DELETE /api/comments/:id` - remove comment
