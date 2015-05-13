# Dependencies
Required dependencies before building KaleWithFriends:
* Java 1.6 SDK or greater
* Play! Framework version 2.3.7
* PostgreSQL 9.3.6

## Building and Testing
Install required dependencies on development computer.

Clone, fork, or download KaleWithFriends repository.

Open a terminal and login to the PostgreSQL database manager with ```psql```.

Once logged in, type ```create database kale_with_friends;```
This will create the database necessary for KaleWithFriends.
Type ```\q``` to exit the database manager.

Next, navigate to the KaleWithFriends project directory.

To test the dependencies and KaleWithFriends, type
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

#Overview of Project
KaleWithFriends follows the MVC design paradigm using the Play! framework.

##Model
The primary models in KaleWithFriends are ```Farmer```, ```Market```, ```TimedIngredient```, and ```Recipe```. ```Farmer``` contains information on each individual farmer, such as name, location, and their stock of ingredients. Each farmer can also be associated to a farmer's market. ```TimedIngredient``` is the model that defines each individual ingredient a farmer can have. ```TimedIngredient``` also contains information on the freshness of the produce by the use of ```start``` and ```end``` dates. The ```Recipe``` model is used for defining recipes that users can cook using the available ingredients the Farmers can sell. The models can be found in the ```app/models``` folder.

##View
Each page in KaleWithFriends is represented by a view found in the ```app/views``` folder. 

The ```FarmersDashboard``` and ```FarmerProfile``` are profile pages that allows a user to view and edit their preferences, such as their produce. These views uses the ```Farmer``` model to fetch their data.

The ```AvailableNow``` page lists all current fresh produce that can be bought from a farmer. ```AvailiableNow``` uses a combination of the ```Ingredient```, ```Market```, and ```Farmer``` models to generate the view.

The ```Cookbook``` and ```MealPlanner``` pages lists all the recipes stored in KaleWithFriends. ```Recipe``` and ```TimedIngredient``` models are referenced to generate these views.

##Controller
The controller contains the ```Application``` class that controls all information passing for KaleWithFriends. Each view has a method that instructs the application on what to do as information is passed between different views. ```Application``` can be found in the ```app/controllers``` folder.

In addition to the ```Application``` class, there is a ```routes``` file located in the ```conf``` folder. The ```routes``` file describes what method to use in ```Application``` as a new page is being rendered. 

##Assets
The ```app/assets``` folder contains utility classes that help support the application. In particular, ```Timestamp``` is a static class that allows the developer to easily create calendar objects for a specific date. ```IngredientsToRecipe``` is also an abstract class that allows the application to fetch all the recipes that can be made currently with the given ingredients.