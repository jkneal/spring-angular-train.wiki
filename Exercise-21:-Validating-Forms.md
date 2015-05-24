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

3. Again in index.html, wrap the hyperlink with text 'Back' in a div. Move the CSS class 'right' from the a tag to the div, and add the CSS class 'right-align'. When you are done you should have this:

  ```html
       <div class="right right-align">
        <a th:href="@{/shop/back}">Back</a>
      </div>
  ```

4. Within this div and before the hyperlink, add a div with the text 'Please Login to Shop'. Only display this div if the request attribute named 'userSession' is null and the model property 'browsing' is not true

5. After the div you created in step 4, add a second div. This div should contain a span tag that displays the text 'Welcome ' followed by the value for the 'userName' property of the object stored in the request attribute 'userSesson'. Only display the div if the request attribute named 'userSession' is not null

## VERIFICATION

1. Start the training application and go to the app home page
2. Click on the link 'Ex 19'. Verify the returned page looks like the following:

 [[images/ex19.png]]

3. Now go back to the menu and click on the link 'Ex 19 Browsing'. Verify you get the same result as in verification #2, except the text 'Please Login to Shop' does not display

4. Now go back to the menu and click on the link 'Ex 19 User'. Verify you get the same result as in verification #2, except the text 'Please Login to Shop' does not display and the text 'Welcome thmeks' does display