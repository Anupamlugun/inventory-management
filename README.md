# 🏬 Inventory Management System — Full Stack Platform

> 🚀 A scalable, microservices-driven Inventory Management System built with  
> **Spring Boot (Backend)** + **React (Frontend)**  
> Designed for real-time operations, modular scalability, and enterprise-grade performance.

---

## 📌 Overview

This project delivers a **full-stack inventory lifecycle solution** enabling:

- 📦 Product & Category Management  
- 🏪 Supplier & Stock Control  
- 💰 Order & Sales Processing  
- 📊 Profit Tracking  
- 🔐 Secure Authentication  
- ⚡ Real-time communication using Kafka  

The system follows a **microservices + event-driven architecture**, ensuring scalability, flexibility, and maintainability.

---

## 🧱 Architecture

### 🔹 Backend (Spring Boot Microservices)

- Spring Boot Microservices  
- Spring Cloud Gateway (API Routing)  
- Eureka Server (Service Discovery)  
- Kafka (Event-driven communication)  
- PostgreSQL (Database)  
- Docker Compose (Container orchestration)  
- Flyway (Planned for DB migration)  

### 🔹 Frontend (React Application)

- React 19 + Vite  
- Redux (State Management)  
- React Router v6  
- Bootstrap (UI Styling)  
- React Hook Form (Validation)  
- ESLint (Code Quality)  

---

## 🧩 Microservices Breakdown

| Service                  | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| ApiGatewayApplication    | Routes requests to appropriate microservices                                |
| AuthServer               | Handles authentication and token-based authorization                        |
| ProductCategory          | Manages product catalog and categories                                      |
| SupplierStock            | Handles supplier inventory and stock levels                                 |
| OrderSale                | Processes orders, sales, and profit calculation                             |
| servicediscovery         | Eureka server for service discovery                                         |

---

## 🔄 System Flow

1. User interacts with the **React frontend**
2. Requests go through **API Gateway**
3. Services communicate via **REST + Kafka events**
4. Data is persisted in **PostgreSQL**
5. Responses are aggregated and returned to UI

---

## ⚙️ Tech Stack

### Backend
- Java, Spring Boot, Spring Cloud  
- Kafka
- redis
- PostgreSQL  
- Docker  

### Frontend
- React.js (Vite)  
- Redux  
- Bootstrap  

---

## 🚀 Getting Started

### 🔹 Prerequisites

- Java 21
- Node.js 20
- PostgreSQL 16
- Docker & Docker Compose
- PostgreSQL

---

### 🔹 Docker Setup

```bash
# Clone repository
git clone <your-backend-repo-url>
cd inventory-management

# Run using Docker
docker-compose up --build
