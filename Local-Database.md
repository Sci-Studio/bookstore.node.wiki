# Local Database for Development
- For development purposes dummy database runs on docker
- To create one run `sudo docker run --name pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=bookstore -p 5432:5432 -d postgres:16`
- After Creating it run `sudo docker ps`, you should see a postgres image running on docker on port 5432
- you start to stop the image by running `sudo docker start pg` or `sudo docker stop pg`
- to test it run run the scripts from project `npm run generate` and `npm run migrate`
- for feeding it with data, try to run the seed script `npm run seed`