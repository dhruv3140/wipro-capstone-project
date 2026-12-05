FROM maven:3.8-eclipse-temurin-11 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn -q -DskipTests package
FROM eclipse-temurin:11-jre
COPY --from=build /app/target/*.jar /app.jar
CMD ["java","-Xmx300m","-jar","/app.jar"]
