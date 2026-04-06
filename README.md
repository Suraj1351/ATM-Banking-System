# 🏦 ATM Banking System (Java)

A Java-based ATM Simulator with GUI that replicates real-world banking operations like account creation, login, deposit, withdrawal, and balance inquiry using MySQL database.

---

## 🚀 Features

* 🔐 User Signup & Login (PIN-based)
* 💰 Balance Inquiry
* 💵 Cash Withdrawal
* 💳 Deposit Money
* ⚡ Fast Cash
* 🔄 PIN Change
* 🧾 Mini Statement
* 🏦 MySQL Database Integration

---

## 🛠️ Tech Stack

* **Language:** Java
* **UI:** Java Swing
* **Database:** MySQL
* **Concepts:** OOP, Event Handling

---

## 📦 Required Dependencies / Libraries

Make sure you install and add these before running:

### ☕ Java Development Kit (JDK)

* Install OpenJDK 17 or above

---

### 🗄️ MySQL Connector (JDBC)

* Required to connect Java with MySQL
* Add `mysql-connector-java.jar`

---

### 📅 JCalendar Library

* Used for date selection in Signup form
* Add `jcalendar.jar`

---

## ⚙️ Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/Suraj1351/ATM-Banking-System.git
```

---

### 2. Open Project in IDE

* Open **IntelliJ IDEA / Eclipse**
* Click **Open**
* Select project folder

---

### 3. Add External Libraries

#### IntelliJ:

* File → Project Structure → Libraries
* Add:

  * mysql-connector-java.jar
  * jcalendar.jar

---

### 4. Setup Database

* Install MySQL
* Create database (example: `atm_system`)
* Update DB connection in your code (`Con.java`)

---

### 5. Run Project

Run this file:

```bash
src/atm/simulator/main_Class.java
```

---

## 📂 Project Structure

```
ATM-Banking-System/
│── src/
│   └── atm/
│       └── simulator/
│           ├── Login.java
│           ├── Signup.java
│           ├── Signup2.java
│           ├── Signup3.java
│           ├── Deposit.java
│           ├── Withdrawl.java
│           ├── BalanceEnquiry.java
│           ├── FastCash.java
│           ├── Pin.java
│           ├── mini.java
│           ├── main_Class.java
```

---

## 📸 Demo



---

## 🎯 Future Improvements

* GUI Enhancements
* Secure Authentication
* Transaction History UI
* Spring Boot Backend Integration
* React Frontend Version

---

## 👨‍💻 Author

Suraj Sambrekar

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
