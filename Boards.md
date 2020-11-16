## Create Board
Creates board based on provided params.

`POST /boards`

### Request
| Parameter |   Type  | Description |
| --- | --- | --- |
| user_id | integer | ID of the user creating the board. |
| name | string | Desired name of the board being created. |

### Example Request
`var url = new URL(`${<base url>}/boards`)

var params = {user_id: <user id>, name: <name>}

url.search = new URLSearchParams(params).toString();

fetch(url)`

### Response
| Parameter |   Type  | Description |
| --- | --- | --- |
| board_id | integer | ID of the created board. |
| user_id | integer | User ID of the created board. |
| name | string | Name of the created board. |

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