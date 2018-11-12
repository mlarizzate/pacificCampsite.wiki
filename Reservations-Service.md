# Endpoints

## GET /availability
Checks the availability for the received range
* Parameters:

| Field | Mandatory | Description |
| ------- | ------ | ------ |
| dateFrom | true | Day in which the reservation starts |
| dateTo | true | Day in which the reservation ends |

* Response:

## POST /book
Books a place in the received Range for the received User.
* Parameters:

| Field | Mandatory | Description |
| ------- | ------ | ------ |
| dateFrom | true | Day in which the reservation starts |
| dateTo | true | Day in which the reservation ends |
| User | true | The User who is booking |

## PUT /modify
Allows to change the received reservation ID
* Parameters:

| Field | Mandatory | Description |
| ------- | ------ | ------ |
| id | true | the unique reservation identifier |
| dateTo | false| Day in which the reservation ends |
| dateFrom | false | Day in which the reservation starts |
| User | true | User who request a place |

* Response:

## GET/modify

Returns the reservation by received ID
* Parameters:

| Field | Mandatory | Description |
| ------- | ------ | ------ |
| id | true | the unique reservation identifier |

* Response: