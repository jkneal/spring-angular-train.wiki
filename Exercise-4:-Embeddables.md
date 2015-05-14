> **Exercise 4**
> 
> Embeddables

## GOALS

We now need a customer class to keep track of people who purchase our products.  The customer should minimally store a username and the person's first and last name.

## INSTRUCTIONS

1. Add a new table to hold customers in the schema.xml file with the following constraints:

 |   Field   |    Type     | Constraints |
 |-----------|-------------|-------------|
 | id        | IDENTITY    | Primary Key |
 | username  | VARCHAR(20) |             |
 | firstName | VARCHAR(40) |             |
 | lastName  | VARCHAR(40) |             |

1. Add some example data for a customer in the data.sql file

1. Create a new class in the `edu.train.customer` package named `Name` and mark it as an embeddable class

1. Add first and last name properties to the `Name` class which map up to the columns added earlier in the exercise

1. Map up the id, username, and `Name` properties in the `Customer` class

## VERIFICATION

1. Start the training application and go to the app home page

1. Click on the customer link and verify the resulting JSON contains all of the values you add in data.sql.  Pay close attention to the JSON structure and notice that the name object is a nested JSON hash.
