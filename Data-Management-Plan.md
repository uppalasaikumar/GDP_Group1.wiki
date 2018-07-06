### Iteration 1

1.  We need to store the Sign-Up information of the student organizers which includes.
    * User Name
    * Password which is encrypted
    * Acess code 
    * Mail ID
    * Address
    * Contact Number
    * Profile Picture

2.  We need to store the Access information which gives permissions based on the Access code.
    * Access codes
    * User Id

3.  There should be a table that contains performer Info which includes personal information and medication information
    * Name of the performer
    * Character Name
    * Age
    * Mail ID
    * Address
    * Contact Number
    * Sample pictures
    * Notes about Allergies
    * Height
    * color(Hair, Eye) 
    * Corrective Eye wear
    * Notes for medication
    * Any suggestions

4. There should be a table that contains the information about the performer which includes his/her general measurements.
  
    * Chest
    * Waist
    * Sleeve 
    * Hip
    * InSeam
    * OutSeam
    * Shoe Size
    * Head 
    * Neck
    * Full girth
    * Full hip
    * Half girth
    * Armscye


5.  There should be a table that contains the list of information for Pull List and Shop Pull List.
     
    * Production/Play title
    * Performer Name
    * Character Name 
    * Clothing Item
    * Color
    * Size
    * Notes
    * Flag Box : This is True/False based upon the input from the organizers(Shop Pull list)

## Summary of Data we store:

We need to store the information related to designers and organizers along with the encrypted password and access code for each user. The main part of the project is to store the data related to performers. We store the personal information of the performer along with medication and general measurements and the measurements that were taken by the designer.we are using non-relational database(NoSql) with 6 collections that include EmployeeInfo, MeasuremetInfo, EventInfo, LoginInfo, PerformerInfo. These 6 collections provide all functionalities that are required for the project. our project repository consists of Seed data which contains all 6 collections which can be used in implemetation process.


## Mapping of Functional Requirements to data:

1. By storing the information of designers and organizers we can provide the login and sign up functionality along with the access permissions. 
2. By storing the performer information and measurements information, we can filter the same data in different fields that give flexibility to the designers. 
3.  We store the information related to plays/Events that makes the dashboard showing event information with deadlines.
4. The collecting the information of the performer we will provide the drop-down functionality in the designer pull list page.

## Steps to load test data in to database:

1. Start the Mongo server and open mongo shell.

2. Create the database<br/>
   Example command : use GDP1_testdata

3. Create the collections in the database using the following command.<br/>
   Example command : db.createCollection('EmployeeInfo')

4. Insert the JSON data in the new collections by using the following command.<br/>
   command:  db.EmployeeInfo.insertMany() #Insert complete data set in the brackets.

5. To view, the collections use the following command <br/>
    Exmaple command : db.getCollection('EmployeeInfo').find().pretty()

### Link to MongoDB documentation showing CRUD operations: [https://docs.mongodb.com/manual/crud/](https://docs.mongodb.com/manual/crud/)
    
## Pic showing the EmployeeInfo collection<br/>
![capture](https://user-images.githubusercontent.com/31738776/42363384-164cd496-80bd-11e8-93fd-a12caae8c155.PNG)


## we are not using relational database. The below is just for reference which is part of our initial plan.
## ER diagram: 
![er-diagram - page 1](https://user-images.githubusercontent.com/31708244/42253032-6996396c-7f05-11e8-93c9-3a31e85c9498.png)

## Summary of ER Diagram: 
As a part of the first Iteration, we divide the data into 6 entities. They are DesignerPullList, GeneralMeasurement, MeasurementsDesignerForm, Performer, Project, Event.
The Performer entity consists of all personal information related to the performer including medication information such as allergies and suggestion notes. The General measurements entity consists of all information measures of the performer, whereas measurementsDesignerform consists of all precise measurements taken by the designers. From these three entities, the designer will make the pull list and the data is stored in DesignerPullList entity. The event consists of all information related to upcoming events/plays. All the relations between the entities are shown in the ER-Diagram.

