# ShopSphere – Project Structure Documentation

## 1. Project Directory Overview

ShopSphere follows a layered Spring Boot application architecture. The application separates backend business logic, database operations, frontend templates, static resources, and configuration.

```text
Ecomm/
│
├── .mvn/
│
├── src/
│   │
│   ├── main/
│   │   │
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── mohit/
│   │   │               └── Ecomm/
│   │   │                   │
│   │   │                   ├── controller/
│   │   │                   │
│   │   │                   ├── service/
│   │   │                   │
|   |   |                   |__ dto/
|   |   |                   |
│   │   │                   ├── repo/
│   │   │                   │
│   │   │                   ├── model/
│   │   │                   │
│   │   │                   ├── config/
│   │   │                   │
│   │   │                   ├── security/
│   │   │                   │
│   │   │                   └── EcommApplication.java
│   │   │
│   │   └── resources/
│   │       │
│   │       ├── static/
│   │       │   ├── css/
│   │       │   │
│   │       │   ├── js/
│   │       │   │
│   │       │   └── images/
│   │       │
│   │       ├── templates/
│   │       │   │
│   │       │   ├── admin/
│   │       │   │
│   │       │   ├── fragments/
│   │       │   │
│   │       │   └── Customer-facing HTML templates
│   │       │
│   │       └── application.properties
│   │
│   └── test/
│       └── java/
│
├── uploads/
│   ├── products/
│   └── returns/
│
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
├── README.md
├── WORKING.md
└── STRUCTURE.md
```

*Note: This is the logical project structure. Existing files and additional packages should be retained according to the actual project directory.*

---

## 2. Backend Structure – Java Packages

Main package:

```text
com.example.mohit.Ecomm
```

### 2.1 Controller Package

**Location:**
`src/main/java/com/example/mohit/Ecomm/controller/`

Purpose:
- Handle HTTP requests.
- Process form submissions.
- Connect frontend pages with service classes.
- Return Thymeleaf templates.
- Manage customer and administrator workflows.

Examples of controller responsibilities:

| Controller Area | Responsibility |
|---|---|
| User | Registration, login and account operations |
| Product | Product listing and details |
| Admin | Administrative operations |
| Order | Order placement and management |
| Payment | Payment-related operations |
| Return | Return request management |
| Feedback | Customer feedback operations |

Confirmed example:

`ProductController.java`

---

### 2.2 Service Package

**Location:**
`src/main/java/com/example/mohit/Ecomm/service/`

Purpose:
- Implement business logic.
- Validate incoming requests.
- Coordinate repository operations.
- Handle order and payment workflows.
- Manage product image uploads.
- Process returns and refunds.
- Coordinate email notifications.

Service responsibilities include:

- User and authentication services.
- Product management services.
- Order processing services.
- Payment and Razorpay integration.
- Return and refund processing.
- Feedback and email services.
- Image and file storage.

---

### 2.3 Repository Package

**Location:**
`src/main/java/com/example/mohit/Ecomm/repository/`

Purpose:
- Communicate with the MySQL database through Spring Data JPA.
- Perform CRUD operations.
- Retrieve records using custom queries.
- Check relationships between database entities.
- Support transaction and locking operations where required.

Examples of repository responsibilities:

- User data access.
- Product data access.
- Order and order-item data access.
- Payment data access.
- Return request data access.
- Feedback data access.

---

### 2.4 Model Package

**Location:**
`src/main/java/com/example/mohit/Ecomm/model/`

Purpose:
- Define application entities.
- Map Java classes to database tables.
- Define relationships between entities.
- Store application data.

Confirmed example:

`Product.java`

Important Product entity fields:

| Field | Purpose |
|---|---|
| id | Product identifier |
| name | Product name |
| description | Product description |
| price | Product price |
| imageUrl | Existing primary/external image URL |
| category | Product category |
| active | Product availability status |

The existing `imageUrl` field is preserved for backward compatibility with URL-based products while supporting additional product images.

Other model responsibilities include:

- User
- Orders
- OrderItem
- ReturnRequest
- Feedback
- Other payment and application entities

---

### 2.5 Configuration Package

**Location:**
`src/main/java/com/example/mohit/Ecomm/config/`

Purpose:
- Configure application-wide components.
- Configure database-related settings.
- Register beans and integrations.
- Maintain application configuration.

---

### 2.6 Security Package

**Location:**
`src/main/java/com/example/mohit/Ecomm/security/`

Purpose:
- Manage authentication and authorization.
- Enforce role-based access.
- Protect administrator routes.
- Protect customer account operations.
- Configure password security.

ShopSphere uses separate security filter chains for administrator and customer access.

---

## 3. Frontend Structure – Thymeleaf Templates

**Location:**

`src/main/resources/templates/`

The application uses Thymeleaf to render dynamic HTML pages using backend data.

### 3.1 Admin Templates

**Location:** `templates/admin/`

Responsible for the administration interface.

Major sections:

- Admin dashboard.
- Product management.
- Add product.
- Edit product.
- View product.
- User management.
- Order management.
- Return and refund management.
- Feedback management.

### 3.2 Customer Templates

Responsible for the customer-facing shopping experience.

Major sections:

