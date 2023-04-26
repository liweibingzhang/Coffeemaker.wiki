# Inspection for System Test Plans 
## Are the test ids or test methods unique?
Each of the 12 test cases have unique id, which you used UIUD. 

## Are descriptions, repeatable, specific, and unambiguous?
In the description, please set what you are testing exactly in all of your 12 test cases. It's quite hard to know exactly what you are testing. Instead, I have to make assumptions based on steps and expected results. However, your expected result gives an idea, but I would like it to be clear for all of your test cases as well in your description. In addition, you should also specify the inputs more in your tests cases. For instance, 7th and 11th test cases in the table is good example to go off on when explaining the inputs in your steps. In addition, for all test cases, we should explicity say what type of users you are in the description. 

## Are expected results clearly stated?
In the 1st and 2nd test case, you should specify what's the particular actions that they can take as a particular use. For example, customer can only pickup/order drinks from the homepage. In addition, you should specify what the prompoted message say in test case, which ensures that we are meeting the exact expected results. Although you mention what the message should say, I believed that we should be more detailed oriented on what it should say back to the user. In addition, I liked how you described all of your test cases and what a user should expected. In all of your testcase, you should mention what the frontend should look like alongside the output as well. Please specify that you are a customer user or staff user in both the description and expected result as well. 

## Are preconditions defined for each test?
The preconditions for all your test cases are quite clear. However, I believed you have a typo in the preconditions for 2nd to 6th test cases for staff, which should be "Users will checkbox for selecting the type of staff and fill in the text field for the respective inputs." In addition, I liked how you truly defined all of the condiitons that needs to be met. In addition, I liked how you put it at the beginning of the description to ensure that we meet the conditions before starting the tests. 

## Is the test behavior tied to a requirement?
The test cases match to each of the requirement, but maybe you should mention which requirements that you are covering to be more clear to our teammates. In addition, I liked how you was able to cover the subflow as well, which ensures that our program is robusted and well implemented. 

## Does each test accurately verify a specific requirement?
Each test cases accurately verifies a specific requirement and its subflow which ensures that the system is robust and working correctly. 

## Does the test evaluate the right results to know that it passed?
All of the tests evaluate the right results to know that it passed, but to ensure that we are doing the right results, please put what subflow and requirement you are testing in the test case. 

## Do the tests sufficiently cover the requirements? Are more tests needed? 
The tests cases cover the situations for login as a user for custumer/staff, fulling orders as staff, and order/pickup orders. 

## Addressing the Inspection 
To address the "Are descriptions, repeatable, specific, and unambiguous?" section, I added a short description in the Description column of each test that reflects what that test is testing. I also made sure each description explicitly states what type of user is performing the test. I also provided specific data inputs for the user to type in for each test that requires input.

To address the "Are expected results clearly stated?" section, I added specific messages that would be returned by each test case, I also added what the frontend should look like in each test case. I also made sure to say in the expected result what type of user the user should be.

To address the "Are preconditions defined for each test?" section, I fixed the types to properly reflect the required pre conditions for system test 2 to 6.

To address the "Is the test behavior tied to a requirement?" section, I added a section to each system test called "Target:" which tells the reader what specific use case each tests is testing.

To address the "Does the test evaluate the right results to know that it passed?" section, I added what subflow each test is testing  in the description column under the "Target" section. I only added the subflows for tests that test subflows and not main flows.

