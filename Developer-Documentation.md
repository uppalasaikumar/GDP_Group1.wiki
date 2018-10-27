## **Contents**:  
1. [Tools/services used](https://github.com/S530489/GDP_Group1/wiki/Developer-Documentation/#tools)  
2. [Directions to set up a development environment](https://github.com/S530489/GDP_Group1/wiki/Developer-Documentation/#setupenvi)  
3. [Directions to run the code for testing](https://github.com/S530489/GDP_Group1/wiki/Developer-Documentation/#runcode)

## **Prerequisites**
Following must be downloaded, installed, and configured according to the product directions: 

1. Node.js and npm 
2. Git version control system
3. [A firebase account](https://github.com/S530489/GDP_Group1/wiki/Connection-to-Firebase) 
  
<a id="tools"></a>
## **Tools/services used**
It is a costume designing app that uses the following:
- **Node.js platform**: It is an open source, cross-platform that provides a run-time environment for developing server-side and networking applications. These applications are written in JavaScript.
- **Express web framework**: It is a fast, unopinionated, minimalist web framework that is used to create web applications on Node.js platform.
- **EJS templating engine**: It is used to combine data and a template to produce HTML.
- **MVC design pattern**: It specifies that an application consist of a data model, presentation information, control information and each of these are separated into different objects.
- **Lodash for JavaScript object iteration and manipulation**: A modern JavaScript utility library delivering modularity, performance.  
- **Nodemailer**: It is a module for node.js to send the mails.
- **jQuery library**: It takes a lot of common tasks that require many lines of JavaScript code to accomplish, and wraps them into methods that you can call with a single line of code. It also does DOM manipulation.
- **BootStrap framework**: It is the most popular HTML, CSS, and JavaScript framework for developing responsive websites.
- **Winston logger**:  It is a universal logging library with support for multiple transports that stores your logs.
- **Firebase**: It is a Backend-as-a-Service(BaaS) which is a real-time database which provides a flexible, expression-based rules and uses a web socket to connect to an app.  

**Tools used for editing and building the code**:  
- **MS Visual Code**: It includes support for debugging, embedded Git control, syntax highlighting, intelligent code completion. 
- **MS Command Panel/ GitBash terminal**: Used for running the commands that makes the application run. It supports the Linux commands.

<a id="setupenvi"></a>
## **Directions to setup environment**
Follow the below steps to run the costume designing web application:

1. Clone this repository to your local machine or just download the zip folder. If Windows, 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Right-click on parent folder and select:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - git clone https://github.com/S530489/GDP_Group1.git  

2. Install dependencies as needed before running the app  
Run npm install to install all the dependencies in the package.json file once before you begin and as new dependencies are added.

```
> npm install
```  
3. Open a command window in your new project folder. Install nodemon globally to enable live updates.

```
> npm install -g nodemon
```

4. Open a command window and type the following command to install nodemailer so that send emails from your computer.  

```
> npm install nodemailer
```

<a id="runcode"></a>
## **Directions to run the code for testing**  
1. Run the app  
In Windows, right-click on the project folder and "Open Command Window Here as Administrator". At the prompt, type nodemon app to start the server.  (CTRL-C to stop.)

```
> nodemon app.js
```
Open your browser to the location displayed, e.g. http://localhost:8081/  

**The structure of application**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - app.js - starting point for the application that loads everything and begins listening for events.   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Seed data/ - seed data loaded each time the application starts  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - models/ - schema descriptions for custom data types  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - routes/ - route definitions for the API  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - views/ - EJS - embedded JavaScript and HTML used to create dynamic pages  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - test/ - test filer for testing the UI and unit test  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - public/ - has the components that can be used in the whole application like images


 
 