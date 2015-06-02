## Goals

Until now we have not done any validation on our objects before they are saved to the database.  This is fine in some situations, but there are other cases where you have specific rules for the structure of the data in your system.  During this exercise we will add some basic validations to the `Store` object.

## Instructions

1. Review the new tests in the `StoreRepositoryTest` class

1. Add the following validations to the `Store` class:

  * The name property should not be blank and should be between 5 and 40 characters in length
  * The owner property should not be blank and should be between 1 and 40 characters in length
  * The website property should not be blank and should be between 1 and 120 characters in length
  * The open property should not be null
  * The address property should not be null

1. Run the test class and verify the tests all pass.

## Verification

1. The test cases will pass when the exercise is complete