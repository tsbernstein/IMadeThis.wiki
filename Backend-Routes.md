# HTML
* `GET /` `StaticPagesController#root`
# API Endpoints
### `users`
* `GET /api/users/:id` - returns a users details
* `POST /api/users` - sign up page for new user
### `session`
* `POST /api/session` - log in /return current user info
* `DELETE /api/session` - log current user out
### `products`
* `GET /api/products` - returns a list of all products listed
* `GET /api/products/:id` - returns a single product with its product information
* `GET /api/products/search?` - returns a product based on search query
### `reviews`
* `POST /api/reviews` - write a new review
* `PATCH /api/reviews/:id` - edit an existing review (can only edit users own reviews)
* `DELETE /api/reviews/:id` - delete an existing review (can only delete users own reviews)
### `cart_items`
* `POST /api/cart_items` - adds an item to the cart
* `UPDATE /api/cart_items/:id` - +/- number of an item in the cart
* `DELETE /api/cart_items/:id` - remove/delete item from cart