# 🏬 Inventory Management System — Backend

> Microservices-based Spring Boot backend for a real-time Inventory Management System.  
> Kafka-driven, container-ready, and designed for scalability.

---

## 📌 Overview

This repository hosts the **backend microservices** for the Inventory Management System, built with Spring Boot, leveraging Kafka for asynchronous communication, and Docker for containerization.

The system includes:

- Product & Category Management
- Supplier Stock Control
- Sales & Order Processing
- Profit Tracking
- Authentication & Service Discovery
- Kafka-based event handling

---

## 🧱 Microservices Breakdown

| Service             | Description                                                 |
|---------------------|-------------------------------------------------------------|
| `ApiGatewayApplication` | Routes client requests to microservices via Spring Cloud Gateway |
| `AuthServer`           | Authorization Server handling secure token-based login            |
| `ProductCategory`      | Manages product catalog, categories, and metadata          |
| `SupplierStock`        | Manages supplier stocks and inventory levels               |
| `OrderSale`            | Handles sales transactions, profit calculation, and updates |
| `servicediscovery`     | Eureka service registry for service discovery              |

---

## 🛰️ Architecture

- **Spring Boot Microservices**
- **Spring Cloud Gateway** – API Routing
- **Eureka Server** – Service Discovery
- **Kafka** – Event-Driven Communication
- **PostgreSQL** – Primary Data Store
- **Docker Compose** – Environment Orchestration
- **Flyway** – Database Migration (future enhancement)

