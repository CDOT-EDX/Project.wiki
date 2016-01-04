"Conditionals" database was created by using Mongodb [(here is the manual)](https://docs.mongodb.org/manual/)
Database scheme consists of two collections "Students" and "Slides". 
There is two options to access mongodb : 
  1. [Robomongo](http://robomongo.org/) - is a shell-centric cross-platform open source MongoDB management tool (i.e. Admin GUI)
  2. On the same system where the MongoDB is running, open a terminal window and run the mongo shell with the following command `mongo`

From the current server dump two collections "Students" and "Slides" 
  1. Run mongo with `mongo` command
  2. Choose edxapp database `use edxapp`
  3. Dump Students collection `mongodump -d edxapp -c students`
  4. Dump Slides collection `mongodump -d edxapp -c slides`
  * Step 3 and 4 create a dump of the collections named students and slides from the database test in a dump/ subdirectory of the current working directory.
  5. copy dump/ directory to edx mongo on your new server
  6. Restore collections with `mongorestore dump/`

Now when you have your database set up you can modify slides collection. 
For the "Conditionals" to work all slides that have quizzes or instrument interaction should be added to Slides collection 
Example of the document scheme(Snap 6 Slide 7-11, Spot the Anomaly 2): 
  `{
    "_id" : "95b9bd91ba4f4834a2bba7b46947ac82",
    "quiz" : [ 
        {
            "id" : "0",
            "weight" : "25"
        }
    ],
    "pattern" : [ 
        {
            "id" : "2",
            "weight" : "75"
        }
    ]
}`
Where pattern id is the instrument index. If pattern id = -1 it means that to get full marks(weight) user should click a button "Flight Control Correction Required" as we have in Spot the Anomaly 3  
