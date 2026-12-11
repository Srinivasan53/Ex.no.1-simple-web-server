## Ex 01 - Simple Web Server using Spring Boot
**Name: SRINIVASAN S** 

**Reg No: 212224220105** 

## AIM:
To develop a Simple Web Server using Spring Boot that can handle basic HTTP requests and return appropriate responses through RESTful endpoints.

## ALGORITHM:
1. **Start a New Spring Boot Project:**
   - Use Spring Initializr (`https://start.spring.io/`) or VS Code Spring Boot Extension.
   - Select dependencies: **Spring Web** (along with DevTools / Lombok if needed).
2. **Create the Main Application Class:**
   - This class contains the `main()` method with `@SpringBootApplication` annotation to bootstrap the application.
3. **Create a Controller Class:**
   - Create a class annotated with `@RestController`.
   - Define HTTP request handler methods using `@GetMapping`, `@PostMapping`, etc.
4. **Write Endpoint Methods:**
   - Inside the controller, define a method for handling GET requests (e.g., return `"Hello, Spring Boot"` when `/hello` is accessed).
5. **Configure Server Port:**
   - Set `server.port=8081` in `application.properties`.
6. **Run the Application:**
   - Run the application in VS Code or via the command line (`.\mvnw.cmd spring-boot:run`).
7. **Test the Endpoint:**
   - Open a web browser or Postman and visit:
     `http://localhost:8081/hello`
   - Verify the output (`Hello, Spring Boot`).
8. **Stop the Server:**
   - Stop the Spring Boot server once testing is complete.

## Program

```text
demo/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── DemoApplication.java
│       │       └── HelloController.java
│       └── resources/
│           └── application.properties
└── pom.xml
```

### pom.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>4.2.1-SNAPSHOT</version>
		<relativePath/>
	</parent>
	<groupId>com.example</groupId>
	<artifactId>demo</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>demo</name>
	<properties>
		<java.version>25</java.version>
	</properties>
	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-devtools</artifactId>
			<scope>runtime</scope>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.projectlombok</groupId>
			<artifactId>lombok</artifactId>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>
	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>
</project>
```

### DemoApplication.java
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}

}
```

### HelloController.java
```java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/hello")
    public String sayHello() {
        return "Hello, Spring Boot";
    }
}
```

### application.properties
```properties
spring.application.name=demo
server.port=8081
```

## Output:
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/54007eca-34c8-4e4d-94b2-ddc1858857ca" />
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/7084bc73-4335-44da-9cde-46bd13793b48" />


## Result:
Thus, a simple web server was successfully developed using Spring Boot in VS Code. The application ran on port 8081, handled a GET request through the `/hello` REST endpoint, and returned the response `"Hello, Spring Boot"`.
