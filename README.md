# ClickNBuy
A Java Spring Boot-based e-commerce web application with user authentication, product management, shopping cart, OTP verification, and password reset functionality.
# ClickNBuy – E-commerce Web Application

ClickNBuy is a Java-based e-commerce web application built with Spring Boot. It provides customer account features, product browsing, shopping-cart functionality, and administrator tools for managing products.

## Features

- Customer registration and login
- Email OTP verification, including OTP resend
- Forgot-password and password-reset flow
- Browse products on the home page
- Add products to a shopping cart and view the cart
- Admin product management: add, edit, and delete products
- Role-based access control for `USER` and `ADMIN` roles
- Server-rendered web pages using Thymeleaf
- Product image handling integration with Cloudinary

## Tech Stack

- **Language:** Java 17
- **Backend:** Spring Boot 3.5.5, Spring MVC
- **Security:** Spring Security, BCrypt password encoder
- **Persistence:** Spring Data JPA, Hibernate
- **Database:** MySQL
- **Frontend / Templates:** Thymeleaf, HTML, CSS, JavaScript
- **Email:** Spring Boot Mail
- **Build Tool:** Maven
- **Additional integrations:** Cloudinary; Spring AI OpenAI starter is included as a project dependency

## Project Structure

```text
ClickNBuy/
├── src/
│   ├── main/
│   │   ├── java/com/m15/ClickNBuy/
│   │   │   ├── config/          # Security configuration
│   │   │   ├── controller/      # MVC controllers
│   │   │   ├── dao/              # Data access components
│   │   │   ├── dto/              # Data transfer objects
│   │   │   ├── entity/           # JPA entities
│   │   │   ├── exception/        # Exception handling
│   │   │   ├── repository/       # Spring Data repositories
│   │   │   ├── security/         # User details and authentication
│   │   │   ├── service/          # Service interfaces and implementations
│   │   │   └── util/             # Utility and integration classes
│   │   └── resources/
│   │       ├── templates/        # Thymeleaf HTML pages
│   │       └── application.properties
│   └── test/                     # Application tests
├── pom.xml
├── mvnw
└── mvnw.cmd
```

## Prerequisites

- JDK 17
- MySQL Server
- Maven (or use the included Maven Wrapper)
- Credentials/configuration for the external services you intend to use (email and Cloudinary)

## Setup and Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/Suhasinikotyal/ClickNBuy.git
   cd ClickNBuy
   ```

2. **Create a MySQL database**

   Create a database for the application, for example:

   ```sql
   CREATE DATABASE clicknbuy;
   ```

3. **Configure application properties**

   Open `src/main/resources/application.properties` and configure your local values for:

   - Application/server settings
   - MySQL JDBC URL, username, password, and driver settings
   - Hibernate/JPA settings
   - SMTP host, port, username, password, and mail options
   - OpenAI API key (only if the related integration is used)
   - Any Cloudinary credentials required by the image utility

   **Security:** Never commit real passwords, API keys, SMTP credentials, or cloud-service secrets. Use environment variables or a local, untracked configuration file. If credentials have already been pushed publicly, revoke/rotate them.

4. **Run the application**

   On macOS/Linux:

   ```bash
   ./mvnw spring-boot:run
   ```

   On Windows:

   ```bat
   mvnw.cmd spring-boot:run
   ```

   Alternatively, run `mvn spring-boot:run` if Maven is installed.

5. **Open the application**

   Visit `http://localhost:8080` in your browser (unless you configured a different server port).

## Main Application Pages

- `/` – Home page and product listing
- `/login` – Login
- `/register` – Customer registration
- `/otp` – OTP verification
- `/forgot-password` – Password recovery
- `/reset-password` – Set a new password
- `/user/cart` – Customer shopping cart (requires user login)
- `/admin/add-product` – Add a product (requires admin role)

## Notes

- Access to `/user/**` is restricted to users with the `USER` role.
- Access to `/admin/**` is restricted to users with the `ADMIN` role.
- Email delivery and image uploads require valid external-service configuration.
- Configure and provision an administrator account in your local database before using admin-only product-management pages.

## Author

**Suhasini Kotyal**

- GitHub: [Suhasinikotyal](https://github.com/Suhasinikotyal)
- LinkedIn: [Suhasini Kotyal](https://www.linkedin.com/in/suhasini-kotyal-b4567b2b8)
