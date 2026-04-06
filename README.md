# 🏦 ATM Banking System (Java)

A desktop-based ATM Simulator built using Java that mimics real-world banking operations such as account creation, login, deposit, withdrawal, and balance inquiry.

---

## 🚀 Features

* 🔐 User Signup & Login (PIN Authentication)
* 💰 Balance Inquiry
* 💵 Cash Withdrawal
* 💳 Deposit Money
* ⚡ Fast Cash Option
* 🔄 PIN Change
* 🧾 Mini Statement
* 🏦 MySQL Database Integration

---

## 🛠️ Tech Stack

* **Language:** Java
* **Concepts:** OOP, Swing (GUI), Event Handling
* **Database:** MySQL

---

## 📦 Required Dependencies / Libraries

Before running this project, make sure you have the following installed:

### 1. ☕ Java Development Kit (JDK)

* Install **OpenJDK 17+** or higher
* Set `JAVA_HOME` properly

---

### 2. 🗄️ MySQL Connector (JDBC Driver)

* Required to connect Java with MySQL database
* Add `mysql-connector-java` JAR file to your project

---

### 3. 📅 JCalendar Library

* Used for date selection in Signup form
* Add `jcalendar` JAR file to your project

---

## ⚙️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/Suraj1351/ATM-Banking-System.git
```

---

### 2. Import into IDE

* Open **IntelliJ IDEA / Eclipse**
* Click **Open Project**
* Select the cloned folder

---

### 3. Add External Libraries

#### ➤ In IntelliJ IDEA:

* Go to **File → Project Structure → Libraries**
* Click **+ → Add JARs**
* Add:

  * `mysql-connector-java.jar`
  * `jcalendar.jar`

---

### 4. Setup Database

* Install MySQL
* Create database (example: `atm_system`)
* Update DB credentials inside your code (usually in `Con.java`)

---

### 5. Run the Project

* Locate:

```bash
src/atm/simulator/main_Class.java
```

* Run the file

---

## 📂 Project Structure

ATM-Banking-System/
│── src/
│   └── atm/simulator/
│       ├── Login.java
│       ├── Signup.java
│       ├── Deposit.java
│       ├── Withdrawl.java
│       ├── BalanceEnquiry.java
│       ├── FastCash.java
│       ├── Pin.java
│       ├── mini.java
│       ├── main_Class.java

---

## 📸 Demo



---

## 🎯 Future Improvements

* 🔐 Advanced security (OTP / Encryption)
* 📊 Transaction history with UI
* 🌐 Web-based version (Spring Boot + React)
* 🧱 MVC architecture

---

## 👨‍💻 Author

**Suraj Sambrekar**

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
