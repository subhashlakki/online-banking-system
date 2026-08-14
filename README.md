# Online Banking System

## Project Overview
Online Banking System is a full-stack web application that simulates core banking operations. It allows users to register, log in, create accounts, check balances, deposit money, withdraw money, transfer funds, and view transaction history.

## Tech Stack
- Java 21
- Spring Boot
- Spring Data JPA / Hibernate
- Maven
- H2 Database
- HTML
- CSS
- JavaScript
- Postman

## Features
- User Registration
- User Login
- Account Creation
- Get All Accounts
- Get Account By ID
- Balance Inquiry
- Deposit Money
- Withdraw Money
- Transfer Money
- Transaction History
- Validation and Exception Handling

## Project Structure
```text
online-banking/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/subhash/onlinebanking/
│       │       ├── controller/
│       │       ├── dto/
│       │       ├── entity/
│       │       ├── exception/
│       │       ├── repository/
│       │       ├── service/
│       │       └── OnlineBankingApplication.java
│       └── resources/
│           └── application.properties
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── pom.xml
└── README.md
