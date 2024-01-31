# User Stories

## Users 

### Feature: Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

    #### When I'm on the signup modal (accessible through the homepage: `/`):

    * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form so that I can seamlessly access the site's functionality.

  #### When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations that I failed to pass so that I can attempt to fill out the fields again with valid information. Example: Password is too short or username already taken.
   

<br>

### Feature: Log In

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

  #### When I'm on the login modal (accessible through the homepage: `/`):

    * I would like to be able to enter my email or username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form so that I can seamlessly access the site's functionality.

  #### When I enter invalid data on the log-in form:

    * I would like the website to inform me of the validations I failed to pass so that I can attempt to fill out the form again with valid data to log in to my account.

<br>

### Feature: Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a demo user without signing up or logging in.

  #### When I'm on either the `/signup` or `/login` pages:

  * I can click on a Demo User button to log me in and allow me access as a normal user so that I can test the site's features and functionality without needing to stop and enter credentials.

<br>

### Feature: Log Out

* As a logged in user, I want to see a "Sign out" option within the User menu so that I am immediately logged out of my account when I click it.

  #### While on any page of the site:

  * I can log out of my account and be redirected to the `/home` route so that I can easily log out to keep my information secure.


***
## Products

### Feature: View Products

* As a site visitor or logged in user, I want to be able to see a grid view of all of the products with a thumbnail image, product name, average star rating, average number of reviews, price, and a "Quick Shop" button.

  #### The following should be displayed/occur when I am on the `/products` route:

    * If I hover over a product tile, a heart icon appears on the top-right corner of the product's thumbnail image which would allow me to favorite the product when clicked. If the user is hovering over the heart icon, the icon will slightly grow and a drop-shadow will occur on the heart icon.
    * If I click on a product tile, I will be redirected to the `/products/<int:id>` route to view that product's details.
    * If I click on the "Quick Shop" button, which is located at the bottom of each product tile, a modal will pop up with a preview of that product's details which include the product's price, average star rating, average number of reviews, and the product seller's shop name. I should also see a "View details" button and an "Add to cart" button at the bottom of the modal.
    * When the product seller's shop name is clicked, I am redirected to the seller's shop page.
    * When the "View details" button is clicked, I am redirected to the product's detail page.
    * When the "Add to cart" button is clicked, a new modal appears with the text "1 item added to cart" at the top of the modal, the product's thumbnail image, name, and price at the center of the modal, and a "View cart & check out" button (which would redirect me to the checkout page when clicked) at the bottom of the modal.

***
## Product Details

### Feature: View Products

#### As a site visitor, the following should be displayed/occur when I am on a product's detail page (`/products/<int:id>` route):
  * I should be able to see the selected product's details which includes its name, description, price, reviews, the average star rating, the average number of reviews, the seller's shop name, and all of its images.
  * If I click on the seller's shop name, I am redirected to the seller's shop page and can view all of the products they have listed.
  * An "Add to cart" button should be displayed on the page that when clicked, the selected product will be added to my cart.
 * An "Add a review" button should be displayed on the page that when clicked, a modal will appear instructing me to log in or sign up if I do not have an account.


#### As a logged in user, the following should be displayed/occur when I am on a product's detail page (`/products/<int:id>` route):
  * I should be able to see the selected product's details which includes its name, description, price, reviews, the average star rating, the average number of reviews, the seller's shop name, and all of its images.
  * If I click on the seller's shop name, I am redirected to the seller's shop page and can view all of the products they have listed.
  * An "Add to cart" button should be displayed on the page that when clicked, the selected product will be added to my cart.
  * An "Add a review" button should be displayed on the page that when clicked, a review modal will appear.
  * A heart icon should appear at the upper-right corner of the selected product's preview image that when clicked, the product will be added to my favorites page. If the heart icon is clicked again, the product should be removed from my favorites page. 


***
## Shop Manager

* As an authenticated and authorized user, a shop manager button (represented by a storefront icon) will appear on the navigation bar.
* Upon clicking the shop manager button, I should be redirected to my shop's page.


### Feature: Create A Product
#### The following should be displayed/occur when I am on my shop manager's page:
* I should be able to see a grid view of all of my listings with a product thumbnail image, product name, average star rating, average number of reviews, and price.
* A "Create A Listing" button should be displayed on the page that when clicked, it will redirect me to the `/products/new` route where I can create a listing by filling out a form that requires input on the following fields: name, description, price, quantity, and preview image URL.

* When redirected to the "Create A Listing" form page, placeholders will be displayed on form fields that will direct me to input data that meet the validation requirements listed below. The "Create Listing" button located at the bottom of the form page will also be disabled until all fields are populated with data that meets the validation requirements.
* When I click on the "Create Listing" button and if validations pass, the product will be added to the database, my shop manager page, and the product's page.
* When I click on the "Create Listing" button and if validations fail, I will see validation error messages alongside each input that did not pass. The "Create Listing" button will also be disabled until the validation errors are resolved.

