## Unit Tests
1. Go to the `Inventory` project.
2. Under `src\test\java\com\example\inventory` add a new JUnit Test Case class called `InventoryRestControllerTests`.
3. We'll add one unit test that will check the `getBookById()` method:
```
import static org.mockito.Mockito.*;
import static org.assertj.core.api.Assertions.assertThat;

import java.math.BigDecimal;
import java.util.Optional;
import org.junit.Test;

public class InventoryRestControllerTests {

	@Test
	public void getBookById_bookisFoundAndHasOneCopy_bookIsReturned() {
		// Arrange
		long bookId = 1L;
		BookRepository bookRepository = mock(BookRepository.class);
		Book expected = new Book(bookId, "Moby Dick", "Herman Melville", new BigDecimal(100), 1);
		when(bookRepository.findById(bookId)).thenReturn(Optional.of(expected));
		InventoryRestController target = new InventoryRestController(bookRepository);
		
		// Act
		Book actual = target.getBookById(bookId);
		
		// Assert
		assertThat(actual).isEqualTo(expected);
	}
}

```

## Component Test

1. Next we'll add a component test for the `inventory` service.
2. Under `src\test\java\com\example\inventory` add a new JUnit Test Case class called `ComponentTests`.
3. Add these static imports: 
```
import static org.hamcrest.CoreMatchers.is;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;
import static org.springframework.test.web.servlet.setup.MockMvcBuilders.*;
```
4. And these regular imports:
```
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.junit4.SpringRunner;
import org.springframework.test.context.web.WebAppConfiguration;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.web.context.WebApplicationContext;
```
5. Add the following annotations to the class:
```
@RunWith(SpringRunner.class)
@SpringBootTest(classes = InventoryApplication.class)
@WebAppConfiguration
```

6. Two members for `mockMvc`:
```
    @Autowired
    private WebApplicationContext webApplicationContext;
    private MockMvc mockMvc;
```

7. And a `@Before` to fire it up:
```
    @Before
    public void setup() throws Exception {
        this.mockMvc = webAppContextSetup(webApplicationContext).build();
    }
```

8. And the test itself:
```
    @Test
    public void getBook_id1_returnsMobyDick() throws Exception {
        mockMvc.perform(get("/books/1"))
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON_UTF8.toString()))
            .andExpect(jsonPath("$.id", is(1)))
            .andExpect(jsonPath("$.title", is("Moby Dick")))
            .andExpect(jsonPath("$.author", is("Herman Melville")))
            .andExpect(jsonPath("$.price", is(30.0)))
            .andExpect(jsonPath("$.numberOfCopies", is(10)));
    }
```

## End to End Tests
1. In STS, Create a New > Other > Maven > Maven Project.
2. Choose "Create a simple project (...)".
3. Don't forget to set the location to your working folder **including the project name**.
4. Click next and enter Group Id "com.example" and Artifact Id and name "end-to-end-tests".
5. Click "Finish".
6. In `pom.xml` add a dependency on JUnit and RestAssured:
```
	<dependencies>
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.12</version>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>io.rest-assured</groupId>
			<artifactId>rest-assured</artifactId>
			<version>3.0.7</version>
			<scope>test</scope>
		</dependency>
	</dependencies>
```
7. Create a new package `com.example.e2etests` under `end-to-end-tests/src/test/java`
8. Create a new JUnit Test Case class called `CheckoutTests` there.
9. Add these imports:
```
import static io.restassured.RestAssured.*;
import static io.restassured.matcher.RestAssuredMatchers.*;
import static org.hamcrest.Matchers.*;

import org.junit.Test;
```
9. Add this test to the class:
```
    @Test
    public void testCheckout() {
        given()
            .body("{" + 
                    " \"nameOnCard\":\"Uri\"," + 
                    " \"number\": 12345678," + 
                    " \"expiryMonth\": 12," + 
                    " \"expiryYear\": 2008," + 
                    " \"ccv\": 100" + 
                    "}")
            .contentType("application/json").
        when()
            .put("http://localhost:8090/checkout/book/1").
        then()
            .statusCode(200)
            .and().body(is("true"));;
    }
```
10. Run both `checkout` and `billing` services and then run the test.