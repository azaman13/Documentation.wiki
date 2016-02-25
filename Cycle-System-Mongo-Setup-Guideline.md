###Cycle Mongo Setup (Read it to know about the system):###

We installed mongo in the cycle machines. The MongoDB version we are using is 2.6.11. We configure the mongo configuration according to the settings mentioned in the ```/p/twitter8/mongodb/mongodb.config``` file. In the config file we specify the database data storage path to be ```/p/twitter8/mongodb/data```.

Once we have mongo installed in the cycle system, we run ***mongod***, the daemon process that start an instance of MongoDB on port 27017. Note, we installed Mongo under Anis Zaman's user space in the cycle system, so that he (as a graduate student) manages the database, insert documents, etc. So if you are to add a collection/table to the mongo database, please get in touch with Anis, he can help you do it. 

_One thing to remember that we are running the **mongod** daemon in cycle2 under anis'(azaman2) user space_
by doing the following:

```cd /p/twitter8/mongodb/``` then run ```run_mongo.sh```

Note: that the mongodb log is located in the /p/twitter8/mongodb/log which contains the mongodb.log file which
may get bigger in size as time goes on. We should periodically(every month may be) just stop the mongodb, delete the 
log file, and run the script run_mongo.sh to spin up the mongo server.


Mongo Client has been installed in the cycle system by Dave; you will have access to our data if you log into any of the
cycle machines and just type mongo from the terminal.


Also, as long as you are within the network of UofR you should be able to directly login or access the mongo database
by doing the following command from your terminal:


```mongo --host cycle2.cs.rochester.edu --port 27017```

For simplicity and usability one can use [Robomongo](https://robomongo.org/) for easier viewing of the data
For Robomongo, the hostname is **cycle2.cs.rochester.edu** and port is the default mongo port **27017**
