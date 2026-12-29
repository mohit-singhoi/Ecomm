
# 🛒 ShopSphere – E-Commerce Web Application

ShopSphere is a full-stack e-commerce web application developed using Java and Spring Boot. It provides a complete online shopping experience with product browsing, user authentication, shopping cart management, order processing, online payments, and return/refund functionality.

The application also includes a dedicated Admin Dashboard for managing products, users, orders, customer feedback, and return requests.

---

## 🚀 Features

### 👤 User Features

- User Registration and Login
- Secure Password Encryption using BCrypt
- Role-Based Authentication and Authorization
- Browse and Search Products
- Product Categories and Filtering
- Detailed Product Information
- Product Image Gallery
- Shopping Cart Management
- Checkout and Order Placement
- Cash on Delivery (COD)
- Online Payment Integration using Razorpay
- Order History and Order Tracking
- Order Cancellation for Eligible Orders
- Product Return Requests
- Return Reason and Evidence Upload
- Refund Processing
- Email Notifications

### 🛠️ Admin Features

- Admin Login and Role-Based Access
- Admin Dashboard
- Product Management
- Add, View, Edit, and Manage Products
- Product Image Upload and Gallery Management
- Product Activation and Deactivation
- User Management
- Order Management
- Customer Feedback Management
- Return Request Management
- Return Status Processing
- Online Refund Processing
- COD Refund Management

### 💳 Payment and Refund System

- Razorpay Online Payment Integration
- Payment Status Verification
- Support for Cash on Delivery
- Return Eligibility Validation
- Refund Amount Calculation
- Razorpay Refund Integration
- Refund Status Management

> Razorpay integration has been tested in Test Mode. Test Mode transactions do not transfer real money.

---

## 🧰 Tech Stack

### Backend
- Java
- Spring Boot
- Spring MVC
- Spring Security
- Spring Data JPA
- Hibernate
- Maven

### Frontend
- HTML5
- CSS3
- JavaScript
- Thymeleaf
- Bootstrap

### Database
- MySQL

### Payment Integration
- Razorpay

### Development Tools
- IntelliJ IDEA / Eclipse / Spring Tool Suite
- Visual Studio Code
- Git
- GitHub
- MySQL Workbench
- Postman

---

## 🏗️ Project Architecture

ShopSphere follows a layered application architecture to separate responsibilities and improve maintainability.

    ShopSphere
    │
    ├── Controller Layer
    │   ├── Handles HTTP requests
    │   ├── Manages application routes
    │   └── Returns Thymeleaf views
    │
    ├── Service Layer
    │   ├── Business logic
    │   ├── Order processing
    │   ├── Payment processing
    │   └── Return and refund handling
    │
    ├── Repository Layer
    │   ├── Database operations
    │   └── Spring Data JPA repositories
    │
    ├── Model / Entity Layer
    │   ├── User
    │   ├── Product
    │   ├── Orders
    │   ├── OrderItem
    │   └── ReturnRequest
    │
    ├── Thymeleaf Templates
    │   ├── User Pages
    │   ├── Product Pages
    │   ├── Order Pages
    │   └── Admin Dashboard
    │
    ├── Static Resources
    │   ├── CSS
    │   ├── JavaScript
    │   └── Images
    │
    └── Upload Directories
        ├── uploads/products
        └── uploads/returns

---

## ⚙️ Prerequisites

Before running the application, make sure the following software is installed:

- Java Development Kit (JDK)
- Maven
- MySQL Server
- Git
- An IDE such as IntelliJ IDEA, Eclipse, or Spring Tool Suite

---

## 📥 Installation and Setup

### 1. Clone the Repository

    git clone https://github.com/mohit-singhoi/Ecomm.git

### 2. Navigate to the Project Directory

    cd Ecomm

### 3. Create the MySQL Database

Open MySQL Workbench or MySQL Command Line and execute:

    CREATE DATABASE ecommerce;

### 4. Configure Database Credentials

Open the following file:

    src/main/resources/application.properties

Configure your MySQL connection:

    spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce
    spring.datasource.username=YOUR_MYSQL_USERNAME
    spring.datasource.password=YOUR_MYSQL_PASSWORD

    spring.jpa.hibernate.ddl-auto=update
    spring.jpa.show-sql=true

