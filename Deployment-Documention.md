# Deployment Documentation
  
## **Requirements for deploying code**:

1. Application working in your local repository.

2. Heroku account
 
* Add scripts in package.json ("scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node app.js"
  },)
* Add engines in package.json ( "engines": {
    "node": "10.x"
  },)
* Add .env file in your project
* Add Procfile file in your project (web: node app.js)

## **Steps followed by a developer to deploy code to production**:
1. Download and install Heroku CLI in your system.

2. Login into your Heroku account or use the command **$ Heroku Login**

3. Create a new app in Heroku account or use the command **$ heroku create**

4. Use **$ git add .** command to add file to your repository.

5. Use **$ git commit -am "Deploy app"** command to commit the files to the your repository.

6. Use **$ git push heroku master** command to push local repository to the heroku remote.

7. Deployment of the application into the heroku is done after this use **$ heroku open** to open the application in heroku server.

## **Heroku Deployment**:

(https://gdpproject01.herokuapp.com/)

