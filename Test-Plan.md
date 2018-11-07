# Test Plan

## Costume Designing
## Last updated: 10/26/2018

----

### Introduction

The test plan is created to communicate the test approach to the members of the team. It includes the objectives, scope, schedule and approach.  This document will clearly identify what are the test deliverable's and what is considered in and out of scope. We have some functionalities which are in progress, we need to complete them first and then test them.

### References

Include here (at minimum) links to:

* [Project Charter](https://github.com/S530489/GDP_Group1/wiki/Project-Charter)
* [Functional Requirements List](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List)
* [Problem Statement](https://github.com/S530489/GDP_Group1/wiki/Problem-Statement)

### Features

#### To be tested

The data in this table is for a fictional project; replace it with stuff from yours! 
For the feature description, think more at the level of a use case/user story.
A functional requirement may be associated with more than one feature!
Delete this paragraph after you have filled this table in

| Feature description | List of functional requirements | 
| ------------------- | ------------------------------- |
| Login | FR 1,2,3,8,9,17,18 |
| CRUD(create/read/update/delete) operations | FR 4,5  | 
| Create event | FR 6,7,10,19,24 |
| Send mail | FR 14 |
| Designer pull list | FR 11,13,23 |
| Performer information for performers | FR 12,21 |

#### Not to be tested

There should be very few (if anything) in this table.  
This is reserved for things that cannot be tested for some reason. 
When you have completed this table, delete this paragraph.

| Feature description | List of functional requirements | Rationale |
| ------------------- | ------------------------------- | --------- |
| The system SHOULD provide a measurement chart to the performers to know the sizes of the costume. | FR 16 | Cannot be verified; its just a display of measurement chart |
| Search any play by month | FR 20 | Cannot be verified; requires correct format of mm/dd/yyyy  |
| displays the list of projects with pictures/text. | FR 19 | Cannot be verified; just displays the pictures for projects  |


### Approach

#### Tools

* Selenium
* Mocha
* Chai

#### Methods

* Unit testing (Mocha, Chai)
* UI (Selenium)

### Test Deliverables

#### Login

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 1      | System allows only the designer to sign up if the user enters all the fields| UI (selenium) | | |
| FR 1      | System rejects the designer registration if the user doesn't enter all the fields| UI (selenium) | | |
| FR 2      | System accepts the designer's correct login credentials | Unit | | |
| FR 2      | System rejects the designer with incorrect password | Unit | | |
| FR 2      | System accepts the designer's correct login credentials and redirect to the performer information page | UI (selenium) | | |
| FR 3      | System allows the student organizers to sign in by giving valid user id given by the designer | UI (selenium) | | |
| FR 3      | System allows the student organizers to sign in by giving valid user id given by the password | UI (selenium) | | |
| FR 3      | System rejects the student organizers to sign in if the user id or password is incorrect | UI (selenium) | | |
| FR 3      | System authenticates the student organizers who sign in with valid user name and password  | Unit | | |
| FR 8      | System shall allow the designer to give access codes to the student organizers  | Unit | | |
| FR 9      | System rejects the login access to the performers.  | Unit | | |
| FR 17     | System allows the forgot password option only for the registered users. | UI (selenium) | | |
| FR 18     | System accepts all the logged in users sign out from the webpage. | UI (selenium) | | |

#### CRUD(create/read/update/delete) operations for performers

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 4       | System accepts the authenticated designer to review the measurements | UI (selenium) | | |
| FR 5      |  System accepts the designer to create the measurements only with numeric values | Unit | | |
| FR 5      |  System rejects the designer to create the measurements if they are not numeric | Unit | | |
| FR 4       | System accepts the authenticated student organizer to review the measurements | UI (selenium) | | |
| FR 4       | System rejects the designer to update measurements if the access code doesn't match | UI (selenium) | | |
| FR 4       | System accepts the designer to update measurements if the access code matches | UI (selenium) | | |
| FR 5      |  System accepts the student organizers to create the measurements only with numeric values | Unit | | |
| FR 5      |  System rejects the student organizers to create the measurements if they are not numeric | Unit | | |
| FR 5      |  System accepts the student organizers to delete the performer by showing an alert message | UI (selenium) | | |

#### Create event
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 7       | System accepts the designer to create an event by giving the event name, date | UI (selenium) | | |
| FR 7       | System rejects the designer to create an event if the event date and the name is not filled | UI (selenium) | | |
| FR 7       | System allows the designer to create an event by giving the event name, date | Unit | | |
| FR 10       | System accepts the student organizers to create an event by giving the event name and date| UI (selenium) | | |
| FR 24       | Provide instructions to get into the designers office in contact page of designer | UI (selenium) | | |

#### Send mail
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 14       | System mails the personal info form to the performers who gives the valid email id| UI (Selenium) | | |
| FR 14       | System do not send a mail of personal info form to the performers if the mail id is not correct | UI (Selenium) | | |
| FR 14       | System does not sent mail the personal info form to the performers if the net connection fails | Unit | | |

#### Designer pull list
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 11       | System accepts to add a row in designer pull list only if all the fields are filled | UI (selenium) | | |
| FR 13       | System allows the designer to assign the material to a role by selecting the material from the drop down list based on the play and the designed costume | Unit | | |
| FR 11       | System rejects to add a row in designer pull list if any of the fields are empty | UI (selenium) | | |
| FR 23       | System provide a list for the student organizers to check off the items from the designers pull list | Unit | | |

#### Performer information
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 12       | System accepts the designer to upload a photo of performer with a size limit | Unit | | |
| FR 12       | System rejects the designer to upload a photo of performer if there is no file to upload | UI (selenium) | | |
| FR 21       | System accepts the designer/student organizers to take all the body measurements separately(top & bottom) | Unit | | |
| FR 21       | System rejects the designer/student organizers take the body measurements separately if they are not in numeric form or in special characters | Unit | | |