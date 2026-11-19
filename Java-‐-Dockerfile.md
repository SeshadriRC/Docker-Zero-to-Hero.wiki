```
my-java-project/
├── pom.xml
├── src/
│   └── main/
│       └── java/
│           └── Application.java
└── Dockerfile
```

Step 1: Build the Java application using Maven

```
mvn clean package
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

Good question. In this Dockerfile, **the Java application is NOT built inside Docker.** It is assumed that the JAR file has already been built before running `docker build`.

The build happens in your local machine or CI/CD pipeline (Jenkins/GitLab).

### **1. Application build process**

For example, assume you have a Java project with the following structure:

```
my-java-project/
├── pom.xml
├── src/
│   └── main/
│       └── java/
│           └── Application.java
└── Dockerfile
```

**Step 1: Build the Java application using Maven**

```
mvn clean package
```

Maven compiles the source code, runs tests (unless skipped), and generates a JAR file.

For example:

```
target/myapp.jar
```

**Step 2: Copy the generated JAR**

```
cp target/myapp.jar app.jar
```

**Step 3: Build Docker image**

```
docker build -t java-app:v1 .
```

Docker copies the existing `app.jar` into the image.

**Step 4: Run the container**

```
docker run -d -p 8080:8080 java-app:v1
```

### **2. Complete workflow**

<img width="1147" height="631" alt="image" src="https://github.com/user-attachments/assets/a5678f8e-e877-4dff-87bd-38b08810c683" />



### **3. How this happens in a CI/CD pipeline**

In a typical GitLab/Jenkins pipeline:

1. Checkout source code from Git.
2. Build the application using Maven.
3. Generate the JAR file.
4. Build the Docker image using the Dockerfile.
5. Push the image to a container registry.
6. Deploy the image to Kubernetes/OpenShift.

**Remember this difference for interviews:**

- Single-stage Dockerfile using JRE: Application is built outside Docker.
- Multi-stage Dockerfile using Maven + Temurin: Application is built inside Docker during the image build process.

Both approaches are valid in real-world DevOps projects.