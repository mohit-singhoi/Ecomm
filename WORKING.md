
# ShopSphere – Development & Working Documentation

## 1. Project Overview

**Project Name:** ShopSphere  
**Project Type:** Full-Stack E-Commerce Web Application  
**Backend:** Java, Spring Boot  
**Frontend:** HTML5, CSS3, JavaScript, Thymeleaf, Bootstrap  
**Database:** MySQL  
**ORM:** Spring Data JPA / Hibernate  
**Build Tool:** Maven  
**Payment Gateway:** Razorpay  
**Version Control:** Git & GitHub  

**GitHub Repository:**  
https://github.com/mohit-singhoi/Ecomm

ShopSphere is a full-stack e-commerce web application developed using Java Spring Boot. It provides customers with an online shopping platform where they can browse products, manage shopping carts, place orders, make payments, and request returns.

The application also provides an administrative dashboard to manage products, customers, orders, feedback, returns, and refunds.

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Java | Backend programming |
| Spring Boot | Application framework |
| Spring MVC | Request handling |
| Spring Security | Authentication and authorization |
| Spring Data JPA | Database operations |
| Hibernate | Object-relational mapping |
| MySQL | Relational database |
| Thymeleaf | Dynamic HTML rendering |
| HTML5 | Frontend structure |
| CSS3 | Frontend styling |
| JavaScript | Client-side functionality |
| Bootstrap 5 | Responsive UI components |
| Maven | Dependency management |
| Razorpay | Online payment integration |
| Git | Version control |
| GitHub | Source code hosting |

---

## 3. Application Architecture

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
               MYSQL DATABASE
```

### Layer Responsibilities

| Layer | Responsibility |
|---|---|
| Controller | Handles HTTP requests and responses |
| Service | Implements business logic |
| Repository | Performs database operations |
| Model | Defines entities and database relationships |
| Configuration | Configures application components |
| Security | Manages authentication and authorization |
| Templates | Displays dynamic frontend pages |
| Static Resources | Stores CSS, JavaScript and images |

---

## 4. Project Initialization and Configuration

The project was initially created using Spring Boot.

### Initial Setup

1. Created the Spring Boot project.
2. Configured Maven dependencies.
3. Established the Java package structure.
4. Configured MySQL database connectivity.
5. Integrated Spring Data JPA and Hibernate.
6. Configured Thymeleaf for frontend rendering.
7. Configured application properties.
8. Started the application locally.

### Application Configuration

Main configuration file:

`src/main/resources/application.properties`

Responsibilities:

- Application server configuration.
- MySQL database connection.
- Hibernate and JPA settings.
- File upload configuration.
- Razorpay configuration.
- Other application properties.

**Local Development URL:**

`http://localhost:8080`

**Database Name:** `ecommerce`

---

## 5. User Registration and Authentication

ShopSphere provides customer registration and authentication functionality.

### 5.1 User Registration

Registration workflow:

1. Customer opens the registration page.
2. Customer enters the required details.
3. The application validates the submitted information.
4. Password is encrypted using BCrypt.
5. User information is saved in MySQL.
6. Customer can log in using registered credentials.

### 5.2 User Login

Login workflow:

1. Customer opens the login page.
2. Customer enters login credentials.
3. Spring Security authenticates the credentials.
4. The application checks account status and role.
5. An active authorized user can access protected pages.

### 5.3 Authentication Features

- User registration.
- User login and logout.
- BCrypt password encryption.
- Role-based authorization.
- Active account management.
- Deactivated account restrictions.
- Password reset functionality.

**Important Routes:**

| Route | Purpose |
|---|---|
| `/users/register` | User registration |
| `/userlogin` | Customer login |

---

## 6. Admin Authentication and Dashboard

ShopSphere provides a separate administration area.

### Admin Features

- Separate admin login.
- Admin dashboard.
- Role-based access control.
- Admin navigation.
- Reusable admin navbar and footer fragments.
- Protected admin routes.
- Access to management modules.

**Important Routes:**

| Route | Purpose |
|---|---|
| `/adminlogin` | Admin login |
| `/admin/**` | Admin operations |
| `/admin/dashboard` | Admin dashboard |

The application uses Spring Security to protect administrative functionality.

---

## 7. Product Management

Product Management allows administrators to manage the ShopSphere product catalog.

### 7.1 Product Operations

Administrators can:

- Add new products.
- View product details.
- Edit existing products.
- Delete products.
- Manage product categories.
- Update product descriptions.
- Update product prices.
- Manage product availability.
- Search products.
- Filter products by category.

