# Atelier — Premium Menswear E-Commerce Platform

Atelier is a premium, fully responsive, and feature-rich menswear e-commerce application. It is built with a decoupled architecture utilizing a modern **Angular v20 + Bootstrap 5** frontend client and a robust **Spring Boot 3 + Hibernate + MySQL** backend server.

---

## 🏗️ System Architecture

```mermaid
graph TD
    subgraph Frontend [Angular Client: Port 4200]
        A[App Router] --> B[Storefront Catalog]
        A --> C[Product Details & Sizing]
        A --> D[Cart & Promos]
        A --> E[Secure Checkout]
        A --> F[Payment Sandbox]
        A --> G[Orders History & Tracking]
        A --> H[Auth Suite: OTP / JWT]
        A --> I[Admin Control Room]
    end

    subgraph Backend [Spring Boot API: Port 9090]
        J[REST Controllers] --> K[Services Layer]
        K --> L[Spring Data JPA Repositories]
        M[Spring Security + JWT Filter] -.-> J
        N[Flyway Migrations] -.-> L
    end

    subgraph Database [MySQL Server: Port 3306]
        O[(ecommerse DB Schema)]
    end

    B & C & D & E & F & G & H & I -->|API Proxy: /api/*| J
    L --> O
```

---

## ✨ Features Checklist

### 1. Customer Storefront
* **Dynamic Catalog**: Full search bar querying, category filters (Suits, Shirts), sorting (Price, Name), and paginated layouts.
* **Product details & Sizing**: Sizing/color variant selectors, dynamic inventory levels display, and responsive imagery.
* **Voucher System**: Validate promo codes (e.g. `WELCOME10` for percentages, fixed discounts, etc.) during checkout.
* **Smart Cart**: Real-time tax (8%), shipping fee calculations, and discount updates.
* **Secure Checkout**: Multi-step forms offering **Cash on Delivery (COD)** or **Credit/Debit Card** payment modes.
* **Payment Sandbox**: Interactive credit card emulator validating mock transactions with the backend.
* **Order History & Real-Time Tracking**: Visual step progress tracker pipeline showing order status updates:
  * `PLACED` &rarr; `CONFIRMED` &rarr; `PACKED` &rarr; `SHIPPED` &rarr; `DELIVERED`.
* **Reviews & Feedback**: Customers can submit rating stars and descriptions for delivered items.

### 2. Security & Authentication
* **JWT Token Security**: Interceptors auto-inject headers, refresh expired sessions, and guard administrative portals.
* **OTP Email Validation**: Code-based verification checks sent to terminal logs (simulated SMTP) during signups and resets.

### 3. Admin Control Room (Dashboard)
* **Dispatch Feed**: Move order statuses step-by-step or trigger cancellations and refunds.
* **Return Queue**: Audit return requests with reasons and execute refund payments.
* **Catalog Inventory Controller**: Add/edit catalog products and variants (SKUs, price, size, color), and edit stock levels.
* **Voucher Code Generator**: Create/modify promo code targets, max uses, and activation dates.
* **Reports & Analytics Tab**:
  * Date range selector querying completed dispatches.
  * Real-time calculation of **Total Revenue**, **Completed Orders**, **AOV (Average Order Value)**, and **Unique Customers count**.
  * Complete export table logs.

---

## 🚀 Step-by-Step Setup Guide

### 📋 Prerequisites
Ensure the following are installed on the target machine:
* **Java JDK 21** or higher
* **Node.js v20** or higher (with npm)
* **MySQL Server** running locally on port `3306`

---

### 1. Database Configuration
1. Open your MySQL client (e.g. MySQL Workbench, Command Line, or DBeaver) and log in.
2. Run the following command to create the schema:
   ```sql
   CREATE DATABASE ecommerse;
   ```

---

### 2. Start the Backend API (Port 9090)
1. Navigate to the project root directory.
2. Set your MySQL credentials as environment variables:
   * **PowerShell (Windows)**:
     ```powershell
     $env:MYSQL_USER="root"
     $env:MYSQL_PASSWORD="your_mysql_password_here"
     ```
   * **CMD (Windows)**:
     ```cmd
     set MYSQL_USER=root
     set MYSQL_PASSWORD=your_mysql_password_here
     ```
   * **Terminal (macOS/Linux)**:
     ```bash
     export MYSQL_USER="root"
     export MYSQL_PASSWORD="your_mysql_password_here"
     ```
3. Run the Spring Boot application using Maven:
   * **Windows**:
     ```cmd
     mvnw.cmd -DskipTests spring-boot:run
     ```
   * **macOS/Linux**:
     ```bash
     ./mvnw -DskipTests spring-boot:run
     ```
4. The backend runs on `http://localhost:9090`. Flyway will automatically run script migrations and set up all database tables on startup.
5. **Default Admin User**: The system pre-seeds an administrative account on boot:
   * **Email**: `admin@atelier.com`
   * **Password**: `admin123`

---

### 3. Start the Frontend client (Port 4200)
1. Open a new terminal window and navigate to the `frontend/` directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the Angular development server:
   ```bash
   npm run start
   ```
4. Open your web browser and navigate to:
   ```
   http://localhost:4200
   ```

---

## 🛠️ How It Works (Developer Details)

### 1. API Reverse Proxying
To prevent CORS (Cross-Origin Resource Sharing) blockages during development, Angular is configured with a proxy server:
* `proxy.conf.json` maps any outgoing browser calls beginning with `/api` to the backend server at `http://localhost:9090`.
* In local runs, accessing `/api/products` retrieves data from `http://localhost:9090/api/products` seamlessly.

### 2. Automatic JWT Interceptor
* `auth.interceptor.ts` acts as a middleware in the Angular pipeline.
* It extracts the `accessToken` from local storage and appends it as a `Bearer` token to the headers of all outgoing HTTP requests.
* If a request fails with `401 Unauthorized` (due to expired session), the interceptor automatically calls the backend refresh endpoint to renew the token without interrupting the user.

### 3. Database migrations (Flyway)
* Located in `src/main/resources/db/migration/`.
* Flyway reads incremental SQL files on boot to apply new schema structures (e.g. reviews, returns, promo targets) chronologically, keeping database states synchronized.
