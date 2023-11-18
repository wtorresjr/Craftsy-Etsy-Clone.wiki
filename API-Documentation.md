# Craftsy API Document

## User Authentication / Authorization

## All endpoints that require authentication

`All endpoints that require a user to be logged in:`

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

## All endpoints that require proper authorization

`All endpoints that require authentication and the current user does not have the correct role(s) or permission(s):`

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

## Get the Current User

`Returns the information about the current user that is logged in:`

- Required Authentication: True

- Request

  - Method: `GET`
  - URL: `/current-user`
  - Body: None

`Successful response when there is a logged in user`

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

`Successful response where there is no logged in user`

- Status Code: `200`

- Headers:

  - Content-Type: application/json

- Body:
  ```json
  {
    "user": null
  }
  ```

## Log In a User

`Logs in a current user with valid credentials and returns the current user's
information.`

- Require Authentication: False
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

`Successful Response`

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

`Error Response: Invalid credentials`

- Status Code: `401`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Invalid credentials"
  }
  ```

`Error response: Body validation errors`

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

## Sign Up a User

`Creates a new user, logs them in as the current user, and returns the current
user's information.`

- Require Authentication: False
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

`Successful Response`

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

`Error response: User already exists with the specified email`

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

`Error response: User already exists with the specified username`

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

`Error response: Body validation errors`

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

# Products

## Get all Products

`Returns all the products.`

- Require Authentication: False

- Request
  - Method: `GET`
  - URL: `/api/products`
  - Body: none

`Successful Response`

- Status Code: `200`
- Headers:

  - Content-Type: application/json

- Body:
  ```json
  {
    "Products":[
    { "id": 1,
      "name": "Daniels Lamp",
      "description": "A cool lava lamp in blue with yellow wax."
      "price": 19.99,
      "preview_image_url": "http://product1-preview-image-url.jpg",
      "user_id": 5
      "Product_Images":[
        {
          "id": 1,
          "image_url": "http://product1-image-2.jpg",
          "preview": false
        },
        {
          "id": 2,
          "image_url": "http://product1-image-3.jpg",
          "preview": false
        },
        {
          "id": 3,
          "image_url": "http://product1-preview-image-url.jpg",
          "preview": true
        }
      ]
    }
    ]
  }
  ```

## Get all Products created by the Current User

`Returns all the products created by the currently logged in user.`

- Require Authentication: True

- Request
  - Method: `GET`
  - URL: `/api/products/current-user`
  - Body: none

`Successful Response`

- Status Code: `200`
- Headers:

  - Content-Type: application/json

- Body:
  ```json
  {
    "User_Products":[
      "id": 1,
      "name": "Daniels Lamp",
      "description": "A cool lava lamp in blue with yellow wax."
      "price": 19.99,
      "preview_image_url": "http://product1-preview-image-url.jpg",
      "user_id": 5
    ]
  }
  ```

`Successful Response: No products created`

- Status Code: `200`
- Headers:

  - Content-Type: application/json

- Body:
  ```json
  {
    "message": "You have not created any items."
  }
  ```


## Get details of a Product by id

`Returns the details of a product by its id.`

- Require Authentication: False

- Request
  - Method: `GET`
  - URL: `/api/products/<int:product_id>`
  - Body: none

`Successful Response`

- Status Code: `200`
- Headers:

  - Content-Type: application/json

- Body:

  ```json
  {
      "id": 1,
      "name": "Daniels Lamp",
      "description": "A cool lava lamp in blue with yellow wax."
      "price": 19.99,
      "preview_image_url": "http://product1-preview-image-url.jpg",
      "user_id": 5,
      "num_reviews": 2,
      "avg_star_rating": 4,
      "Product_Images":[
        {
          "id": 1,
          "image_url": "http://product1-image-2.jpg",
          "preview": false
        },
        {
          "id": 2,
          "image_url": "http://product1-image-3.jpg",
          "preview": false
        },
        {
          "id": 3,
          "image_url": "http://product1-preview-image-url.jpg",
          "preview": true
        }
      ],
      "Seller":{
        "id": 5,
        "first_name": "John",
        "last_name": "Smith",
        "email:": "johnsmith@email.com"
      }
  }
  ```

  `Error Response: Couldn't find a Product with the specified id.`

  - Status Code: `404`

  - Header:

    - Content-Type: application/json

  - Body:
    ```json
    {
      "message": "Product couldn't be found"
    }
    ```

## Create a Product

`Creates and returns a new Product.`

- Require Authentication: True