### 7.2 Product Entity

The Product entity is located in:

`com.example.mohit.Ecomm.model.Product`

Existing fields:

| Field | Purpose |
|---|---|
| id | Unique product identifier |
| name | Product name |
| description | Product description |
| price | Product price |
| imageUrl | Existing product image URL |
| category | Product category |
| active | Product availability status |

The existing `imageUrl` field is preserved for backward compatibility.

### 7.3 Product Image Management

ShopSphere supports multiple product image handling.

Features:

- External image URL.
- Multiple image uploads.
- Image preview before submission.
- Primary image selection.
- Image removal before submission.
- Supported formats: JPG, PNG and WEBP.
- Maximum six selected images.
- Maximum 5 MB per image.
- Existing URL-based product compatibility.

### 7.4 Product Image Storage

Uploaded images are stored in:

`uploads/products/`

### 7.5 Product Deletion

Product deletion must respect database relationships.

If an order item references a product, the application must handle the foreign-key relationship before deleting the product.

A product referenced by an existing order should not be deleted in a way that damages historical order records.

**Status:** Product management implemented. Continue verifying deletion and image-management edge cases.

---

## 8. Product Browsing and Details

Customers can browse the available ShopSphere product catalog.

### Features

- Product listing.
- Product images.
- Product names.
- Product prices.
- Product categories.
- Product descriptions.
- Individual product details.

Customers can open the product details page to view more information about a selected product.

**Important Route:**

`/products/{id}`

---

## 9. Shopping Cart

The shopping cart allows customers to collect products before checkout.

### Shopping Cart Workflow

1. Customer selects a product.
2. Customer adds the product to the cart.
3. Customer views selected products.
4. Customer updates quantities where supported.
5. Customer reviews the cart.
6. Customer proceeds to checkout.

The cart provides the transition between product browsing and order placement.

---

## 10. Checkout and Order Placement

The checkout module processes customer order information.

### Order Placement Workflow

1. Customer reviews the shopping cart.
2. Customer proceeds to checkout.
3. Customer provides or confirms the required order details.
4. Customer selects an available payment method.
5. The application processes the order workflow.
6. Order and order-item information are saved.
7. Customer can view the placed order.

**Important Route:**

`/orders/place/{userId}`

---

## 11. Payment Integration

ShopSphere supports two payment methods:

1. Cash on Delivery (COD).
2. Online Payment through Razorpay.

### 11.1 Cash on Delivery

COD workflow:

1. Customer selects COD.
2. Customer places the order.
3. The application records the COD payment method.
4. Payment is collected when the order is delivered.

### 11.2 Razorpay Online Payment

Online payment workflow:

1. Customer selects online payment.
2. Application initiates Razorpay checkout.
3. Customer completes the payment.
4. Payment information is received by the application.
5. Backend verifies payment details.
6. Payment and order statuses are updated according to the result.

### 11.3 Payment Verification

Payment verification includes checking the payment information and the validity of the payment response.

### 11.4 Testing

Razorpay Test Mode checkout was successfully tested using a ₹499 test transaction.

**Important:** Test Mode transactions do not transfer real money.

Further refund and reconciliation testing is required.

---

## 12. Order Management

Order Management allows customers and administrators to manage order information.

### Customer Features

- View My Orders.
- View order details.
- Check order status.
- Check payment information.
- Access eligible cancellation operations.
- Access eligible return operations.

### Admin Features

- View customer orders.
- Manage order information.
- Update order processing status.
- Monitor order progress.

Order management maintains the relationship between customers, orders, and individual order items.

---

## 13. Order Cancellation

ShopSphere includes order cancellation functionality.

### Cancellation Workflow

1. Customer opens My Orders.
2. Customer selects an eligible order.
3. Application checks the current order status.
4. Application validates cancellation eligibility.
5. Cancellation is processed when permitted.
6. Order status is updated.

Cancellation must respect the existing order and payment workflow.

---

## 14. Return Management

ShopSphere provides a return request system for eligible delivered orders.

### 14.1 Return Eligibility

The current return eligibility rules include:

- Order must have Delivered status.
- Delivery date must be available.
- Return request must be submitted within seven days of delivery.
- Return quantity must be valid.
- An existing blocking return request must not exist for the same order item.

### 14.2 Supported Return Reasons

1. Damaged or defective.
2. Wrong product.
3. Differs from description.
4. Size or fit.
5. Other.

