# Product Service API (Lab 2)

![CI](https://github.com/Recklesssss/se4801-Lab2-ATE-5576-14/actions/workflows/ci.yml/badge.svg)

This is a RESTful Product Catalogue API built with Spring Boot 3.x and Java 17, demonstrating the use of DTOs, Validation, Global Exception Handling (RFC 9457), and OpenAPI documentation.

## Features
- **Spring Boot 3.x** and **Java 17**
- **H2 In-Memory Database** with JPA
- **DTO Pattern** mapping payloads via `ProductRequest` and `ProductResponse`
- **RFC 9457 Exception Handling** for 404 and 400 Validation errors
- **OpenAPI 3.0 / Swagger UI** integration
- **MockMvc** Integration Testing
- **GitHub Actions** CI pipeline
- **Postman Collection** included

## Requirements
- Java 17+
- Maven 3.8+

## Setup & Run
1. Clone the repository
2. Run the application:
   ```bash
   ./mvnw spring-boot:run
   ```
3. Access the API on `http://localhost:8080/api/v1/products`

## Swagger UI Documentation
Once the application is running, view the interactive API documentation at:
- **Swagger UI:** [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)
- **OpenAPI JSON:** [http://localhost:8080/api-docs](http://localhost:8080/api-docs)

## Endpoints

| Method | Path | Status | Description |
|---|---|---|---|
| GET | `/api/v1/products` | 200 OK | Returns an array of all products. |
| GET | `/api/v1/products/{id}` | 200 OK | Returns a single product; 404 if not found. |
| POST | `/api/v1/products` | 201 Created | Creates a product; returns it with its generated id. |
| PUT | `/api/v1/products/{id}` | 200 OK | Fully replaces a product; 404 if not found. |
| DELETE | `/api/v1/products/{id}` | 204 No Content | Deletes a product; 404 if not found. |

## Running Tests
Run the integration tests using:
```bash
./mvnw test
```

## Postman Collection
A pre-configured Postman collection is available in `postman/product-service-lab2.json`. Import this file into Postman to quickly test all endpoints including validation edge cases.
