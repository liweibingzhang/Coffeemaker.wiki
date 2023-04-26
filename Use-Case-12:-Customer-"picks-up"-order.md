#### Use Case 12: Customer "picks up" order

#### Prequesistes: 
UC 8 and 10 must be implemented beforehand

#### Preconditions:
- User has opened the program and logged in as a customer and they also selected the pickup order option 

#### Main Flow:
- User is presented with all of their orders that they sent to CoffeeMaker with its order status 
- The user is allowed to select multiple orders if the order is ready 
- Clicked pickup button 
- All of the orders that was selected have their order status to picked up 

#### Alternative Flow: 
[Invalid Selection] If the user selects no orders or pending order and click the pick up button, the user should be alerted about not selecting any orders 


#### Logging:
<html>
<body>
<!--StartFragment-->

Transaction Code | Verbose Description | Logged In MID | Secondary MID | Transaction Type | Customer Viewable
-- | -- | -- | -- | -- | --
1201 | Customer picks up drink | Customer | N/A | Delete | Yes

<!--EndFragment-->
</body>
</html>

#### Data Format:
### Order
[CustomerId] has picked up the following order id of [OrderId] 

#### Acceptance Scenario:
- Customer can select their items to be picked up once they are made
- User should be able to select one fulfilled order and pick up 
- User should not be able to pick up an pending order which should be alerted
- User should not be able to pick up no orders, which should be alerted 
- This use case can only accessed by authenticaed user. 
 