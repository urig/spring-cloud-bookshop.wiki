## Exercise 4 - Eureka

### Eureka Server

1. Browse to https://start.spring.io/ .
2. Enter artifact name `eureka-server`.
3. Choose `Web` and `Eureka Server` as dependencies.
4. Download the project and extract it to the working folder.
5. Import to STS as Maven project.
6. Annotate `EurakaServerApplication` with `@EnableEurekaServer`.
7. In `application.settings` set:
    ```
    spring.application.name = eureka-server
    eureka.name = eureka-server
    server.port = 8761 
    ```
8. Run as Spring Boot app.
9. Browse to http://localhost:8761

### Eureka Clients
In each client app (inventory, checkout, billing)
1. Add the following to the pom.xml
    a. Add to `<properties>`
    ```
    <spring-cloud.version>Finchley.M8</spring-cloud.version>
    ```
    
    b. Add to `<dependencies>`
    ```
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
    </dependency>
    ```
    
    c. Add to `<project>`:
    ```
	<dependencyManagement>
		<dependencies>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-dependencies</artifactId>
				<version>${spring-cloud.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
	</dependencyManagement>
    ```

    d. Add to `<project>`:
    ```
	<repositories>
		<repository>
			<id>spring-milestones</id>
			<name>Spring Milestones</name>
			<url>https://repo.spring.io/milestone</url>
			<snapshots>
				<enabled>false</enabled>
			</snapshots>
		</repository>
	</repositories>
    ```

2. Annotate the `Application` with `@EnableEurekaClient`
3. In `application.properties` add 
    ```
    spring.application.name = <service-name>
    eureka.serviceUrl.default=http://localhost:8761/eureka/v2/ 
    eureka.preferSameZone=true 
    eureka.shouldUseDns=false 
    eureka.decoderName=JacksonJson 
    ```
5. Re-run the three apps
6. Refresh the page at http://localhost:8761
7. In the `checkout` service fix the BillingClient:
    a. `@FeignClient("billing")`
    b. `@PutMapping(value = "/billing/creditCardCharge")`
8. Terminate and Relaunch `checkout`
9. Demonstrate through **Postman** that `checkout` still works
