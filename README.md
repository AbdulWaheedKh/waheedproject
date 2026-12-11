# OneCable Backend

A Java/Spring Boot REST backend for a cable-service management application. The code is organized into controller, manager/service, repository, and entity layers.

## Technology

- Java 11
- Spring Boot 2.5.3
- Spring Data JPA and Hibernate
- MySQL
- Spring HATEOAS
- Springdoc/OpenAPI
- Spring Boot Actuator
- Maven; packaged as a WAR

## Functional areas

The inspected code includes domain areas for accounts, areas, employees, operators, packages, profiles, roles, and access rights.

## API examples

The application configuration uses port `8081` and context path `/oneCable`.

| Method | Path | Purpose |
|---|---|---|
| POST | `/oneCable/accounts/authenticate` | Account authentication |
| GET | `/oneCable/areaResource/getAllAreas` | Retrieve areas |
| POST | `/oneCable/areaResource/createNewArea` | Create an area |

Confirm the exact request/response DTOs in the source before integrating a client.

## Run locally

1. Install JDK 11 and Maven.
2. Create a local MySQL database.
3. Supply database settings through environment variables or an untracked local configuration file.
4. Run `mvn spring-boot:run` or build the WAR with `mvn clean package`.

## Security and maintenance

This repository needs security remediation before public demonstration or production use. The review identified committed database credentials and unsafe authentication/password handling, with potential exposure through logging or entity serialization. Rotate any credentials that were ever committed, remove secrets from the current tree and Git history, use a modern password encoder, return dedicated response DTOs, and avoid logging passwords or sensitive account data.

## Related project

The Angular client is maintained separately in [OneCable](https://github.com/AbdulWaheedKh/OneCable).

## Status

Legacy application sample; not production-ready without the security and dependency upgrades described above.