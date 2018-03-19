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
3. 