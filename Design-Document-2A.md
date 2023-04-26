# Design Decisions
## Frontend Decisions


## Customer Place Order (UC 6)
A customer user will click on Place Order which will redirect them to the place order page. The page has a list of recipes for customers to choose. When customers choose some recipes by clicking symbol "-" or "+", it will show the total price of them and the amount of each recipe on the page. After that, customers can enter the payment for it. If the payment is exactly the same as the total, it will pop out an alert box to inform "Your order is successfully sent". If the payment is less than the total, it will pop out an alert box to inform "The payment should be bigger than the total". If the payment is more than the total, it will pop out an alert box to inform "Your order is successfully sent and your exchange is "the payment minus total". If the payment is a negative number, it will pop out an alert box to inform "The payment should be a positive number". If customer click the "Place Order" without choosing any recipe, it will pop out an alert box to inform"You should at least choose 1 order".

## Customer View/Pickup order (UC 12) 
A customer user will click on View/Pickup order which will redirect them to the view/pickup page. The page will show the order ID, items, cost and status of the all orders. If the status of the order is Done, customer can click the Pick up and then click Pick Up Order button to pick all their orders. But if the orders chosen by customers contain the status which are not done, it will pop out an alert box to inform "Please select an order with the status"Done" to pick up". Also, customers can click refresh button to refresh the lists.


## Staff view/fulfill orders (UC 11)
A staff user will click on view/fulfill order which will redirect them to the fulfillment page. 
The fulfillment page has a list of orders by the customers. We also have a dropbox to select an order, which is required. If a user does not select an order and click on the fulfill order, it will pop up an alert that says `Please select an order to be fulfill`. If a user selects an order and fulfill order, we will be presented with an alert that is a confirmation order that atates `Order # has been fulfill.` Finally, the user can click home to be redirected to the homepage. 


## Backend Decisions (Static and Dynamic for UC 6, 11, and 12)
For this iteration, a new Coffeemaker order class has been created in models. This stores information about a particular users order, including the recipes in that order as well as the state of the order (fulfilled, picked up, etc.). The CoffeemakerOrderQueue singleton holds every order, and may be changed in the future to support more order related features.

The OrderService class has a findById method. The ID of orders used by hibernate can also be used as a unique ID for orders to use on the frontend and in API endpoints.

The APIOrderController class is used to create, get, and modify the state of orders. The getOrders endpoint is for populating the list of orders for the staff. The getOrder endpoint gets a specific order, for a customer to view. The createOrder endpoint is for customers to create a order with multiple recipes and corespoding quantities. It returns the created order's ID as part of the response entity. fulfillOrder is for staff to change an orders state to fulfilled, and pickupOrder is for a customer to change an orders state to picked up. Most of the endpoints take the orders ID to modify the corresponding order. 
# Frontend Design Elements (Static and Dynamic for UC 6, 11, and 12)
### Staff view/fulfill orders and History of Orders (Static and Dynamic for UC 11) 
![New Wireframe 1 (1)](https://media.github.ncsu.edu/user/28474/files/c8edffb9-2760-4195-afe4-3a02baa1c9f0)


### Customer view/pickup orders and place order (Static and Dynamic for UC 6 and 12) 
![New Wireframe 1](https://media.github.ncsu.edu/user/28474/files/8729df8b-8c3b-4111-ac8d-adfb05b19d5e)



# Backend Design Elements (UC 6  11, and 12)
### UML Diagram for orders
![](https://github.ncsu.edu/engr-csc326-spring2023/csc326-TP-213-2/blob/main/images/Interation2StaticDesign.png?raw=true)
See the Backend Decisions for description and justification.
### Sequence Diagram for pickup order
![Sequence Diagram-Pickup](https://media.github.ncsu.edu/user/28474/files/768157cb-f1c4-424a-997f-f539b5e32e4b)
<br>
The frontend will send a pickuporder request to the APIOrderController. Then, it will try to find the ID of the order in the OrderService, which will try to find it in the OrderRepository. If it does exist, it will return a CoffeemakerOrder to the APIOrderController. If it doesn't exist, it will return a failure. When it returns a CoffeemakerOrder, the APICOntroller will send getinstance to get a Queue for that. After that, it will send arequest to pickuporder to pickup, which will return a boolean type. If it is false, then it will send a failure to show on the frontend. If it is true, it will save the status of this order in the repository and return success to show on the frontend.

### Staff fulfill orders (UC 11)
![UC11SequenceDiagram](https://media.github.ncsu.edu/user/28474/files/4ae21dd6-4d6e-4d10-8d0a-99d31d938d37)
<br>
The front end will send a fulfillOrder() request to the APIOrderController class, then it will communicate with the service and repository to check if the requested order even exists in the database. If it does not exist, then a response entity displaying a status of failure will be returned to the front end as we cannot fulfill and order that does not exist. If it does exist, then the API controller will access the singleton for CoffeemakerOrderQueue and call the fulfillOrder(order) method, passing in the order retrieved from the database, then the singleton will communicate with the order object itself and move it to the fulfilled orders set. If the operation is successful the database is saved and a successful response entity is returned, other a failing response entity will be returned.

# REST API Endpoints Design (UC 6, 11, and 12) 
## Endpoints:
* Name: getOrders()
* CRUD Type: GET
* Route: /api/v1/orders
* Description: Used to list all the current orders
* Data Details:

Example Input: N/A
Returned Output: We'd expect the following output
```
{
  [
     {
         'id': 307,
         'customerName': "Robert",
         'recipes': {...},
         'quantities': {...},
         'fulfilled': false,
         'pickedUp': false,
         'creationTime': 132348323
     },
     {
         'id': 308,
         'customerName': "Bobert",
         'recipes': {...},
         'quantities': {...},
         'fulfilled': true,
         'pickedUp': false,
         'creationTime': 132348888
     }
  ]
}
```
Failure Statuses:
404: User with username not found.
401: Session ID is incorrect.
***
* Name: createOrder(Map<String,Integer> contents)
* CRUD Type: PUT
* Route: /api/v1/order
* Description: Used to create a new order
* Data Details:

Example Input: If a user is creating a new order. Username is taken from the existing session cookies.
```
{
  'Blue Coffee': 1,
  'Red Coffee': 2
}
```
Returned Output: We'd expect the following output
```
{
  'Status': 'success'
  'id': 203
}
```
Failure Statuses:
404: User with username not found.
401: Session ID is incorrect.
***
* Name: fulfillOrder(Long id)
* CRUD Type: POST
* Route: /api/v1/order/fulfill
* Description: Used to fulfill an existing order
* Data Details:

Example Input: Fulfill an existing order.
```
{
  'id': 203
}
```
Returned Output: We'd expect the following output
```
{
  'Status': 'success'
}
```
***
* Name: pickupOrder(Long id)
* CRUD Type: POST
* Route: /api/v1/order/pickup
* Description: Used to pickup an existing order
* Data Details:

Example Input: Pickup an existing order.
```
{
  'id': 203
}
```
Returned Output: We'd expect the following output
```
{
  'Status': 'success'
}
```
Failure Statuses:
404: User with username not found.
401: Session ID is incorrect.

## Technical Changes 
In terms of changes, we actually decided to show the status of the orders to show which orders has been fulfilled, picked up, and ordered for viewing order as customer or staff at their respective pages. For order history, we decided to make a total to be clear of how much revenue is being made in the coffeemaker system which does not require our staff user to manually calculate the amount made. The other features was quite straightforward and did not need any further modifications. 
