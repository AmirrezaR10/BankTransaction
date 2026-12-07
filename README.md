# Bank Transaction Management System

A C++ and Python-based bank transaction management application that retrieves, processes, and stores transaction data using a background worker.

## Features

- Retrieve bank transaction data through an HTTP API
- Manage and display transaction records
- View the latest transaction
- Calculate account balance
- Search for transactions by customer
- Automatically fetch transaction data in the background
- Save transaction records to a local file
- Use multithreading and mutexes for thread-safe operations

## Technologies Used

- C++
- Python
- Windows API
- HTTP communication
- Multithreading
- Mutex synchronization
- Visual Studio
- Flask
- cpp-httplib

## Project Structure

```text
BankTransaction/
├── main.cpp
├── Transaction.h
├── TransactionManager.h
├── BankClient.h
├── TransactionWorker.h
├── httplib.h
├── server.py
└── transactions.txt
```

## How to Run

### 1. Start the Python server

```bash
pip install flask
python server.py
```

### 2. Run the C++ application

Open the project in Visual Studio, build the solution, and run the application.

Make sure the Python server is running on port `8080`.

## Purpose

This project was developed to practice object-oriented programming, HTTP communication, file handling, multithreading, and synchronization in C++.
