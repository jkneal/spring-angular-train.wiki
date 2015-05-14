## Goals

Until now we have not done any validation on our objects before they are saved to the database.  This is fine in some situations, but there are other cases where you have specific rules for the structure of the data in your system.

## Instructions

1. Add entity validation annotations on `Product` to make sure the name is between 1 and 40 characters in length

1. Add a custom error message via the annotation

1. In a separate annotation use an error message which comes in from message resources

## Verification
