## Mongo--no sql
Mongo is create for blogs, articles, and content
*Mongo has collections (not tables) and documents ( not rows)
not "record" -> "document"

reference folder, mongo cheatsheet, mongo commands

terminal commands: 
* mongod --dbpath=/path/to/some/folder
* mongo to get in
* show dbs

* use {db}

* show collections (shows all stuff)

* db.{collection name}.find(); 
* db.players.find().pretty(); //makes nicer looking json
* db.players.find({name:"Ben"}); //should return ben

* db.players.remove({}) //deletes whole players database
* db.dropDatabase(); //drops the name of the database you are in