- Request
  - Method: `POST`
  - URL: `/api/products`
  - Body:
    ```json
    {
      "name": "Dot Painting",
      "description": "Hand painted black dot on 24 x 36 white canvas.",
      "price": 2999.99,
      "quantity": 1
      "preview_image_url": "http://product2-preview-image-url.jpg"
    }
    ```

`Successful Response`

- Status Code: `201`
- Headers:

  - Content-Type: application/json

- Body:

  ```json
  {
    "id": 2,
    "name": "Dot Painting",
    "description": "Hand painted black dot on 24 x 36 white canvas.",
    "price": 2999.99,
    "preview_image_url": "http://product2-preview-image-url.jpg",
    "user_id": 5,
    //If multiple images added...
    "Product_Images": [
      {
        "id": 3,
        "image_url": "http://product1-image-4.jpg",
        "preview": false
      },
      {
        "id": 4,
        "image_url": "http://product1-image-5.jpg",
        "preview": false
      }
    ]
  }
  ```

  `Error Response: Body validation error`

  - Status Code: `400`
  - Header:

    - Content-Type: application/json

  - Body:
    ```json
    {
    "message": "Bad Request", // (or "Validation error"),
    "errors": {
    "name": "name is required",
    "description": "description is required" or "Description must be between 3 and 255 characters.",
    "price": "Price is required" or "Price must be a valid number",
    "preview_image_url": "Preview image is required" or "Preview image must be .jpg, .jpeg or .png format."
      }
    }
    ```

## Edit a Product

`Updates and returns an existing Product.`

- Require Authentication: True
- Require proper authorization: Product must belong to the current user
- Request

  - Method: `PUT`
  - URL: `/api/products/<int:product_id>`
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "name": "Starry Night Replica",
      "description": "Hand painted replica of Vincent van Gogh's famous 'Starry Night' on 24 x 36 white canvas.",
      "price": 999.99,
      "preview_image_url": "http://product20-preview-image-url.jpg"
    }
    ```

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "id": 1,
    "name": "Starry Night Replica",
    "description": "Hand painted replica of Vincent van Gogh's famous 'Starry Night' on 24 x 36 white canvas.",
    "price": 999.99,
    "preview_image_url": "http://product20-preview-image-url.jpg",
    "user_id": 5
  }
  ```

`Error Response: Body validation error`

- Status Code: `400`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Bad Request", // (or "Validation error" if generated by Sequelize),
    "errors": {
      "name": "Name is required",
      "description": "Description is required",
      "price": "Price is required",
      "preview_image_url": "Preview image url is required"
    }
  }
  ```

`Error response: Couldn't find a Product with the specified id`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Product not found"
  }
  ```

## Delete a Product

`Deletes an existing Product.`

- Require Authentication: True

- Require proper authorization: Product must belong to the current user
- Request
  - Method: `DELETE`
  - URL: `/api/products/<int:product_id>`
  - Body: none

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Successfully deleted"
  }
  ```

`Error response: Couldn't find a Product with the specified id`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Product couldn't be found"
  }
  ```

# Reviews

## Get all Reviews of the Current User

`Returns all the reviews written by the current user.`

- Require Authentication: True
- Request
  - Method: `GET`
  - URL: `/api/current-user/reviews`
  - Body: none

`Successful Response`

- Status Code: 200
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "Reviews": [
      {
        "id": 1,
        "user_id": 1,
        "product_id": 1,
        "review": "This lava lamp was so cool! I'm thinking about getting another.",
        "star_rating": 5,
        "User": {
          "id": 1,
          "first_name": "John",
          "last_name": "Smith"
        },
        "Product": {
          "id": 1,
          "name": "Daniels Lamp",
          "description": "A cool lava lamp in blue with yellow wax."
          "price": 19.99,
          "preview_image_url": "http://product1-preview-image-url.jpg",
          "user_id": 5
        },
        "Review_Images": [
          {
            "id": 1,
            "image_url": "image url"
          }
        ]
      }
    ]
  }
  ```
`Error Response: No reviews created`

- Status Code: `200`
- Headers:

  - Content-Type: application/json

- Body:
  ```json
  {
    "message": "You have not created any reviews."
  }
  ```

## Get all Reviews by a product's id

`Returns all the reviews that belong to a product specified by id.`

