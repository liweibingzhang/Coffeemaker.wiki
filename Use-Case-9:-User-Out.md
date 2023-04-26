Use Case 9: User Login out 

#### Prequesistes: 
UC 8 and 10 must be implemented ahead of time 

#### Preconditions: 
User is logged in as customer or staff and located on the homepage. 

####  Main Flow: 
1. Click the logout button on the homepage 
2. Redirects to the Sign in Page 

#### Logging : 
<html>
<body>
<!--StartFragment-->

Transaction Code | Verbose Description | Logged In MID | Secondary MID | Transaction Type | Customer Viewable
-- | -- | -- | -- | -- | --
901 | User log out | Either | N/A | Log out | Yes

<!--EndFragment-->
</body>
</html> 

	
#### Data Format: 
N/A 

#### Acceptance Scenario:  
- User successfully logged out after clicking "log out" 
- User cannot go back to the other flows as the system is not logged in 
