# account-ms — Account & Transaction Management Microservice

RESTful microservice API built with **Java**, **Spring Boot**, and **MongoDB** for managing account operations and financial transactions.

## Overview

This service exposes endpoints to record, query, and manage account transaction data using a NoSQL document model in MongoDB, following a microservice architecture.

## Tech Stack

- **Language & Framework:** Java, Spring Boot
- **Database:** MongoDB
- **API Style:** RESTful JSON API

## Getting Started (Local Setup)

1. **Clone the repository:**

```bash
git clone [https://github.com/OssCrv/account-ms.git](https://github.com/OssCrv/account-ms.git)
cd account-ms
```

2. **Ensure MongoDB is running:**
Start your local MongoDB instance (or configure a MongoDB connection URI).

3. **Configure application settings:**
Update the MongoDB connection URI and database name in `src/main/resources/application.properties` (or `application.yml`).

4. **Run the application:**

```bash
./mvnw spring-boot:run
```

*(Or run `mvn spring-boot:run` if using a global Maven installation.)*

## Author

**Ossman Carvajal** — [LinkedIn](https://linkedin.com/in/carvajalossman) · `carvajalossman@gmail.com`
