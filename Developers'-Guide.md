# Developers' Guide
The developer's guide details how to setup, test, and run CoffeeMaker.

## Import CoffeeMaker into Eclipse Workspace
If you cloned your repository on the command line, you'll need to add a reference to the repository in Eclipse by adding a local repository in the Git Repositories view.

If you cloned your repository using eGit, the repository will be listed in the Git Repositories view.

In the Git Repositories view, select the Refresh button in the top level tool bar. This will update the Eclipse view of the repositories as updated on your file system.

YOU MUST DO THE FOLLOWING EXACTLY OR YOUR PROJECT WON'T LAUNCH IN A BROWSER!

To import your project:

Right click in the Package Explorer and select Import... > Maven > Existing Maven Projects.
Browse to your repository location
Select /CoffeeMaker/pom.xml
Click Finish
Give your workspace time to build. If you run into issues with your project building, you may want to shut down Eclipse, delete the .m2 directory in your user directory and restart Eclipse with a fresh Maven setup.

## CoffeeMaker Properties
In order for CoffeeMaker to be connected with your database, you must setup a properties file. To do this, copy CoffeeMaker/src/main/resources/application.yml.template to CoffeeMaker/src/main/resources/application.yml and add in your database credentials. Do not rename the file or it will break the gitignore setup

## Run CoffeeMaker on Tomcat
To run CoffeeMaker:

Right-click on CoffeeMaker in Eclipse
Select Run As -> Maven Build...
In the "Goals" field, type spring-boot:run
Click "Apply"
Click "Run"
If you see an error message like:

[ERROR] No compiler is provided in this environment. Perhaps you are running on a JRE rather than a JDK?

make sure that you add a JDK to your Eclipse workspace: Window -> Preferences -> Java -> Installed JREs -> Remove the JRE selected and click Add -> Standard VM -> JRE Home -> Browse to where your JDK is located (for me, C:\Program Files\Java\jdk1.8.0_181) -> Click Finish -> Click the check next to the JDK -> click "Apply and Close". Then, try running again. Note that you do not need to keep entering the Maven goal; you can just do "Run As -> Maven Build" and Eclipse will remember what you did last

Alternatively, you can also right-click on the project and select Run As > Java Application, and then select CoffeeMakerApplication.

Once the server is running, open a browser window and go to https://localhost:8080/ where you will see a login screen with a sign up option!

## Setting up a User
There are two types of users in CoffeeMaker, staff and customer, both of which have to login to access their respective functionalities. To set up a user account, simply click the sign up button on the login/start page and enter the prompted information (username, password, and user type) which will then create your account.

## Run Tests
You can run all of the tests at once by right clicking on the src/test/java folder and selecting Run As > JUnit or you can run the tests by type by selecting each package and then selecting Run as > JUnit Test.

If tests seem to fail for no reason, drop your database (through MySQL Workbench or similar) and rerun.

## Run CheckStyle
CoffeeMaker has been set up with the CSC Checkstyle configuration in src/test/resources/reporting/csc_checkstyle.xml. The requirement for the @author tag has been removed, so you can update your local Checkstyle to use the updated configuration file in your CoffeeMaker project.

## Run Maven Build
Maven is set up to run locally so you can start testing what the build will look like on Github Actions. The goals are clean test checkstyle:checkstyle.

The Tomcat application server is started/stopped as part of the build. Do NOT have a local instance of Tomcat running, or you'll receive errors during the build.

If you don't want to use Eclipse, you can also run CoffeeMaker in development mode directly from the command line. To run the main CoffeeMaker server, run mvn spring-boot:run. Note that to run any of these, you'll need to have Maven on your path. If you do not, instructions are available [here](https://maven.apache.org/install.html).

## Push to GitHub
After the initial configuration is complete and your CoffeeMaker is working locally, one team member should push the project to [GitHub](http://github.ncsu.edu/). Ensure that the project structure is correct.

## Share Project
The other team members should now clone the repository and import CoffeeMaker to their workspace by following the instructions starting with "Import CoffeeMaker into Eclipse Workspace", above. Don't forget to import as a Maven project and set up your database properties!

## CoffeeMaker REST API Information
When developing API endpoints, it can be helpful to test them outside of Spring in order to make sure you have the JSON structure right. [Postman](https://www.postman.com/) is the preferred tool for this. Here's how you can use it (note, this is not relevant right away, but may come in help during 1B when you're developing).

Make a GET request to /login and grab the _csrf token from the hidden input at the top of the Login form

Make a POST request to /login with the _csrf token from above and a valid username + password. Add these as key/value pairs and set the body type to x-www-form-urlencoded: 

Make any requests to API resources (/api/v1/**). You do not need to supply a username and password for these requests -- Spring will keep track of the session and authenticate automatically as long as you remain in the current session.

(Optionally) make a POST request to /logout with the CSRF token when you're done.

## Test Naming Conventions
Unit tests must have Test in their name. *Test or Test* are valid names. This will ensure that unit tests are run via the surefire plugin.

## Date/Time Handling in CoffeeMaker
In CoffeeMaker, we used a long which was representative of the number of seconds that had passed since January 1st, 1970 to handle dates/times that orders were placed.

