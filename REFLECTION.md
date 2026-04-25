# Reflection

**1. Why should the ProductRequest DTO carry the @Valid annotations instead of the Product entity itself?**
Using `@Valid` on the DTO prevents invalid data from ever reaching the service or domain layers. It cleanly separates API payload validation rules (which might change based on API versions) from database constraints on the JPA entity. It also prevents exposing domain details and keeps validation logic focused strictly on what the client sends.

**2. What is the purpose of the Location header returned on a POST 201 Created response, and which HTTP specification mandates it?**
The `Location` header provides the exact URI where the newly created resource can be accessed. This allows clients to immediately fetch or manipulate the new resource without needing to construct the URL themselves. It is mandated by RFC 9110 (HTTP Semantics) as the correct way to inform a client of the new resource's location after a `201 Created` response.

**3. Explain the difference between @ControllerAdvice and @ExceptionHandler. When would you use each?**
`@ExceptionHandler` is used to handle specific exceptions locally within a single controller class. `@ControllerAdvice` (or `@RestControllerAdvice`) is a global, application-wide interceptor that allows you to define `@ExceptionHandler` methods shared across all controllers. Use `@ExceptionHandler` for controller-specific errors, and `@ControllerAdvice` for cross-cutting, global errors (like validation failures or 404s) to enforce consistent error response structures like RFC 9457.

**4. In your MockMvc tests you used @Transactional on the test class. What would happen to the database state between tests if you removed this annotation?**
If `@Transactional` was removed, any inserts, updates, or deletes performed during a test would persist in the database, potentially interfering with subsequent tests. `@Transactional` ensures that any database changes made during a test method are rolled back at the end of the method, keeping tests isolated and independent.

**5. What does RFC 9457 define, and why does following it produce better APIs than returning a generic { error: 'something went wrong' } message?**
RFC 9457 defines a standard "Problem Details for HTTP APIs" JSON format. Following it produces better APIs because it provides clients with a predictable, machine-readable, and structured error payload containing the `type`, `title`, `status`, `detail`, and `instance`. This makes it significantly easier for clients to parse errors programmatically and for developers to debug issues.

**6. What is the difference between an integration test (MockMvc) and a unit test (Mockito)? When is each approach preferable?**
A unit test (using Mockito) tests a single class (e.g., `ProductService`) in isolation by mocking its dependencies (like `ProductRepository`), making it very fast and highly focused on business logic. An integration test (using MockMvc) loads the Spring Application Context and tests the interaction between layers (Controller -> Service -> Repository) including HTTP serialisation and validation. Unit tests are preferable for complex domain logic, while MockMvc is preferable to verify endpoint behaviour, routing, and proper integration of all components.
