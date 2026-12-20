# Multi-Threaded Inventory & Order Processing System

A **C++ console application** that simulates a concurrent warehouse inventory and order processing system using multi-threading, mutex synchronization, STL containers, and smart pointers. Developed as a COMP315 semester project at the **University of KwaZulu-Natal (UKZN)**.

---

## 📋 Overview

The system simulates a real-world trading environment where multiple warehouse units (threads) operate simultaneously, accessing and updating a shared inventory of car parts. The primary objective is to demonstrate how concurrent operations can be handled safely while maintaining data integrity using modern C++ concepts.

> *Group Name: **The Code Fellas***

---

## ✨ Features

### 🖥️ Main Menu
- Display All Products
- Add Product (Taxable or Discounted)
- Remove Product
- Search Product
- Process Orders (Multi-threaded)
- Sort Products By Quantity
- Sort Products By Price
- Exit

### ⚙️ Core Functionality
- **Multi-threading** — 20+ threads simulate concurrent warehouse operations
- **Thread Synchronization** — uses mutexes and lock guards to coordinate concurrent access to shared inventory resources.
- **OOP Design** — abstract Product base class with TaxableProduct (+15%) and DiscountedProduct (-10%)
- **Smart Pointers** — std::shared_ptr for safe memory management across threads
- **STL Containers** — std::map for O(log n) product operations, std::vector for orders and threads

---

## 🖥️ Screenshots

### Display All Products
![Display Products](images/display_products.png)

### Processing Orders (Multi-threaded)
![Process Orders](images/process_orders.png)

### Sort By Price
![Sort Price](images/sort_price.png)

### Sort By Quantity
![Sort Quantity](images/sort_quantity.png)

### Search Product
![Search Product](images/search_product.png)

### Add Product
![Add Product](images/add_product.png)

### Remove Product
![Remove Product](images/remove_product.png)

---

## 🛠️ Tech Stack

| Technology | Details |
|---|---|
| Language | C++ (C++17) |
| IDE | Code::Blocks / VS Code |
| Threading | std::thread |
| Synchronization | std::mutex, std::lock_guard |
| Memory Management | std::shared_ptr, std::unique_ptr |
| Data Structures | std::map, std::vector |
| Paradigm | Object-Oriented Programming |

---

## 📁 Project Structure

```
CodeFellazProject/
├── main.cpp                  # Entry point & CLI menu
├── Product.h / product.cpp   # Abstract base class
├── TaxableProduct.h / .cpp   # Taxable product (+15% tax)
├── DiscountedProduct.h / .cpp # Discounted product (-10%)
├── Inventory.h / Inventory.cpp # Core inventory manager
├── Order.h / Order.cpp       # Order class
└── images/                   # Screenshots
```

---

## 🏗️ System Architecture

```
User Interface (CLI)
        ↓
Inventory Manager
  ├── addProduct()
  ├── removeProduct()
  ├── searchProduct()
  ├── displayProducts()
  ├── sortByPrice()
  ├── sortByQuantity()
  ├── processOrder()
  └── std::mutex (thread safety)
        ↓
Data Layer (std::map<int, shared_ptr<Product>>)
  ├── TaxableProduct
  └── DiscountedProduct

Order Processor (Threads)
  ├── Creates 20+ threads
  ├── Generates random orders
  └── Calls Inventory::processOrder()
```

---

## 🚀 Getting Started

### Prerequisites
- C++17 compatible compiler (g++ recommended)
- Code::Blocks IDE **or** VS Code with C++ extension

### Compile & Run (Terminal)
```bash
g++ -std=c++17 -pthread main.cpp product.cpp TaxableProduct.cpp DiscountedProduct.cpp Inventory.cpp Order.cpp -o inventory
./inventory
```

### Or open in Code::Blocks:
1. Open `CodeFellazProject.cpp.cbp`
2. Press **F9** to Build and Run

---


## 👥 Development Team & Contributions

This project was collaboratively developed by **The Code Fellas**,
a six-member team of Computer Science students at the
**University of KwaZulu-Natal (UKZN)** as part of the COMP315 module.

### Team Members

| Name | Area of Responsibility | 
|---|---|
| Ndabezinhle Mbatha | Project Coordination  |
| Khethukuthula Fortune Mnyandu | Concurrency & Order Processing  |
| Kwanele Mthimkhulu | Inventory Operations | 
| Anele Zamabomvu Ngubane | Testing, Validation & Report Editing | 
| Msizi Mzomuhle Shamase | System Architecture & UML | 
| Khethelo Siyanda Zondi | Product Classes Implementation | 

### Individual Contributions

#### Ndabezinhle Mbatha
- Project coordination.

#### Khethukuthula Fortune Mnyandu
- Concurrency and order processing.
- Multithreaded order processing using C++.
- Thread synchronization using mutexes and lock guards.
- Concurrency control and shared inventory access.

#### Kwanele Mthimkhulu
- Inventory operations.

#### Anele Zamabomvu Ngubane
- Software testing and validation.
- Project report editing.

#### Msizi Mzomuhle Shamase
- System architecture.
- UML modelling and design.

#### Khethelo Siyanda Zondi
- Product class implementation.

### Collaboration

The project was developed through a collaborative academic
development process, with team members responsible for different
components of the system.

---

## 🔮 Future Improvements

- Strengthen concurrency control by ensuring stock validation and inventory updates occur within a single synchronized operation.
- Introduce automated unit tests and concurrent stress testing.
- Improve input validation and exception handling.
- Implement persistent inventory and order storage.
- Introduce a thread pool to improve scalability.
- Enhance order processing logs and reporting.
- Develop a graphical user interface (GUI).

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
