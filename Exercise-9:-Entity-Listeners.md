## Goals

We now need some basic auditing capabilities on some of our objects.  We should track the times when our objects are created or updated.

## Instructions

1. Add dateCreated and dateLastModified to the mapped superclass

1. Add methods with @PrePersist and @PreUpdate to set the time when the objects are created or modified

## Verification

1. Start the training application and go to the app home page

1. Click the "Update Product" button which will update the name of a product in the database

1. Click the product link and verify you see a different name for the product in the JSON