- Require Authentication: False
- Request
  - Method: `GET`
  - URL: `/api/products/<int:product_id>/reviews`
  - Body: none

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "Reviews": [
      {
        "id": 1,
        "user_id": 1,
        "product_id": 1,
        "review": "This was an awesome lightsaber!",
        "star_rating": 5,
        "User": {
          "id": 1,
          "firstName": "John",
          "lastName": "Smith"
        },
        "ReviewImages": [
          {
            "id": 1,
            "image_url": "image url"
          }
        ]
      }
    ]
  }
  ```

`Error response: Couldn't find a Spot with the specified id`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Product not found"
  }
  ```

## Create a Review for a Product based on the Product's id

`Create and return a new review for a product specified by id.`

- Require Authentication: True
- Request

  - Method: `POST`
  - URL: `/api/products/<int:product_id>/reviews`
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "review": "This was an awesome lightsaber!",
      "star_Rating": 5
    }
    ```

`Successful Response`

- Status Code: `201`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "id": 1,
    "user_id": 1,
    "product_id": 1,
    "review": "This was an awesome lightsaber!",
    "star_rating": 5
  }
  ```

`Error Response: Body validation errors`

- Status Code: `400`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Bad Request", // (or "Validation error" if generated by Sequelize),
    "errors": {
      "review": "Review text is required",
      "star_rating": "Stars must be an integer from 1 to 5"
    }
  }
  ```

`Error response: Couldn't find a product with the specified id`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Product couldn't be found"
  }
  ```

`Error response: Review from the current user already exists for the Product`

- Status Code: `500`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "User already has a review for this product"
  }
  ```

## Edit a Review

`Update and return an existing review.`

- Require Authentication: True
- Require proper authorization: Review must belong to the current user
- Request

  - Method: `PUT`
  - URL: `/api/reviews/<int:review_id>`
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "review": "The custom painting I received was amazing quality!",
      "stars": 5
    }
    ```

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "id": 1,
    "userId": 1,
    "spotId": 1,
    "review": "The custom painting I received was amazing quality!",
    "star_rating": 5
  }
  ```

`Error Response: Body validation errors`

- Status Code: `400`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Bad Request", // (or "Validation error" if generated by Sequelize),
    "errors": {
      "review": "Review text is required",
      "star_rating": "Stars must be an integer from 1 to 5"
    }
  }
  ```

`Error response: Couldn't find a Review with the specified id`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Review couldn't be found"
  }
  ```

`Error Response: User not an owner of Review`

  - Status Code: `403`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "current user does not own this review"
  }
  ```

## Delete a Review

`Delete an existing review.`

- Require Authentication: True
- Require proper authorization: Review must belong to the current user
- Request
  - Method: `DELETE`
  - URL: `/api/reviews/<int:review_id>`
  - Body: none

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Successfully deleted"
  }
  ```

`Error response: Couldn't find a Review with the specified id`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Review couldn't be found"
  }
  ```

`Error Response: User not an owner of Review`

  - Status Code: `403`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "current user does not own this review"
  }
  ```

# Favorites

## View Favorites

`Returns all logged in user favorites`

- Require Authentication: True
- Request
  - Method: `GET`
  - URL: `/api/current-user/favorites`
  - Body: none

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "Favorites": [
      {
        "id": 1,
        "name": "Dot Painting",
        "price": 2999.99,
        "quantity": 1,
        "preview_image_url": "http://product-preview-img.jpg"
      }
    ]
  }
  ```

`Successful Response: No Favorites`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "You have no saved favorites."
  }
  ```

`Successful Response: Out of stock`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Sorry, this item is sold out"
  }
  ```

## Add a Favorite

`Adds a product to favorites for the logged in user.`

- Require Authentication: True
- Request
  - Method: `POST`
  - URL: `/api/current-user/favorites`
  - Body:
    ```json
    {
      "product_id": 1,
      "user_id": 1
    }
    ```

`Successful Response`

- Status Code: `201`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "id": 1,
    "product_id": 1,
    "user_id": 1
  }
  ```

`Error response: Attempting to favorite a product that is currently favorited`

- Status Code: `400`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "This product has already been favorited. Please unfavorite product before attempting to favorite it again."
  }
  ```

## Delete a Favorite

`Adds a product to favorites for the logged in user.`

- Require Authentication: True
- Request
  - Method: `DELETE`
  - URL: `/api/current-user/favorites/<int:favorite_id>`
  - Body: None

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Successfully deleted."
  }
  ```

`Error response: Removing a favorite that does not exist`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "No favorite by that id was found."
  }
  ```

# Shopping Cart

## View Shopping Cart

`Returns all items in user's cart`

- Require Authentication: True
- Request
  - Method: `GET`
  - URL: `/api/cart/<int:cart_id>`
  - Body: none

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "Cart": [
      {
        "id": 1,
        "name": "Dot Painting",
        "price": 2999.99,
        "quantity": 1,
        "preview_image_url": "http://product-preview-img.jpg"
      },
      {
        "id": 2,
        "name": "Dot Painting",
        "price": 2999.99,
        "quantity": 1,
        "preview_image_url": "http://product-preview-img.jpg"
      }
    ]
  }
  ```

`Successful Response: No items in cart`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "You have no items in your cart."
  }
  ```

