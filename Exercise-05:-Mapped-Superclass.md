## Goals

We have several objects in our system now, but we just realized that we need to track the time we created each object for auditing purposes.  Right now the `Order` class is the only one which keeps track of this information.  Rather than duplicating several column definitions let's use a MappedSuperclass to handle the mapping for all of our classes in a single place.

## Instructions

1. Create new superclass named `GenericEntity`

1. Make product, order, store and customer all extend the shared superclass

1. Add a new `createDate` property with a mapping that is similar to the one found in the Order class

1. Remove the existing `createDate` property from the `Order` class since it is now redundant

## Verification

1. Start the training application and go to the app home page

1. Browse through the data for all four classes and ensure they are still being returned appropriately

## Bonus Exercise

1. Change the name of the CREATE_DT field in the PRODUCT_T table to CREATION_DT and update the entry in data.sql appropriately

1. Add an attribute override annotation to the person class which uses a custom @Column annotation to change the name of the field