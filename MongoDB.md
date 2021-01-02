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
> Install the Xcode command-line tools by running the following command in your macOS Terminal: __xcode-select --install__
* Install Homebrew
> Install brew using the official Home-brew installation instructions: _https://brew.sh/#install_
* Tap the MongoDB Homebrew Tap:
> Run the following command in your macOS Terminal:
> _brew tap mongodb/brew_
* Installing MongoDB 4.4 Community Edition:
1. Verify that your system meets all the installation prerequisites by running the following command in your macOS Terminal: _brew tap | grep mongodb_
1. To install MongoDB, run the following command in your macOS Terminal application: _brew install mongodb-community@4.4_

***
* Run MongoDB Community Edition
1. To run MongoDB (i.e. the mongod process) as a macOS service, issue the following:
_brew services start mongodb-community@4.4_

2. To stop a mongod running as a macOS service, use the following command as needed:
_brew services stop mongodb-community@4.4_
***

For more details on MongoDB installation see the following link: 
>https://docs.mongodb.com/manual/administration/install-community/

