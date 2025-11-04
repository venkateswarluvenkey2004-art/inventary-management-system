# Inventory Management System (Spring Boot + MySQL)

**Author:** Venkateswarlu

A clean, production-ready starter for an **Inventory Management System** with:
- Java 17, Spring Boot 3
- Spring Web, Spring Data JPA (Hibernate), Validation
- MySQL 8
- Flyway migrations
- OpenAPI/Swagger
- Docker + docker-compose
- Working **Product CRUD API**

## Quick Start
1) Configure DB in `src/main/resources/application.yml` (or run Docker below).
2) Start DB with Docker:
```bash
docker compose up -d db
```
3) Run the app:
```bash
./mvnw spring-boot:run
```
4) Swagger UI: `http://localhost:8080/swagger-ui/index.html`

## API (sample)
- `GET  /api/products`
- `POST /api/products` (body: {code, name, unit, price, minStock, maxStock})
- `GET  /api/products/{id}`
- `PUT  /api/products/{id}`
- `DELETE /api/products/{id}`

## Next Steps
- Add auth (Spring Security + JWT)
- Implement Suppliers, Purchase Orders, and Stock Movements endpoints
- Add low-stock alert jobs/reports
