## Goals

Learn how to build Spring EL statements. Learn how to create variable expressions in Thymeleaf templates. Finally, learn how to iterate and create conditional statements in Thymeleaf templates.

## Instructions

1. In `src/main/resources/templates/shop/index.html`, after the blockquote create a section (using the HTML `section` tag) with the following content:
 * An h4 header that displays the `name` property of store (in the model)
 * A paragraph that displays the `address.fullAddress` property of store
 * A paragraph that displays the text 'Owned by ', following by the `owner` property of store. Also make the owner display in uppercase
 * A paragraph that contains a span with CSS classes 'highlight' and 'badge'. The span should display the text 'Open' if the store's `open` is 'OPEN', otherwise display the text 'Closed'. Do this using the elvis operator 

2. Now in `src/main/resources/templates/shop`, create a new file named 'index.html'

3. In index.html, add the standard HTML 5 doctype, followed by the html tag that imports thymeleaf into the 'th' namespace

4. Next add the following content to index.html:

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

4. Now within the main tag, add a hyperlink for the path '/shop/back'. Display 'Back' for the link text, and add the CSS class 'right'

5. After the link you created in step 4, add a blockquote. The blockquote should display the external message with key 'msgs.todaysSales', and default to the text "Today's Sales" (for natural templating). Finally add the CSS classes 'red-text' and 'text-lighten-1'

6. In `src/main/resources` create a new file named 'messages.properties'

7. In messages.properties, add a message with key 'msgs.todaysSales' and value "50% Off All Items!"

8. In `edu.train.shop.ShopController`, change the method `getAllProducts` to return the logical view name for the view you created in step 2

9. In the same controller, add a new method named 'back' that maps to the request path '/shop/back' and accepts Http Get methods. Within this method, redirect to the path "/"

## VERIFICATION

1. Start the training application and go to the app home page
2. Click on the link 'Exercise 18'. Verify the returned page looks like the following:

[[images/ex18.png]]

3. Not click the link with text 'Back', and verify you are returned to the app home page (menu)