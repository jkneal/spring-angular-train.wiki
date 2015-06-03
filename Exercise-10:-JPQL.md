## Goals

Our store API has a few methods which we have not implemented yet: finding all stores and finding a store by its name and owner.  We will use JPQL to implement these new methods.

## Instructions

1. Review the new tests in the `StoreRepositoryTest` class.  Execute them to make sure the new tests still fail.

1. Implement the `findAll` method in the `JpaStoreRepository`.  Use JPQL to create a new query which will return all stores in the database.

1. Run the tests again to verify that the `testFindAll` test now passes

1. Now that you have created the query directly in your repository convert it into a named query on our `Store` class

1. Refactor the `findAll` method in the `JpaStoreRepository` class to use the new named query

1. Run the tests again to verify that the `testFindAll` test still passes

## Verification

1. The test cases will pass when the exercise is complete