> **Exercise 3**
> 
> Converters

## GOALS

The Product class needs to have an additional field which indicates whether the product can be backordered.  In addition the value in the database needs to be stored as 1 if it can be backordered and 0 if it cannot for reporting purposes.

## INSTRUCTIONS

1. In `Product` add a new `backorderAvailable` property

1. Create a new class in the `edu.train` package named "BooleanToNumberConverter"

1. Make the new `BooleanToNumberConverter` class implement the AttributeConverter interface using type parameters Boolean and Integer

1. Since we don't want to apply the converter globally, add the converter directly to the `backorderAvailable` property in the `Product` class


## VERIFICATION

1. Start the training application and go to the app home page
1. Click on the link 'Exercise Two Get Product'. Verify the resulting JSON contains:

     "name" : "Basketball",
     "quantity" : 5,
1. Click on the link 'Exercise Two Get Order'. Verify the resulting JSON contains:

     "total" : 19.99,
     "createDate" : "2012-09-17T22:47:52.690+0000",
     "quantity" : 0,
     "version" : 1,
1. Click on the link 'Exercise Two Get Store'. Verify the resulting JSON contains:

   "name":"Joe's Sports Store","owner":"Joe","website":"joesports.com","open":"OPEN"