# Product Management REST API

A Spring Boot REST API for managing products. The application supports creating, retrieving, updating, partially updating, and deleting product records stored in a MySQL database.

## Tech Stack

- Java 21
- Spring Boot 4.2.1
- Spring Web MVC
- Spring Data JPA
- Jakarta Bean Validation
- MySQL
- Maven

## Features

- Create a product with request validation
- Retrieve all products
- Retrieve a product by ID
- Update all editable product fields
- Partially update selected product fields
- Delete a product by ID
- Persist product data using Spring Data JPA and MySQL

## Project Structure

```text
src/
├── main/
│   ├── java/com/hcl/harsha/
│   │   ├── HarshaApplication.java
│   │   ├── controller/
│   │   │   └── ProductController.java
│   │   ├── model/
│   │   │   └── Product.java
│   │   └── repository/
│   │       └── ProductRepository.java
│   └── resources/
│       └── application.properties
└── test/
```

## Prerequisites

- JDK 21
- MySQL Server
- Maven (or use the included Maven Wrapper)

## Database Configuration

Create a MySQL database:

```sql
CREATE DATABASE harsha;
```

The application is configured to connect to `localhost:3306` using the `root` user. Set the database password in the `DB_PASSWORD` environment variable before starting the application.

Example (Linux/macOS):

```bash
export DB_PASSWORD=your_mysql_password
```

Example (Windows PowerShell):

```powershell
$env:DB_PASSWORD="your_mysql_password"
```

Hibernate is configured with `spring.jpa.hibernate.ddl-auto=update`, so it updates the schema based on the entity mapping. Product records are stored in the `items` table.

## Run the Application

From the project root, run:

```bash
./mvnw spring-boot:run
```

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

The API uses the Spring Boot default port `8080`.

## Product Model

| Field | Type | Validation |
|---|---|---|
| `id` | Integer | Auto-generated |
| `name` | String | Required; cannot be blank |
| `qty` | Integer | Required |
| `price` | Double | Required; must be zero or greater |

Example product JSON:

```json
{
  "name": "Laptop",
  "qty": 10,
  "price": 55000.0
}
```

## API Endpoints

Base URL: `http://localhost:8080/products`

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/products` | Create a product |
| `GET` | `/products` | Get all products |
| `GET` | `/products/{id}` | Get a product by ID |
| `PUT` | `/products/{id}` | Replace the product's name, quantity, and price |
| `PATCH` | `/products/{id}` | Update only the supplied fields |
| `DELETE` | `/products/{id}` | Delete a product |

### 1. Create a Product

```http
POST /products
Content-Type: application/json
```

```json
{
  "name": "Laptop",
  "qty": 10,
  "price": 55000.0
}
```

A successful request returns `201 Created` and the saved product. Validation errors return `400 Bad Request` with field-level messages.

### 2. Get All Products

```http
GET /products
```

Returns the list of products.

### 3. Get a Product by ID

```http
GET /products/1
```

Returns the matching product. The current controller returns `null` when the ID does not exist.

### 4. Update a Product

```http
PUT /products/1
Content-Type: application/json
```

```json
{
  "name": "Updated Laptop",
  "qty": 8,
  "price": 52000.0
}
```

A successful request returns the updated product. If the product does not exist, the API returns `404 Not Found`.

### 5. Partially Update a Product

```http
PATCH /products/1
Content-Type: application/json
```

```json
{
  "qty": 12
}
```

Only non-null fields supplied in the request are updated. If the product does not exist, the API returns `404 Not Found`.

### 6. Delete a Product

```http
DELETE /products/1
```

Returns a success message when the product is deleted, or `404 Not Found` if the product does not exist.

## Run Tests

```bash
./mvnw test
```

## Notes

- The API currently has no authentication or authorization configured.
- Configure `DB_PASSWORD` before launching the application; do not commit database credentials to source control.
- The examples use `localhost` and the default Spring Boot port. Adjust the configuration if your local environment differs.
