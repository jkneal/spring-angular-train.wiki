## Goals

Learn how to forward to views and redirect. Learn how to create Thymeleaf templates.

## Instructions

1. In `src/main/resources/templates`, create a new folder named 'shop'

2. Now in `src/main/resources/templates/shop`, create a new file named 'index.html'

3. In index.html, add the standard HTML 5 doctype, followed by the html tag that imports thymeleaf into the 'th' namespace

2. Add the following code to the method body, then adapt the method signature as needed:

 ```java
    Resource resource = new ClassPathResource("public/newsletter.pdf");
    try {
      InputStream inputStream = resource.getInputStream();
      OutputStream outputStream = httpServletResponse.getOutputStream();
      IOUtils.copy(inputStream, outputStream);
    } catch (IOException e) {
      throw new RuntimeException(e);
    }
 ```

## VERIFICATION

1. Start the training application and go to the app home page
2. Click on the link 'Exercise 17'. Verify a PDF with newsletter content is returned
