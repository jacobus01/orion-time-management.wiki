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

Run the following script on the database:

[up.sql](https://github.com/jacobus01/orion-time-management/blob/master/wiki/up.sql)

Now run the solution
password is 123456
email is in the up script