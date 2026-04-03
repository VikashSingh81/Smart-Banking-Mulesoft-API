# 🚀 Smart Banking API (MuleSoft)

## 📌 Overview

This project is a **Smart Banking API** developed using MuleSoft Anypoint Studio, following API-led connectivity principles.
It provides RESTful services for fetching account details and processing transactions with built-in fraud detection logic.

---

## 🎯 Key Features

* 🔹 Fetch account details using GET API
* 🔹 Process transactions using POST API
* 🔹 Fraud detection for high-value transactions
* 🔹 Dynamic request handling using query parameters
* 🔹 Contextual logging for monitoring and debugging
* 🔹 Error handling for robust API responses

---

## 🏗️ Architecture

This project follows a simplified **API-led approach**:

* **Experience Layer** → Handles client requests
* **Process Layer** → Implements business logic (fraud detection)
* **System Layer** → Provides data (mocked for simplicity)

---

## ⚙️ Technologies Used

* MuleSoft Anypoint Studio
* DataWeave 2.0
* REST APIs
* Postman (for testing)

---

## 🔗 API Endpoints

### 📥 Get Account Details

**Endpoint:**

```
GET /account?accountNumber=12345
```

**Response:**

```json
{
  "accountNumber": "12345",
  "name": "Vikash",
  "balance": 50000
}
```

---

### 💸 Process Transaction

**Endpoint:**

```
POST /transaction
```

**Request Body:**

```json
{
  "accountNumber": 12345,
  "amount": 15000
}
```

**Fraud Response:**

```json
{
  "status": "ALERT",
  "message": "Fraud transaction detected",
  "amount": 15000
}
```

**Success Response:**

```json
{
  "status": "SUCCESS",
  "message": "Transaction successful",
  "amount": 5000
}
```

---

## 📊 Logging Strategy

* Logs incoming requests with account and transaction details
* Logs transaction outcomes (SUCCESS / ALERT)
* Helps in debugging and monitoring API behavior

---

## ⚠️ Error Handling

* Handles invalid or missing input gracefully
* Returns structured JSON error responses
* Improves reliability of the API

---

## 🚀 How to Run

1. Open project in Anypoint Studio
2. Right-click → Run As → Mule Application
3. Test APIs using Postman

---

## 💡 Learning Outcomes

* Understanding of API-led connectivity
* Hands-on MuleSoft API development
* DataWeave transformation
* Logging and error handling

---

## ⭐ Future Enhancements

* Database integration (MySQL)
* JWT Authentication
* CloudHub deployment
* Dashboard integration (Power BI / Tableau)
