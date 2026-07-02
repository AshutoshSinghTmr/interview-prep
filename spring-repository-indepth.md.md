# Spring Boot Repository Variations Guide

In Spring Boot, the repository layer abstracts database interactions, allowing you to choose the exact level of control and functionality you need. This guide breaks down every major repository variation in Spring Boot, ranging from built-in Spring Data abstractions to custom and hybrid implementations.

---

## 1. Built-in Spring Data Interfaces (The Core Variations)

Spring Data provides a structured hierarchy of repository interfaces. You simply extend them to instantly inherit their predefined query capabilities.

### CrudRepository
* **Purpose**: Provides baseline Create, Read, Update, and Delete operations.
* **Best For**: Microservices or lightweight applications where pagination and sorting are unnecessary.

```java
@Repository
public interface ProductCrudRepository extends CrudRepository<Product, Long> {
    // Inherits: save(), findById(), existsById(), findAll(), count(), deleteById()
}
```

### ListCrudRepository
* **Purpose**: Identical to `CrudRepository`, but modifies query returns to output standard `List` collections.
* **Best For**: Avoiding casting issues or explicit data conversion when working with Java collections.

```java
@Repository
public interface ProductListRepository extends ListCrudRepository<Product, Long> {
    // Inherits standard CRUD methods, but returns List<T> instead of Iterable<T>
}
```

### PagingAndSortingRepository
* **Purpose**: Focuses entirely on sorting and handling paginated data.
* **Best For**: Displaying large data tables or feeds on user interfaces.

```java
@Repository
public interface ProductPagingRepository extends PagingAndSortingRepository<Product, Long> {
    // Inherits: findAll(Sort sort), findAll(Pageable pageable)
}
```

### JpaRepository
* **Purpose**: Combines both `CrudRepository` and `PagingAndSortingRepository` capabilities while exposing JPA-specific actions like batch deletion and flushing persistence contexts.
* **Best For**: The default choice for relational databases utilizing Hibernate.

```java
@Repository
public interface ProductJpaRepository extends JpaRepository<Product, Long> {
    // Fully combines CRUD, Paging, Sorting, and JPA persistence flushing
}
```

### Marker Repository Interface
* **Purpose**: A blank marker interface containing no methods. It allows you to strictly control which data operations are exposed outside your persistence layer.
* **Best For**: Read-only tables or secure data views.

```java
@Repository
public interface ProductReadOnlyRepository extends Repository<Product, Long> {
    // No methods are exposed by default; you explicitly whitelist what you want
    Optional<Product> findById(Long id);
    List<Product> findByName(String name);
}
```

---

## 2. Derived and Declared Query Variations

When built-in methods are insufficient, you can add custom queries directly to your repository interfaces through method naming conventions or explicit annotations.

### Derived Query Methods
* **Mechanism**: Spring Data interprets the method name to dynamically build your SQL or target database query syntax.

```java
public interface ProductQueryRepository extends JpaRepository<Product, Long> {
    List<Product> findByCategoryAndPriceLessThan(String category, Double price);
    boolean existsBySku(String sku);
}
```

### JPQL / HQL Queries (`@Query`)
* **Mechanism**: Executes object-relational abstraction queries tied to your Java entities rather than concrete database tables.

```java
public interface ProductJpqlRepository extends JpaRepository<Product, Long> {
    @Query("SELECT p FROM Product p WHERE p.status = :status")
    List<Product> findByStatus(@Param("status") String status);
}
```

### Native SQL Queries (`nativeQuery = true`)
* **Mechanism**: Executes raw SQL directly on the underlying database engine, bypassing entity translation layers.

```java
public interface ProductNativeRepository extends JpaRepository<Product, Long> {
    @Query(value = "SELECT * FROM products WHERE inventory_count < 10", nativeQuery = true)
    List<Product> findLowStock();
}
```

### Modifying Queries
* **Mechanism**: Tells Spring to execute data mutations (updates/deletions) using specific transaction handling rules.

```java
public interface ProductModifyingRepository extends JpaRepository<Product, Long> {
    @Modifying
    @Transactional
    @Query("UPDATE Product p SET p.price = p.price * 1.1 WHERE p.category = :category")
    int increaseCategoryPrice(@Param("category") String category);
}
```

---

## 3. Custom and Multi-Source Implementations

If you need complex multi-table logic, custom entity manager logic, or specific JDBC queries, you must construct a custom implementation pattern.

### Custom Repository Implementation (The Fragment Pattern)
* **Mechanism**: Combines a declarative Spring Data interface with a standard class to write custom persistence methods.

1. **Define the interface fragment:**
```java
public interface ProductCustomRepository {
    void complexDatabaseOperation(Long productId);
}
```

2. **Implement the interface fragment:**
```java
@Component
public class ProductCustomRepositoryImpl implements ProductCustomRepository {
    @PersistenceContext
    private EntityManager entityManager;

    @Override
    public void complexDatabaseOperation(Long productId) {
        // Implement complex native queries, updates, or bulk logic here
    }
}
```

3. **Merge with your main repository interface:**
```java
@Repository
public interface ProductRepository extends JpaRepository<Product, Long>, ProductCustomRepository {
    // Automatically merges standard CRUD and custom operations into one bean
}
```

### Pure Custom Repository (No Spring Data Interfaces)
* **Mechanism**: Interacts directly with the database using an injected `EntityManager` or `JdbcTemplate` without extending any Spring Data wrappers.

```java
@Repository
public class ProductLegacyRepository {
    private final JdbcTemplate jdbcTemplate;

    public ProductLegacyRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public void RawInsert(Product product) {
        jdbcTemplate.update("INSERT INTO products (name, price) VALUES (?, ?)", product.getName(), product.getPrice());
    }
}
```

---

## 4. Advanced Dynamic Query Variations

These design implementations enable your repository to accept dynamic, runtime filters (such as user-controlled search dashboards).

### Specifications (Criteria API)
* **Mechanism**: Leverages DDD (Domain-Driven Design) specifications to string complex query clauses together dynamically.

```java
// Main Interface
@Repository
public interface ProductSpecRepository extends JpaRepository<Product, Long>, JpaSpecificationExecutor<Product> {
    // Inherits: findAll(Specification<T> spec)
}

// Usage in Service Layer:
// productSpecRepository.findAll(Specification.where(isPremium()).and(hasLowStock()));
```

### Query by Example (QBE)
* **Mechanism**: Creates queries dynamically by inspecting a provided, partially populated entity object.

```java
// Service layer implementation using a standard JpaRepository
Product probe = new Product();
probe.setCategory("Electronics");
probe.setStatus("ACTIVE");

Example<Product> example = Example.of(probe);
List<Product> results = productJpaRepository.findAll(example);
```

---

## Summary of Differences

| Repository Variation | Returns | Best Use Case |
| :--- | :--- | :--- |
| **Marker Repository** | Explicitly defined | Secure/Whitelisted models, Read-Only data views |
| **CrudRepository** | `Iterable<T>` | Basic CRUD operations without sorting overhead |
| **ListCrudRepository** | `List<T>` | Basic CRUD operations returning standard lists |
| **PagingAndSortingRepository** | `Page<T>` / `Slice<T>` | Tabular UI rendering with large datasets |
| **JpaRepository** | `List<T>` / Page collections | Standard JPA web applications utilizing relational engines |
| **Custom Fragment** | Developer defined | Multi-table or vendor-specific calculations |
