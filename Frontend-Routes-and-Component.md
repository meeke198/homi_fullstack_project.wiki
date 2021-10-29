### Organization for Frontend Components:
* Root
   * Web
     * NavBar
        * NavLinks
     * [ Main Component ]

The following routes will be defined in the Web Component and will render the components as the [Main Component] above. 
### If logged in:

* `/`  
  * SplashContent
* `/logout`
  * `SessionForm`
* `/products`
  * `ProductIndex`
    * `ProductIndexItem.`
* `/products/:productId`   
  * `ProductShow`
  * `ProductReviewsIndex.` 
* `/cart` 
  * `CartIndex.` 
    * `CartIndexItem.` 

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

* signin
* signup
* checkout
