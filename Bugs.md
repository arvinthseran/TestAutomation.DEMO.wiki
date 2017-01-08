###001 - Bug - Can Submit with Invalid Email Address
 * Description : Application is letting the user to click Send button when an invalid email address is entered
 * Expected Result : An error message saying "Invalid Email Address" should be displayed after clicking send
 * Actual Result : Being redirected to Server Error page which says "An unhandled exception occurred during the execution of the current web request."
 * Test Coverage : 009 - Scenario: Can Not Submit with Invalid Email Address

###002 - Bug - Thank You message is not displayed after submission as an acknowledgement 
 * Description : Thank You message should be displayed once user clicked send button and request is processed by the server
 * Expected Result : Thank You message should be displayed 
 * Actual Result : No acknowledgement message is displayed
 * Test Coverage : 003 - Scenario: Thank You Message is displayed after Successful Submission