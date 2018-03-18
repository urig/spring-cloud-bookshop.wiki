## Exercise 1 - Hello, World

1. Fire up STS (because it takes a while to start up).
2. Create your working folder. Ex: `md c:\spring-cloud-bookshop`
2. Browse to https://start.spring.io/ .
3. Enter artifact name `hello-world`.
4. Choose `Web` as a dependency.
5. Download the project and extract it to the working folder.
6. Import to STS as Maven project.
6. Notice we have `HelloWorldApplication.java` and its test. The microservice runs as a console application.
7. Take a moment to review the pom.xml file
7. Add a new class called `HelloRestController`
7. Annotate it with `@RestController` and `@RequestMapping("/hello")`. Explain the annotations.
8. Add this method to the class: 
    ```
    @GetMapping()
    public String HelloWorld(@RequestParam String name) {
        return "Hello, " + name;
    }
    ```
12. Run the project as a Spring Boot app (`mvn spring-boot:run`)
13. Browse `to localhost:8080/hello/?name=World!`

