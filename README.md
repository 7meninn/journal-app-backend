# Journal App

A comprehensive backend API for a personal journaling application, built with **Spring Boot**. This project allows users to securely manage their journal entries, while leveraging modern technologies like **MongoDB**, **Redis**, and **Apache Kafka** for advanced features like sentiment analysis and caching.

## 🚀 Features

*   **User Management**: Secure user registration and login using JWT Authentication and Google OAuth2.
*   **Journal Entries**: Create, read, update, and delete (CRUD) personal journal entries.
*   **Secure**: Protected endpoints ensuring users can only access their own data.
*   **Sentiment Analysis**: Integration with Kafka for processing and analyzing entry sentiment.
*   **Weather Integration**: Fetches weather data for journal entries using external APIs.
*   **Performance**: Redis caching implemented for improved response times.
*   **Email Notifications**: Automated email services for user alerts and updates.
*   **API Documentation**: Integrated Swagger/OpenAPI UI for easy API exploration.

## 🛠️ Tech Stack

*   **Language**: Java 8+
*   **Framework**: Spring Boot 2.7.x
*   **Database**: MongoDB
*   **Caching**: Redis
*   **Messaging**: Apache Kafka
*   **Security**: Spring Security, JWT (JSON Web Tokens)
*   **Build Tool**: Maven

## ⚙️ Setup & Installation

### Prerequisites

*   Java Development Kit (JDK) 8 or higher
*   Maven
*   MongoDB (running locally or a connection string)
*   Redis Server
*   Kafka (optional, for sentiment features)

### Configuration

Create a configuration file (or set environment variables) with the following keys. You can set these in your IDE or system environment:

```properties
# Server
SERVER_PORT=8080

# Database
MONGODB_URI=mongodb://localhost:27017/journaldb

# Redis
REDIS_HOST=localhost
REDIS_PASSWORD=your_redis_password

# Authentication
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# External Services
WEATHER_API_KEY=your_weather_api_key
JAVA_EMAIL=your_email@gmail.com
JAVA_EMAIL_PASSWORD=your_email_app_password

# Kafka
KAFKA_SERVERS=localhost:9092
```

### Building the Project

```bash
./mvnw clean install
```

### Running the Application

```bash
./mvnw spring-boot:run
```

## 📖 API Documentation

Once the application is running, you can access the Swagger UI documentation at:

```
http://localhost:8080/journal/swagger-ui.html
```

(Note: Adjust the port if you changed `SERVER_PORT`)

## 👨‍💻 Author

**Bimal Tyagi**

---
*Built with ❤️ using Spring Boot*
