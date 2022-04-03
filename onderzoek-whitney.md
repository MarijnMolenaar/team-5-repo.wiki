# Use Mongoose to object model your database.

## What is mongoose ?
Mongoose is a package which helps us interact with MongoDb. It is a javascript layer on topm of MongoDb and in addition adds extra special methods that makes our live easier 

## How to install Mongoose 
In order to install Mongoose you can use the npm installation method that is 

` npm install mongoose `

By creating a  javascript file you can require the mongoose with this code 

`var mongoose  = require( "mongoose")`

In order for mongoose to interact with mongoDb, Mongoose need to be connected to MongoDb  by using this single line of code 




``mongoose.connect("mongodb:localhost/name of your database)``

## Adding data to database  
First a variable containing the data

EXample   

      var matchSchema = new.mongoose.Schema({

      name: String,

      Age : Number,

      Land : String, 

      Pet : String  

      var matches = mongoose.model("matche", matchesSchema);

##  To add data to the database 
  Create a var of the data you want to add to the database 

  Example 

    var joost = new Match({

     name: "Joost"

     Age: 22

     Land : Netherland

     Pet : Dog 

The data is not yet saved yet unless we use the `name,save()` method to save it to the database. With a **callback function** we give two parameters that is the **error &  match**, the **error** is to check if there is any error for example when the code is incorrect or there is no internet connection and the second one is the match we want to return.

      joost.save (function(err, match) {

      if (err){

      console.log("something is wrong");

      } else {

       console.log(" A new match has been added to database");

         console.log(score);`

       } 

      }); 

## Retrieving data from the database 
  In order to retrieve data from the database we need to use the the find method. In this case Match,find({},function(){}).
  We are passing an empty object since we are not looking for any particular match 

     Match.find {} , (function(err, matches) {

     if (err){

     console.log("Oh no ");

     console.log(err);

     } else {

     console.log("all matches shown ");

      console.log(matches);

     }

     });

  To see the result run the matches.js in the terminal 

### Retrieving one or more than one 
To retrieve one or more matches you can use the 

` findOne() method.`

## Deleting data
   To delete data or a match you can use the delteOne() method or deleteMany ({}.

`DeleteOne() `: Delete a specific match or data 

`DeleteMany({})`: delete all data/matches 

## Structuur Model 

Hieronder is de structuur van de model die ik gemaakt heb voor de app. Het was me niet helemaal gelukt met het implementeren. We hadden al de code die we nodig hebben voor het ophalen, verwijderen en updaten van data uit de database met de  await db.collection methode .Telkens als ik probeer de code om te zetten naar mongoose, crasht de app de hele tijd. Ik heb 3 dagen daaraan besteden en de studentenassistanten ook om hulp gevraagd maar nog steeds kwam ik niet eruit. 

![image](https://user-images.githubusercontent.com/90154152/161449418-d14ddffa-e561-44be-a92a-3ee572f67bfe.png)








