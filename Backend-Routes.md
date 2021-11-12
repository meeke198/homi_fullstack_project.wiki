## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints

### `users`

* `GET /api/users/:id` - return user's profile
* `POST /api/users` - sign up new user

### `session`

* `POST /api/session` - log in user
* `DELETE /api/session` - log out user

### `products`

* `GET /api/products` - return all product listings
* `GET /api/products/:id` - return detailed view of individual product listing
* `GET /api/products/categories/:id` - return view of catergorized product listing

### `cart_items`

* `POST /api/cart_items` - create cart item
* `PUT /api/cart_items/:id` - update cart items in user's cart
* `DELETE /api/cart_items/:id` - delete cart items in user's cart

### `cart`

* `GET /api/carts/:id` - return individual user's cart

### `reviews`

* `POST /api/reviews/` - create new review
* `PUT /api/reviews/:id` - edit existing review
* `DELETE /api/reviews/:id` - delete existing review