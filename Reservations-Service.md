# Endpoints

## GET /availability
Checks the availability for the received range
* Parameters:

| Field | Mandatory | Description |
| ------- | ------ | ------ |
| dateFrom | true | Day in which the reservation starts |
| dateTo | true | Day in which the reservation ends |

* Response:

## GET /book
Books a place in the received Range for the received User.
* Parameters:

| Field | Mandatory | Description |
| ------- | ------ | ------ |
| dateFrom | true | Day in which the reservation starts |
| dateTo | true | Day in which the reservation ends |
| User | true | User who request a place |

* Response: