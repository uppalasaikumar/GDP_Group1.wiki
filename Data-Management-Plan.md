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

## Summary:

We need to store the information related to designers and organizers along with the encrypted password and access code for each user. The main part of the project is to store the data related to performers. We store the personal information of the performer along with medication and general measurements and the measurements that were taken by the designer.

By storing the information of designers and organizers we can provide the login and sign up functionality along with the access permissions. By storing the performer information and measurements information, we can filter the same data in different fields that give flexibility to the designers. We store the information related to plays/Events that gives makes the dashboard showing event information with deadlines.


   
ER diagram: 
![er-diagram - page 1](https://user-images.githubusercontent.com/31740161/41988030-8d0b39c4-7a00-11e8-97b7-44f7be85cb74.png)

## Summary of ER Diagram: 
As a part of the first Iteration, we divide the data into 6 entities. They are DesignerPullList, GeneralMeasurement, MeasurementsDesignerForm, Performer, Project, Event.


