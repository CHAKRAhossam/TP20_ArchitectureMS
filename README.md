# TP20 - Complete Spring Cloud Microservices

## 📋 Description

Full-stack microservices architecture with service discovery, API gateway, and inter-service communication using Spring Cloud ecosystem.

## 🛠️ Technologies

| Technology | Purpose |
|------------|--------|
| Java 17+ | Programming Language |
| Spring Boot 3.x | Microservice Framework |
| Spring Cloud | Cloud Native Tools |
| Eureka Server | Service Discovery |
| Spring Cloud Gateway | API Gateway |
| OpenFeign | REST Client |

## 📁 Project Structure

```
TP20-Microservices/
├── EurekaServer/          # Service registry
├── gateway/               # API Gateway
├── client/                # Client microservice
│   ├── controllers/
│   ├── entities/
│   ├── services/
│   └── repositories/
├── service-voiture/       # Vehicle microservice
│   ├── controllers/
│   ├── entities/
│   └── services/
└── pom.xml
```

## 🚀 Getting Started

```bash
git clone https://github.com/CHAKRAhossam/TP20_ArchitectureMS.git
cd TP20_ArchitectureMS

# Start services in order
cd EurekaServer && mvn spring-boot:run
cd ../gateway && mvn spring-boot:run
cd ../client && mvn spring-boot:run
cd ../service-voiture && mvn spring-boot:run
```

## 👤 Author

**CHAKRA Hossam**

## 📸 Screenshots
<img width="632" height="314" alt="image" src="https://github.com/user-attachments/assets/3baf19fc-17c5-401b-8f42-bb51d7607c88" />
<img width="633" height="303" alt="image" src="https://github.com/user-attachments/assets/a2d06918-4ef0-4b0c-835a-e5da4eab22db" />
<img width="196" height="166" alt="image" src="https://github.com/user-attachments/assets/7e817703-a93c-46c4-979d-793f0266492d" />
<img width="222" height="132" alt="image" src="https://github.com/user-attachments/assets/82a1f295-6bcc-42e9-9f01-3387c86d283c" />
<img width="246" height="168" alt="image" src="https://github.com/user-attachments/assets/1a4c4371-c2b6-460a-8f94-b1ff90b7fe8f" />
<img width="392" height="266" alt="image" src="https://github.com/user-attachments/assets/e68eadd4-4eaf-4302-91cc-780142a8ae0d" />
