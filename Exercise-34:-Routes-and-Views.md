## Goals

Learn how to create routes

## Instructions

1. In the directory partials, create a new file named home.html
2. Move the cart tag and div with ngInclude from products.html to home.html. After the cart tag in home.html, add a ‘<br/>’ (quick fix for a styling issue)
3. Now in the same directory create a file named add-product.html
4. Grab the content from products.html starting with the h2 ‘Add Product’ header and move to add-product.html
5. After the ‘add’ button, create a link with text ‘<- back’ that navigates to ‘#/home’
6. Again in the partials directory, create a file named checkout.html. In this file add the following content:

    ```html
    <div class="alert alert-success">
      Thank you for your order! <a ng-href="#/home"><- back</a>
    </div>
    ```

7. Now in product.html, after the table add a link with text ‘add new product’ that will navigate to ‘#/add’
8. In app.js, add a config function to the ‘storeApp’ module. The config function should take $routeProvider as a dependency
9. Now configure the following three routes (‘path’ – ‘template’):
  * ‘/home’ – ‘partials/home.html’
  * ‘/add’ – ‘partials/add-product.html’
  * ‘/checkout’ – ‘partials/checkout.html’
10. If none of the routes are matched, default to the route with path ‘/home’

## VERIFICATION

1. Start the training application and go to the app home page
2. Click on the link 'Angular Exercises', and verify your page looks like the following:

   [[images/ex33.jpg]]

3. Now click the ‘add to cart’ button for some of the records (including some you create). Verify the cart count and total are incremented correctly, and the ‘add to cart’ button is hidden