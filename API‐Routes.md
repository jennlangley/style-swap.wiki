# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Products

* All users can view the list of products listed for sale.

  * `GET /api/products`

* A logged in user may list a new product for sale, adding it to the list of visible products.

  * `POST /api/products`
  * `POST /api/images/:productId`

* A logged in user may edit one of their own product listings, updating it in the list of visible products.

  * `PUT /api/products/:productId`

* A logged in user may delete one of their own product listings, removing it from the list of visible products.

  * `DELETE /api/products/:productId`

## Reviews

* A user can view all reviews of another user for products they have sold as well as purchased.

  * `GET /api/reviews`

* A logged in user may add a review for another user for a product they have purchased.

  * `POST /api/reviews/:userId`

* A logged in user may edit a review for another user for a product they have purchased.

  * `PUT /api/reviews/:userId`

* A logged in user may delete their review of another user for a product they have purchased.

  * `DELETE /api/reviews/:reviewId`

## Cart

* A user can add products to as well as remove products from their cart.

## Follows

* A logged in user can follow another user.

  * `POST /api/follows/followedId`

* A logged in user can unfollow another user.
  * `DELETE /api/follows/followedId`

## Likes

* A logged in user can like a product to save it for later, and display it on their profile.

  * `POST /api/likes/:productId`

* A logged in user can unlike a product to remove it form their saved products, and remove it from their profile.

  * `DELETE /api/likes/:productId`

