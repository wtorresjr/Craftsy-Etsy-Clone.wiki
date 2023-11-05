# User Stories

## Application Header
### Feature: Application Header
* As a site visitor or authenticated user, I want to see a logo in the upper-left area of every page so that I know which site I'm on.
* As a site visitor or authenticated user, when I click the logo, I want to return to the home page.
* As a site visitor or authenticated user, I want to see the name of the application in the browser tab so that I can quickly find this app when I have other tabs open.
* As a site visitor or authenticated user, I want to see a search bar in the center of the header so that I can search for a product by name or keyword.
* As a site visitor, I want quick access to the "Sign in" button in the upper-right area of every page (actions/flow is in the Log In feature).
* As a site visitor, I want to see a shopping cart icon to the right of the "Sign in" button of every page so that I have immediate access to my shopping cart.
* As an authenticated user, I no longer want to see the "Sign in" button and instead have access to a Favorites button (represented by a heart icon), Shop Manager button (represented by a storefront icon), and a User menu (represented by a circular profile icon).
* As an authenticated user, I want to see a shopping cart icon in the upper-right area of every page (except for when I am on the "Create A Listing" form page) so that I have immediate access to my shopping cart.

***
## Users 

### Feature: Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form so that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill form fields I entered valid data into.


### Feature: Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email or username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
    * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill form fields I entered valid data into.


### Feature: Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I am on either the */signup* or */login* pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user so that I can test the site's features and functionality without needing to stop and enter credentials.


### Feature: Log Out
* As a logged in user, I want to see a "Sign out" option within the User menu so that I am immediately logged out of my account when I click it.
  * While on any page of the site:
    * I can log out of my account and be redirected to the */home* route so that I can easily log out to keep my information secure.

***
# Products
## Feature: View Products
* As a site visitor or authenticated user, I want to be able to see a grid view of all of the products with a thumbnail image, product name, average star rating, average number of reviews, price, and a "Quick Shop" button.
  * The following should be displayed/occur when I am on the */products* route:
    * If I hover over a product tile, a heart icon appears on the top-right corner of the product's thumbnail image which would allow me to favorite the product when clicked.
    * If I click on a product tile, I will be redirected to the */products/<int:id>* route to view that product's details.
    * If I click on the "Quick Shop" button, which is located at the bottom of each product tile, a modal will pop up with a preview of that product's details which include the product's price, average star rating, average number of reviews, and the product seller's shop name. I should also see a "View details" button and an "Add to cart" button at the bottom of the modal.
      * When the product seller's shop name is clicked, I am redirected to the seller's shop page.
      * When the "View details" button is clicked, I am redirected to the product's detail page.
      * When the "Add to cart" button is clicked, a new modal appears with the text "1 item added to cart" at the top of the modal, the product's thumbnail image, name, and price at the center of the modal, and a "View cart & check out" button (which would redirect the user to the checkout page when clicked) at the bottom of the modal.

***
# Product Details
## View Products
* When I am on product's details page, I want to be able to view the product's details including all images, name, description, price, reviews, the average review rating, and the seller's shop name:
  * If I click on the seller's shop name, I am redirected to the seller's shop page and can view all of the products they have listed.
  * If I click on the add to cart button, the product will be added to my cart.
  * If I try to leave a review without being logged in, a modal will appear instructing me to log in or sign up if I do not have an account.
* As a logged in user, when I'm on the /products/:id page I want to be able to view the product's details including all images, name, description, price, reviews, the average review rating, view the name of the seller:
  * If I click on the heart icon, the product will be added to my favorites page. Clicking on the heart icon again will remove the product from my favorites page. 
  * If I click on the add a review button, a review modal will appear. 

***
# Shop Manager
* As an authenticated and authorized user, a "shop manager" button will appear on the nav bar.
* Upon clicking the shop manager button, the user will be taken to their shop's page.

## Create Products
* While on the shop's page, the user will be redirected to /products/new and would be able to create a product by filling out a form that requires the product's name, description, price, quantity, and images (including preview image).
* When redirected to the create product form page, placeholders will be displayed on fields to direct users to input data that meet the validation requirements listed below. The create product button will also be disabled until all fields are populated with data that meets the validation requirements.
* Once the user clicks the "Create Product" button and if validations pass, the product will be added to the database, and will be listed on the user's shop manager page as well as the product's page.
* Once the user clicks the "Create Product" button and validations fail, the user will be prompted with the validation requirements below

Valid data:
- Product name must be between 3 and 50 characters.
- Product description must be between 3 and 255 characters.
- Quantity must be an integer greater than 0 .
- Price must be a float number greater than 0.
- Preview image URL cannot be null and must have a .jpeg, .jpg, or .png extension.


## Delete Products
* When a user clicks on the "Delete Product" button a modal pops up prompting the user to choose whether to delete the product or keep the product. 
* If a user chooses to delete the product, the modal will close and the product will be removed from the database, the shop manager's page, and the product's page.
* If a user chooses to keep the product, the modal will close and the product will remain on the database, the shop manager's page, and the product's page.

