# Endpoints

## POST
Creates a new User on the system.
* Parameters:

| Field | Mandatory | Description |
| ------- | ------ | ------ |
| email | true | user email address |
| fullName | true | User full name |
| country | false | where the user come from |
* Response:
`User{id=0, emailAddress='null', fullName='null', country='null'}`

## PUT
Allows to change User attribute values.
Email Address and Fullname can't be changed.
* Parameters:

| Field | Mandatory | Description |
| ------- | ------ | ------ |
| id | true | unique identification in system |
| country | false | where the user come from |
* Response:

## DELETE
Allows to deactivate a created User
* Parameters:


| Field | Mandatory | Description |
| ------- | ------ | ------ |
| id | true | unique identification in system |
* Response:

## GET
Returns the given ID User
* Parameters:


| Field | Mandatory | Description |
| ------- | ------ | ------ |
| id | true | unique identification in system |
* Response: