## Functional Requirements
### UC8
Something that would make this requirement better is the addition of what actual criterion a "valid" input for each field would satisfy. So far it only has to be "non-empty". At the minimum, there should be a note in the requirement that acknowledges that duplicate usernames are not allowed in the system. Something else that is missing in this requirement is a note on what measures ar being taken to have data privacy, such as password hashing, and any security and safety considerations that is to be had regarding this requirement. If there are none, we should justify why they aren't present. That being said, this requirement has a good basis for design and system tests, it just needs some more detail.

### UC9
This requirement did a good job of explicitly stating the difference in how this use case would flow according to each user type. A major problem with this requirement is that the main flow is incorrect, it seems to be the same as UC10, this must be updated to accurately reflect this requirement. Besides this, the requirement is sufficient in every other area and after fixing the main flow it can be a good basis for design and system tests. The precondition is also wrong and should be that the user is already logged in.

### UC10
This requirement is well done and does not seem to be missing any crucial information, even the specific outputs for each alternate flow is listed, which is good for robustness. This test is a good basis for design and system tests, and it is a verifiable requirement in terms of testing in the backend and front end.

### UC11
This requirement is also well written and contains the correct information relevant to it. An area of improve meant would be the Data Format section as it seems incomplete or is very vague, please review with the team to figure out what the exact format would be. This test works well in design and testing.

### UC12
This requirement is sufficient in all sections except for the Data Format section, it has the same issue as UC11 and requires a more explicit and specific format to be displayed. This requirement can be tested properly and reflect actual functionality.

## NonFunctional Requirments
Almost all of the nonfunctional requirements are satisfactory except for "Program must run the same way upon start up", this requirement is a bit vague and should be expanded upon to better explain what is meant and required by this requirement.


## General Feedback
All Functional requirements are missing sections on Security and safety considerations, and data privacy requirements. While not every functional requirement requires specific data privacy requirements we should make mention why that is the case. None of the requirements conflict with the others and there is a good sense of flow between the use cases. An area we can improve on is better explaining the differences between the user types, specifically, we should say what each user type cannot do and why, in other words as a level of rationale to these decisions that may seem obvious but should be documented nonetheless. We should also add notes to each use case that affects the other use cases, for example, UC10 should be successful before UC11 and Uc12 can be run.

## Addressing the Feedback V1 (Mathew Chanda) 
In the following changes would be, I added data format for valid data in UC8. In addition, I have also added the option to make it secure if we have time for creating an account. For UC9, I have updated the requirements with the main flow and acceptance scenarios. I believed what caused this issue of showing UC10 on UC9 page was that we simply resued the same page for UC10 page wiki, and we might've forgot to change it. In addition, for UC11, I have added a data format that's more clear of what we print back to the user via ([Username] has fulfill the order of [orderID] at MM/DD/YYYY HH:MM:SS ). In addition, UC12 explains the data format as [CustomerId] has picked up the following order id of [OrderId]. 

However, I'm unsure what you mean with security and safety considerations. I felt that the only places for secruity and safety would be in the login which I explained about how we secure the password. In addition, I will also added that UC 11 and 12 use case should be only accessed by authenticaed user as acceptance scenario. 

What we meant for "Program must run the same way upon start up" is that the program must start in the same way for all devices that want to run the CoffeeMaker System. However, I explained it more in the non-functional requirement. 

In addition for the feedback of "An area we can improve on is better explaining the differences between the user types, specifically, we should say what each user type cannot do and why, in other words as a level of rationale to these decisions that may seem obvious but should be documented nonetheless," I have mention this in the requirement wiki which states the types of users and its limitations. 

Also, I finally added a section for which preqiesistes use cases needs to be completed to start this use case. 


