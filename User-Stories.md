# User Stories

## Users

### Sign up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in   

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the login form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Posts.
      * So that I can easily log out to keep my information secure.

## Products

### Create Products

* As a logged in user, I want to be able to create new posts.
  * When I'm on the `/products/new` page:
    * I can create and submit a new product.
      * So that I can add my product to the list of available products.

### Viewing Products

* As a logged in _or_ logged out user, I want to be able to view a selection of products.
  * When I'm on the `/products` page:
    * I can view most recent products, and filter by categories.
      * So that I can browse the listed products for any I would like to purchase.
  * When I'm on the `/users/:id/products` page:
    * I can view the products listed by each user.
  * When I'm on the `/users/:id/sold` page:
    * I can view the products sold by each user.
  * When I'm on the `/users/:id/liked` page:
    * I can view the products liked by each user.

* As a logged in _or_ logged out user, I want to be able to view a specific product and its product details.
  * When I'm on the `/products/:id` page:
    * I can view all of the products associated details and other listings below by that user.
      * So that I can choose if I would like to make a purchase.

### Updating Products

* As a logged in user, I want to be able to edit my product listings by clicking an Edit button associated with the product anywhere that post appears.
  * When I'm on the `/products`, `/products/:id`, or `/users/:id/products` pages:
    * I can click "Edit" to make permanent changes to products I have listed.
      * So that I can fix any errors I make in my product listings.

### Deleting Products

* As a logged in user, I want to be able to delete my product listings by clicking a Delete button associated with the post anywhere that post appears.
  * When I'm on the `/products`, `/products/:id`, or `/users/:id/products` pages:
    * I can click "Delete" to permanently delete a product I have listed.
      * So that I can easily remove products I no longer want to sell.

## Reviews

### Create Reviews

* As a logged in user, I want to be able to review other users that I have purchased from.
  * When I'm on the `/products/:id`, `/users/:id`, or `/users/:id/purchases`  pages:
    * I can create and submit a new review.
      * So that I can share my feedback on a product and transaction with a user.

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view the reviews on a user's sold items and purchased items.
  * When I'm on the `/products/:id` or `/users/:id` pages:
    * I can view all of the reviews for a user.
      * So that I can read the feedback on another user.

### Updating Reviews

* As a logged in user, I want to be able to edit my review by clicking an Edit button associated with the review for a user.
  * When I'm on the `/products/:id`, `/users/:id`, or `/users/:id/purchases` pages:
    * I can click "Edit" to make permanent changes to reviews I have created.
      * So that I can update my feedback and fix any errors I make in my reviews.

### Deleting Reviews

* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the review for another user.
  * When I'm on the `/products/:id`, `/users/:id`, or `/users/:id/purchases` pages:
    * I can click "Delete" to permanently delete a review I have created.
      * So that I can easily remove reviews I no longer want.

## Cart

### Adding Products to Cart

* As a logged in _or_ logged out user, I want to be able to add products to my cart.
  * When I'm on the `/products` or `/products/:id` pages:
    * I can click the add to cart button to add the product to my cart.

### Removing Products from Cart

* As a logged _or_ logged out user, I want to be able to remove products that I have previously added to my cart.
  * When I'm on the `/products` or `/users/:id/products` pages:
    * I can click the remove from cart button to remove the product from my cart.


## Follows

### Following Users

* As a logged in user, I want to be able to follow another User.
  * When I'm on the `/users/:id` page:
    * I can click a follow button to follow the User.
      * So that I can follow other users selling items I am interested in.

### Unfollowing Users

* As a logged in user, I want to be able to unfollow another User.
  * When I'm on the `/users/:id` page:
    * I can click an unfollow button to unfollow the User.

## Likes

### Liking Products

* As a logged in user, I want to be able to like products.
  * When I'm on the `/products` or `/products/:id` page:
    * I can click a like button to save the product to my liked items.
      * So that I can add the product to my liked items and to my profile.

* As a logged in user, I want to be able to unlike products.
  * When I'm on the `/products` or `/products/:id` page:
    * I can click the like button again to remove the product from my liked items.
      * So that I can remove the product from my liked items and profile.