Replace the username and password with your own MySQL credentials.

### 5. Configure Razorpay

Add your Razorpay Test Mode credentials to your application's configuration.

    razorpay.key.id=YOUR_RAZORPAY_KEY_ID
    razorpay.key.secret=YOUR_RAZORPAY_KEY_SECRET

Use the property names expected by your existing Razorpay configuration if they differ.

**Security Note:** Never upload database passwords, Razorpay secrets, or other private credentials to GitHub.

### 6. Run the Application

Using Maven:

    mvn spring-boot:run

Or run the main Spring Boot application class from your IDE.

### 7. Open the Application

    http://localhost:8080

---

## 🔗 Important Application Routes

| Route | Description |
|---|---|
| `/` | Application home page |
| `/products` | Product listing |
| `/products/{id}` | Product details |
| `/users/register` | User registration |
| `/userlogin` | User login |
| `/adminlogin` | Admin login |
| `/admin/**` | Admin dashboard and management |
| `/orders/place/{userId}` | Order placement |

---

## 📦 Product Management

ShopSphere supports product management through the Admin Dashboard.

Administrators can:

- Add new products
- Update product information
- Manage product categories
- Upload product images
- Maintain product image galleries
- Activate or deactivate products

The Product entity maintains the existing `imageUrl` field for backward compatibility while supporting multiple product images.

---

## 🔄 Return and Refund Workflow

The application includes a return and refund management workflow.

1. The customer places an order.
2. The order is delivered.
3. The customer requests a return within the eligible return period.
4. The customer selects a return reason and optionally uploads evidence.
5. The administrator reviews the request.
6. The return request progresses through the return processing statuses.
7. After the returned product is received, the refund can be initiated when eligible.
8. The refund status is updated after processing.

Return eligibility and refund processing are validated using order status, delivery date, payment status, return quantity, and refund information.

---

## 🔐 Security

ShopSphere includes:

- Spring Security
- Role-Based Access Control
- BCrypt Password Encryption
- Protected Admin Routes
- User Authentication
- Session-Based Access Management
- CSRF Protection

Sensitive configuration values should be stored securely and excluded from version control.

---

Add screenshots of your application's main pages here to make the repository more attractive and easier to understand.
## 📸 Application Screenshots

The following screenshots demonstrate the customer-facing pages and administrative features of the ShopSphere E-commerce Application.

---

## 🛍️ Public Pages

The public section provides a complete shopping experience, including product browsing, user authentication, account management, checkout, payments, and customer support.

### 🏠 Home & Information Pages

| Home Page | Home Page After Login |
|---|---|
| <img src="screenshots/Public_SS/01_HomePage.png" width="450"> | <img src="screenshots/Public_SS/12_HomePage1.png" width="450"> |
| **ShopSphere Home Page** | **Home Page with User Account** |

| About | Contact Us |
|---|---|
| <img src="screenshots/Public_SS/04_About.png" width="450"> | <img src="screenshots/Public_SS/05_ContactUs.png" width="450"> |
| **About ShopSphere** | **Contact & Support** |

| FAQ | Search Products |
|---|---|
| <img src="screenshots/Public_SS/06_Faq.png" width="450"> | <img src="screenshots/Public_SS/07_SearchProduct.png" width="450"> |
| **Frequently Asked Questions** | **Search Products** |

---

### 🔐 Authentication & Account Management

| Signup | Create Account |
|---|---|
| <img src="screenshots/Public_SS/08_Signin.png" width="450"> | <img src="screenshots/Public_SS/09_CreateAcc.png" width="450"> |
| **User Sign In** | **User Registration** |

| Admin Login | User Profile |
|---|---|
| <img src="screenshots/Public_SS/10_AdminLogin.png" width="450"> | <img src="screenshots/Public_SS/13_Profile.png" width="450"> |
| **Admin Login Page** | **User Profile & Account** |

| Feedback | Account Settings |
|---|---|
| <img src="screenshots/Public_SS/14_Feedback.png" width="450"> | <img src="screenshots/Public_SS/16_AccountSetting.png" width="450"> |
| **Customer Feedback** | **Account Settings** |

