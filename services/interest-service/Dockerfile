# Build stage
FROM maven:3.9.9-eclipse-temurin-21 AS build

WORKDIR /app

# COPY pom.xml pom.xml
COPY services/interest-service/pom.xml services/interest-service/pom.xml
COPY services/interest-service/src services/interest-service/src

RUN mvn -f services/interest-service/pom.xml clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /app/services/interest-service/target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
