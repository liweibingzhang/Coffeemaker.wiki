#### Use Case 8 : User Creates an Account 

#### Prequesistes: 
No prior UC needs to be implemented ahead of time 


#### Preconditions
User is at the login page 

#### Valid Input 
- First name : Must contain only letters and length must be greater than 1 (ex. Mathew) 
- Last name : Must contain only letters and length must be greater than 1 (ex. Chanda) 
- Username : Must contain only letters and numbers, length must be greater than 1, and the usernmae must be unique in our system (ex. mvchanda) 
- Password : Must contain only letters and numbers and length must be greater than 1 (ex. Chanda10) 

#### Main Flow: 
- The user is presented with a form that contains textfields for first name, last name, username, and password and checkbox for selecting the type of user 
- User will fill in the text field for the respective inputs 
- User will checkbox for selecting the type of user 
- User will hit the create button 
- User will be redirected to the homepage with options to do particular actions in coffeemaker 

#### Subflows 
- User will use the checkbox for selecting the type of user as staff or customer which can be changed by clicking the appropriate checkbox 

#### Alternate Flow: 
- [Invalid name, username, and password] : The user submit information for any of these textfields with empty input, then the user will be redirected to edit the form.  

#### Logging : 
<html>
<body>
<!--StartFragment-->

Transaction Code | Verbose Description | Logged In MID | Secondary MID | Transaction Type | Customer Viewable
-- | -- | -- | -- | -- | --
801 | User Account | Either | N/A | Create | Yes

<!--EndFragment-->
</body>
</html>

#### Data Format 
##### User Account
Username - Non-empty string
Password - Non-empty string
First name - Non-empty string
Last name - Non-empty string
Type - boolean

#### Acceptance Scenario: 
- The user was successfully able to create an account by identifying/stating type, username/password, and first/lastname
- The checkbox for type of user is automatically selected to either customer or staff type and cannot be empty 
- The user is able to be redirected to the correct type of homepage or show the current options for a specific user
- The user will be alerted which field is invalid or empty 
- For time, we could implement hasing + salting to ensure that our password are secure for our users. However, storing the password in the database will work. 
