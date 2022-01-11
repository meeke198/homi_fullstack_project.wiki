## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints

### `users`

* `GET /api/users/profile` - return user's profile
* `POST /api/users` - sign up new user

### `session`

* `POST /api/session` - log in user
* `DELETE /api/session` - log out user

### `products`

* `GET /api/products` - return all product listings
* `GET /api/products/:id` - return detailed view of individual product listing
* `GET /api/products/categories/:catergory` - return view of catergorized product listing (front-end)

### `cart_items`

* `POST /api/cart_items` - create cart item
* `GET /api/cart_items` - return view of cart items listing
* `PATCH /api/cart_items/:id` - update cart items in user's cart
* `DELETE /api/cart_items/:id` - delete cart items in user's cart


### `reviews`

* `POST /api/reviews/` - create new review
* `GET /api/reviews/` - return view of reviews listing
* `PATCH /api/reviews/:id` - edit existing review
* `DELETE /api/reviews/:id` - delete existing review