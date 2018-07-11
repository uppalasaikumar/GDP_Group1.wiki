<a id="SignIn"></a>Use Case: 1 Sign in
--------------------------------------------------------------------------------------------------------
**Title(Goal)**: Designer sign in to the account to perform the operations like sending forms. <br/>
**Primary Actor**: Designer<br/>
**Scope**: Stephi's office<br/>
**Level**: Primary task<br/>
**Story**: The designer sign in using the admin access credentials ([FR1,2](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr1)) so that she can view the projects, send the measurement form to the performers, give access to the student organizers and also change the password if she forgets it [(FR 4, 8, 14, 17) ](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr4).<br/>

<a id="AccessToOrganizers"></a>Use Case: 2 Access to organizers
-------------------------------------------------------------------------------
**Title(Goal)**: Designer can create organizers by giving them the login credentials. <br/>
**Primary Actor**: Designer<br/>
**Scope**: Stephi's office<br/>
**Level**: Primary task<br/>
**Story**: The designer creates the login credentials for the student organizers who work under her [(FR 8)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr8). By having these credentials the organizers can perform all the CRUD operations on the measurements of the performer [(FR 13, 20, 21, 24, 5 )](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr13).<br/>

**Usecase diagram:**<br>
![accesstoorganizers - page 1](https://user-images.githubusercontent.com/31740161/42186020-a0a090ba-7e10-11e8-986e-be37ca8dad10.png)

<a id="ViewProjects"></a>Use Case: 3 View Projects
-------------------------------------------------------------------------------
**Title(Goal)**: Designer can view the projects and the actors in the play with their respective measurements. <br/>
**Primary Actor**: Designer, Student organizer<br/>
**Scope**: Stephi's office<br/>
**Level**: Sub Function<br/>
**Story**: The designer and the student organizers can access the information of the performers based on the projects once they sign in [(FR 3,19)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr3). The measurements of the individual actors would be displayed and only the required measurements can be selected from the drop down list to design a costume for the play [(FR 13)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr13).<br/>

<a id="TakeMeasurements"></a>Use Case: 4 Take Measurements
-------------------------------------------------------------------------------
**Title(Goal)**: Designer can take the measurements of the performers once they visit their office.<br/>
**Primary Actor**: Designer <br/>
**Scope**: Stephi's office<br/>
**Level**: Sub Function<br/>
**Story**: The designer takes the measurements of a performer when he visits the office [(FR 21)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr21). The performer's costume is designed by the designer based on the role in the play and the measurements by selecting the names from the drop down list so that a designer pull list can be created [(FR 13)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr13).<br/>
**Usecase diagram:**<br>
![takemeaurements - page 1](https://user-images.githubusercontent.com/31740161/42186125-00b73116-7e11-11e8-8b8a-3b482446c44e.png)

<a id="ShopMaterials"></a>Use Case: 5 Shop Materials
-------------------------------------------------------------------------------
**Title(Goal)**: The student organizers starts searching for the material based on the assigned costume by the designer . <br/>
**Primary Actor**: Student Organiser <br/>
**Scope**: Stephi's office<br/>
**Level**: Primary task <br/>
**Story**: The student organizers would have a list for the actors and the materials used for the play along with the respective measurements. They search for the materials based on the sizes assigned [(FR 23) ](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr23). <br/>

<a id="AssignMaterials"></a>Use Case: 6 Assign Materials
-------------------------------------------------------------------------------
**Title(Goal)**: The designer designs the suitable costume for the role and assigns the material for the actors. <br/>
**Primary Actor**: Designer <br/>
**Scope**: Stephi's office<br/>
**Level**: Primary task <br/>
**Story**: The designer assigns the material to a role by selecting the material from the drop down list based on the play and the designed costume. The material is assigned to an actors considering the personal information of the actors like allergic to materials, health issues [(FR 13)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr13). <br/>

<a id="DesignCostume"></a>Use Case: 7 Design costume
-------------------------------------------------------------------------------
**Title(Goal)**: The designer designs the suitable costume for the role like the color combination, the accessories, foot ware and many more. <br/>
**Primary Actor**: Designer <br/>
**Scope**: Stephi's office<br/>
**Level**: Summary <br/>
**Story**:The costume includes the accessories from head to toe [(FR 21)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr21). The designer designs the costume based the role of the performer in the play [(FR 13)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr13). <br/>
**Usecase Diagram:**<br>
![design costume - page 1](https://user-images.githubusercontent.com/31740161/42192541-1b5efa8a-7e2f-11e8-8fad-86d0387f49bd.png)

<a id="ViewProgress"></a>Use Case: 8 View Progress
-------------------------------------------------------------------------------
**Title(Goal)**: The designer and the organizers can view the progress of the costume like is the costume ready or the materials are assigned to the costume. <br/>
**Primary Actor**: Designer, Student organizer<br/>
**Scope**: Stephi's office<br/>
**Level**: Sub function <br/>
**Story**: The designer and the student organizers can view the progress of the costume like tracking it whether the costume designing has started or the materials are assigned or the the costume is ready to deliver to the performer [(FR 25)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr25).<br/>

<a id="FillMeasurementForm"></a>Use Case: 9 Fill Measurement form
-------------------------------------------------------------------------------
**Title(Goal)**: The performer is responsible to fill the personal information form <br/>
**Primary Actor**: Performer<br/>
**Scope**: Stephi's office<br/>
**Level**: Sub function <br/>
**Story**: The performer fills the personal information form that includes the columns like size, allergies, specifications in the materials, health problems and any restrictions to the costume [(FR 16, 6)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#16). <br/>
**Usecase diagram:**<br>
![performer - page 1](https://user-images.githubusercontent.com/31740161/42193057-1de90388-7e32-11e8-8762-8824a5481fcc.png)

<a id="SignOut"></a>Use Case: 10 Sign out
-------------------------------------------------------------------------------
**Title(Goal)**: The designer, organizers can sign out once the task is done <br/>
**Primary Actor**: Designer, Organizer<br/>
**Scope**: Stephi's office<br/>
**Level**: Sub function <br/>
**Story**: The designer and organizers can sign out once the tasks are completed [(FR 18)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr18).<br/>

<a id="CreateEvent"></a>Use Case: 11 Create event
-------------------------------------------------------------------------------
**Title(Goal)**: The designer can create an event <br/>
**Primary Actor**: Designer <br/>
**Scope**: Stephi's office <br/>
**Level**: Primary task <br/>
**Story**: The designer creates an event by giving the information about the event, number of actors and date of the event [(FR 7)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr7).<br/>
**Usecase Diagram:**<br>
![create event - page 1](https://user-images.githubusercontent.com/31740161/42231952-9f823ace-7eb2-11e8-8baf-2c10a6159224.png)

<a id="DesignerPullList"></a>Use Case: 12 Create a Designer Pull List
-------------------------------------------------------------------------------
**Title(Goal)**: The designer can create a designer pull list that have the information about the actor and the role.<br/>
**Primary Actor**: Designer <br/>
**Scope**: Stephi's office <br/>
**Level**: Primary task <br/>
**Story**: The designer creates a designer pull list which includes drop downs for selecting the performers name and its role [(FR 13, 11)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr13). The material is accordingly selected by the designer and once the list is finalized it is given to the student organizers as a shop pull list [(FR 23)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr23).<br/>
**Usecase Diagram:**<br>
![designer pull list](https://user-images.githubusercontent.com/31740161/42186189-400a8dea-7e11-11e8-83db-a0cf68d1ddef.png)


<a id="ShopPullList"></a>Use Case: 13 Check-off items in Shop Pull List
-------------------------------------------------------------------------------
**Title(Goal)**: The student organizers can shop the materials based on the designer pull list created by the designer.<br/>
**Primary Actor**: Student Organizer <br/>
**Scope**: Stephi's office <br/>
**Level**: Primary task <br/>
**Story**: The designers pull list can be accessed by the student organizers. The pull list is given to them with an extra column to check off whether they collected the materials or not [(FR 23)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr23). <br/>

**Usecase diagram:**<br>
![shoppull list - page 1](https://user-images.githubusercontent.com/31740161/42186311-ce12ab40-7e11-11e8-9a31-61dbd7b54695.png)

<a id="UploadPhoto"></a>Use Case: 14 Add a photograph of the performer
-------------------------------------------------------------------------------
**Title(Goal)**: The student organizers and designer can take photograph of the performer to embed it along with measurements.<br/>
**Primary Actor**: Designer, Student Organizer <br/>
**Scope**: Stephi's office <br/>
**Level**: Sub-function <br/>
**Story**: The designer and the student organizers can embed a picture of the performer so that it would be easy while designing the costume rather than imagining the performers who have same names [(FR 12)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr12). <br/>

<a id="RentalInformation"></a>Use Case: 15 Add rental information about a costume
-------------------------------------------------------------------------------
**Title(Goal)**: The designer gives her costumes to customers on rental basis which can be maintained as informaion<br/>
**Primary Actor**: Designer<br/>
**Scope**: Stephi's office <br/>
**Level**: Sub-function <br/>
**Story**: The designer can enter the information of the rented costume by noting the date given, date to be returned and the customer details [(FR 15)](https://github.com/S530489/GDP_Group1/wiki/Functional-Requirements-List/#fr15). <br/>

**Actors:**<br/>
* Designer
* Student organizers
* Performer<br/>

**Activities:**<br/>
* Sign in
* Sending forms to performer
* Access to organizers
* Take measurements 
* View Projects
* Assigning materials
* Shop materials
* Design the costumes
* View Progress
* Fills measurement form
* Create Designer's pull list
* Check-off items in the Shop pull list
* Add photograph of the performer 
* Sign out 


The prototype of Use Case Diagram:
![group1_usecase - page 1](https://user-images.githubusercontent.com/31740161/42106994-7e38d446-7b9b-11e8-8fe1-80e618a818bf.png)

Link to Lucid Chart to edit the use Case Diagram: [Click Here](https://www.lucidchart.com/documents/edit/941bf0fb-c194-48a9-ae9f-3e02fa18655b/0)
