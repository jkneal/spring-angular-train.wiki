## Goals

Learn how to invoke services and populate model data for views.

## Instructions

1. In `edu.train.shop`, create a new controller class named 'ShopController' that maps to the request path '/shop'

2. Now create a method named 'getAllProducts' that maps to '/shop' and accepts Http Get methods. The method return type should be a String

3. Add a method argument of type `org.springframework.ui.Model` and with name 'model'

4. Populate the model with the following attributes (note to invoke the repositories you will need to autowire them as dependencies for the controller):

 |      Name    | Value |
 |-------------|----------|
 | store | Invoke the `edu.train.store.StoreRepository` method `find` with the values: "Joe's Sports Store", "Joe" |
 | products | Invoke the `edu.train.product.ProductRepository` method `findAll` |

5. Finally return the String "shop"

6. In the same controller, expose a model attribute named "shoppingOptions". This should be a List with the following values: "In Store", "Online", and "Order"

## VERIFICATION

1. Start the training application and go to the app home page
2. Click on the link 'Exercise 16'. Verify you get the result:

 >  You invoked controller method:
 >
 >  Search
 >  
 >  Search Term is apples
 >
 >  Sort By is id

3. Click on the link 'Ex 15 Default Sort'. Verify you get the result:

 >  You invoked controller method:
 >
 >  Search
 >  
 >  Search Term is apples
 >
 >  Sort By is name

4. Click on the link 'Ex 15 Delete By Id'. Verify you get the result:

 >  You invoked controller method:
 >
 >  Delete Product By Id
 >
 >  Delete Product Id is 311