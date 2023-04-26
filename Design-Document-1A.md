# Design Decisions
## Frontend Decisions

### Login as a User(UC10)
User will be presented with two inputs for username and password that are required and must have a length of 1. In addtion to the two inputs, we have two buttons for login and sign up. The sign up button will go to the sign up page. In addition, the login button will redirect to the correct page based on the type of user if CoffeeMaker is given the correct credientials. If the user fails to put any input in the input fileds or presents invalid credientials, a popup will appear when we click on the login button. 

### Creating a User Account(UC8)
For this section please refer to the UC8 wireframe further below in the document, references to specific frames will be formatted as "[Frame #]". To start off UC8, the user will start on the same root page[1] as the UC10 and will select and click the  "Sign Up" button which will take them to the Signup page[2]. From this point, there are multiple flows the user may go these include: Successful creation of a customer account, Successful creation of a staff account, User tries to sign up without filling any required fields, User tries to sign up without filling one or more required fields, User tries to sign up without a username, User tries to sign up with a taken username, and User tries to sign up with an invalid password.

First I will go over the valid flows, which are inclosed in a green box in the wireframe design. If the user fills in every required field with valid information and they choose the "Staff" user type option[3.1], then they are taken to the home page for staff users[3.2]. If they filled every required field and selected the "Customer" user type option[4.1], then they are taken to the home page for customers[4.2]. Both home pages have different available options that are exclusive the specific user type, it was implemented this way to avoid having users over-extend their permissions in the front end. Having users self-identify is not the most secure way of authenticating users but it fits the current requirement of our system, any changes to make it more secure could later serve to fulfill the security audit extra credit.

There are many invalid flows, the red box encloses them in the wireframe design. Frames [2.1x] illustrate the case in which the user completely fails to fill in any required information, this would lead the system to prompt them of their mistake[2.1a], and it would return them to the form with all the fields marked with an asterisk to symbolize their invalidness[2.1b]. Frame [2.2x] illustrates the case of the user failing to fill in one or more fields but not all, this would lead to the same error prompt[2.1a], but then the user would be returned to the form with only the missing fields marked with an asterisk[2.2b].

Frames[2.3x] illustrate the case in which the user fails to provide a username to the form, in this case, they would receive a prompt telling them to provide a user name[2.3a], then they would be returned to the form[2.3b]. Frames[2.4x] illustrate the case in which the user provides a username that is already taken, this is an important thing to validate as the MySQL database will keep track of unique users by their usernames, so we must not allow any duplicates. This case is made to specifically avoid creating duplicates in user objects. If the username is found in the database then the user is prompted by a message[2.4b] and is returned to the form[2.4a]. Lastly, we have a flow that illustrates the case in which a user types in an invalid password in the frames[2.5x].

## Backend Decisions(UC8 and UC10)

This design updates Coffeemaker to support user roles and authentication. Users contain a username and password fields, as well as an overridden method that describes permissions granted to that type of user. Permissions are listed in an Enum, allowing more to be added should they be required. Permission checks happen when an API endpoint is reached. Before performing an action, an endpoint checks if the relevant user has the associated permission.

In the future, users may be associated with other objects, such as orders. Additional methods like getName may be added to help support such functionality.

This design leaves open the possibility to add better security in the future, by replacing some of the fields of the user class with ones required to implement Spring's user authentication system.



# Frontend Design Elements (Static and Dynamic) 

