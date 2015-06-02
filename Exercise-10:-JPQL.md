## Goals

Our store API has a few methods which we have not implemented yet: finding all stores and finding a store by its name and owner.  We will use JPQL to implement these new methods.

## Instructions

1. Review the new tests in the `StoreRepositoryTest` class.  Execute them to make sure the new tests still fail.

1. Implement the `findAll` method in the `JpaStoreRepository`.  Use JPQL to create a new query which will return all stores in the database.

1. Run the tests again to verify that the `testFindAll` test now passes

1. Implement the `findByNameAndOwner` method in the `JpaStoreRepository`.  Use JPQL to create a query with name and owner parameters which will allow you to find a single store by its name and owner.

1. Run the tests again to verify the `testFindByNameAndOwner` test now passes

## Verification

1. The test cases will pass when the exercise is complete