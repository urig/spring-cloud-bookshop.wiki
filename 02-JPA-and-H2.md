## Exercise 2 - JPA and H2

### The inventory service
1. Browse to https://start.spring.io/ .
2. Enter artifact name `inventory`.
3. Choose `Web`, `JPA` and, `H2` as dependencies.
4. Download the project and extract it to the working folder.
5. Import to STS as Maven project.
8. Add a new entity class called `Book`:
    ```
    import java.math.BigDecimal;
    import javax.persistence.Id;
    import javax.persistence.Entity;
    import javax.persistence.GeneratedValue;

    @Entity
    public class Book {
    	@Id
    	@GeneratedValue
    	private long id;
    	private String title;
    	private String author;
    	private BigDecimal price;
    	private int numberOfCopies;
    
    	public Book() {
    	}
    
    	public Book(long id, String title, String author, BigDecimal price, int numberOfCopies) {
    		super();
    		this.id = id;
    		this.title = title;
    		this.author = author;
    		this.price = price;
    		this.numberOfCopies = numberOfCopies;
    	}
    
    	public long getId() {
    		return id;
    	}
    
    	public void setId(long id) {
    		this.id = id;
    	}
    
    	public String getTitle() {
    		return title;
    	}
    
    	public void setTitle(String title) {
    		this.title = title;
    	}
    
    	public String getAuthor() {
    		return author;
    	}
    
    	public void setAuthor(String author) {
    		this.author = author;
    	}
    
    	public BigDecimal getPrice() {
    		return price;
    	}
    
    	public void setPrice(BigDecimal price) {
    		this.price = price;
    	}
    
    	public int getNumberOfCopies() {
    		return numberOfCopies;
    	}
    
    	public void setNumberOfCopies(int numberOfCopies) {
    		this.numberOfCopies = numberOfCopies;
    	}
    }
    ```

9. Add a new interface to the project called `BookRepository`:
    ```
    import org.springframework.data.jpa.repository.JpaRepository;
    
    public interface BookRepository extends JpaRepository<Book, Long> {}
    ```

10. Add a new REST controller class called `InventoryRestController.java`:
    ```
    import java.util.List;
    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.web.bind.annotation.GetMapping;
    import org.springframework.web.bind.annotation.PathVariable;
    import org.springframework.web.bind.annotation.RequestMapping;
    import org.springframework.web.bind.annotation.RestController;
    
    @RestController
    @RequestMapping("/books")
    public class InventoryRestController {
    
    	private BookRepository bookRepository;
    
    	@Autowired
    	public InventoryRestController(BookRepository bookRepository) {
		    super();
		    this.bookRepository = bookRepository;
	    }
    
	    @GetMapping()
	    public List<Book> getBooks() {
    		List<Book> books = bookRepository.findAll();
	    	return books;
	    }
    
	    @GetMapping(path = "/{bookId}")
	    public Book getBookById(@PathVariable Long bookId) {
		    Book book = bookRepository.findById(bookId).orElse(null);
		    if (book != null && book.getNumberOfCopies() > 0) {
    			return book;
	    	} else {
		    	return null;
		    }
	    }
    }
    ```

11. Go to the `InventoryApplication` class and populate the DB using this `CommandLineRunner`:
    ```
	    @Bean
	    public CommandLineRunner getInit(BookRepository bookRepository) {
		    return (args) -> bookRepository.save(new Book(1, "Moby Dick", "Herman Melville", new BigDecimal(30), 10));
	    }
    ```
12. Run the project as a Spring Boot App.
13. Using a browser or postman GET http://localhost:8080/books/1
