# store-order-microservicesre

/*
 Store Order Reservation System
 Microservices Architecture - Spring Boot
 Combined Academic Version (Single File)

 Services included:
 - Discovery Server
 - API Gateway
 - Product Service
 - Order Service
*/

/////////////////////////////////////
// 1. DISCOVERY SERVER (EUREKA)
/////////////////////////////////////

@SpringBootApplication
@EnableEurekaServer
class DiscoveryServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(DiscoveryServerApplication.class, args);
    }
}

/////////////////////////////////////
// 2. API GATEWAY
/////////////////////////////////////

@SpringBootApplication
class ApiGatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(ApiGatewayApplication.class, args);
    }
}

/////////////////////////////////////
// 3. PRODUCT SERVICE
/////////////////////////////////////

@Entity
class Product {
    @Id
    @GeneratedValue
    private Long id;
    private String name;
    private double price;

    // getters and setters
}

@Repository
interface ProductRepository extends JpaRepository<Product, Long> {}

@RestController
@RequestMapping("/products")
class ProductController {

    private final ProductRepository repository;

    public ProductController(ProductRepository repository) {
        this.repository = repository;
    }

    @PostMapping
    public Product createProduct(@RequestBody Product product) {
        return repository.save(product);
    }

    @GetMapping
    public List<Product> getProducts() {
        return repository.findAll();
    }
}

/////////////////////////////////////
// 4. ORDER SERVICE
/////////////////////////////////////

@Entity
class OrderEntity {
    @Id
    @GeneratedValue
    private Long id;
    private Long productId;
    private int quantity;

    // getters and setters
}

@Repository
interface OrderRepository extends JpaRepository<OrderEntity, Long> {}

@RestController
@RequestMapping("/orders")
class OrderController {

    private final OrderRepository repository;
    private final RestTemplate restTemplate = new RestTemplate();

    public OrderController(OrderRepository repository) {
        this.repository = repository;
    }

    @PostMapping
    public OrderEntity createOrder(@RequestBody OrderEntity order) {

        // Communication with Product Service
        restTemplate.getForObject(
            "http://PRODUCT-SERVICE/products/" + order.getProductId(),
            Object.class
        );

        return repository.save(order);
    }

    @GetMapping
    public List<OrderEntity> getOrders() {
        return repository.findAll();
    }
}

/////////////////////////////////////
// END OF FILE
/////////////////////////////////////