- Home and product listing.
- Product details.
- Registration and login.
- Shopping cart.
- Checkout.
- My Orders.
- Return requests.
- Feedback and account pages.

### 3.3 Fragments

**Location:**

`src/main/resources/templates/fragments/`

Purpose:
- Reuse common page components.
- Avoid duplicating navigation and footer HTML.
- Maintain a consistent application layout.

Existing fragments include:

| Fragment | Purpose |
|---|---|
| `admin-navbar` | Administrator navigation |
| `admin-footer` | Administrator footer |
| `user-navbar` | Customer navigation |
| `navbar` | Shared navigation |
| `footer` | Shared footer |

Important existing Thymeleaf fragment references:

```html
<div th:replace="~{fragments/admin-navbar :: adminNavbar}"></div>

<div th:replace="~{fragments/admin-footer :: adminFooter}"></div>
```

Preserve these existing fragment references when modifying admin pages.

---

## 4. Static Resources

**Location:**

`src/main/resources/static/`

Contains the frontend resources served directly by Spring Boot.

### 4.1 CSS

**Location:** `static/css/`

CSS files manage page layouts, colors, typography, responsive design, and component styling.

Previously established CSS files include:

- `navbar.css`
- `user-navbar.css`
- `footer.css`
- `products.css`
- `admin-navbar.css`
- `admin-footer.css`
- `admin-products.css`
- `admin-add-product.css`

### 4.2 JavaScript

**Location:** `static/js/`

Purpose:
- Handle client-side interactions.
- Manage dynamic UI behavior.
- Validate form inputs.
- Manage product image previews.
- Support interactive features.

Confirmed example:

`feedback.js`

Other JavaScript files support navigation, product image handling, and other interactive modules.

### 4.3 Images

**Location:** `static/images/`

Contains static application assets such as logos, icons, and other frontend images.

---

## 5. File Upload Structure

ShopSphere uses separate directories for uploaded files.

```text
uploads/
│
├── products/
│   └── Product images
│
└── returns/
    └── Return evidence images
```

### Products Folder

Stores uploaded product images.

Features:
- Multiple product image support.
- Primary image selection.
- Image preview.
- Image removal before submission.
- Existing external image URL compatibility.

### Returns Folder

Stores optional evidence images submitted with customer return requests.

---

## 6. Database Structure

**Database:** `ecommerce`

**Database Engine:** MySQL

The application uses Hibernate and Spring Data JPA for database interaction.

Major entity areas:

| Entity | Responsibility |
|---|---|
| User | Customer and administrator accounts |
| Product | Product catalog |
| Orders | Customer orders |
| OrderItem | Individual products in an order |
| ReturnRequest | Product return requests |
| Feedback | Customer feedback |
| Payment-related entities | Payment records and transaction details |

Entity relationships are managed through JPA mappings and database constraints.

---

## 7. Application Configuration

**File:**

`src/main/resources/application.properties`

Responsible for:
- Application configuration.
- Server port.
- MySQL database connection.
- Hibernate and JPA configuration.
- File upload limits.
- Razorpay configuration.
- Other application settings.

Sensitive credentials and API secrets should not be committed to the public GitHub repository.

---

## 8. Build and Dependency Management

**File:** `pom.xml`

Maven manages:
- Spring Boot dependencies.
- Spring MVC.
- Spring Data JPA.
- MySQL Connector.
- Thymeleaf.
- Spring Security.
- Validation.
- Razorpay integration dependencies.
- Other application libraries.

Maven wrapper files:

- `mvnw`
- `mvnw.cmd`

These allow the project to be built using the Maven wrapper.

---

## 9. Application Architecture

ShopSphere follows a layered architecture.

```text
             CUSTOMER / ADMIN
                    |
                    v
             THYMELEAF UI
                    |
                    v
               CONTROLLER
                    |
                    v
                SERVICE
                    |
                    v
               REPOSITORY
                    |
                    v
                 MYSQL
```

External integrations:

```text
       SERVICE LAYER
             |
       +-----+------+
       |            |
       v            v
    RAZORPAY      EMAIL
```

File storage:

```text
       SERVICE LAYER
             |
             v
       FILE STORAGE
             |
       +-----+------+
       |            |
       v            v
    PRODUCTS      RETURNS
```

---

## 10. Development Guidelines

When modifying the project:

1. Follow the existing package structure.
2. Keep controllers, services, repositories, and models separated.
3. Reuse existing Thymeleaf fragments.
4. Preserve existing routes and security configurations.
5. Preserve backward compatibility of existing product data.
6. Keep product uploads and return evidence in their respective directories.
7. Avoid duplicate controllers, services, or templates.
8. Test dependent modules after making changes.
9. Keep database credentials and API secrets private.
10. Update `WORKING.md` whenever development progress changes.

---

## 11. Documentation Files

The project maintains three main documentation files:

| File | Purpose |
|---|---|
| `📖 [README.md](README.md)` | Project introduction, features, technologies and setup instructions |
| `⚙️ [WORKING.md](WORKING.md)` | Development progress, implemented features, testing and pending work |
| `🏗️ [STRUCTURE.md](STRUCTURE.md)` | Project directory organization and architectural responsibilities |

---

**End of Structure Documentation**