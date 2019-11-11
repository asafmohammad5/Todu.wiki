 # HTML

* `GET / StaticPagesController#root`

# API Endpoints

## Users

* `GET /api/users` - returns user information on joined or owned boards and lists. Also for searching users.
* `POST /api/users` - sign up

## Session

* `POST /api/session `- log in
* `DELETE /api/session `- logout

## Boards

* `GET /api/boards` - returns all relevant boards (filtered by data / params)
* `GET /api/boards/:board_id` - returns a single board.
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:board_id` - edit a board (if owner)
* `DELETE /api/boards/:board_id` - deletes a board (if owner)

## Lists

* `GET /api/boards/:board_id/lists` - returns all relevant lists that belong to the board (filtered by data / params)
* `GET /api/boards/:board_id/lists/:list_id` - returns a single list (if member or owner)
* `POST /api/boards/:board_id/lists` - creates a list (if board owner)
* `PATCH /api/boards/:board_id/lists/:list_id` - edit a list (if board owner)
* `DELETE /api/boards/:board_id/lists/:list_id` - deletes a list (if board owner)

## Cards 

* `GET /api/boards/:board_id/lists/:list_id/cards` - returns all relevant cards that belong to the list (filtered by data / params)
* `GET /api/boards/:board_id/lists/:list_id/cards/:card_id` - returns a single card (if list member or board owner)
* `POST /api/boards/:board_id/lists/:list_id/cards/` - creates a card (if list member or board owner)
* `PATCH /api/boards/:board_id/lists/:list_id/cards/:card_id` - edit a card (if list member or board owner)
* `DELETE /api/boards/:board_id/lists/:list_id/cards/:card_id` - deletes a card (if list member or board owner)