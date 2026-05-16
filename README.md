# 🛍️ Ciclone E-Commerce Backend API

A complete, robust RESTful API for an e-commerce platform built with **Node.js**, **Express**, and **MongoDB**. 

This application provides the core functionality required to run a scalable modern e-commerce platform, including secure authentication, product and inventory management, order processing, payment gateway integration (SSLCommerz), real-time notifications via Socket.io, email/SMS services, and third-party courier tracking.

---

## 🚀 Features

- **Robust Authentication & Authorization:**
  - JWT-based authentication (Access and Refresh tokens).
  - Role-based Access Control (RBAC) with detailed permissions.
  - Password encryption using Bcrypt.
- **Product Management:**
  - Create and manage Products, Variants, Categories, Subcategories, and Brands.
- **Order & Cart Management:**
  - Full shopping cart functionality.
  - Comprehensive order lifecycle management.
- **Payment Integration:**
  - Secure payments via SSLCommerz.
- **Media Storage:**
  - Cloudinary integration for scalable image uploads and management using Multer.
- **Logistics & Delivery:**
  - Courier integration using Packzy API.
  - Dynamic delivery charge management.
- **Marketing & Promotions:**
  - Support for Coupons, Discounts, and promotional Banners.
- **Notifications & Communication:**
  - Email sending with Nodemailer.
  - SMS notifications using BulkSMSbd.
  - Real-time updates with Socket.io.
- **Utilities:**
  - Barcode & QR Code generation (via `bwip-js` & `qrcode`).
  - Validation with Joi.

---

## 🛠️ Technology Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB & Mongoose
- **Real-Time Engine:** Socket.io
- **Authentication:** JSON Web Tokens (JWT) & bcrypt
- **File Uploads:** Multer & Cloudinary
- **Validations:** Joi
- **Payments:** SSLCommerz
- **Mailing:** Nodemailer

---

## 📂 Project Structure

```
Server/
├── src/
│   ├── controller/      # Contains all route handlers and business logic
│   ├── database/        # Database connection configuration
│   ├── helpers/         # Reusable helper functions
│   ├── middleware/      # Custom middlewares (auth, file uploads, etc.)
│   ├── model/           # Mongoose schemas & models
│   ├── routes/api/      # Express API routes
│   ├── seeders/         # Scripts for populating default DB data
│   ├── soket/           # Socket.io configuration and event handlers
│   ├── template/        # Email/SMS templates
│   ├── utils/           # Utility classes/functions
│   └── validation/      # Joi schemas for request validation
├── public/              # Static files
├── .env                 # Environment variables (not checked into git)
├── .env.sample          # Template for environment variables
├── index.js             # Main application entry point
└── package.json         # Project dependencies and scripts
```

---

## ⚙️ Setup & Installation

### 1. Prerequisites
- **Node.js** (v14+ recommended)
- **MongoDB** cluster (local or MongoDB Atlas)
- **Cloudinary** account
- **SSLCommerz** sandbox/live account
- App Password for **Gmail** (for Nodemailer)

### 2. Clone the Repository
```bash
git clone <repository-url>
cd ciclone/Server
```

### 3. Install Dependencies
```bash
npm install
```

### 4. Environment Variables Configuration
Duplicate the `.env.sample` file and rename it to `.env`. Fill in the required values:

```bash
cp .env.sample .env
```
*(Check `.env.sample` for details on required API keys and DB URI.)*

### 5. Seed the Database
Before starting the application, you must seed the roles and permissions into the database.
```bash
npm run seedrole
npm run seedpermission
```

### 6. Run the Application
**For Development:**
```bash
npm run dev
```

**For Production:**
```bash
npm start
```

The server will typically start on `http://localhost:5000` (depending on the `PORT` defined in your `.env`).

---

## 📘 API Endpoints Summary

The API routes are prefixed by `/api/v1` (as configured in `BASE_API`). The project is divided into several modules:

- **Authentication & Users:** `/user`, `/userCreate`, `/userPermission`
- **Product Catalog:** `/product`, `/variant`, `/category`, `/subcategory`, `/brand`
- **Marketing:** `/banner`, `/coupon`, `/discount`
- **Sales:** `/cart`, `/order`, `/payment`, `/deliveryCharge`
- **Interactions:** `/customerReview`

> **Note:** For specific request payloads and query parameters, please refer to the corresponding route files in `src/routes/api/`.

---

## 🧑‍💻 Scripts

- `npm run start` - Starts the application using Nodemon (Standard execution).
- `npm run dev` - Starts the application with plain node.
- `npm run socket` - Runs a test client script for Socket.io.
- `npm run seedrole` - Executes the role seeding script.
- `npm run seedpermission` - Executes the permission seeding script.

---

## 📄 License
This project is licensed under the ISC License.
