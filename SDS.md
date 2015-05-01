## Overview 
_The purpose of this document is to view the architecture of our system, and the interaction between the user and the system.
We will go over our software components and will check their use in our software product._

|#|Capability|Priority|Description|Risk|
|----|--------|-------------------|-----------|---------------------|
|1|Registration (volunteer)|High|Every volunteer will have to create an account to use the application|There is no control over who will be registered and what are their true intentions|
|2|Login (volunteer)|High|Every volunteer who posses an account, would be able to login and connect to our server (based on his personal details; username & password.|Everyone can login once they have a username and password.|
|3|Help Request (Help seeker)|High|Every person who needs help can open a request and input contact information and case details||
|4|'Volunteering status'|High|Every volunteer will be able to change his status whether is available for volunteering or not.|Once the volunteer status is on "Available" he will continue to receive messages until he will change his status back to "Not Available".|
|5|Closing a request (volunteer)|Medium-Low|After volunteering process, a volunteer will have the option of closing the request - Marking it as "Closed".|If not implemented - request will stay at the database, using its free space. Moreover, the help seeker will keep getting calls even tho the request is irrelevant.|
|6|Deleting a user (stop using our service)|Medium-Low|In case a volunteer would like to stop using our service, he will be able to delete his user from our database|If not implemented - there will be users in our database with no purpose.|


***
### Diagrams:

#### [Deployment Diagrams](https://github.com/chenbachar/HelpApp/wiki/Deployment-Diagram)
_A diagram that describes the hardware of our product._

#### [CRC Cards](https://github.com/chenbachar/HelpApp/wiki/CRC-Cards)
_Class-responsibility-collaboration cards that was created after the 'brainstorming meeting' and will show how our product is going to be designed._

#### [Class/Object Diagrams](https://github.com/chenbachar/HelpApp/wiki/Class-Diagram)
_A first look into the product code, including which classes will be used, what are their features and attributes._

#### [Sequence Diagrams](https://github.com/chenbachar/HelpApp/wiki/Sequence-Diagrams)
_Sequence diagram is an interaction diagram that shows how processes operate with one another and what is their order. In other words, it describes the process of requesting for help in our application._

#### [Persistence](https://github.com/chenbachar/HelpApp/wiki/Persistence)
_Description on how the data will be stored in the database._

***

#### Risk management:
|Risk|Severity|Description|Probability|Actions to decrease|System Reaction|
|----|--------|-------------------|-----------|----------------------------|---------------|
|Cannot connect to server|High|The application cannot connect to the server|Medium-Low|No action can be done, we work with google server, thus, we depend on them|Error message.|
|Database is full|High|New volunteer tries to register, but cannot complete the registration process|Low|We will be aware of our free space in the DB beforehand. Therefore, our users won't have to worry about Data space|Error message|
|System can't find volunteers|High|After help request sent, no volunteer has been found|At First: High, Later: Low|Advertising the app|Error message|
|Request solved|Low|The request is still in the system, even tho it's irrelevant.|High|Every volunteer will have to delete the request after the work is done|After certain hours the request will be deleted automatically|
|Hostile users|High|User with bad intentions that uses the application to reach the weak people|Low|Getting feedback from the help seeker|System deletes the hostile user|

***
#### [User Manual](https://github.com/chenbachar/HelpApp/wiki/User-Manual)
_A technical communication document intended to give assistance to people using our system and product._