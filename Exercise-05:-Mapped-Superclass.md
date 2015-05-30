## Goals

Now that we have several objects with similar mappings for their ID columns, let's refactor our code to move the ID property to a shared superclass.

## Instructions

1. Create new superclass named `BusinessObject`

1. Make product, order, store and customer all extend the shared superclass

1. Add an id property using an identity strategy to the `BusinessObject` class

1. The order and store classes both use custom ID fields so use attribute overrides to set those up appropriately

1. Remove the ID property from product and customer classes and all relevant annotations

## Verification

1. Start the training application and go to the app home page

1. Browse through the data for all four classes and ensure they are still being returned appropriately