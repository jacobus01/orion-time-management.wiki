Orion time management consists of 2 repositories:
* orion-time-management
* [orion-time-management-ng](https://github.com/jacobus01/orion-time-management-ng)

To keep things simple and in one place, all documentation will be provided in this wiki

orion-time-management is the .Net Core solution providing all back end functionality as well as a Web API.
orion-time-management-ng is the Angular 9 Single Page Application front end.

clone both repositories into a folder structure as follow:

* myReposituries
     * orion-time-management
     * orion-time-management-ng

## Requirements
* Visual Studio 2019 Community or better
* Visual Studio Code
* Node.js LTS version higher than 5
* MS Sql Server 2016 Express or higher

# Angular

Open a command prompt in Adminstrator

navigate to your orion-time-management-ng folder

run the following command:

`npm install`

Do not install any other peer dependencies

`ng serve`

this should compile and run the frontend

in your browser, open http://localhost:4200

you should see the login screen

try logging in

you should see the spinner and the toaster telling you there is an error

this is because we still need to start the .net core api

# Entity Framework Core

Open the .net core solution in Visual studio 2019

Build the solution

Make sure all packages are restored

in Orion.Web.Api
 - in appsettings.json
 - find the connectionstring "Server=localhost;Database=Orion;Trusted_Connection=True;"
 - change it to your connectionstring but do not change the connectionstring's name or the database's name

in Orion.DAL.EF
 - in model/db/orioncontext.cs
 - find the connectionstring "Server=localhost;Database=Orion;Trusted_Connection=True;"
 - change it to your connectionstring but do not change the connectionstring's name or the database's name

Open your package manager console

Switch to project Orion.DAL.EF

Run: `update-database`
(migrations are already enabled)

You should now have a Orion Database

Now run the solution
password is 123456
email is admin@admin.com