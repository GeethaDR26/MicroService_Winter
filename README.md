# MicroService_Winter

🚀 Microservices Architecture Project (Spring Boot)

This project demonstrates a basic microservices architecture using Spring Boot, focused on service discovery, API Gateway routing, and inter-service communication.

It is built to understand real-world backend architecture, not just CRUD operations.

# 🧱 Architecture Overview

The system consists of multiple independent services:

API Gateway

Single entry point for all client requests

Routes requests to appropriate services

Service Registry (Eureka Server)

Handles service discovery

Removes hardcoded service URLs

User Service

Manages user-related data

Order Service

Manages order-related data

Communicates with User Service using OpenFeign

Inter-service communication is handled using Feign Client with Eureka-based discovery.

# 🛠️ Tech Stack

Java 17

Spring Boot

Spring Cloud

Eureka Service Registry

Spring Cloud API Gateway

OpenFeign

# 🔄 Request Flow

Client sends request to API Gateway

API Gateway routes the request using service name

Order Service processes the request

Order Service fetches user details from User Service using Feign

Combined response is returned to the client

# ✅ Features Implemented

Centralized routing via API Gateway

Dynamic service discovery using Eureka

Feign-based inter-service communication

Independent service deployment

Clean separation of concerns

# 🚧 Challenges Faced & What I Learned
1️⃣ Dependency & Version Conflicts

Faced issues with Spring Boot and Spring Cloud version compatibility

Learned how to align versions using spring-cloud-dependencies BOM

2️⃣ API Gateway Configuration Issues

Initial routing resulted in 404 errors

Understood how path predicates and service IDs work

3️⃣ Service Discovery Delays

Requests failed when services were not registered yet

Learned the importance of Eureka registration timing

4️⃣ Security Auto-Configuration Confusion

Unexpected login page appeared due to default Spring Security behavior

Learned how Spring Boot auto-configures security and how to control it

5️⃣ Understanding Feign Properly

Initially unclear how Feign replaces RestTemplate

Gained clarity on how Feign integrates with Eureka for load-balanced calls

These challenges significantly improved my debugging skills and architectural understanding.

# 🔮 Future Enhancements

Integrate database (MySQL/PostgreSQL) for persistent storage

Add JWT-based authentication at API Gateway

Implement centralized logging and monitoring

Improve fault tolerance and scalability


📌 Note

This project intentionally avoids database integration to keep the focus on architecture and service communication.
Databases can be added easily for large-scale data handling.

🙌 Conclusion

This project helped me gain hands-on experience with microservices architecture, service discovery, and backend system design.

More enhancements planned 🚀


<img width="1334" height="867" alt="image" src="https://github.com/user-attachments/assets/b46de145-f495-4c32-95b9-9263e28e840e" />

<img width="1737" height="889" alt="image" src="https://github.com/user-attachments/assets/40f50bab-1830-4e4e-b3d1-d3d797c3107c" />

<img width="1872" height="935" alt="Screenshot 2025-12-25 130257" src="https://github.com/user-attachments/assets/f5ba9bef-f768-427d-91e7-da7c92323f94" />

<img width="1889" height="512" alt="Screenshot 2025-12-25 143044" src="https://github.com/user-attachments/assets/6630d29b-46c5-43ab-b498-66f9de98193a" />