### 14.3 Return Request Workflow

1. Customer opens My Orders.
2. Customer selects an eligible order item.
3. Customer submits a return request.
4. Customer selects a return reason.
5. Customer can provide an additional description.
6. Customer can optionally upload an evidence image.
7. Application validates return eligibility.
8. Return request is saved.
9. Administrator reviews the request.

### 14.4 Return Evidence Storage

Evidence images are stored in:

`uploads/returns/`

### 14.5 Return Statuses

The return workflow uses the following statuses:

| Status | Meaning |
|---|---|
| REQUESTED | Customer submitted a return request |
| APPROVED | Return request approved |
| PICKUP_PENDING | Return pickup is pending |
| RETURN_RECEIVED | Returned product received |
| REFUND_INITIATED | Refund processing started |
| REFUNDED | Refund completed |

### 14.6 Return Request Date

The original request date is stored separately using the request date field.

This ensures that the original customer request date remains unchanged when administrators process the return later.

---

## 15. Refund Management

ShopSphere supports refund processing for eligible return requests.

### 15.1 Online Payment Refund

Online payment refunds are integrated with Razorpay.

Before initiating a refund, the application validates:

- Return request identifier.
- Return request status.
- Existing refund status.
- Original payment method.
- Payment status.
- Razorpay payment ID.
- Original payment amount.
- Refund amount.
- Previously refunded amount.

### 15.2 Refund Amount Calculation

Refund amount is calculated using:

`Refund Amount = Purchase Price × Return Quantity`

The application validates the refund amount against the original payment and existing refunds.

### 15.3 COD Refund

COD orders do not have an original Razorpay payment transaction.

Therefore, COD refunds require a separate manual refund workflow.

### 15.4 Refund Status Tracking

Refund processing status is maintained separately from the return request status.

The application prevents duplicate refund initiation based on the existing refund status.

### 15.5 Refund Testing

Razorpay Test Mode must be used for testing the online refund workflow.

Test payment IDs must be used for test refund operations.

**Status:** Refund implementation developed. Complete end-to-end verification and reconciliation testing before production use.

---

## 16. Feedback Management

ShopSphere includes customer feedback functionality.

### Customer Features

- Submit feedback.
- Provide feedback information.
- Receive acknowledgement through email.

### Admin Features

- View submitted feedback.
- Open feedback details.
- Review customer feedback.
- Send an administrative response.

### Email Notifications

The application supports:

- Feedback submission acknowledgement emails.
- Admin response notification emails.

The admin response email includes the customer's name, administrator response, and ShopSphere Support Team signature.

---

## 17. File Upload Management

ShopSphere uses local file storage for uploaded images.

Current upload structure:

```text
uploads/
│
├── products/
│   └── Product images
│
└── returns/
    └── Return evidence images
```

### Product Uploads

Used for product images uploaded through the admin product form.

### Return Uploads

Used for optional evidence images attached to return requests.

External product image URLs are also supported.

---

## 18. Database Management

**Database:** `ecommerce`  
**Database Engine:** MySQL

The application uses Spring Data JPA and Hibernate.

### Major Entities

| Entity | Responsibility |
|---|---|
| User | Customer and administrator information |
| Product | Product catalog |
| Orders | Customer order information |
| OrderItem | Individual products in orders |
| ReturnRequest | Product return requests |
| Feedback | Customer feedback |
| Payment-related records | Payment information |

### Database Relationships

The application maintains relationships between:

- Users and orders.
- Orders and order items.
- Products and order items.
- Users and return requests.
- Order items and return requests.

Database constraints protect related records from invalid deletion.

---

## 19. Security Implementation

ShopSphere uses Spring Security.

### Security Features

- User authentication.
- Admin authentication.
- BCrypt password encoding.
- Role-based authorization.
- Protected administrative routes.
- Protected customer operations.
- CSRF protection.
- Account status validation.
- Session-based access control.

The security configuration uses separate filter chains for administrative and customer access.

---

## 20. UI and Responsive Design

The application uses Thymeleaf, HTML, CSS, JavaScript and Bootstrap.

### UI Components

- Customer navigation.
- Admin navigation.
- Admin footer.
- Product listing.
- Product details.
- Registration and login forms.
- Product management forms.
- Image upload gallery.
- Order management pages.
- Return request pages.
- Feedback pages.

### Reusable Fragments

Admin pages use existing reusable fragments:

```html
<div th:replace="~{fragments/admin-navbar :: adminNavbar}"></div>

<div th:replace="~{fragments/admin-footer :: adminFooter}"></div>
```

