Iteration 1
Prototype 1 done using moqups

![prototype1](https://user-images.githubusercontent.com/31738776/41791908-d022e24e-761c-11e8-87b1-ffefdd961885.PNG)
![prototype2](https://user-images.githubusercontent.com/31738776/41791912-d6f6c14e-761c-11e8-97b9-a823f23dde04.PNG)
![prototype3](https://user-images.githubusercontent.com/31738776/41791921-dd6365d2-761c-11e8-9d64-79ef47bb00e7.PNG)
![prototype4](https://user-images.githubusercontent.com/31738776/41791923-de160eee-761c-11e8-8cc4-9af09a71e4b8.PNG)
![prototype5](https://user-images.githubusercontent.com/31738776/41791925-e0419d1e-761c-11e8-8203-ea3c3e6686c1.PNG)


Prototype 2 done using moqups:


![home page prototype 2](https://user-images.githubusercontent.com/31738776/41792130-6fb9a144-761d-11e8-8968-35f9c9ebdabb.PNG)
![login page prototype 2](https://user-images.githubusercontent.com/31738776/41792132-713bbe58-761d-11e8-815b-75cc9fd8c5c2.PNG)
![newperformer page 2 prototype 2](https://user-images.githubusercontent.com/31738776/41792134-72ba588e-761d-11e8-9572-53040c284e43.PNG)
![newperformer prototype 2](https://user-images.githubusercontent.com/31738776/41792139-76f6142e-761d-11e8-894b-b84daec18556.PNG)
![performer list prototype 2](https://user-images.githubusercontent.com/31738776/41792142-7a051066-761d-11e8-9021-55b740d8121e.PNG)
![project info page prototype 2](https://user-images.githubusercontent.com/31738776/41792146-7b352584-761d-11e8-9069-3f6016e6148b.PNG)
![projects page prototype 2](https://user-images.githubusercontent.com/31738776/41792147-7c74e830-761d-11e8-8078-e04f4216c18b.PNG)

Iteration 2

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



