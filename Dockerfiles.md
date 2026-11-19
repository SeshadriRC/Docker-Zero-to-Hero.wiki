```
my-java-project/
├── pom.xml
├── src/
│   └── main/
│       └── java/
│           └── Application.java
└── Dockerfile
```

## Java single stage

```
# Use Eclipse Temurin Java 17 base image
FROM eclipse-temurin:17-jdk

# Set working directory
WORKDIR /app

# Copy Java application JAR
COPY app.jar app.jar

# Expose application port
EXPOSE 8080

# Start Java application
CMD ["java", "-jar", "app.jar"]
```