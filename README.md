# Drizel-Pay
# Drizel Pay

### A Python-Based Mobile Money Wallet Simulation

Drizel Pay is a desktop-based mobile money wallet application developed using Python and Tkinter. It simulates the basic operations of a mobile money platform, allowing users to manage accounts and perform financial transactions through a graphical user interface.

The project demonstrates the application of object-oriented programming, GUI development, data validation, exception handling, and file management in Python.

---

##  Features

- **Account Management** – Supports personal and merchant wallet accounts.
- **Deposit Money** – Add funds to a wallet.
- **Withdraw Money** – Withdraw funds from an account.
- **Money Transfer** – Transfer money between wallet accounts.
- **Transaction History** – View records of wallet transactions.
- **Merchant Transactions** – Supports merchant accounts with a 1% outgoing transaction fee.
- **Input Validation** – Validates transaction details and prevents invalid operations.
- **Insufficient Funds Protection** – Prevents transactions that exceed the available wallet balance.
- **Data Persistence** – Stores wallet information and transaction records in a JSON file.
- **Graphical User Interface** – Provides an interactive desktop interface built with Tkinter.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Tkinter | Graphical User Interface |
| JSON | Data storage and persistence |
| Object-Oriented Programming | Application structure and account management |
| Exception Handling | Error management and transaction validation |

---

##  Concepts Demonstrated

Drizel Pay demonstrates several important programming concepts:

- Classes and objects
- Inheritance
- Polymorphism
- Encapsulation
- Custom exceptions
- File handling
- JSON serialization and deserialization
- Input validation
- GUI programming
- Financial transaction logic

---

## Project Structure

```text
Drizel-Pay/
│
├── drizelpay.py
├── drizelpay_data.json
└── README.md
```

**Files:**

- `drizelpay.py` – Contains the main application logic and graphical interface.
- `drizelpay_data.json` – Stores wallet data and transaction records.
- `README.md` – Project documentation.

The JSON data file is created or updated by the application when wallet data is saved.

---

## ⚙️ Installation and Setup

### 1. Install Python

Download and install Python 3 from the official website:

https://www.python.org/downloads/

### 2. Clone the Repository

Open your terminal or command prompt and run:

```bash
git clone https://github.com/estellaclc123-star/Drizel-Pay.git
```

### 3. Navigate to the Project Folder

```bash
cd Drizel-Pay
```

### 4. Run the Application

```bash
python drizelpay.py
```

Alternatively, open the project in PyCharm and run `drizelpay.py`.

---

##  How It Works

Drizel Pay uses an object-oriented structure to manage different wallet account types.

The application supports:

- Personal accounts
- Merchant accounts

Merchant accounts extend the basic account functionality and apply a 1% fee to outgoing transactions.

Wallet data is stored locally using JSON, allowing account balances and transaction records to remain available between application sessions.

---

##  Data and Security

Drizel Pay is an educational project designed to demonstrate mobile money wallet functionality.

The application uses local JSON storage and does not connect to a real mobile money provider or banking network.

It is not intended for handling real money or sensitive financial information.

---

##  Project Objective

The objective of Drizel Pay is to apply Python programming concepts to the development of a practical financial application.

The project provides hands-on experience with software design, transaction processing, account management, GUI development, and persistent data storage.

---

##  Developer

**Fosu Estella**

Computer Engineering Student

---

##  Disclaimer

Drizel Pay is a simulated mobile money wallet developed for educational and demonstration purposes only. It is not an official mobile money service and should not be used for real financial transactions.

---

*Built with Python, creativity, and a passion for technology.*
