# Hello World Maven Web Application

## Requirements
- Java 21
- Maven 3.9+ (the project has been tested conceptually against Java 21; run the build in your environment)

## Build WAR
```bash
mvn clean package
```
The WAR is generated at `target/hello-world.war`.

## Run locally with Docker
```bash
docker build -t hello-world-web:1.0 .
docker run --rm -p 8080:8080 hello-world-web:1.0
```
Open `http://localhost:8080/` and `http://localhost:8080/hello`.

The project uses the Servlet 6 / Jakarta namespace and is intended for Tomcat 10.1.
