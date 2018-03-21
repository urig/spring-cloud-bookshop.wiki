## Exercice 3 - Feign

### The checkout service
1. Browse to https://start.spring.io/ .
2. Enter artifact name `checkout`.
3. Choose `Web`, and `Feign` as a dependencies.
4. Download the project and extract it to the working folder.
5. Import to STS as Maven project.
6. Examine the pom.xml file with the class.
7. Goto `application.properties` and set `server.port=8090`.
8. Create the class CreditCard
    ```
    public class CreditCard {
    	private String nameOnCard;
    	private int number;
    	private int expiryMonth;
    	private int expiryYear;
    	private int ccv;
    	
    	public CreditCard() {}
    	
    	public CreditCard(String nameOnCard, int number, int expiryMonth, int expiryYear, int ccv) {
    		super();
    		this.nameOnCard = nameOnCard;
    		this.number = number;
    		this.expiryMonth = expiryMonth;
    		this.expiryYear = expiryYear;
    		this.ccv = ccv;
    	}
    	
    	public String getNameOnCard() {
    		return nameOnCard;
    	}
    	public void setNameOnCard(String nameOnCard) {
    		this.nameOnCard = nameOnCard;
    	}
    	public int getNumber() {
    		return number;
    	}
    	public void setNumber(int number) {
    		this.number = number;
    	}
    	public int getExpiryMonth() {
    		return expiryMonth;
    	}
    	public void setExpiryMonth(int expiryMonth) {
    		this.expiryMonth = expiryMonth;
    	}
    	public int getExpiryYear() {
    		return expiryYear;
    	}
    	public void setExpiryYear(int expiryYear) {
    		this.expiryYear = expiryYear;
    	}
    	public int getCcv() {
    		return ccv;
    	}
    	public void setCcv(int ccv) {
    		this.ccv = ccv;
    	}
    }
    ```

10. Create a new interface called `BillingClient.java`
```
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestParam;

@FeignClient(name="billing", url="http://localhost:8100/billing")
public interface BillingClient {

	@PutMapping(value = "creditCardCharge")
	public boolean chargeCreditCard(@RequestBody CreditCard creditCard);

}
```

11. Add a new controller class called `CheckoutRestController.java`:
    ```
    import org.springframework.web.bind.annotation.PathVariable;
    import org.springframework.web.bind.annotation.PutMapping;
    import org.springframework.web.bind.annotation.RequestBody;
    import org.springframework.web.bind.annotation.RequestMapping;
    import org.springframework.web.bind.annotation.RestController;
    
    @RestController
    @RequestMapping("/checkout")
    public class CheckoutRestController {
    
        private BillingClient billingClient;
    
        CheckoutRestController(BillingClient billingClient) {
            this.billingClient = billingClient;
        }
    
        @PutMapping("/book/{bookId}")
        public boolean buyBook(@PathVariable long bookId, @RequestBody CreditCard creditCard) {
            return billingClient.chargeCreditCard(creditCard);
        }
    }
    ```

12. Go to `CheckoutApplication` and annotate it with `@EnableFeignClients`


### The billing service

1. Browse to https://start.spring.io/ .
2. Enter artifact name `billing`.
3. Choose `Web`as a dependency.
4. Download the project and extract it to the working folder.
5. Import to STS as Maven project.
7. Goto `application.properties` and set `server.port=8100`.
8. Copy over the `CreditCard` class from the `checkout` service.
8. Add the following REST controller:
    ```
    import org.springframework.web.bind.annotation.PutMapping;
    import org.springframework.web.bind.annotation.RequestBody;
    import org.springframework.web.bind.annotation.RequestMapping;
    import org.springframework.web.bind.annotation.RestController;
    
    @RestController
    @RequestMapping("/billing")
    public class BillingRestController {
    
    	@PutMapping("/creditCardCharge")
	    public boolean chargeCreditCard(@RequestBody CreditCard creditCard) {
		    return true;
	    }
    }
    ```

### Putting it all together
1. Run both Spring Boot applications (via Alt-Shift-D + B)
2. Using **Postman** make a put request to http://localhost:8090/1 with this payload:
    ```
    {
    	"nameOnCard":"moshe",
    	"number":12345678,
    	"expiryMonth":12,
    	"expiryYear":2008,
    	"ccv":100
    }
    ```
Remember to set `Content-Type` header to `application/json`
3. Use a breakpoint where Feign calls the `billing` service from the `checkout` service.


