# User Authentication / Authorization

**Get the Current User**

`GET: api/session`

- Successful Response when there is a User (200)
- Successful Response when there is NO User (200)

**Log In a User**

A User should be able to Log in with visible confirmation and without causing any crashes. 

`POST: api/session`

- Successful Response (200)
- Error Response: Invalid Credentials (401)
- Error Response: Body Validation Errors (400)

**Sign Up a User**

A User should be able to Sign Up for Mello without any crashes or bugs.

`POST: api/users`

- Successful Response (201)
- Error Response: User already exists with specified Email (500)
- Error Response: User already exists with specified Username (500)
- Error Response: Body Validation Error (400)

# Boards

**Logged in User can create a Board (Create)**

`POST: api/boards`

- Successful Response (201)
- Error Response: Body Validation Error (400)

**Logged in User can view all of their Boards (Read)**

`GET: api/boards/session `

- Successful Response (200)
- Successful Response when there are no Boards (200)
- Error Response: Board not found (404)

**Logged in User can edit their Board (Update)**

`PUT: api/boards/:boardId`

- Successful Response (200)
- Error Response: Body Validation Error (400)

**Logged in User can delete their Board (Delete)**

`DELETE: api/boards/:boardId`

- Successful Response (200)
- Error Response: Board not Found (404)

# Lists

Logged in User can create lists for each Board (Create)

`POST api/boards/:boardId/lists`

- Successful Response (200)
- Error Response: Body Validation Error (400)
- Error Response: Board does not Exist (404)

Logged in User can view lists for each Board (Read)

`GET api/boards/:boardId/lists`

- Successful Response (200)
- Error Response: Board does not Exist (404)

Logged in User can update lists for each Board (Update)

`PUT api/lists/:listId`

- Successful Response (200)
- Error Response: Body Validation Error (400)
- Error Response: List does not Exist (404)

Logged in User can delete lists for each Board (Delete)

`DELETE api/lists/:listId`

- Successful Response (200)
- Error Response: List does not Exist (404)

# Cards

Logged in User can add a new card to a List (Create)

`POST api/lists/:listId/cards`

- Successful Response (201)
- Error Response: Body Validation Error (400)
- Error Response: List not found (404)

Logged in User can view all cards in a List (Read)

`GET api/lists/:listId/cards`

- Successful Response (200)
- Successful Response when there are no cards (200)

Logged in User can update the card in a List (Update)

`PUT api/cards/:cardId`

- Successful Response (200)
- Error Response: Body Validation Error (400)
- Error Response: Card does not Exist (404)

Logged in User can delete cards for each List (Delete)

`DELETE api/cards/:cardId`

- Successful Response (200)
- Error Response: Card does not Exist (404)

# Comments

Logged in User can Add a new comment to a card (Create)

`POST api/cards/:cardId/comment`

- Successful Response (201)
- Error Response: Body Validation Error (400)
- Error Response: Card not found (404)

Logged in User can View all comments in a card (Read)

`GET api/cards/:cardId/comment`

- Successful Response (200)
- Successful Response when there are no cards (200)

Logged in User can Update the comment in a card (Update)

`PUT api/comments/:commentId`

- Successful Response (200)
- Error Response: Body Validation (400)

Logged in User can Delete the comment in a card (Delete)

`DELETE api/comments/:commentId`

- Successful Response (200)
- Error Response: Comment not Found (404)
