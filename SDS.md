## Overview 

***
### Diagrams:
#### [Deployment Diagrams](https://github.com/chenbachar/HelpApp/wiki/Deployment-Diagram)
#### [CRC Cards](https://github.com/chenbachar/HelpApp/wiki/CRC-Cards)
#### [Class/Object Diagrams](https://github.com/chenbachar/HelpApp/wiki/Class-Diagram)
#### [Sequence Diagrams](https://github.com/chenbachar/HelpApp/wiki/Sequence-Diagrams)
***
## [Persistence](https://github.com/chenbachar/HelpApp/wiki/Persistence)

#### Risk management:
|Risk|Severity|Description|Probability|Actions to decrease|System Reaction|
|----|--------|-------------------|-----------|----------------------------|---------------|
|Cannot connect to server|High|The application cannot connect to the server|Medium-Low|No action can be done, we work with google server, thus, we depend on them|Error message.|
|Database is full|High|New volunteer tries to register, but cannot complete the registration process|Low|We will be aware of our free space in the DB beforehand. Therefore, our users won't have to worry about Data space|Error message|
|System can't find volunteers|High|After help request sent, no volunteer has been found|At First: High, Later: Low|Advertising the app|Error message|
|Request solved|Low|The request is still in the system, even tho it's irrelevant.|High|Every volunteer will have to delete the request after the work is done|After certain hours the request will be deleted automatically|
|Hostile users|High|User with bad intentions that uses the application to reach the weak people|Low|Getting feedback from the help seeker|System deletes the hostile user|