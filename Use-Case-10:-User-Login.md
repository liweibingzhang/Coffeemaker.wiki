# Use Case 10: User Login

#### Prequesistes: 
Nothing needs to be made before hand 

# Preconditions: 
User has been redirected to the site at the root of the url while not being logged prior

# Main Flow: 
- The user is presented with two text fields for username and password. 
- The user will type the username into the text field for the username
- The user will type the password into the text field for the password
- Click the login button
- Users will be presented with a homepage where they will be presented with the different actions of CoffeeMaker. For a staff user, they should only have options to create recipes, ingredients, and maintain inventory. For customer user, they should be able to only order beverages and view/pickup  the current orders. 

# Alternate Flow:
- User leaves a username textfield being blanked or length < 1 after clicking the login button , which will be presented with a error message via an alert 
- User leaves a password textfield being blanked or length < 1 after clicking the login button, which will be presented with a error message via an alert 
- User put a username that does not exists in the database after clicking the login button which will be present with a error message via an alert 
- User put a password that is wrong in the database after clicking the login button which will be present with a error message via an alert 
- User is logged in prior to the website should redirect them to the homepage 

# Logging:

<html>
<body>
<!--StartFragment-->

Transaction Code | Verbose Description | Logged In MID | Secondary MID | Transaction Type | Customer Viewable
-- | -- | -- | -- | -- | --
1001 | User Login | N/A | N/A | Login | Yes


<!--EndFragment-->
</body>
</html>

- [Username] Successfully Login in at [Date and Login of Login] 
- [Username] Failed Login in via [Error Message] in at [Date and Login of Login] 
- [Username] Does Not Exists in Database at [Date and Login of Login] 

# Data Format:
### User login
username - Non-empty string

password - Non-empty string

# Acceptance Scenario:
- User could successfully login upon providing the correct credentials
- User should have valid username that’s in the database 
- User should have valid password to a username that’s in the database
- The two text fields for the username and password should have inputs filled before submitting, which should be noticed 
- User should be able to know if the username or password is invalid via an alert 
- User should be alerted when the fields are empty 
