# multiple-db-data-fetcher

## Overview

`multiple-db-data-fetcher` is a Spring Boot application designed to continuously connect to multiple databases (MySQL, MSSQL, PostgreSQL), fetch data from their tables in parallel, publish the data to Kafka topics, and delete the records after publishing to prevent duplicate fetching. This solution is ideal for real-time data pipeline scenarios where multiple heterogeneous databases are involved.

## Features

- Connects to multiple database types: MySQL, MSSQL, PostgreSQL.
- Parallel fetching of data from configured tables.
- Publishes fetched records to configurable Kafka topics.
- Deletes records from source tables after publishing to avoid duplicates.
- Easy configuration and extension for additional databases/tables.

## Technologies Used

- **Spring Boot**
- **JDBC**
- **Kafka**
- **MySQL, MSSQL, PostgreSQL drivers**

## Getting Started

### Prerequisites

- Java 11+
- Maven
- Access credentials for MySQL, MSSQL, PostgreSQL databases.
- Running Kafka broker with accessible topic(s).

### Configuration

Edit `application.yml` (or `application.properties`) to specify database connections and Kafka details. Example configuration:

```yaml
spring:
  datasource:
    mysql:
      url: jdbc:mysql://localhost:3306/db_name
      username: user
      password: pass
      driver-class-name: com.mysql.cj.jdbc.Driver
    mssql:
      url: jdbc:sqlserver://localhost:1433;databaseName=db_name
      username: user
      password: pass
      driver-class-name: com.microsoft.sqlserver.jdbc.SQLServerDriver
    postgres:
      url: jdbc:postgresql://localhost:5432/db_name
      username: user
      password: pass
      driver-class-name: org.postgresql.Driver

kafka:
  bootstrap-servers: localhost:9092
  topic: my-data-topic
```

Specify which tables to monitor in your code or configuration as needed.

### Build & Run

```sh
# Build the project
mvn clean install

# Run the application
java -jar target/multiple-db-data-fetcher.jar
```

Or use Maven:

```sh
mvn spring-boot:run
```

## How it Works

1. The application initializes connections to all configured databases.
2. For each target table, a worker fetches unprocessed data in parallel.
3. Fetched data is published to the Kafka topic.
4. On successful publish, the corresponding rows in the table are deleted.

## Contributing

Contributions are welcome! Please fork the repository and create a pull request for any feature or fix.

## License

This project is licensed under the MIT License.

## Contact

For issues or feature requests, please open an issue in the GitHub repository.
