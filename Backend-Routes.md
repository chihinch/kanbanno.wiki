# Backend Routes

## HTML

`GET /StaticPagesController#root`

## API Endpoints
### users
* `GET /api/users/:id, UsersController#show` : return the user's account information (username)
* `POST /api/users, UsersController#create` : create a new account

### session
* `POST /api/session, SessionsController#create` : log in existing user
* `DELETE /api/session, SessionsController#destroy` : log out the user

### boards
* `GET /api/boards, BoardsController#index` : return the boards that the current user can access
* `GET /api/boards/:id, BoardsController#show` : return a board
* `POST /api/boards, BoardsController#create` : create a new board
* `PATCH /api/boards/:id, BoardsController#update` : edit a board
* `DELETE /api/boards/:id, BoardsController#destroy` : delete a board 

### lists
* `GET /api/lists, ListsController#index` : return lists (that belong to the current board)
* `GET /api/lists/:id, ListsController#show` : return a particular list
* `POST /api/lists, ListsController#create` : create a new list
* `PATCH /api/lists/:id, ListsController#update` : edit a list
* `DELETE /api/lists/:id, ListsController#destroy` : delete a list

### cards
* `GET /api/cards, CardsController#index` : return cards (that belong to lists on the current board)
* `GET /api/cards/:id, CardsController#show` : return a particular card
* `POST /api/cards, CardsController#create` : create a new card
* `PATCH /api/cards/:id, CardsController#update` : edit a card
* `DELETE /api/cards/:id, CardsController#destroy` : delete a card

### comments
* `GET /api/comments, CommentsController#index` : return comments (that belong to cards on the current board)
* `GET /api/comments/:id, CommentsController#show` : return a particular comment
* `POST /api/comments, CommentsController#create` : create a new comment
* `PATCH /api/comments/:id, CommentsController#update` : edit a comment
* `DELETE /api/comments/:id, CommentsController#destroy` : delete a comment