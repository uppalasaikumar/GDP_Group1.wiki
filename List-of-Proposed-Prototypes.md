## Functional Prototypes

As per the client requirements, we need to create a pull list for students and designers. The pull list needs to be accessed from the database.
1. We will be creating a pull list tab in the navigation bar whereby clicking it we get an option to select it for student or designers. 
2. In designer pull list we can add rows.
3. After adding a row we need to select 
* Production/play title
* Performer name
* Character name
* Clothing item
* color
* size
* notes
4. All the items in the rows are drop-downs as the client need them are drop-downs. we pull the data from the database for these drop-downs.

5. When designer logs in he/her only have the permission to create the designer pull list by clicking on the "Add Row" button.

6. when student organizer logs in he/her do not have the permission to create the pull list. They can just use the pull list created by the designer and if they found an item on the pull list, they need to check the box beside it.

7. By this, the designer can check for the Pull list and if the item is not checked in the list, they can assign under design. 

## Working Prototype 1:

### Save the part of HTML as PDF 

1. As it is difficult to carry desktop to the storage area to find costumes, we need to take the hard copy of the Pull list. 

2. In performers tab and measurements tab we need to have a "Save as PDF" feature for the Pull list and measurement form.

3. we can make this feature by JavaScript using "jspdf" library.

4. we are creating a working prototype of how we can implement the feature in the project.

### ScreenShot of the web-page taking user Information: 

![costume design](https://user-images.githubusercontent.com/31738776/42115093-3e394288-7bb7-11e8-8a35-f7b4f33f27c4.PNG)

### ScreenShot of PDF file generated: 

![costumedesignpdf](https://user-images.githubusercontent.com/31738776/42115095-408e334a-7bb7-11e8-9514-3ae51060a486.PNG)



