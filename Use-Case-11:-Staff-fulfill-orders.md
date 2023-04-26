
#### Use Case 11: Staff fulfill orders

#### Prequesistes: 
UC 8 and 10 must be implemented beforehand

#### Preconditions: 
- User has opened the program and logged in as a staff and choose to fulfill orders from the options on the homepage 

#### Main Flow: 
- Staff is presented with a chronological list of beverage orders via a drop down menu
- Staff selects beverage order they would like to fulfill
- Staff hits fulfill button

#### Sub Flow:
- Staff sent to Make Coffee 

#### Alternate Flow:
- [Nothing Selected] Staff hits fulfill button without selecting anything. Message pops up asking them to please select an order

#### Logging: 
<html>
<body>
<!--StartFragment-->

Transaction Code | Verbose Description | Logged In MID | Secondary MID | Transaction Type | Customer Viewable
-- | -- | -- | -- | -- | --
1101 | Staff makes beverage | Staff | N/A | Create | No

<!--EndFragment-->
</body>
</html>
 
#### Data Format: 
[Username] has fulfill the order of [orderID] at MM/DD/YYYY HH:MM:SS 


#### Acceptance Scenario:
- Staff can successfully complete order requests
- Valid beverages displayed in the dropdown 
- Beverage selected via selecting a beverage from the dropdown
- Button hit to fulfill the order to ensure the order went through
- This use case can only accessed by authenticaed user. 
