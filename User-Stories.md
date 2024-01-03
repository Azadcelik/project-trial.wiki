##  Users

###  Sign Up
  * As an unregistered and unauthorized user, I want to be able to sign up for the website 
  via a sign-up form.
     *  When I'm on the /signup page:
         *  I would like to be able to enter my email, username, and preferred password on a 
          clearly laid out form.
         * I would like the website to log me in upon successful completion of the sign-up 
         form. 
             * So that I can seamlessly access the site's functionality
     * When I enter invalid data on the sign-up form
          * I would like the website to inform me of the validations I failed to pass, and 
            repopulate the form with my valid entries (except my password).

          * So that I can try again without needing to refill forms I entered valid data into.

###  Log In

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

###  Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

###  Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a home page.
      * So that I can easily log out to keep my information secure.


## Products

### Creating Products

* As a logged in user, I want to add a product to my store.
  * When I'm on the `/my-store` page:
    * I can click on the "Add Product" button to be taken to a form where I can upload the product name, description, images, price etc.
    * After successfully completing the form with valid data:
      * I would like to be redirected to my store with the new product displayed.
        * So that I know my product is now available for customers to view and purchase.
  * When invalid data is entered on the new product form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid data.
      * So that I can try again without having to re-enter data that I previously successfully entered.

### Viewing Products

* As a logged in or logged out user, I want to view products.
  * When I'm on the `/products` page or any product-specific page:
    * I can click on a product to view its details.
      * So that I can learn more about the product and decide if I want to purchase it.

### Updating Products

* As a logged in user, I want to update information about one of my products.
  * When I'm on any page where I can view a product I listed:
    * I can click on an "Edit Product" button to be taken to a form to update the product's information, including name, description, images, price etc.
    * After successfully completing the form with valid data:
      * I would like to be redirected to my store with the updated product.
        * So that I can see that my product has been successfully updated.
  * When invalid data is entered on the edit product form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid data.
      * So that I can try again without having to re-enter data that I previously successfully entered.

### Deleting Products

* As a logged in user, I want to delete one of my products.
  * When I'm on any page where I can view a product I listed:
    * I can click on a "Delete Product" button to remove the product from my store.
      * So that I can manage my product listings effectively.



## Comments

### Posting Comments
* As a logged in user, I want to post comments on products.
  * When I'm on a product detail page:
    * I can enter my comment in a comment box and submit it.
    * After submitting a valid comment:
      * I would like to see my comment appear under the product.
        * So that I can engage with the product and its community.

### Viewing Comments
* As a logged in or logged out user, I want to view comments on products.
  * When I'm on a product detail page:
    * I can scroll through the comments section to read comments made by other users.
      * So that I can understand the community's views and experiences with the product.

### Editing Comments
* As a logged in user, I want to edit my comments.
  * When I view a comment I have made:
    * I can click on an "Edit" button.
    * After editing and submitting my comment with valid data:
      * I would like to see the updated comment in place.
        * So that I can correct or update my thoughts on the product.

### Deleting Comments
* As a logged in user, I want to delete my comments.
  * When I view a comment I have made:
    * I can click on a "Delete" button.
      * So that I can remove my comment if I no longer wish it to be displayed.


## Favorites

### Adding to Favorites
* As a logged in user, I want to add products to my favorites.
  * When I'm viewing a product:
    * I can click on an heart icon.
    * After adding a product to favorites:
      * I would like to see some form of confirmation (like a change in the icon  appearance).
        * So that I know the product has been added to my favorites list.

### Viewing Favorites
* As a logged in user, I want to view my list of favorite products.
  * When I'm on the `/favorites` page or a similar section in my account:
    * I can see a list or gallery of all the products I've marked as favorites.
      * So that I can easily find and revisit the products I am interested in.

### Removing from Favorites
* As a logged in user, I want to remove products from my favorites.
  * When I'm viewing my list of favorites:
    * I can click on a heart icon.
    * After removing a product from favorites:
      * I would like to see the product immediately disappear from my favorites list.
        * So that I can easily manage my favorites list.


## Shopping Cart

### Adding Items to Cart
* As a logged in or logged out user, I want to add products to my shopping cart.
  * When I'm viewing a product:
    * I can click on an "Add to Cart" button.
    * After adding a product to the cart:
      * I would like to see a confirmation (such as a change in the cart icon.
        * So that I know the product has been successfully added to my shopping cart.

### Viewing Cart Items
* As a logged in or logged out user, I want to view items in my shopping cart.
  * When I'm on the `/shopping-cart` page or access shopping cart through side bar:
    * I can see a list or gallery of all the products currently in my cart.
      * So that I can review my potential purchases and proceed to checkout.

### Removing Items from Cart
* As a logged in user, I want to remove products from my shopping cart.
  * When I'm viewing my shopping cart:
    * I can click on a "Remove from Cart" button or icon next to each product.
    * After removing a product from the cart:
      * I would like to see the product immediately disappear from the cart.
        * So that I can manage the items in my shopping cart before checkout.


## Product Images

### Adding Images to Products
* As a logged in user, I want to add images to my products.
  * When I'm on the product editing or creation page:
    * I can upload images through an "Add Image" button.
    * After successfully uploading images:
      * I would like to see the uploaded images displayed as thumbnails.
        * So that I can visually confirm the product images have been added.

### Viewing Product Images
* As a logged in or logged out user, I want to view images of products.
  * When I'm on a product detail page:
    * I can view all the images associated with the product, ideally carousel format.
      * So that I can get a better understanding of the product’s appearance and features.

### Updating Images of Products
* As a logged in user, I want to update images of my products.
  * When I'm managing my product listings:
    * I can replace an existing image by uploading a new one through an "Update" button .
    * After successfully updating an image:
      * I would like to see the new image replace the old one immediately.
        * So that my product listings are always displaying the most current images.

### Removing Images from Products