##### Valid data:
- Product name must have a length between 3 and 50 characters.
- Product description must have a length between 3 and 255 characters.
- Quantity must be an integer greater than 0 .
- Price must be a float number greater than 0.
- Preview image URL cannot be null and must have a .jpeg, .jpg, or .png filename extension.

<br>

### Feature: Delete A Product
#### The following should be displayed/occur when I am on my shop manager's page:
* A "Delete Product" button should be displayed alongside each product tile that when clicked, a modal will appear prompting me to choose whether to delete or keep the selected product.
* If I choose to delete the product, the modal will close and the product will be removed from the database, my shop manager's page, and the product's page.
* If I choose to keep the product, the modal will close and the product will remain on the database, my shop manager's page, and the product's page.

<br>

### Feature: Update A Product
#### The following should be displayed/occur when I am on my shop manager's page:
* An "Update Product" button should be displayed alongside each product tile that when clicked, I will be redirected to the selected product's "Update Current Listing" form page. This form page reuses the "Create A Listing" form and has existing data of the product pre-populated into the form fields of which I can change to update my listing. The "Update Listing" button will also be disabled upon being redirected to this form page.
* If I change any of the selected listing's data and meet validation criteria, the "Update Listing" button will be enabled.
* If I change any of the selected listing's data but fail to meet validation criteria, the update button will remain disabled.
* If I do not change any of the selected listing's data, the update button will remain disabled.
* If I click on the "Cancel" button, I will be redirected to the previous page and any data that was changed will be reset to the original data of the product.

##### Valid data:
- Product name must have a length between 3 and 50 characters.
- Product description must have a length between 3 and 255 characters.
- Quantity must be an integer greater than 0 .
- Price must be a float number greater than 0.
- Preview image URL cannot be null and must have a .jpeg, .jpg, or .png filename extension.


***
## Reviews

### Feature: View Reviews
* As a site visitor or logged in user, I should see a list of all of the reviews for a specific product located below its preview image on its details page (`/products/<int:id>` route).
* When viewing each review, I should see the reviewer's star rating, review text, review image (if any), first name and/or last name, as well as the date that the review was created.

<br>

### Feature: Create A Review
* As a logged in user (but NOT the owner of the selected product) and as long as I do not have an existing review for the selected product, a "Create A Review" button will be visible on the product's details page.
* If I click on the "Create A Review" button, a modal will appear prompting me to input my review text and star rating of the selected product. The "Post Review" Button, which is located at the bottom of the modal, will be disabled until I select a star rating for the product.

##### Valid data:
- Review text can be null; however if adding text, text must have a length between 3 and 255 characters.
- Star rating must be an integer between 1 and 5.

<br>

### Feature: Delete A Review
* As a logged in user, and if I had created a review for a product, a "Delete Review" button should be displayed alongside my review on the selected product's details page.
* If I click on the "Delete Review" button, a modal appears prompting me to choose whether to delete or keep my review. 
* If I choose to delete my review, the modal will close and my review will be removed from the database and the product's details page.
* If I choose to keep my review, the modal will close and the review will remain on the database and the product's details page.

<br>

### Feature: Update A Review
* As a logged in user, and if I had created a review for a product, an "Update Review" button should be displayed alongside my review on the selected product's details page.
* If I click on the "Update Review" button, a modal will pop up with the review text (if one was added) and star rating fields pre-populated with the previous data.
* If I click on the "Update" button, which is located at the bottom of the modal, the modal will close and the review will be updated in both the database and the product's details page.
* If I click on the "Cancel" button, the modal will close and the review will remain unchanged in the database and on the product's details page.

##### Valid data:
- Review text can be null; however, if the user decided to add text, text must have a length between 3 and 255 characters.
- Star rating must be an integer between 1 and 5.


***
## Shopping Cart
- As a logged in user, items added to my shopping cart will be retained after log out if no purchase was made.


### Feature: View Shopping Cart

#### As a site visitor or logged in user, one of the following would occur when I click on the shopping cart icon (located on the navigation bar):

*  If I do not have any products in my shopping cart, I will be redirected to a page that displays the text “Your cart is empty.” with a link below it that says “Discover something unique to fill it up”. When I click on this link, I should be redirected to the `/products` route.
* If I have products in my shopping cart, I will be redirected to my shopping cart page (`/cart` route), which displays a list of the items to be bought.

#### As a site visitor or logged in user, one of the following would occur when I hover over the shopping cart icon:

