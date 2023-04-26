## System Tests and Use Cases Review 
After going through all of the main flow, sub flow, and alternative flow of all the pages and use cases, recipes can be made even if there is not enough ingredients, which is a bug that needs to be investigated. However, we did not discover any other issues with the current implementation of CoffeeMaker in the other pages that CoffeeMaker has to offer. In addition, we might need to look further on what's causing the issue of not stating that we can make coffee depsite insufficent ingredients. 

## Frontend Review 
Upon review of the frontend of our program I did not find any unknown issues. I find that the home page and the various links to the different pages of our program is a helpful structure for both staff and customers. Of course, for either, we will have to remodel it so only appropriate functionalities are presented. Furthermore, as for UCs 11 and 12 there could be a specific page for customers and staff to enact their respective "abilities".
As for the other UCs, we will implement a "log out" in the home page,  design a landing page for which users can log in from, and also the page that they're taken to after logging out.

## REST API Endpoint and Backend Code Review 
After scanning through APIs and relevant backend portions of our software, I did not find any significant faults or errors. When it comes to UCs, the APIs of course will be tying the front end and back ends together. Each UC action will likely, foretelling, need a respective API which will help keep the front and back ends connected/updated with each other.

## Which pages should be associated with each role? 
People with customers roles should be the only people that can order drinks while the people with staff roles is the only people that should see and update recipes, ingredients, and inventory. 

Therefore the following pages should be for a customer role: 
- Order Coffee 
- Pickup Coffee 

Therefore the following pages should be for a staff role: 
- Update Inventory
- Add a Recipe
- Edit Recipe
- Delete Recipe 
- Add Ingredients
- Make Coffee

## Acceptance scenarios
In the first version of Coffeemaker, everyone can see and update recipes, ingredients and inventory. In this version. only specific users(staff) can see and update these things. Customers can only order and pickup coffee. Also in this version, users can create accounts and sign up for the user type(customer or staff). When they try to login, they must input valid username and password or the system will pop out a warning message and decline the login request. If they are done with things, they can logout at any pages and the system will redirect them to the homepage



