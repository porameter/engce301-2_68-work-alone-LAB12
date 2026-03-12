🔐 ENGCE301 Lab — JWT Microservices Security Architecture
Secure Task Board System (Microservices + Docker)
👤 Student Information
	
Name	ปรเมษฐ สุริคํา
Student ID	66543206038-2
Course	ENGCE301 Software Design and Development
📌 Project Overview

This lab demonstrates the development of a Secure Task Board System using Microservices Architecture with additional Security Architecture components.

The system separates responsibilities into multiple services and communicates through an API Gateway (Nginx).

Security mechanisms implemented in this system include:

🔑 JWT Authentication

🌐 API Gateway

🚦 Rate Limiting

👤 Role-Based Access Control

📊 Centralized Logging

🏗 System Architecture

The overall system architecture is illustrated below.

                 ┌──────────────┐
                 │   Browser    │
                 │   Frontend   │
                 └──────┬───────┘
                        │
                        ▼
               ┌──────────────────┐
               │  Nginx API Gateway │
               └──────┬──────┬─────┘
                      │      │
         ┌────────────┘      └────────────┐
         ▼                                 ▼
   ┌──────────────┐                 ┌──────────────┐
   │  Auth Service │                 │  Task Service │
   └──────┬────────┘                 └──────┬────────┘
          │                                  │
          ▼                                  ▼
     PostgreSQL                         PostgreSQL
      (auth-db)                           (task-db)

                      ▼
                ┌──────────────┐
                │ User Service │
                └──────┬───────┘
                       │
                       ▼
                  PostgreSQL
                   (user-db)
🧩 System Components
1️⃣ Auth Service

Responsibilities:

User Login

User Registration

JWT Token Generation

Token Verification

Example APIs:

POST /api/auth/login
POST /api/auth/register
GET  /api/auth/verify
2️⃣ Task Service

Responsibilities:

Create Task

Read Task

Update Task

Delete Task

Example APIs:

GET    /api/tasks
POST   /api/tasks
PUT    /api/tasks/:id
DELETE /api/tasks/:id
3️⃣ User Service

Responsibilities:

Retrieve user information

Check user permissions

Example APIs:

GET /api/users/me
GET /api/users
🔐 Security Mechanisms

The system includes several security mechanisms.

🔑 JWT Authentication

Users must login to receive a JWT Token.

Example request header:

Authorization: Bearer <token>

All services verify the token before granting access to protected APIs.

🌐 API Gateway

Nginx acts as the API Gateway.

Responsibilities:

Request routing

Forward Authorization headers

Add security headers

Implement rate limiting

🚦 Rate Limiting

Limit the number of requests per IP address.

Auth API : 20 requests/min
API      : 60 requests/min

If exceeded:

HTTP 429 Too Many Requests
👤 Role-Based Access Control

The system supports two roles.

member
admin

Example permissions:

Role	Permission
member	Manage own tasks
admin	View all users
📊 Centralized Logging

The system uses Loki + Grafana for centralized log monitoring.

Log flow:

Container Logs
      │
      ▼
Loki Docker Driver
      │
      ▼
Loki
      │
      ▼
Grafana Dashboard

This allows monitoring logs from all services in one dashboard.

🧪 Week 12 — Security Architecture Analysis
Part 1 — Security Test Cases

Security testing is documented in:

REPORT.md

Test cases include:

Login success

Login failure

Access API without JWT

Access API with invalid token

Role-based access control

Rate limiting test

Part 2 — Architecture Comparison

Architecture comparison files:

docs/c2-security-architecture-week6.drawio
docs/c2-security-architecture.drawio

Contents:

Week 6 Architecture

Week 12 Security Architecture

Addition of Auth Service

Addition of API Gateway

Logging stack integration

Part 3 — Architecture Decision Record (ADR)

ADR documentation:

docs/ADR-001-auth-service.md

Contents:

Problem statement

Design alternatives

Reason for separating Auth Service

System impact analysis

🐳 Running the System
Install Loki Docker Driver
docker plugin install grafana/loki-docker-driver:latest \
  --alias loki \
  --grant-all-permissions
Start the System
docker compose up --build
Access Services

Application:

http://localhost

Grafana Dashboard:

http://localhost:3030
🧰 Technology Stack
Category	Technology
Backend	Node.js, Express.js
Database	PostgreSQL
Container	Docker, Docker Compose
Gateway	Nginx
Authentication	JWT
Logging	Loki, Grafana
🎯 Conclusion

This lab demonstrates the design of a Security-Aware Microservices Architecture.

Key architectural improvements include:

JWT Authentication

API Gateway

Role-Based Access Control

Centralized Logging

These components enhance:

System security

Scalability

Observability

✅ Author: ปรเมษฐ สุริคํา
ENGCE301 — Software Design and Development

ถ้าคุณต้องการ ผมสามารถช่วยเพิ่มให้ README นี้ ดูโปรระดับ GitHub โปรเจกต์จริง เช่น:

🐳 Docker Architecture Diagram

☁ Deployment Architecture

📊 C4 Model Diagram

🛡 Security Architecture Diagram