# Dependencies
Required dependencies before building KaleWithFriends:
* Java 1.6 SDK or greater
* Play! Framework version 2.3.7

## Instructions
Install required dependencies on development computer.
Clone, fork, or download KaleWithFriends repository.
Open a terminal and navigate to the KaleWithFriends project directory.
To Test the dependencies and KaleWithFriends, type
```
activator test
```
After a successful test, you are now able to run the application. To run the application, type
```
activator run
```
This will start the application and the web server. Open a Internet browser and navigate to "http://localhost:9000". The site may take a short while to load as Play! will compile the Java and Scala files.  If everything was built correctly, you will see the main page.

#Deployment
The easiest way to deploy KaleWithFriends onto the web is to use Heroku's application services. To begin, create an account with Heroku and install the Heroku Toolbelt.

To begin deploying the application, open a terminal and navigate to the project's root directory. Type
```
heroku create
```
This will create a branch that Heroku will reference during deployment.

Type ``` git push heroku master``` and the project will be uploaded to Heroku's application services. The upload will take some time depending on the size of the project and your Internet speed. Upon successful upload, you should see ```remote: Verifying deploy... done.``` To go to the deployed website, type ```heroku open```.