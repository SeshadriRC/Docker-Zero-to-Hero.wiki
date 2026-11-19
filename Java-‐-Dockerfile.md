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

## Java Multistage

```
# Stage 1: Build the application
FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

# Stage 2: Run the application
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

Interview point: Multi-stage builds allow us to build Java applications using Maven in the first stage and run them using a lightweight JRE image in the second stage. This reduces the final Docker image size and avoids including Maven and build dependencies in the production container.


**Why separately copied**

```
COPY pom.xml .
COPY src ./src
```

<html>
<body>
<!--StartFragment--><div><div></div><div><div><p><span>In a multi-stage Dockerfile, we copy </span><code><span>pom.xml</span></code><span> and </span><code><span>src</span></code><span> separately mainly to </span><span><span><strong>improve Docker build caching and avoid unnecessary Maven dependency downloads.</strong></span></span></p><p><span>Consider this:</span></p><div><pre dir="ltr"><code>FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src

RUN mvn clean package -DskipTests</code></pre></div><h3><span><strong>Why copy them separately?</strong></span></h3><p><span><span><strong>1. </strong></span><code><span>COPY pom.xml .</span></code></span></p><ul><li><div><div><p><span>Copies only the Maven configuration file.</span></p></div></div></li><li><div><div><p><code><span>pom.xml</span></code><span> contains project dependencies and build configurations.</span></p></div></div></li><li><div><div><p><span>Maven downloads the required dependencies.</span></p></div></div></li></ul><p><span><span><strong>2. </strong></span><code><span>RUN mvn dependency:go-offline</span></code></span></p><ul><li><div><div><p><span>Downloads project dependencies in advance.</span></p></div></div></li><li><div><div><p><span>Docker caches this layer if </span><code><span>pom.xml</span></code><span> remains unchanged.</span></p></div></div></li></ul><p><span><span><strong>3. </strong></span><code><span>COPY src ./src</span></code></span></p><ul><li><div><div><p><span>Copies Java source code into the container.</span></p></div></div></li><li><div><div><p><span>If developers modify Java code, Docker can reuse the previously cached Maven dependency layer.</span></p></div></div></li></ul><p><span><span><strong>4. </strong></span><code><span>RUN mvn clean package</span></code></span></p><ul><li><div><div><p><span>Compiles Java source code.</span></p></div></div></li><li><div><div><p><span>Runs tests (unless skipped).</span></p></div></div></li><li><div><div><p><span>Generates the JAR file.</span></p></div></div></li></ul><h3><span><strong>Example scenario</strong></span></h3><div><div>
Scenario | What happens?
-- | --
Only Java source code changes | Docker reuses the dependency download layer
pom.xml changes | Docker downloads dependencies again
No changes | Docker can reuse cached build layers

</div></div><h3><span><strong>Interview answer</strong></span></h3><p><span>"We copy pom.xml separately before copying the source code to optimize Docker layer caching. Since dependencies are defined in pom.xml, Docker can reuse the dependency download layer when only the application source code changes. This reduces build time in CI/CD pipelines."</span></p></div></div></div><div></div><!--EndFragment-->
</body>
</html>

---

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