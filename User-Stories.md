# User Stories

## Users 
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
    * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill form fields I entered valid data into.
### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email or username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
    * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill form fields I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
    * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the /home page.
    * So that I can easily log out to keep my information secure.

# Products
## View Products
* When I'm on the /products I want to be able to view all products with the product preview image, price:
  * If I hover over the product, I can view the product name, price, and I can favorite the product when clicking the heart icon.
  * If I click on an individual product, I will be redirected the /products/<int:id> to view the product details.
  * If I click on the "Quick Shop" button of a product, a modal will pop up with a preview of that product's details, customization options, 
an add to cart button, and a view details button that would take the user to the product's detail page.
  * If I click on the search bar a the top page, I would be able to search for a product by keyword and be directed to a list of products related to that keyword.


# Product Details
## View Products
* When I'm on the /products/:id page I want to be able to view the product's details including all images, name, description, price, reviews, the average review rating, view the name of the seller:
  * If I click on the seller name, I can view the sellers shop and view all the products they have listed.
  * If I click on the add to cart button, the product will be added to my cart.
  * If I try to leave a review without being logged in, a modal will appear instructing me to log in or sign up if I do not have an account.
* As a logged in user, when I'm on the /products/:id page I want to be able to view the product's details including all images, name, description, price, reviews, the average review rating, view the name of the seller:
  * If I click on the heart icon, the product will be added to my favorites page. Clicking on the heart icon again will remove the product from my favorites page. 
  * If I click on the add a review button, a review modal will appear. 


## Create Products
* As an authenticated and authorized user, a "shop manager" button will appear on the nav bar.
* Upon clicking the shop manager button, the user will be taken to their shop's page.











# Reviews

## Create 

# Reviews

# 