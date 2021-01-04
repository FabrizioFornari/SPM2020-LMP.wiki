In the project the MongoDb database was used for data storage and management.
MongoDB is the database that used in this project document database, which means it stores data in JSON-like documents.

MongoDB is:
* General purpose
* Document-based
* Distributed database 

MongoDB characteristics:
* Rich JSON Documents for describing stored data
* Powerful query language 
* All the power of relational database

As regards its installation of the Community Edition, the various phases will be described below (installation on MacOs System)
Before starting with the procedure we need some prerequisites as:
* Install Xcode Command-Line Tools
> Install the Xcode command-line tools by running the following command in your macOS Terminal:   
  `xcode-select --install`
* Install Homebrew
> Install brew using the official Home-brew installation instructions:   
  `https://brew.sh/#install`
* Tap the MongoDB Homebrew Tap:
> Run the following command in your macOS Terminal:   
 `brew tap mongodb/brew`
* Installing MongoDB 4.4 Community Edition:
1. Verify that your system meets all the installation prerequisites by running the following command in your macOS Terminal:   
`brew tap | grep mongodb`
1. To install MongoDB, run the following command in your macOS Terminal application:   
`brew install mongodb-community@4.4`

***
* Run MongoDB Community Edition
1. To run MongoDB (i.e. the mongod process) as a macOS service, issue the following:   
`brew services start mongodb-community@4.4`

2. To stop a mongod running as a macOS service, use the following command as needed:   
`brew services stop mongodb-community@4.4`
***

For more details on MongoDB installation see the following link: 
>https://docs.mongodb.com/manual/administration/install-community/

