## 🧪 Postman API Test Collection – Restful Booker

This repository contains example **Postman automation tests** created for the **Restful Booker API**.  
The test suite includes end-to-end scenarios such as authentication, booking creation, listing, updating, and deletion.

---

## 🚀 Test Scope

### 🔐 Authentication Tests
- **POST /auth**
- ✔ 200 status validation  
- ✔ Saving the generated token into an environment variable  

---

### 🏨 Booking Operations

#### ✔ Create Booking — **POST /booking**
- 200 status validation  
- Saving **bookingID** into the environment  
- Dynamic **totalPrice** generation using a pre-request script  

#### ✔ Get All Bookings — **GET /booking**
- 200 status validation  

#### ✔ Get Booking by ID — **GET /booking/:id**
- 200 status validation  
- Validating `totalprice` field with the environment value  

#### ✔ Update Booking — **PUT /booking/:id**
- 200 status validation  
- Sending token inside **Cookie**  

#### ✔ Partial Update — **PATCH /booking/:id**
- 200 status validation  

#### ✔ Delete Booking — **DELETE /booking/:id**
- 201 status validation  
- Token-based authorization  

---

## 🧰 Used Features
- Postman Collection Runner  
- Tests tab (`pm.test`, `pm.expect`, `pm.response`)  
- Pre-request Scripts  
- Environment Variables  

---

## 📁 Project Structure

```plaintext
API-Test-POSTMAN/
|
+-- collection/
|   +-- BookingTests.postman_collection.json
|
+-- environment/
|   +-- Test.postman_environment.json
|
+-- README.md
```
---

## ⚙️ How to Run

### 1️⃣ Import Collection & Environment
Postman → **File → Import → Files**
- `collection.json`
- `environment.json`

### 2️⃣ Select the environment
Choose the **Test** environment from the top right corner.

### 3️⃣ Run all tests
Runner → **Run Collection**

---

## 👤 Notes
- These tests are for educational and demonstration purposes.  
- Restful Booker is a public test API and contains no sensitive data.  
- Dynamic data usage is included (`token`, `bookingID`, `random totalPrice`).  