### Login as a User (UC10)
![Login Wireframe](https://user-images.githubusercontent.com/101506659/234639199-4f8ebe17-f69e-43d5-8f7f-bbd85f23e744.png)



### Create Account (UC8)
![TP-CreateUser-Wireframe](https://user-images.githubusercontent.com/101506659/234639225-8058fb85-7bb5-4724-a3e7-2f6389bc23c1.png)


# Backend Design Elements (Static Design and Dynamic Design)
## Old UML Diagram 
![UML-For-Adding-New-Ingredients](https://user-images.githubusercontent.com/101506659/234639354-d0ad13ea-cdf3-4f19-820a-626f8bf2ef1b.png)


## UML Diagram for Login and Account Creation (UC8 and UC10)
![StaticDesignIteration1](https://user-images.githubusercontent.com/101506659/234639384-96de39b4-5461-4397-97e1-831a5c130254.png)


Changes:
* Added CoffeemakerUser abstract class in models.
* Added CoffeemakerCustomer and CoffeemakerStaff classes in models.
* Added Permissions Enum in models.
* Added APIUserController class in controllers.
* Added UserService in services.
* Added UserRepository in repositories.

These additions allow for user authentication to fit in smoothly with the existing design. They will also allow for proper security implementations to be slotted in without complete refactoring. A new user account is made using the makeUser API endpoint. When that user logs in, they are given a session ID that is valid until that account logs out. With each API request made, this session ID is sent. If it is valid for that user, we then check if that user has permission to use that endpoint with the hasPermission method. It will be easy to add this to each endpoint, and adding more permissions should they be needed will be easy. By default, it is assumed that a user does not have a permission unless stated otherwise, so adding permissions does not risk forgetting to implement them on all users.

As of now, some of these methods/steps may remain unused until we fully implement them when we do a security audit.

Note: A different implementation of comparing session IDs (other than equals) should be used in the future to prevent timing attacks.

## Sequence Diagram for Login (UC10)
![](https://github.ncsu.edu/engr-csc326-spring2023/csc326-TP-213-2/blob/main/images/TP-CreateUser-SequenceDiagram.png)
![Sequence Diagram](https://media.github.ncsu.edu/user/28474/files/b8608f2c-4e32-4852-a1d4-3f52c3515587)

For the login, APIUserController will receive the login request from the frontend and use user.getUsername to get name from CoffeemakerUser. And it will find the CoffeemakerUser in UserRepository. If UserService.findByName returns null which means the user doesn't exist in the repository, it will fail in ResponseEntity. After making sure the name exists, it will check whether the password in the frontend is equal to the password in the DB. If it is equal, user can login successfully. If not, it will fail in ResponseEntity.

## Sequence Diagram for Account Creation (UC8)
![TP-CreateUser-SequenceDiagram1](https://user-images.githubusercontent.com/101506659/234639590-e12cfb6d-fe27-4377-b57e-c636e8f27c60.png)


This diagram illustrates the case in which a user attempts to create a new account in the database. It begins with the frontend making a call to the APIUserController class' makeUser() method, this will create a temporary CoffeeMakerUser object using the JSON inputs from the frontend. After we create this temporary user object we must check if there already exists a user with that username in the system, if that's the case then we cannot create the new user as that would cause a duplicate to exist in the system. To perform this check we will make a call to UserService's findByName(name) method, this will then extend to the UserRepository.findOne() method which will either return a NULL object if no matching user exists or the actual user that matches the new proposed user. If we do not get back null then we must send a ResponseEntity to the frontend that says the user could not be made and the temporary object gets thrown out. If no matching user exists in the UserRepository, we can then save the new user into the repository, allowing us to have a permanent version of the user in the system for as long as we allow. Finally, at the end of adding a new user, we will send a ResponseEntity to the frontend that states that the creation was successful. 

# REST API Endpoints Design (UC8 and UC10) 

**New API Endpoints for Account Creation and Login**

***  

## Endpoints:
* Name: makeUser(String name, String password)
* CRUD Type: POST 
* Route: /api/v1/user
* Description: Used to create a new user
* Data Details:

Example Input: If we want to make a user with the following info
```
{
  'username': 'joe',
  'password': 'mama',
  'type': Staff 
}
```
Returned Output: We'd expect the following output
```
{
  'Status': 'success',
  'message': [HEX SESSION ID]
}
```
Failure Statuses:
400: User type is invalid
409: Username is already taken
***
* Name: loginUser(String name, String password)
* CRUD Type: GET
* Route: /api/v1/user/login
* Description: Used to login a user into the program
* Data Details:

Example Input: If we want to login a user with the following info
```
{
  'name': 'joe',
  'password': 'mama',
}
```
Returned Output: We'd expect the following output
```
{
  'Status': 'success',
  'message': [HEX SESSION ID]
}
```
Failure Statuses:
404: User with username not found.
401: Password is incorrect.
***
* Name: logoutUser(String name, String sessionid)
* CRUD Type: GET
* Route: /api/v1/user/logout
* Description: Used to log a user out
* Data Details:

Example Input: If we want to log out a user
```
{
  'username': 'joe',
  'sessionid": [HEX SESSION ID]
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
401: Session ID is incorrect or invalid.

## Technical Changes and Reflections
* Our original wireframe for creating new users included fields for the first and last names of any users created, we decided not to collect that data as we went with a simpler username and password setup. This was to limit the amount of personal data collected by the system.
* We also did not implement any specifications for passwords, this was due to time constraints and our desire to finish the implementation quickly.

Overall, we kept most of the pivotal aspects of our design intact for the eventual implementation. Our exclusion of extra details was done in order to speed up development and put more focus on the essential components of our final system. These changes were minor and did not impact the actual interaction between the front end and back end, hence our system is quite similar to our design.