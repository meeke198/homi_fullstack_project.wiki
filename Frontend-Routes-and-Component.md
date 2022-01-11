### Organization for Frontend Components:
* Root
   * Web
     * NavBar
        * NavLinks
     * [ Main Component ]
     * Footer

The following routes will be defined in the Web Components and will render the components as the [Main Component] above. 
### If logged in:

* `/`  
  * SplashContent
* `/products`
  * `ProductIndex`
    * `ProductIndexItem.`
* `/products/:productId`
  * `ProductShow`
* `/products/categories/:category`
  * `Category`
* `/products/:productId`   
  * `ProductShow`
  * `ProductReviewsIndex.` 
* `/cart_items` 
  * `CartItemIndex.` 
    * `CartIndexItem.` 
* `/reviews/new`
  * `ReviewForm`
* `/reviews/reviewId/edit`
  * `EditReview`
* `/users/profile`
  * `Profile`
* `/order_confirmation`
  * `OrderConfirm`

### If not logged in:
* `/`
   * `SplashContent`
     * LoginHeader
     * SignUpHeader

* `/products` 
  * `ProducsIndex`
  * `ProductIndexItem`

* `/products/:productId`   
  * `ProductShow`
  * `ProductReviewsIndex.` 

### Modals:

* Login
* Signup
