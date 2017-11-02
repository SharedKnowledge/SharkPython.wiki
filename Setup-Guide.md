## Prerequisites
  - [ ] Install PyCharm or another IDE of your choice (but PyCharm is used in this guide)
  - [ ] Download and install MongoDB, please use [the latest MSI][1] for that 

## Connecting your IDE with MongoDB
  - [ ] Follow [these instructions][3] for setting up MongoDb with IntelliJ/PyCharm
  - [ ] Open your IDE and checkout the project [SharkPython][2]
  - [ ] You can start a local Mongo server with running the mongod.exe (Programs/MongoDB/Server/3.4/bin/mongod.exe)

## Testing and Inspecting the database
  - [ ] Now it's time to run some tests, start with the simple [TestMain class][4] and run it as a Unittest
  - [ ] Now try the [TestMongoDb class][5], which calls some CRUD methods and the [MongoHelper][6]
  - [ ] After successfully running the TestMongoDb class, you can inspect the new created documents semantic_tags and knowledge_base of the local MongoDb database
  - [ ] All tests green? If so, you also run the test in the [TestCommunication class][7]












[1]: https://www.mongodb.org/dl/win32
[2]: https://github.com/SharedKnowledge/SharkPython
[3]: https://adilmca.wordpress.com/2016/02/20/installation-and-configuration-of-jetbrains-ides-for-mongodb/
[4]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/tests/TestMain.py
[5]: https://github.com/SharedKnowledge/SharkPython/blob/master/shark-python/tests/TestMongoDB.py
[6]: https://github.com/SharedKnowledge/SharkPython/blob/aa54e4fb81d29027a4f247f11f64af6950c70a3e/shark-python/MongoHelper.py
[7]: https://github.com/SharedKnowledge/SharkPython/blob/aa54e4fb81d29027a4f247f11f64af6950c70a3e/shark-python/tests/TestCommunication.py