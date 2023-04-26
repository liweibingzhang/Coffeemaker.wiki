# User's Guide
## Both Customers and Staff
### Creating an account
Assuming you do not already have an account with the Coffeemaker system, click the "Sign up" button from the login page to be redirected to the Sign Up page.

![userguide3](https://user-images.githubusercontent.com/101506659/234642093-647366d1-2f15-4770-95ee-31a0cfb31d6c.png)

<br>
From there, provide a username and password for the account, also choose the correct user type option. If the username is already taken, you will be alerted by a dialog box and the account will not be created. Another error will be displayed if both password fields' passwords do not match. 


![UserGuide7](https://user-images.githubusercontent.com/101506659/234642185-7c616184-7338-47ee-b453-5d8a4aab1de6.png)
<br>
After successfully signing up, you will be redirected to either the staff or customer homepage depending on what option was selected, this will be the future homepage for every session  tied to that user


<br>

![userguide7 (1)](https://user-images.githubusercontent.com/101506659/234642324-bfd62aff-fc96-43f4-ad3e-9ffad3983a38.png)
<br>

![userguide6](https://user-images.githubusercontent.com/101506659/234642366-42584733-4052-4dc0-91f7-ca92a4c1453d.png)

### Logging in
Assuming that an account for the user is already created and that the user is not logged in. Input the username and password for that account. If the credentials are invalid the user will be prompted with an error message. If the login was successful the user will be redirected to the homepage for whichever user type the account is registered as.

### Logging out
From the homepage for the user logged in, press the "Log out" button to end the session and be redirected back to the login page.

### "Home" Button
From any page accessible by a user, there is a button labeled "Home" that will redirect them back to the homepage for the specific user type the logged-in account is tied to.

## Customer 
### Sending an Order
From the customer home page, select the "Send a Order" link to be redirected to the order system page.

![userguide9](https://user-images.githubusercontent.com/101506659/234642591-7c88584e-aef7-4333-a5b5-347de95cb836.png)
<br>

On this page, you can select any recipe from all the recipes in the system to add to your order. You can also select how much of that recipe to have in your order using the number field below it. You also have the total cost of the order below all the items, you will need to provide the exact cost or more for your order to submit.

You can use the "+" button to add another item to the order, keep in mind if you add two separate instances of the same recipe in the same order then upon submitting the order you will be prompted with a message telling you that "Duplicate Items not allowed.".

![UserGuide9 (1)](https://user-images.githubusercontent.com/101506659/234642670-cd6dccbf-89f2-4f21-8da4-ef07b6129cc6.png)
<br>

You can use the "-" button to remove items from the order, keeping in mind that there must always be at least one order so you are not able to remove the first option.

Any missing fields in the form will cause the submit button to prompt the user to fill them out upon clicking it, not making any API calls until the form is valid.

If the amount provided for the order is less than the costs, the user will be prompted to pay the correct amount. If the amount provided is greater than the total costs then the user is given the correct change of their payment.


![UserGuide10](https://user-images.githubusercontent.com/101506659/234665008-617602b0-9f7b-43bb-8be6-9a8aa7dead00.png)

<br>

### View/Pick Up Order
From the customer home page, select the "View/Pick Up Order" button to view all the orders tied to the logged-in account.

On this page, you can choose any order from the drop-down, each labeled by the time in which they were ordered from oldest to newest. After selecting an order, you can then see the status of the order and the order contents.

![userguide17](https://user-images.githubusercontent.com/101506659/234665203-170370ff-bc07-4961-a0b6-3472cefd9490.png)
<br>
The status of "Ordered" indicates that the order has been ordered but not fulfilled by staff yet, the status of "Fulfilled" indicates that the order was fulfilled by staff and can be picked up, lastly the status of "Picked Up" indicates that the order was both fulfilled and picked up. The only state in which an order can be picked up from the customer is the status of "Fulfilled", after being picked up the order cannot be modified in any way and exists in the system solely for logging purposes.

Note, if an order with the "Fulfilled" status has the submit button greyed out, select another order in the drop-down and then select the original one again and this should fix the issue.

To pick up a "Fulfilled" order, click the "Pickup" button, this is to pick up the order and updates the order status. Upon picking up an order, the selected order will be reset to the first order in the list. If you selected the picked-up order you will see its status was updated.

![userguide13](https://user-images.githubusercontent.com/101506659/234665284-947c99da-501e-4f1d-a994-62df937af2a4.png)
<br>

## Staff 
### Fulfilling Order
From the Staff homepage, select the "Fulfill Order" option.

On this page there is a drop-down that contains all orders in the system, they are distinguished by the name of the client and the date and time of placement. 
![userguide14](https://user-images.githubusercontent.com/101506659/234665325-8e90997b-b45b-4a57-9727-1b902580d83d.png)
<br>

After selecting an order, the status and contents of the order are displayed to the user. The three possible statuses are "Ordered", "Fulfilled", and "Picked Up". The only state in which an order can be fulfilled is the "Ordered: status. 

Note, if an order with the "Ordered" status has the submit button greyed out, select another order in the drop-down and then select the original one again and this should fix the issue.


Click the "Submit" button to fulfill the order, this will update the status and refresh the list. If you switch back to the order the status will be updated.
![userguide15](https://user-images.githubusercontent.com/101506659/234665360-4996a84a-e62c-47a9-aafd-5b46137eb9a1.png)
<br>


### Viewing Order History
From the Staff, homepage selects the "History of Orders" option.

On this page, you can see the complete history of orders in the system. Each order displays the username of the customer, the time and date, the order contents, the status, and the total costs of the order. Additionally, the page keeps track of the total money earned by the orders below the table.

![userguide1](https://user-images.githubusercontent.com/101506659/234665519-4d0a07de-eda8-4649-9816-ef82f96b8fff.png)
<br>


