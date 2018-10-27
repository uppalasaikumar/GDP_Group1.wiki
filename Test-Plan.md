# Test Plan

## Costume Designing
## Last updated: 10/26/2018

----

### Introduction

Describe the purpose of this document, the summary of the goals of this plan, and any constraints you may be facing in the implementation of this test plan

### References

Include here (at minimum) links to:

* Project description/summary/charter : https://github.com/S530489/GDP_Group1/wiki/Project-Charter
* Functional Requirements Documentation : https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List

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
| Performer information | FR 12,21 |

#### Not to be tested

There should be very few (if anything) in this table.  
This is reserved for things that cannot be tested for some reason. 
When you have completed this table, delete this paragraph.

| Feature description | List of functional requirements | Rationale |
| ------------------- | ------------------------------- | --------- |
| Provide Costume Progress to the student managers and designer | FR 25 | Cannot be verified; requires frequent updates  |
| Allow designer to enter rental information | FR 15 | Cannot be verified; requires additional navigation tab |
| Search any play by month | FR 20 | Cannot be verified; requires correct format of mm/dd/yyyy  |


### Approach

#### Tools

* List
* your
* tools
* here (with links if necessary)

#### Methods

* Unit testing (which tools)
* Other kinds of testing

### Test Deliverables

For this, you may group things by functional requirements or features; whichever is the most logical for you.
You do not need to fill out who is responsible for each test at this time.  
As you complete a test (either unit or not), include a link to the test file that 

#### Login

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 1      | Allow only the designer to sign up | UI (selenium) | | |
| FR 2      | System accept designer login credentials | Unit | | |
| FR 3      | Allow the student organizers to sign in  | UI (selenium) | | |
| FR 8      | Allow the designer to give access codes to the student organizers  | UI (selenium) | | |
| FR 9      | Don't allow login access to the performers.  | UI (selenium) | | |
| FR 17      | Create forget password option in login page  | UI (selenium) | | |
| FR 18      | Allow the designer to sign out | UI (selenium) | | |

#### CRUD(create/read/update/delete) operations

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 4       | Allow the designer to create/read/update/delete the measurements | UI (selenium) | | |
| FR 5      |  Allow the student organizers to create/read/update/delete the measurements | UI (selenium) | | |

#### Create event
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 6       | Allow the designer/student organizers to create an event | UI (selenium) | | |
| FR 7       | Allow the designer/student organizers to create an event | UI (selenium) | | |
| FR 10       | Allow the designer/student organizers to create an event | UI (selenium) | | |
| FR 19       | Allow the designer/student organizers to create an event | UI (selenium) | | |
| FR 24       | Allow the designer/student organizers to create an event | UI (selenium) | | |

#### Send mail
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 14       | Mail the personal info form to the performers | UI (selenium) | | |

#### Designer pull list
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 11       | Provide a designer pull list | UI (selenium) | | |
| FR 13       | Allow the designer to assign the material to a role by selecting the material from the drop down list based on the play and the designed costume | UI (selenium) | | |
| FR 23       | Provide a list for the student organizers to check off the items from the designers pull list | UI (selenium) | | |

#### Performer information
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 12       | Allow the designer to upload a photo of performer while taking measurements | UI (selenium) | | |
| FR 21       | Allow the designer/student organizers to take body measurements separately(top & bottom) | UI (selenium) | | |