## Goals

Now that we have several objects with similar mappings for their ID columns, let's refactor our code to move the ID property to a shared superclass.

## Instructions

1.  Create new superclass

1. Make product, order, store and customer all extend the shared superclass

1. Add id property using an identity strategy

1. Attribute override for the order and store classes since they have custom identifiers

1. Remove ID property from product and customer classes

## Verification

1. Start the training application and go to the app home page

1. Browse through the data for all four classes and ensure they are still being returned appropriately