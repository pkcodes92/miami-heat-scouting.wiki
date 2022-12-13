# Miami Heat Scouting Solution Overview

This wiki will go through some of the important aspects of the implementation, and will cover the various architecture at a high level. First, this wiki will outline the necessary tools chosen. 

## Development Technologies

The following development technologies were implemented in the overall solution:

1. .NET 6 - This is the latest version which includes libraries for ASP.NET Core, and .NET Core 3.1 which had been mentioned in the Technical Assessment Word document, has reached end-of-life.
2. Azure SQL - This has been chosen as the database to use for two key reasons:  
a. Azure SQL is an offering of the Azure Portal which allows for the data to be stored in a cloud database  
b. Using Azure SQL, the connection string to the database can be provided upon request to be able to connect to my schema and having the necessary tables to be viewed.  
c. With the use of Azure SQL, the database connection string can be changed as part of the appsettings.Development.json or the appsettings.json file and can be run on the local machine to see all of the endpoints available.