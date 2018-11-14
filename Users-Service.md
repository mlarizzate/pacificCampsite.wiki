# Endpoints

## POST /users
Creates a new User on the system.
* Parameters:

| Field | Mandatory | Description |
| ------- | ------ | ------ |
| email | true | user email address |
| fullName | true | User full name |
| country | false | where the user come from |

* Valid Request:

`{ "emailAddress": "email3@a.com", "fullName": "Test Fullname3" }`

* Success Response:

`{ "error": false,"description": "New User Successfully created","campsiteBody": { "User": { "id": 7, "emailAddress": "email3@a.com", "fullName": "Test Fullname3", "country": null } } }`
* Error Response:

`{ true, "[Received User already exists]", { { 0, "email2@a.com", "Test Fullname2","country": null} } }`

## PUT /users
Allows to change User attribute values.
Email Address and Fullname can't be changed.
* Parameters:

| Field | Mandatory | Description |
| ------- | ------ | ------ |
| id | true | unique identification in system |
| country | false | where the user come from |

* Valid Request:

{ "id": 7, "emailAddress": "email3@a.com", "fullName": "Test Fullname3", "country":"Argentina" }

* Success Response:

`{ "error": false, "description": "User change successfully processed", "campsiteBody": { "User": { "id": 7, "emailAddress": "email3@a.com", "fullName": "Test Fullname3", "country": "Argentina" } } }`
* Error Response:

`{ "error": true, "description": "[Expected ID Not found]", "campsiteBody": {}`}

## DELETE /users/{id}
Allows to deactivate a created User
* Parameters:


| Field | Mandatory | Description |
| ------- | ------ | ------ |
| id | true | unique identification in system |

* Valid Request

`http://localhost:8080/users/9`

* Success Response:

`{"error": false, "description": "User successfully deleted", "campsiteBody": { "User": { "id": 9, "emailAddress": null, "fullName": null, "country": null } } }`

* Error Response:

`{ "error": true, "description": "[Received User does not exists]", "campsiteBody": {} }`

## GET /users/{id}
Returns the given ID User
* Parameters:

| Field | Mandatory | Description |
| ------- | ------ | ------ |
| id | true | unique identification in system |

* Valid Request

`http://localhost:8080/users/10`

* Success Response:

`{ "error": false, "description": "User successfully found", "campsiteBody": { "User": { "id": 10, "emailAddress": "email3@a.com", "fullName": "Test Fullname3", "country": null } } }`

* Error Response:

`{ "error": true, "description": "[Received User does not exists]", "campsiteBody": {} }`