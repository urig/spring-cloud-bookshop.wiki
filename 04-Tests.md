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
    		when(bookRepository.getBookById(bookId)).thenReturn(Optional.of(expected));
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

4. Add the following annotations to the class:
```
@RunWith(SpringRunner.class)
@SpringBootTest(classes = InventoryApplication.class)
@WebAppConfiguration
```

5. Two members for `mockMvc`:
```
    @Autowired
    private WebApplicationContext webApplicationContext;
    private MockMvc mockMvc;
```

6. And a `@Before` to fire it up:
```
    @Before
    public void setup() throws Exception {
        this.mockMvc = webAppContextSetup(webApplicationContext).build();
    }
```

7. And the test itself:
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
1. In STS, Create a new Maven project.
2. Don't forget to set the location to your working folder.
3. Click "Next" and choose "maven-archetype-quickstart".
4. Click next and enter artifactId "end-to-end-tests".
5. Click "Finish".
6. In `pom.xml` add a dependency on RestAssured:
```
<dependency>
      <groupId>io.rest-assured</groupId>
      <artifactId>rest-assured</artifactId>
      <version>3.0.7</version>
      <scope>test</scope>
</dependency>
```

7. Delete `App.java` under `src/main/java`.
8. Under `src/test/java` rename `AppTests` to `CheckoutTests`.
9. Clean up the Test Case by removing `extends TestCase` and all methods.
10. Add this test to the class:
```

```