* If I do not have any products in my shopping cart, a non-clickable text “Cart” will appear below the shopping cart icon and disappear when I am no longer hovering over the icon. The shopping cart icon will also not present any floating icon number, which would be representing the number of items in the shopping cart.
* If I have products in my shopping cart, a drop-down will appear displaying the number of cart items, the products (product’s price and product’s name), and an "x" button on the top-right corner of each product tile that would allow me to remove the selected product from the cart. I should also be able to see the subtotal of the cart items, as well as a "View cart & check out" button. The shopping cart icon will also display a floating icon number representing the number of items in the cart.
  * When I click on the "View cart & check out" button, I will be redirected to the `/cart` route, which will have all of the cart items' details displayed on the left-side of the page. These details include the product's name, the product's price, a drop-down for selecting the quantity of the product, a "Remove" button, and a "Save for later" button. On the right-side of the page, I should be able to select my mode of payment, see my shopping cart's total, the subtotal, the estimated shipping fee, and a button with the text "Proceed to Checkout".
  * As a site user, clicking on the "Proceed to Checkout" button will cause a modal to appear, prompting me to either "Checkout as demo user", sign in, or register an account.
  * As a logged in user, clicking on the "Proceed to Checkout" button will redirect me to the checkout page.



<br>

### Feature: Add to Shopping Cart

#### When I'm on the `/products` page:
* As a site visitor or logged in user, I should see a "Quick Shop" button located at the bottom of each product tile.
* When I click on the "Quick Shop" button, a modal will pop up with an "Add to cart" button. If I click this button, a new modal appears with the text "1 item added to cart" at the top of the modal, the product's thumbnail image, name, and price at the center of the modal, and a "View cart & check out" button (which would redirect me to the checkout page when clicked) at the bottom of the modal.

#### When I'm on the `/products/<int:id>` page:
* As a site visitor or logged in user, I should see an "Add to cart" button on the right side of the page.
* If I click on the "Add to cart" button, a modal appears with the text "1 item added to cart", an 80px x 60px preview image of the product just left of the text, as well as a "Keep Shopping" button and a "View cart & check out" button (which would redirect me to the checkout page when clicked) below the text.



<br>

### Feature: Remove from Shopping Cart

#### When I'm hovering over the shopping cart button (located on the navigation bar):
* As a site visitor or logged in user, I should see a list of my shopping cart items in a drop-down with an "x" button on the upper-right corner of each product.
* If I click on a product's "x" button, the product should be removed from my shopping cart and from the database.

#### When I'm on my shopping cart's page:
* As a site visitor or logged in user, I should see a "Remove" button directly below each product's thumbnail image.
* If I click on a product's "Remove" button, the product should be removed from my shopping cart and from the database.


***
## Favorites

### Feature: View Favorites

* As a logged in user, I should see a Favorites button (represented by a heart icon) and a User Menu button(represented by a circular profile icon) on the navigation bar.
* If I click on the Favorites button, I will be redirected to the `/current-user/favorites` route.
* If I click on the User Menu button, a drop-down menu will appear where I can click on the "Favorites" option and be redirected to the `/current-user/favorites` route.
* Once I am on my favorites page, I should see the heading "Favorite Items" with a count of the total number of favorited items alongside it. I should also see a grid view of all of my favorite products and each tile should display the product's name, price, as well as a heart icon on the upper-right corner of the tile so that the product can be unfavorited or re-favorited when clicked. Additionally, a search bar specific to filtering through my favorite products should be displayed above the favorite products grid.

<br>

### Feature: Add to Favorites

* As a site visitor or logged in user, when I hover over a product's tile on the products page (`/products` route), a heart icon will appear on the upper-right corner of the product image. If I click on the heart icon, the heart will be filled-in with a red color.
  * As a logged in user, clicking on the heart icon will cause a pop-up to display at the bottom of the page with the text "Saved to Favorites" while also adding the product to my favorites page and to the database.
  * As a site visitor, clicking on the heart icon will cause a modal to appear prompting me to log in or sign up for an account.

* As a site visitor or logged in user, I should see a heart icon on the upper-right corner of a product's preview image on its details page.
  * As a logged in user, hovering over the heart icon will cause a grey background color on the heart icon, and clicking on it will cause a pop-up to display at the bottom of the page with the text "Saved to Favorites" while also adding the product to my favorites page and to the database.
  * As a site visitor, hovering over the heart icon will cause a grey background color on the heart icon and clicking on the heart icon will cause a modal to appear prompting me to log in or sign up for an account.

<br>

### Feature: Remove from Favorites

* As a site visitor or logged in user, when I hover over a product's tile on the products page (`/products` route), a heart icon will appear on the upper-right corner of the product image.
  * As a logged in user, if I click on the heart icon of an already favorited product, the product will become unfavorited. This will cause a pop-up to display at the bottom of the page with the text "Removed from Favorites" while also removing the product from my favorites page and from the database.

* As a logged in user and while on my favorites page, I can unfavorite a product by clicking on its heart icon. When I do this, the product will continue to remain on my favorites page and I will maintain the ability to favorite or unfavorite the selected product by clicking on the heart icon. It is only after I refresh the page that the product is removed from my favorites page if I do not re-favorite the product.




