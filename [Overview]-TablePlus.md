# Main Link

https://tableplus.com/

# What is TablePlus?

It is a fast and simple app (tool) to connect with your database (working with both remote/production and local databases)

<img width="598" alt="Screenshot 2023-09-09 at 3 59 25 PM" src="https://github.com/UTDallasEPICS/GDYO/assets/55064969/2e7f1b93-6d83-480b-bfdd-5d309fba0106">

# Add new database connection

1. Click on the `+` button

2. Choose the connection type that you want (PostgreSQL, MySQL, ...)

<img width="493" alt="Screenshot 2023-09-09 at 4 01 25 PM" src="https://github.com/UTDallasEPICS/GDYO/assets/55064969/1b04aa10-faa4-46b5-b6c8-cc2b31576a67">

3. Enter any name you want for the connection

4. Then, fill out User, Password, and Database fields. These pieces of information can be found in the `docker-compose.yml` file.

Example:

```
version: "3.8"

services:
  db:
    image: postgres
    restart: always
    ports:
      - 5432:5432
    environment:
      POSTGRES_DB: gdyo <- Here
      POSTGRES_USER: gdyo <- Here
      POSTGRES_PASSWORD: gdyo <- Here
    volumes:
      - postgres-volume:/var/lib/postgresql/data

volumes:
  postgres-volume:
```