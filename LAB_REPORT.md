# 🏗️ SE 3006: Software Architecture - Lab 01 Report

## 🎯 Objective

The aim of this lab was to understand how a software system can be divided into layers and how these layers interact. Instead of using frameworks like Spring, dependencies were managed manually and strict layering rules were applied.

---

## 🏛️ Architecture

The system consists of three layers:

* **Presentation (Controller):** Handles user requests
* **Business (Service):** Contains business logic
* **Persistence (Repository):** Manages data

Communication is only from top to bottom. Lower layers do not know anything about upper layers.

---

## 🛠️ Implementation

* The Persistence layer stores and retrieves product data.
* The Business layer checks product availability and stock before processing orders.
* The Presentation layer receives requests and shows the result to the user.
* In the Main class, all objects were created manually and connected.

---

## 🔄 Dependency Injection

Dependencies were provided through constructors. This helped to clearly see how objects are connected without using any framework.

---

## ⚠️ Error Handling

Basic error handling was implemented:

* Product not found
* Insufficient stock

Errors were handled in the Presentation layer.

---

## 🧾 Conclusion

This lab helped to better understand layered architecture, separation of concerns, and manual dependency management in a simple way.

---
