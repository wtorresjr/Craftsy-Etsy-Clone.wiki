# Craftsy API Document

## User Authentication / Authorization

### All endpoints that require authentication

All endpoints that require a user to be logged in.

- Request: Endpoints that require authentication

- Error Response: Require authentication

  - Status Code: 401

  - Headers:
    - Content-Type: application/json

  - Body:
>     {
>       "message": "Authentication required"
>     }

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

- Request: endpoints that require proper authorization

- Error Response: Require proper authorization

  - Status Code: 403

  - Headers:

    - Content-Type: application/json

  - Body:
>     {
>       "message": "Forbidden"
>     }

### Get the Current User

Returns the information about the current user that is logged in.

- Required Authentication: True

- Request
  
  - Method: GET
  - URL: /current-user
  - Body: None

- Successful response when there is a logged in user

  - Status Code: 200
  
  - Headers: 

    - Content-Type: application/json

  - Body:
>     {
>        "user": {
>          "id": 1,
>          "firstName": "John",
>          "lastName": "Smith",
>          "email": "john.smith@gmail.com",
>          "username": "JohnSmith"
>         }
>     }

- Successful response where there is no logged in user

  - Status Code: 200

  - Headers:

    - Content-Type: application/json

  - Body:
>     {
>        "user": null
>     }




