`Error Response: Cart not found.`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Cart not found."
  }
  ```

## Add To Shopping Cart

`Adds item(s) to user's cart`

- Require Authentication: True
- Request
  - Method: `POST`
  - URL: `/api/cart/<int:cart_id>`
  - Body:
  ```json
  {
    "product_id": 1,
    "cart_id": 123456,
    "quantity": 1,
  }
  ```

`Successful Response`

- Status Code: `201`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Item added to cart."
  }
  ```

`Error Response: Cart not found.`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Cart not found."
  }
  ```

## Remove From Shopping Cart

`Removes an item from user's cart`

- Require Authentication: True
- Request
  - Method: `DELETE`
  - URL: `/api/cart/<int:cart_id>/cart_items/<int:cart_items_id>`
  - Body: None

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Item removed from cart."
  }
  ```
`Error Response (Cart item not found)`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Item couldn't be found."
  }
  ```
`Error Response: Cart not found.`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Cart not found."
  }
  ```

## Edit Shopping Cart

`Edits quantity of item in user's cart`

- Require Authentication: True
- Request
  - Method: `PUT`
  - URL: `/api/cart/<int:cart_id>/cart_items/<int:cart_items_id>`
  - Body:
  ```json
  {
    "quantity": 2
  }
  ```

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Item successfully updated."
  }
  ```
`Error Response (Cart item not found)`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Item couldn't be found."
  }
  ```

`Error Response: Cart not found.`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Cart not found."
  }
  ```

## Purchase Items In Cart

`Completes a purchase of user's cart`

- Require Authentication: True
- Request
  - Method: `PUT`
  - URL: `/api/cart/<int:cart_id>`
  - Body:
  ```json
    "Cart":[
      {
        "product_id": 1,
        "purchased": true
      },
      {
        "product_id": 2,
        "purchased": true
      }
    ]
  ```

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Purchase Completed."
  }
  ```

`Error Response: Cart not found.`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Cart not found."
  }
  ```

`Error Response: Cart Item not found.`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": Cart item 1 not found."
  }
  ```

# Product Images

## Add A Product Image

`Adds a product image by product id`

- Require Authentication: True
- Request
  - Method: `POST`
  - URL: `/api/products/<int:product_id>/images`
  - Body:
  ```json
  {
    "image_url": "http://productimage.jpg",
    "preview": true
  }
  ```

`Successful Response`

- Status Code: `201`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "id": 1,
    "image_url": "http://productimage.jpg",
    "preview": true
  }
  ```

  `Error Response: Wrong Product id`

  - Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Product id could not be found."
  }
  ```

   `Error Response: Invalid file format`

  - Status Code: `400`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Images must be .jpg, .jpeg, or .png format."
  }
  ```

## Delete A Product Image

`Deletes a product image by product id`

- Require Authentication: True
- Request
  - Method: `DELETE`
  - URL: `/api/products/<int:product_id>/images/<int:image_id>`
  - Body: None

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Product image deleted successfully."
  }
  ```

`Error Response: Image not found`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "No image by that id."
  }
  ```

# Review Images

## Add A Review Image

`Adds a review image by review id`

- Require Authentication: True
- Request
  - Method: `POST`
  - URL: `/api/reviews/<int:review_id>/images`
  - Body:
  ```json
  {
    "image_url": "http://reviewimage.png"
  }
  ```

`Successful Response`

- Status Code: `201`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "id": 1,
    "review_id": 2,
    "image_url": "http://reviewimage.png",
  }
  ```

  `Error Response: Wrong review id`

  - Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Review could not be found."
  }
  ```

   `Error Response: Invalid file format`

  - Status Code: `400`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Images must be .jpg, .jpeg, or .png format."
  }
  ```

`Error Response: User not an owner of Review`

  - Status Code: `403`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "current user does not own this review"
  }
  ```

## Delete A Review Image

`Deletes a review image by review id`

- Require Authentication: True
- Request
  - Method: `DELETE`
  - URL: `/api/reviews/<int:review_id>/images/<int:image_id>`
  - Body: None

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Review image deleted successfully."
  }
  ```

`Error Response: Wrong review id`

  - Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Review could not be found."
  }
  ```

`Error Response: Image not found`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "No review image by that id."
  }
  ```

`Error Response: User not an owner of Review`

  - Status Code: `403`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "current user does not own this review"
  }
  ```
