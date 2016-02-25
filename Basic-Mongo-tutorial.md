In Mongo the notion of traditional **table** of in database is represented by **collection** 
Few basic things about mongo:

1. MongoDB use DATABASE_NAME is used to create database. The command will create a new database, if it doesn't exist otherwise it will return the existing database.

2. So to use a database in  mongo you would type use<database name> as the first thing in your terminal. You can type ```show dbs;``` to see the list of databases.

3. To see the list of tables i.e collections in a database, do this:
```show collections;```

4. I find this link to be pretty useful for basic mongo queries: https://blog.codecentric.de/files/2012/12/MongoDB-CheatSheet-v1_0.pdf

5. To talk to mongo from python you will be using the MongoClient libray from the pymongo module. This is basically an
api that allows one to talk to talk to a mongo instance.
Mongo Client: http://api.mongodb.org/python/current/tutorial.html
