
# Microservices Platform

A Spring Boot microservices project using:

- Java 21
- Spring Boot 4.2.1
- Maven
- Docker
- Kubernetes
- Helm

Each service is independently buildable and deployable.

Project is designed to be built on modular structure.  But Currently modular build is not implemented.
pom.xml file of root directory is not being used.

## Local Docker Setup

Go to folder platform-services.
Run below command:
docker compose up --build -d

Url for all services:
user-service: http://localhost:8081
group-service: http://localhost:8082
interest-service: http://localhost:8083