## Update Products
* When a user clicks on the "Update Product" button the user will be redirected to /products/<int:id>/edit which reuses the create product form and populates the fields with existing data of the product to which the user is able to change the data in any of those fields. The "Update" button will also be disabled when the user is first redirected to the update product page.
* If a user chooses to change the data on any of the fields, the update button will be enabled.
* If the user changes data on any of the fields but does not meet the validation criteria, the update button will remain disabled.
* If a user does not choose to change the data, the update button will remain disabled.
* If a user selects the cancel button, the user will be redirected to the previous page and any data that was changed by the user will be reset back to the original product details data.

Valid data:
- Product name must be between 3 and 50 characters.
- Product description must be between 3 and 255 characters.
- Quantity must be an integer greater than 0 .
- Price must be a float number greater than 0.
- Preview image URL cannot be null and must have a .jpeg, .jpg, or .png extension.

***
# Reviews

## View Reviews
* When the user is on a product detail's page, a list of all of the reviews for that product will be displayed.

## Create Reviews
* As an authenticated user (but NOT the owner of the selected product) and as long as the user did not create a review for a specific product, the product detail's page will have a "Create Review" button available to them. 
* When the create review button is clicked, a modal will pop up which will prompt the user to input their review and star rating of the product. The "Leave Review Button" will be disabled until a user selects the number of stars to rate the product.

Valid data:
- Review text can be null; however if adding text, text should be between 3 and 255 characters.
- Star rating should be an integer between 1 and 5.

## Delete Reviews
* While a user is on a product's detail page and the user had created a review for that product, a "Delete Review" button will be displayed below that user's review.
* When a user clicks on the "Delete Review" button a modal pops up prompting the user to choose whether to delete their review or keep their review. 
* If a user chooses to delete their review, the modal will close and the review will be removed from the database the product's detail page.
* If a user chooses to keep the review, the modal will close and the review will remain on the database and the product's detail page.

## Update Reviews
* While a user is on a product's detail page and the user had created a review for that product, an "Update Review" button will be displayed below that user's review.
* If the user chooses to update their review by clicking on the "Update Review" button, a modal will pop up with the review text and star rating fields populated with the previous data.
* If the user clicks on the "Update" button, the modal will close and the review will be updated in both the database and the product detail's page.
* If the user clicks on the "Keep Review" button, the modal will close and the review will remain unchanged in the database and on the product detail's page.

Valid data:
- Review text can be null; however if adding text, text should be between 3 and 255 characters.
- Star rating should be an integer between 1 and 5.


***
# Favorites
## View Favorites
* As an authenticated user, a "favorites" icon and a "profile" icon would appear on the nav.
* Upon clicking the favorites icon, the user will be redirected to /current-user/favorites.
* Upon clicking the profile icon, a drop-down menu will appear where the user can click on the favorites section and be redirected to /current-user/favorites.
* Once the user has been redirected to their favorites page, a list of all of their favorite products will be displayed on the page, a count of the total number of products favorited, and a search bar specific to filtering through their favorite products at the top of the page.

## Add to Favorites
* When a user hovers over a product's tile, a heart icon will appear on the top-right corner of the product image.
* If the user is authenticated and clicks the heart icon, the product will be added to the user's favorites page and to the database.
* If the user is not logged in and clicks the heart icon, a modal will appear prompting the user to log in or sign up for an account.

## Remove from Favorites
* When a user hovers over a favorited product tile, a heart icon will appear at the top right corner of the tile which would allow the user to unfavorite the product if clicked.
* If a user clicks on the heart icon to unfavorite a product, a pop-up will appear at the bottom of the page notifying the user that the selected product was unfavorited; however, the product will still remain on the favorites page allowing the user to still favorite or unfavorite that same product. It is only until the user refreshes the page that the product is removed from the favorites page if the user does not re-favorite that product.

***
# Shopping Cart
## View Shopping Cart
* When a user clicks on the shopping cart icon (located at the nav bar) and has products in the shopping cart, the user will be redirected to the user's shopping cart page, which will display a list of the items to be bought.
* When a user hovers over the shopping cart icon and has products in the shopping cart, a drop-down will appear displaying the number of cart items, the products (price and shop name), and an "x" icon on the top-right of each product tile to allow the user to remove a product from their cart. A user would also be able to see the subtotal of the cart items, as well as a "View cart & check out" button.
* When a user clicks on the shopping cart icon and the cart is empty, the user will be redirected to a page that will display the text "Your Cart Is Empty."
* When a user clicks on the "View cart & check out" button, the user will be redirected to /cart, which will have all of the cart items' details displayed on the left-side of the page. These details include the product's name, the product's price a drop-down for selecting the quantity of the product, a "Remove" button, a "Save for later" button. On the right-side of the page, the user should be able to select their mode of payment, view their shopping cart's total, the subtotal, the estimated shipping fee, and a button with the text "Proceed to Checkout" that when clicked, would redirect the user to the checkout page.


## Add to Shopping Cart
## Remove from Shopping Cart