These fragment references should be preserved when modifying existing admin templates.

### Responsive Design

CSS media queries are used to support desktop, tablet and mobile layouts.

---

## 21. Important Project Routes

The following routes have been identified in the current implementation context.

| Route | Purpose |
|---|---|
| `/userlogin` | Customer login |
| `/adminlogin` | Admin login |
| `/users/register` | User registration |
| `/admin/dashboard` | Admin dashboard |
| `/admin/**` | Administrative operations |
| `/admin/products` | Product management |
| `/admin/products/add` | Add product page |
| `/admin/products/save` | Product submission |
| `/products/{id}` | Product details |
| `/orders/place/{userId}` | Order placement |

Additional routes should be verified from the actual controllers before documenting them.

---

## 22. Development Guidelines

The following rules should be followed during further development:

1. Inspect existing implementation before modifying a feature.
2. Preserve existing working functionality.
3. Avoid unnecessary backend changes for frontend-only tasks.
4. Preserve existing routes and package names.
5. Reuse existing Thymeleaf fragments.
6. Avoid duplicate controllers and services.
7. Preserve the Product `imageUrl` field.
8. Maintain database relationships.
9. Validate sensitive operations on the backend.
10. Test related features after every significant change.
11. Keep credentials and API secrets private.
12. Update documentation after completing new features.

---

## 23. Testing Checklist

Use this checklist during final application testing.

### Authentication

- [ ] User registration.
- [ ] User login.
- [ ] Admin login.
- [ ] BCrypt password verification.
- [ ] Deactivated account restriction.
- [ ] Role-based access control.

### Product Management

- [ ] Add product.
- [ ] View product.
- [ ] Edit product.
- [ ] Delete product.
- [ ] Search products.
- [ ] Filter by category.
- [ ] External image URL preview.
- [ ] Multiple image upload.
- [ ] Primary image selection.
- [ ] Image removal.
- [ ] Image validation.

### Shopping and Orders

- [ ] Product browsing.
- [ ] Product details.
- [ ] Add to cart.
- [ ] Update cart quantities.
- [ ] Checkout.
- [ ] COD order placement.
- [ ] Razorpay payment.
- [ ] My Orders.
- [ ] Order cancellation.

### Returns and Refunds

- [ ] Seven-day eligibility validation.
- [ ] Return reason validation.
- [ ] Return evidence upload.
- [ ] Admin return review.
- [ ] Return status updates.
- [ ] Online refund verification.
- [ ] COD refund workflow.
- [ ] Duplicate refund prevention.

### Feedback

- [ ] Feedback submission.
- [ ] Admin feedback view.
- [ ] Admin response.
- [ ] Email acknowledgement.
- [ ] Admin response email.

### UI

- [ ] Desktop layout.
- [ ] Tablet layout.
- [ ] Mobile layout.
- [ ] Navigation.
- [ ] Forms.
- [ ] Image previews.
- [ ] Error and success messages.

---

## 24. Development Status

ShopSphere has progressed through its main development modules:

- Spring Boot project setup.
- MySQL database integration.
- Customer authentication.
- Admin authentication.
- Product management.
- Product image management.
- Shopping cart.
- Checkout.
- Order management.
- COD payment.
- Razorpay integration.
- Order cancellation.
- Return management.
- Refund processing.
- Feedback management.
- Admin dashboard and UI.

The remaining work includes final integration testing, payment/refund verification, resolving known edge cases, and preparing the application for deployment.

---

## 25. Future Improvements

Potential improvements include:

- Enhanced order tracking.
- Improved admin analytics and reporting.
- Additional payment reconciliation.
- Permanent customer deletion with relationship handling.
- Enhanced product image management.
- Improved security auditing.
- Privacy Policy page.
- Terms and Conditions page.
- Production deployment.

---

## 26. Documentation Maintenance

ShopSphere maintains three primary documentation files.

| File | Purpose |
|---|---|
| 📖 [README.md](README.md) | Project overview, features, setup and usage |
| ⚙️ [WORKING.md](WORKING.md) | Development history and application workflows |
| 🏗️ [STRUCTURE.md](STRUCTURE.md) | Project folder and package organization |

Update this document whenever a major feature is added, modified, tested, or fixed.

---

**Project:** ShopSphere  
**Repository:** https://github.com/mohit-singhoi/Ecomm  
**Documentation:** WORKING.md  
**Status:** Development documentation
