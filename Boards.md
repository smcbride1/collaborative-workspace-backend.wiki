## Create Board
Creates board based on provided params.

`POST /boards`

### Request Parameters
| Parameter |   Type  | Description |
| --- | --- | --- |
| user_id | integer | ID of the user creating the board. |
| name | string | Desired name of the board being created. |

### _Example Request_
`var url = new URL(`localhost:3000/boards`)

var params = {user_id: 1, name: <name>}

url.search = new URLSearchParams(params).toString();

fetch(url)`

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

`GET /boards`

Request
| Parameter |   Type  | Description |
| --- | --- | --- |
| user_id | integer | ID of the user that owns the boards. |

Response
| Parameter |   Type  | Description |
| --- | --- | --- |
| board_id | integer | ID of the created board. |
| user_id | integer | User ID of the created board. |
| name | string | Name of the created board. |