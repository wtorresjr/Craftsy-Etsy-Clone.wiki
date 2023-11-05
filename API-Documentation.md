# Craftsy API Document

## User Authentication / Authorization

### All endpoints that require authentication

##### All endpoints that require a user to be logged in:

- Request: Endpoints that require authentication

- Error Response: Require authentication

  - Status Code: `401`

  - Headers:

    - Content-Type: application/json

  - Body:
    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

##### All endpoints that require authentication and the current user does not have the correct role(s) or permission(s):

- Request: endpoints that require proper authorization

- Error Response: Require proper authorization

  - Status Code: `403`

  - Headers:

    - Content-Type: application/json

  - Body:
    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

##### Returns the information about the current user that is logged in:

- Required Authentication: True

- Request

  - Method: `GET`
  - URL: `/current-user`
  - Body: None

##### Successful response when there is a logged in user

- Status Code: `200`

- Headers:

  - Content-Type: application/json

- Body:
  ```json
  {
    "user": {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
  }
  ```

##### Successful response where there is no logged in user

- Status Code: `200`

- Headers:

  - Content-Type: application/json

- Body:
  ```json
  {
    "user": null
  }
  ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: `POST`
  - URL: `/login`
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

##### Successful Response

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "user": {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
  }
  ```

##### Error Response: Invalid credentials

- Status Code: `401`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Invalid credentials"
  }
  ```

##### Error response: Body validation errors

- Status Code: `400`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Bad Request", // (or "Validation error"),
    "errors": {
      "credential": "Email or username is required",
      "password": "Password is required"
    }
  }
  ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: `POST`
  - URL: `/signup`
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

##### Successful Response

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "user": {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
  }
  ```

##### Error response: User already exists with the specified email

- Status Code: `500`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "User already exists",
    "errors": {
      "email": "User with that email already exists"
    }
  }
  ```

##### Error response: User already exists with the specified username

- Status Code: `500`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "User already exists",
    "errors": {
      "username": "User with that username already exists"
    }
  }
  ```

##### Error response: Body validation errors

- Status Code: `400`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Bad Request", // (or "Validation error"),
    "errors": {
      "email": "Invalid email",
      "username": "Username is required",
      "firstName": "First Name is required",
      "lastName": "Last Name is required"
    }
  }
  ```

## Products

### Get all Products

Returns all the products.

- Require Authentication: False

- Request
  - Method: `GET`
  - URL: `/products`
  - Body: none

##### Successful Response

- Status Code: `200`
- Headers:

  - Content-Type: application/json

- Body:
  ```json
  {
    "Products":[
      "id": 1,
      "name": "Daniels Lamp",
      "description": "A cool lava lamp in blue with yellow wax."
      "price": 19.99,
      "preview_image_url": "http://product1-preview-image-url.jpg",
      "user_id": 5
      "Product_Images":[
        {
          "id": 1,
          "image_url": "http://product1-image-2.jpg",
        },
        {
          "id": 2,
          "image_url": "http://product1-image-3.jpg",
        },
      ]
    ]
  }
  ```
### Get all Products created by the Current User

Returns all the products created by the currently logged in user.

- Require Authentication: True

- Request
  - Method: `GET`
  - URL: `/products/current-user`
  - Body: none

##### Successful Response

- Status Code: `200`
- Headers:

  - Content-Type: application/json

- Body:
  ```json
  {
    "Products":[
      "id": 1,
      "name": "Daniels Lamp",
      "description": "A cool lava lamp in blue with yellow wax."
      "price": 19.99,
      "preview_image_url": "http://product1-preview-image-url.jpg",
      "user_id": 5
    ]
  }
  ```