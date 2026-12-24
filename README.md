# Java Banking Management System

A console-based Banking Management System developed using **Java and MySQL**. This project allows users to create bank accounts, securely log in, check account balances, deposit money, and withdraw funds through a simple command-line interface.

## Features

- **User Registration:** Create a new user account.
- **User Login:** Authenticate users using email and password.
- **Account Creation:** Create a bank account with a unique account number.
- **Balance Enquiry:** View the current account balance.
- **Money Deposit:** Deposit money into an account.
- **Money Withdrawal:** Withdraw money from an account.
- **Database Integration:** Store and retrieve user and account information using MySQL.

## Technologies Used

- **Programming Language:** Java
- **Database:** MySQL
- **Database Connectivity:** JDBC
- **JDBC Driver:** MySQL Connector/J
- **IDE:** Visual Studio Code

## Concepts Implemented

- Object-Oriented Programming (OOP)
- Classes and Objects
- Encapsulation
- Conditional Statements and Loops
- Exception Handling
- SQL Queries and Database Operations
- JDBC Connectivity

## Project Structure

```text
java-banking-management-system/
│
├── src/
│   ├── AccountManager.java
│   ├── Accounts.java
│   ├── BankingApp.java
│   └── User.java
│
├── lib/
│   └── mysql-connector-j-26.10.0.jar
│
├── out/
│
└── README.md
```

## Prerequisites

Before running this project, make sure you have installed:

1. Java JDK 17 or later
2. MySQL Server
3. MySQL Connector/J
4. Visual Studio Code (or any Java IDE)

## Database Setup

1. Open MySQL Shell or MySQL Command Line Client.
2. Connect using your MySQL root account.
3. Execute the following SQL commands:

```sql
CREATE DATABASE banking_system;

USE banking_system;

CREATE TABLE `User` (
    id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL
);

CREATE TABLE Accounts (
    account_number BIGINT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    balance DECIMAL(15,2) DEFAULT 0.00,
    security_pin VARCHAR(10) NOT NULL
);
```

## Configuration

Open `BankingApp.java` and update the MySQL connection details with your credentials:

```java
String url = "jdbc:mysql://localhost:3306/banking_system";
String username = "root";
String password = "YOUR_MYSQL_PASSWORD";
```

Replace `YOUR_MYSQL_PASSWORD` with your actual MySQL root password.

## How to Run

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/java-banking-management-system.git
```

**2. Open the project directory**

```bash
cd java-banking-management-system
```

**3. Compile the Java source files**

```bash
mkdir out
javac -cp "lib/mysql-connector-j-26.10.0.jar" -d out src/*.java
```

**4. Run the application**

On Windows:

```bash
java -cp "out;lib/mysql-connector-j-26.10.0.jar" BankingApp
```

## Future Enhancements

- Password hashing and improved authentication
- Transaction history
- Fund transfers between accounts
- Input validation and improved error handling
- Enhanced database transaction management

## Author

**Sagar Negi**

- GitHub: [@SagarNegi10](https://github.com/SagarNegi10)

---

*This project was developed for learning and practicing Java programming, Object-Oriented Programming, JDBC, and MySQL database integration.*
