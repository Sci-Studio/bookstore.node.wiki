# Local Database for Development
- For development purposes dummy database runs on docker
- To create one run `sudo docker run --name pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=bookstore -p 5432:5432 -d postgres:16`