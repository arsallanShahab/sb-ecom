# Spring Boot E-Commerce Application

A full-featured e-commerce platform built with Spring Boot 3.4.1, featuring JWT authentication, product management, shopping cart functionality, and order processing.

## Project Overview

This is a modern Spring Boot REST API for an e-commerce system that provides comprehensive features for managing products, categories, users, shopping carts, and orders.

## Tech Stack

- **Java Version:** 21
- **Spring Boot:** 3.4.1
- **Build Tool:** Maven
- **Database:** PostgreSQL
- **Authentication:** JWT (JSON Web Tokens)
- **ORM:** Spring Data JPA with Hibernate
- **Additional Libraries:**
  - Lombok (for reducing boilerplate code)
  - Spring Security
  - Spring Web (REST APIs)

## Project Structure

```
src/main/java/com/ecommerce/project/
├── config/                    # Application configuration classes
│   ├── AppConfig.java        # General app configuration
│   └── AppConstants.java      # Application constants
├── Controller/                # REST API endpoints
│   ├── AddressController.java
│   ├── AuthController.java
│   ├── CartController.java
│   ├── CategoryController.java
│   ├── OrderController.java
│   └── ProductController.java
├── exceptions/                # Custom exception handling
│   ├── APIExceptions.java
│   ├── MyGlobalExceptionHandler.java
│   └── ResourceNotFoundException.java
├── model/                     # Entity models (JPA)
│   ├── Address.java
│   ├── AppRole.java
│   ├── Cart.java
│   ├── CartItem.java
│   ├── Category.java
│   ├── Order.java
│   ├── OrderItem.java
│   ├── Payment.java
│   ├── Product.java
│   ├── Role.java
│   └── Users.java
├── payload/                   # DTOs (Data Transfer Objects)
│   ├── AddressDTO.java
│   ├── CartDTO.java
│   ├── CategoryDTO.java
│   ├── OrderDTO.java
│   ├── ProductDTO.java
│   └── ... other DTOs
├── repository/                # Data access layer (JPA repositories)
│   ├── UserRepo.java
│   ├── ProductRepo.java
│   ├── CategoryRepo.java
│   ├── CartRepo.java
│   ├── OrderRepo.java
│   └── ... other repositories
├── security/                  # Security configuration
│   ├── WebSecurityConfig.java
│   ├── jwt/                   # JWT utilities
│   ├── request/               # Security request classes
│   ├── response/              # Security response classes
│   └── services/              # Security services
├── service/                   # Business logic layer
│   ├── AddressService.java
│   ├── CartService.java
│   ├── OrderService.java
│   ├── ProductService.java
│   └── ... other services
└── SbEcomApplication.java     # Main application entry point
```

## Prerequisites

- Java 21 or higher
- Maven 3.6+
- PostgreSQL 12+
- Git

## Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd sb-ecom
```

### 2. Configure Database

Update `src/main/resources/application.properties` with your PostgreSQL credentials:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/ecommerce
spring.datasource.username=postgres
spring.datasource.password=<your_password>
```

Create the database if it doesn't exist:

```sql
CREATE DATABASE ecommerce;
```

### 3. Configure JWT Secret

Update the JWT secret in `application.properties`:

```properties
spring.app.jwtSecret=<your-secure-secret-key>
spring.app.jwtExpirationMs=3600000  # 1 hour in milliseconds
```

### 4. Build the Project

```bash
./mvnw clean build
```

On Windows:

```bash
mvnw.cmd clean build
```

### 5. Run the Application

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

The application will start on `http://localhost:8080` by default.

## API Endpoints

### Authentication

- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `POST /api/auth/logout` - User logout

### Products

- `GET /api/products` - Get all products
- `GET /api/products/{id}` - Get product by ID
- `POST /api/products` - Create product (admin)
- `PUT /api/products/{id}` - Update product (admin)
- `DELETE /api/products/{id}` - Delete product (admin)

### Categories

- `GET /api/categories` - Get all categories
- `GET /api/categories/{id}` - Get category by ID
- `POST /api/categories` - Create category (admin)
- `PUT /api/categories/{id}` - Update category (admin)
- `DELETE /api/categories/{id}` - Delete category (admin)

### Cart

- `GET /api/carts/{userId}` - Get user's cart
- `POST /api/carts/items` - Add item to cart
- `PUT /api/carts/items/{cartItemId}` - Update cart item
- `DELETE /api/carts/items/{cartItemId}` - Remove item from cart

### Orders

- `GET /api/orders` - Get user's orders
- `GET /api/orders/{id}` - Get order by ID
- `POST /api/orders` - Create order from cart
- `PUT /api/orders/{id}` - Update order status (admin)

### Addresses

- `GET /api/addresses` - Get user's addresses
- `POST /api/addresses` - Create address
- `PUT /api/addresses/{id}` - Update address
- `DELETE /api/addresses/{id}` - Delete address

## Configuration

### Application Properties

Key configurations in `application.properties`:

```properties
# Server
server.port=8080

# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/ecommerce
spring.jpa.hibernate.ddl-auto=update

# JWT
spring.app.jwtSecret=mySecretKey...
spring.app.jwtExpirationMs=3600000
spring.ecom.app.jwtCookieName=springBootEcom

# Logging
logging.level.root=INFO
logging.level.com.ecommerce.project=DEBUG
```

## Security Features

- JWT-based authentication
- Role-based access control (User, Admin)
- Password encryption
- Secure cookie handling
- CORS configuration
- Global exception handling

## Database Schema

The application uses JPA with automatic schema generation. Key entities:

- **Users** - Application users with roles
- **Role** - User roles (USER, ADMIN)
- **Product** - E-commerce products
- **Category** - Product categories
- **Cart** - Shopping cart per user
- **CartItem** - Items in the shopping cart
- **Order** - Customer orders
- **OrderItem** - Items in orders
- **Address** - User delivery addresses
- **Payment** - Payment information

## Development

### Running Tests

```bash
./mvnw test
```

### Building JAR

```bash
./mvnw clean package
```

The JAR file will be generated in `target/sb-ecom-0.0.1-SNAPSHOT.jar`

### Running JAR

```bash
java -jar target/sb-ecom-0.0.1-SNAPSHOT.jar
```

## Logging

The application includes comprehensive logging:

- **Spring Framework:** DEBUG level
- **Hibernate SQL:** DEBUG level
- **Spring Security:** DEBUG level
- **Application:** DEBUG level

Adjust logging levels in `application.properties` as needed.

## Error Handling

The application includes global exception handling with custom exceptions:

- `APIExceptions` - Generic API exceptions
- `ResourceNotFoundException` - When resources are not found
- `MyGlobalExceptionHandler` - Centralized exception handling

## Future Enhancements

- [ ] Email notifications
- [ ] Payment gateway integration
- [ ] Product reviews and ratings
- [ ] Search and filtering
- [ ] Inventory management
- [ ] Admin dashboard
- [ ] Order tracking

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues, questions, or contributions, please open an issue or submit a pull request.

## Contact

For more information about this project, please contact the development team.