---

### 🛒 Product & Shopping

| Products | Product Listing |
|---|---|
| <img src="screenshots/Public_SS/02_Products.png" width="450"> | <img src="screenshots/Public_SS/03_Products.png" width="450"> |
| **Browse Products** | **Product Catalog** |

| Product Details | Checkout |
|---|---|
| <img src="screenshots/Public_SS/17_Product.png" width="450"> | <img src="screenshots/Public_SS/18_CheckOut.png" width="450"> |
| **Product Details & Purchase Options** | **Order Checkout** |

---

### 💳 Payment & Returns

| Payment | Payment Page |
|---|---|
| <img src="screenshots/Public_SS/19_Payment.png" width="450"> | <img src="screenshots/Public_SS/20_PaymentPage.png" width="450"> |
| **Payment Confirmation** | **Online Payment Processing** |

| Return & Replacement | Customer Feedback |
|---|---|
| <img src="screenshots/Public_SS/15_Return_replace.png" width="450"> | <img src="screenshots/Public_SS/14_Feedback.png" width="450"> |
| **Return & Replacement Request** | **Customer Feedback** |

---

## 🔐 Admin Panel

The ShopSphere Admin Panel provides centralized management of products, users, orders, returns, and customer feedback.

### 📊 Admin Dashboard

<img src="screenshots/Admin_SS/01_AdminDashboard.png" width="900">

**Admin Dashboard**

---

### 🛒 Product Management

| Manage Products | Product Management |
|---|---|
| <img src="screenshots/Admin_SS/02_ManageProducts.png" width="450"> | <img src="screenshots/Admin_SS/07_ManageProducts1.png" width="450"> |
| **Manage Products** | **Product Management Details** |

| Add Product | Add Product Details |
|---|---|
| <img src="screenshots/Admin_SS/13_AddProducts.png" width="450"> | <img src="screenshots/Admin_SS/14_AddProducts1.png" width="450"> |
| **Add New Product** | **Product Creation Form** |

---

### 👥 User Management

| Manage Users | User Management Details |
|---|---|
| <img src="screenshots/Admin_SS/03_ManageUsers.png" width="450"> | <img src="screenshots/Admin_SS/08_ManageUsers1.png" width="450"> |
| **Manage Users** | **User Management Details** |

---

### 📦 Order Management

| Manage Orders | Order Details |
|---|---|
| <img src="screenshots/Admin_SS/04_ManageOrders.png" width="450"> | <img src="screenshots/Admin_SS/09_OrderDetails.png" width="450"> |
| **Manage Customer Orders** | **Order Details & Status Management** |

| Order Details & Management | Additional Order Details |
|---|---|
| <img src="screenshots/Admin_SS/11_OrderDetails1.png" width="450"> | <img src="screenshots/Admin_SS/09_OrderDetails.png" width="450"> |
| **Order Information** | **Order Management** |

---

### 🔄 Return Management

| Return Requests | Return Request Details |
|---|---|
| <img src="screenshots/Admin_SS/05_ReturnRequest.png" width="450"> | <img src="screenshots/Admin_SS/10_ReturnRequest_Details.png" width="450"> |
| **Manage Return Requests** | **Return Request Details & Processing** |

---

### 💬 Feedback Management

| Feedback Management | Customer Feedback Details |
|---|---|
| <img src="screenshots/Admin_SS/06_FeedbackMgmt.png" width="450"> | <img src="screenshots/Admin_SS/12_CustomerFeedback.png" width="450"> |
| **Manage Customer Feedback** | **Customer Feedback Details** |

---


## 📌 Future Enhancements

- Improved Product Recommendation System
- Advanced Product Filtering
- Wishlist Functionality
- Enhanced Admin Analytics
- Improved Inventory Management
- Additional Payment Options
- Production-Ready Deployment
- Enhanced Automated Testing

---

## 👨‍💻 Developer

**Mohit Kumar**

MCA Graduate | Java Developer | Spring Boot | Backend Development

GitHub: [mohit-singhoi](https://github.com/mohit-singhoi)

---

## 📄 License

This project is developed for educational and portfolio purposes.

A formal open-source license has not yet been specified.

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback.
