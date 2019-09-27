# Backend Routes

## HTML

`GET /StaticPagesController#root`

## API Endpoints
### users
* `GET /api/user/:id` : return the user's account information (username)
* `POST /api/users` : create a new account

### session
* `POST /api/session` : log in existing user
* `DELETE /api/session` : log out the user

### boards
* `GET /api/boards` : return the boards that the current user can access
* `GET /api/boards/:id` : return a board
* `POST /api/boards` : create a new board
* `PATCH /api/boards/:id` : edit a board
* `DELETE /api/boards/:id` : delete a board 
  * (I'm not sure about this - Trello allows boards to be archived, but I haven't seen a delete option)

### lists
* `GET /api/lists` : return lists (that belong to the current board)
* `GET /api/lists/:id` : return a particular list
* `POST /api/lists` : create a new list
* `PATCH /api/lists/:id` : edit a list
* `DELETE /api/lists/:id` : delete a list

### cards
* `GET /api/card` : return cards (that belong to lists on the current board)
* `GET /api/card/:id` : return a particular card
* `POST /api/card` : create a new card
* `PATCH /api/card/:id` : edit a card
* `DELETE /api/card/:id` : delete a card

### comments
* `GET /api/comments` : return comments (that belong to cards on the current board)
* `GET /api/comments/:id` : return a particular comment
* `POST /api/comments` : create a new comment
* `PATCH /api/comments/:id` : edit a comment
* `DELETE /api/comments/:id` : delete a comment