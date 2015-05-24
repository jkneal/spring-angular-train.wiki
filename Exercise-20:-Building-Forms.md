## Goals

Learn how to build forms using Spring and Thymeleaf. Learn how to add items.

## Instructions

1. In `src/main/resources/templates/shop`, create a new file named 'add-product.html'

2. Like you did in exercise 18, add the HTML 5 doctype and the html tag importing thymeleaf, then add the following content:

 ```html
  <head th:replace="home :: head">
  </head>
  
  <body>
    <header th:replace="home :: header">
    </header>
    
    <main class="container">
    </main>
    
    <footer th:replace="home :: footer">
    </footer>
    
    <div th:replace="home :: scripts">
    </div>
  </body>
 ```

3. Now within the main container, add the following content:
 * An h4 header with the text 'Add Product'
 * A form tag that posts to '/shop/add' and works with the model object 'newProduct'
 * Within the form, add an input of type 'text' that points to the field `name`. Before the input, add a label with text 'Product Name'
 * After the input, add a textarea that points to the field `description`. Before the textarea, add a label with text 'Product Description'
 * After the textarea, add a select that points to the field `category`. Add the CSS class 'browser-default' to the select tag. Before the select, add a label with text 'Product Category'
 * Now using the model attribute `categories`, generate options for the select just created. Use the category `id` property as the option value, and the `code` property as the option text
 * After the select, add an input of type 'number' that points to the field `price`. Before the input, add a label with the text 'Product Price'
 * Finally add a paragraph tag. Within the paragraph, add a button tag with type 'submit' and CSS class 'btn'. For the button text use 'Add'

4. Within this div and before the hyperlink, add a div with the text 'Please Login to Shop'. Only display this div if the request attribute named 'userSession' is null and the model property 'browsing' is not true

5. After the div you created in step 4, add a second div. This div should contain a span tag that displays the text 'Welcome ' followed by the value for the 'userName' property of the object stored in the request attribute 'userSesson'. Only display the div if the request attribute named 'userSession' is not null

## VERIFICATION

1. Start the training application and go to the app home page
2. Click on the link 'Ex 19'. Verify the returned page looks like the following:

 [[images/ex19.png]]

3. Now go back to the menu and click on the link 'Ex 19 Browsing'. Verify you get the same result as in verification #2, except the text 'Please Login to Shop' does not display

4. Now go back to the menu and click on the link 'Ex 19 User'. Verify you get the same result as in verification #2, except the text 'Please Login to Shop' does not display and the text 'Welcome thmeks' does display