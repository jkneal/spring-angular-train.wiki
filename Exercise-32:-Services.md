## Goals

Learn how to use built in services and create custom services

## Instructions

1. In app.js, create a constant with name ‘ProductServiceUrl’ and value 'http://localhost:3000/products' within the ‘storeApp’ module
2. In client/scripts, create a new directory named services
3. In the services directory, create a new file named product-services.js
4. In product-services.js, create a new service named ‘ProductService’ that belongs to the ‘storeApp’ module. The service should take the following services as arguments: '$http', '$log', 'ProductServiceUrl'
5. In the product service, add the following methods:
  * getAllProducts() – first log the string ‘retrieving all products’, then using the $http get method invoke the URL given by ProductServiceUrl to return all products on the server (return the promise object from the $http get call)
  * addProduct(product) – first log the string ‘adding product ‘ followed by JSON.stringify(product), then using the $http post method invoke the URL given by ProductServiceUrl and pass the product as post data. Return the promise object from the $http post call
  * removeProduct(index) – first log the string 'removing product with index ' followed by index (the argument), then using the $http post method invoke the URL given by ProductServiceUrl + ‘/remove’ and pass an object with key ‘index’ and value index (the argument) as post data. Return the promise object from the $http post call
6. In store-controller.js, initialize the ‘products’ scope property by invoking the product service’s ‘getAllProducts’ method
7. Next, modify the scope method ‘addProduct’ to invoke the product service’s ‘addProduct’ method (create a new product from the arguments to pass to the service method). If the call is successful, update the scope ‘products’ property from the return data and set the scope property ‘productAdded’ to true
8. Finally, modify the scope method ‘removeProduct’ to invoke the product service’s ‘removeProduct’ method (passing the index argument). If the call is successful, update the scope ‘products’ property from the return data

## VERIFICATION

1. Start the training application and go to the app home page
2. Click on the link 'Angular Exercises'
3. Verify two products are listed in the products table
4. Check the server console (command prompt) and verify the message ‘getting all products on server’ appears. Likewise check the browser console for the message ‘retrieving all products’
5. Add a new product and verify the product appears in the products table and the successful message is displayed
6. Check the server console (command prompt) and verify the message ‘add new product on server: …’ appears. Likewise check the browser console for the message ‘adding product …’
7. Delete a product from the products table and verify it is removed
8. Check the server console (command prompt) and verify the message ‘deleting product on server with index: …’ appears. Likewise check the browser console for the message