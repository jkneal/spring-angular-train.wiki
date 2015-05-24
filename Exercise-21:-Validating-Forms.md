## Goals

Learn how to create formatters. Learn how to validate forms and display errors.

## Instructions

1. In `edu.train.shop`, create a new formatter named 'CurrencyFormatter' that formats BigDecimal. For implementing the formatting, use the Java NumberFormat utility defined as follows:

  ```java
    protected NumberFormat getNumberFormat(Locale locale) {
    DecimalFormat format = (DecimalFormat) NumberFormat.getCurrencyInstance(locale);
    format.setParseBigDecimal(true);
    format.setMaximumFractionDigits(2);
    format.setMinimumFractionDigits(2);
    format.setCurrency(Currency.getInstance("USD"));
    return format;
  }
  ```

2. Now register your new formatter (add as a bean)

3. In `edu.train.product.Product`, add the following field validations:

 | Field   |      Validation    |
 |----------|:-------------:|
 | price | not null |
 | name | min size of 1 and max size of 20   |
 | price | max integer digits of 19 and max fractional digits of 2 |

4. In `src/main/resources`, create a new file named 'ValidationMessages.properties'

5. Now add the following custom validation messages (for the validations in step 3):

 | Validation   |      Message Key    |  Message |
 |----------|:-------------:|:-------------:|
 | not null | error.required | Value for {0} is required |
 | size | error.maxSize  | Value for {0} is not the correct length |
 | digits | error.maxDigits | Value for {0} has more digits than the maximum allowed |

5. Now in `edu.train.shop.ShopController`, modify the method `addProduct` to take a second argument of type `org.springframework.validation.BindingResult` and named 'result'. Only save the product and redirect if there are no errors, otherwise return back to the add product view

## VERIFICATION

1. Start the training application and go to the app home page
2. Click on the link 'Ex 19'. Verify the returned page looks like the following:

 [[images/ex19.png]]

3. Now go back to the menu and click on the link 'Ex 19 Browsing'. Verify you get the same result as in verification #2, except the text 'Please Login to Shop' does not display

4. Now go back to the menu and click on the link 'Ex 19 User'. Verify you get the same result as in verification #2, except the text 'Please Login to Shop' does not display and the text 'Welcome thmeks' does display