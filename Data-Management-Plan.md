### Iteration 1

1.  We need to store the Sign-Up information which includes.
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
  
    * cheast
    * Waist
    * Sleeve 
    * Hip
    * InSeam
    * OutSeam
    * Shoe Size
    * Head

5.  There should be a table that contains the list of information for Pull List and Shop Pull List.
     
    * Production/Play title
    * Performer Name
    * Character Name 
    * Clothing Item
    * Color
    * Size
    * Notes
    * Flag Box : This is True/False based upon the input from the organizers(Shop Pull list)

6. There should be a table that contains all the information regarding the measurements. This information is entered by the designer.

    * Complete Body measurements 

## Summary of Data we store:

We need to store the information related to designers and organizers along with the encrypted password and access code for each user. The main part of the project is to store the data related to performers. We store the personal information of the performer along with medication and general measurements and the measurements that were taken by the designer.

## Mapping of Functional Requirements to data:

1. By storing the information of designers and organizers we can provide the login and sign up functionality along with the access permissions. 
2. By storing the performer information and measurements information, we can filter the same data in different fields that give flexibility to the designers. 
3.  We store the information related to plays/Events that makes the dashboard showing event information with deadlines.
4. The collecting the information of the performer we will provide the drop-down functionality in the designer pull list page.

## ER diagram: 
![er-diagram](https://user-images.githubusercontent.com/31708244/42072155-b78fbac4-7b24-11e8-9c4f-fed5cc688144.jpeg)

## Summary of ER Diagram: 
As a part of the first Iteration, we divide the data into 6 entities. They are DesignerPullList, GeneralMeasurement, MeasurementsDesignerForm, Performer, Project, Event.
The Performer entity consists of all personal information related to the performer including medication information such as allergies and suggestion notes. The General measurements entity consists of all information measures of the performer, whereas measurementsDesignerform consists of all precise measurements taken by the designers. From these three entities, the designer will make the pull list and the data is stored in DesignerPullList entity. The event consists of all information related to upcoming events/plays. All the relations between the entities are shown in the ER-Diagram.

