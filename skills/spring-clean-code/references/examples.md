# Examples

Short before/after pairs for the rules that are easiest to get wrong.

## 1. Flag argument → two methods

Before:
```java
public void render(boolean isSuite) {
    if (isSuite) { renderSuitePage(); } else { renderSingleTestPage(); }
}

render(true); // what does true mean?
```

After:
```java
public void renderForSuite() { ... }
public void renderForSingleTest() { ... }
```

## 2. Hidden side effect

Before: the name says "check", but it also resets the session. The repository returns `User` or null.
```java
public boolean checkPassword(String userName, String password) {
    User user = userRepository.findByUserName(userName);
    if (user != null && passwordEncoder.matches(password, user.getPassword())) {
        sessionService.initialize();
        return true;
    }
    return false;
}
```

After: the method only checks. The caller decides what happens next. The repository returns `Optional<User>`.
```java
public boolean isPasswordValid(String userName, String password) {
    return userRepository.findByUserName(userName)
            .map(user -> passwordEncoder.matches(password, user.getPassword()))
            .orElse(false);
}

if (authService.isPasswordValid(userName, password)) {
    sessionService.initialize();
}
```

## 3. Field injection → constructor injection

Before:
```java
@Service
public class ProductService {
    @Autowired
    private ProductRepository productRepository;
}
```

After: dependencies are explicit, final and easy to mock in tests.
```java
@Service
public class ProductService {
    private final ProductRepository productRepository;

    public ProductService(ProductRepository productRepository) {
        this.productRepository = productRepository;
    }
}
```

## 4. Entity in the API → request/response DTOs

Before: the entity leaks database details and accepts any field from the client.
```java
@PostMapping("/products")
public Product create(@RequestBody Product product) {
    return productRepository.save(product);
}
```

After:
```java
public record CreateProductRequest(
        @NotBlank String name,
        @NotNull @Positive BigDecimal price) {}

public record ProductResponse(Long id, String name, BigDecimal price) {
    public static ProductResponse from(Product product) {
        return new ProductResponse(product.getId(), product.getName(), product.getPrice());
    }
}

@PostMapping("/products")
public ResponseEntity<ProductResponse> create(@Valid @RequestBody CreateProductRequest request) {
    ProductResponse created = productService.create(request);
    return ResponseEntity.created(URI.create("/products/" + created.id())).body(created);
}
```

## 5. Returning null → exception, Optional or empty collection

Before: every caller must remember to check for null.
```java
public ProductResponse getProduct(Long id) {
    return productRepository.findById(id).map(ProductResponse::from).orElse(null);
}

public ProductResponse findBySku(String sku) {
    return productRepository.findBySku(sku).map(ProductResponse::from).orElse(null);
}

public List<ProductResponse> findByCategory(String category) {
    List<ProductResponse> products = productRepository.findByCategory(category).stream()
            .map(ProductResponse::from)
            .toList();
    return products.isEmpty() ? null : products;
}
```

After:
```java
// Absence is an error: throw. The API turns it into 404 (see example 6).
public ProductResponse getProduct(Long id) {
    return productRepository.findById(id)
            .map(ProductResponse::from)
            .orElseThrow(() -> new ProductNotFoundException(id));
}

// Absence is a normal outcome: return Optional and let the caller decide.
public Optional<ProductResponse> findBySku(String sku) {
    return productRepository.findBySku(sku).map(ProductResponse::from);
}

// Collections: return an empty list, never null.
public List<ProductResponse> findByCategory(String category) {
    return productRepository.findByCategory(category).stream()
            .map(ProductResponse::from)
            .toList();
}
```

## 6. Central error handling

Before: every controller method has its own try/catch.
```java
@GetMapping("/products/{id}")
public ResponseEntity<?> get(@PathVariable Long id) {
    try {
        return ResponseEntity.ok(productService.getProduct(id));
    } catch (Exception e) {
        return ResponseEntity.status(404).body("not found");
    }
}
```

After: controllers stay thin, errors are handled in one place.
```java
public class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(Long id) {
        super("Product not found: id=" + id);
    }
}

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ProductNotFoundException.class)
    public ProblemDetail handleNotFound(ProductNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }
}

@GetMapping("/products/{id}")
public ProductResponse get(@PathVariable Long id) {
    return productService.getProduct(id);
}
```

## 7. Don't overdo it: needless interface

Before: one implementation, no second one planned, the interface adds nothing.
```java
public interface ProductService { ProductResponse create(CreateProductRequest request); }

@Service
public class ProductServiceImpl implements ProductService { ... }
```

After:
```java
@Service
public class ProductService { ... }
```
Add the interface later, when a second implementation actually appears.

## 8. Dockerfile

Before: any code change re-downloads every dependency, and the image ships Maven and the source code.
```dockerfile
FROM maven:latest
COPY . .
RUN mvn package
CMD ["java", "-jar", "target/app.jar"]
```

After:
```dockerfile
# Build stage
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
# Needs spring-boot-maven-plugin in pom.xml, otherwise the jar is not executable.
RUN mvn package -DskipTests -B   # tests run in CI, before the image is built

# Runtime stage
FROM eclipse-temurin:21-jre
WORKDIR /app
RUN useradd --system --uid 1001 app
COPY --from=build /app/target/*.jar app.jar
USER app
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

.dockerignore:
```
target/
.git
.idea
*.iml
```
