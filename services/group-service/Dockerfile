# Build stage
FROM maven:3.9.9-eclipse-temurin-21 AS build

WORKDIR /app

# COPY pom.xml pom.xml
COPY services/group-service/pom.xml services/group-service/pom.xml
COPY services/group-service/src services/group-service/src

RUN mvn -f services/group-service/pom.xml clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /app/services/group-service/target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
