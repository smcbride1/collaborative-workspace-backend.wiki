## Create Board
Creates board based on provided params.

### Authentication
Requires session cookie.

### URL
`POST /boards`

### Request Parameters
| Parameter |   Type  | Description |
| --- | --- | --- |
| user_id | integer | ID of the user creating the board. |
| name | string | Desired name of the board being created. |

### _Example Request_
`var url = new URL('localhost:3000/boards')

var params = {board[user_id]: 1, board[name]: <name>}

url.search = new URLSearchParams(params).toString();

fetch(URL, {method: "POST", credentials: 'include'})`

### Response Parameters
| Parameter |   Type  | Description |
| --- | --- | --- |
| board_id | integer | ID of the created board. |
| user_id | integer | User ID of the created board. |
| name | string | Name of the created board. |

### _Example Response_
`{"board_id": 1, "user_id": 1, "name": My Board"}`

***

## Index Boards
Shows all boards belonging to a user.

### Authentication
Requires session cookie.

### URL
`GET /boards`

### Request
| Parameter |   Type  | Description |
| --- | --- | --- |
| user_id | integer | ID of the user that owns the boards. |

### _Example Request_
`var url = new URL('localhost:3000/boards')

var params = {user_id: 1}

url.search = new URLSearchParams(params).toString();

fetch(URL, method: "GET")`

### Response
| Parameter |   Type  | Description |
| --- | --- | --- |
| board_id | integer | ID of the requested board. |
| user_id | integer | User ID of the requested board. |
| name | string | Name of the requested board. |

### _Example Response_
`[{"board_id": 1, "user_id": 1, "name": My Board"}, {"board_id": 2, "user_id": 1, "name": My Second Board"}]`

***

## Show Board
Shows specific board.

### Authentication
Requires session cookie.

### URL
`GET /boards/:id`

### Request
| Parameter |   Type  | Description |
| --- | --- | --- |
| id | integer | ID of the user that owns the boards. |

### _Example Request_
`var url = new URL('localhost:3000/boards/1')

fetch(URL, method: "GET")`

### Response
| Parameter |   Type  | Description |
| --- | --- | --- |
| board_id | integer | ID of the requested board. |
| user_id | integer | User ID of the requested board. |
| name | string | Name of the requested board. |

### _Example Response_
`[{"board_id": 1, "user_id": 1, "name": My Board"}, {"board_id": 2, "user_id": 1, "name": My Second Board"}]`

***