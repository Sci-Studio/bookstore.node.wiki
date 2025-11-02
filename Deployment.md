# Deploy to Azure
- Go to Azure Portal (login first)
- Create a resource (Azure Web App)
> * Select Azure subscription 1
> * Select Resource Group (currently fenicsWeb)
> * Enter Web App Name (currently bookstore-api)
> * Publish Code
> * Runtime stack: Node 20 LTS
> * Operating System: Linux
> * Region: West Europe (preferably same region as database and front end app)
> * Linux Plan (will be selected automatically, currently ASP-fenicsWeb)
> * Review And Create
- Build Project Locally
> * At your local machine build the project by running `npm run build`
> * Create a zip file `zip -r api.zip dist package.json node_modules prisma` where `-r` flag for recursively, `api-zip` is the name of zip file, dist is build location as well as other files
> * Go to resource at Azure Portal
> * At left hand side, Deployment -> Deployment Center , Source: Publish Files and select the zip file just created and press Save.
> * Once Saved, the app should restart, try refresh then check  https://bookstore-api.azurewebsites.net/books
> * If it does not deploy properly, check the logs, Overview -> Logs -> view Log stream and check the errors to debug.
- Setup Environment variables
> * Go to Settings -> Environment Variables, add 2 env variables , `DATABASE_URL` value should be the '"postgresql://&lt;login name&gt;:&lt;password&gt;@&lt;azure-databse-endpoint&gt;:5432/&lt;dbname&gt;?schema=public"' and PORT value equal to 8080.