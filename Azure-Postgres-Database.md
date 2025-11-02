# Create Azure Postgres Database
- Go to Azure Portal
- Create a resource (select Azure database for Postgres SQL)
> * Select Azure subscription 1
> * Select Resource Group (currently fenicsWeb)
> * Enter Server Name (Currently bookstore-db)
> * Select Region West Germany (preferably the same region as API and Web App)
> * Select Postgres version (currently 17)
> * Workload type: Dev/test
> * **Important** Administrator login and password, required later for setup
> * **Important for development in Networking section**, check the checkbox Allow public access from any Azure service within Azure to this server and Add current Client IP Address, this will give you access to connect to Database from local machine while development. For Production it is not required
> * Review and Create
# Create a table for the new database
- Login remotely from your local machine using psql (install first if required), run psql "--host=bookstore-db.postgres.database.azure.com" "--port=5432" "--dbname=postgres" "--username=&lt;selected Administrator login&gt;" "--set=sslmode=require", where host is the URL of database, port is default 5432 and dbname default is postgres, the user name is the selected administrator entered while creating the resource.
- It will prompt the password, enter the password set while creating resource
- `\dt;` to list the tables 
- Create a table `CREATE DATABASE bookstore;` and `\q` to quit
- next login use the newly created table name as dbname, psql "--host=bookstore-db.postgres.database.azure.com" "--port=5432" "--dbname=bookstore" "--username=&lt;selected Administrator login&gt;" "--set=sslmode=require"
# Test the database from local machine
- Modify the `DATABASE_URL` with the new data '"postgresql://&lt;login name&gt;:&lt;password&gt;@&lt;azure-databse-endpoint&gt;:5432/&lt;dbname&gt;?schema=public"'
- run `npm run migrate` and `npm run seed`

For reference check https://www.youtube.com/watch?v=tsPckxpwv4U&t=336s
 