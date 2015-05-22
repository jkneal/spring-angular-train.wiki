## Goals

Learn how to configure beans using discovery and JavaConfig. In addition, learn how to fulfill bean dependencies using Autowiring

## Instructions

1. In `edu.train.transaction`, create a class named `Bank`. Make this a spring component (bean) using bean discovery.

2. Add the following class fields with the specified values:

 |      Field    | Type | Value |
 |-------------|----------|----------|
 | name | String | "First National" |
 | routingNumber | String | "183492239" |

3. Add the following method to the Bank class:

```java
    public boolean transfer(BigDecimal amount) {
      return true;
    }
```

4. In `edu.train.SpringTrainApplication`, add a bean named 'creditOnline'. This bean should be of type `edu.train.transaction.CreditAuthorizer`, and set the following values (note the values can be set using the constructor):

 |      Field    | Value |
 |-------------|----------|
 | name | "CreditOnline" |
 | authorizeEndpoint | "creditonline.com/authorize" |

5. In `edu.train.SpringTrainApplication`, add a bean named 'jimsCreditCheck'. This bean should be of type `edu.train.transaction.CreditAuthorizer`, and set the following values (note the values can be set using the constructor):

 |      Field    | Value |
 |-------------|----------|
 | name | "JimsCreditCheck" |
 | authorizeEndpoint | "jimscreditcheck.com/authorize" |

5. In `Store`, create an Enum named `StoreStatus` with values `OPEN` and `CLOSED`. Now create a field named `open` with type `StoreStatus`. Specify that the Enum String value should be persisted.

## VERIFICATION

1. Start the training application and go to the app home page
2. Click on the link 'Exercise Two Get Product'. Verify the resulting JSON contains:

     "name" : "Basketball",
     "quantity" : 5,
3. Click on the link 'Exercise Two Get Order'. Verify the resulting JSON contains:

     "total" : 19.99,
     "createDate" : "2012-09-17T22:47:52.690+0000",
     "quantity" : 0,
     "version" : 1,
4. Click on the link 'Exercise Two Get Store'. Verify the resulting JSON contains:

   "name":"Joe's Sports Store","owner":"Joe","website":"joesports.com","open":"OPEN"