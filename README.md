# 🚀 Auth-App

[![Java](https://img.shields.io/badge/Java-17-orange)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.2-brightgreen)](https://spring.io/projects/spring-boot)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A robust and secure authentication application built with Spring Boot, featuring JWT-based authentication, user registration, and protected endpoints. Perfect for integrating authentication into your web applications.

## ✨ Features

- 🔐 **JWT Authentication**: Secure token-based authentication
- 👤 **User Registration**: Easy signup with validation
- 🔑 **Login System**: Secure login with JWT token generation
- 🛡️ **Protected Routes**: Access control for sensitive endpoints
- 🗄️ **H2 Database**: In-memory database for development
- 🌐 **CORS Support**: Configured for frontend integration
- 📊 **H2 Console**: Database management interface

## 🛠️ Tech Stack

- **Backend**: Spring Boot 4.0.2
- **Security**: Spring Security, JJWT
- **Database**: H2 (In-memory)
- **ORM**: Spring Data JPA
- **Validation**: Bean Validation
- **Build Tool**: Maven
- **Language**: Java 17

## 📋 Prerequisites

- Java 17 or higher
- Maven 3.6+
- Git

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/auth-app.git
   cd auth-app
   ```

2. **Build the project**
   ```bash
   mvn clean install
   ```

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

The application will start on `http://localhost:8080`

## 📖 Usage

### Accessing H2 Console
- URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:authdb`
- Username: `sa`
- Password: (leave blank)

### API Endpoints

#### Authentication Endpoints

**POST** `/api/auth/signup`
- Register a new user
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "password123"
}
```

**POST** `/api/auth/login`
- Authenticate user and get JWT token
```json
{
  "username": "johndoe",
  "password": "password123"
}
```
Response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "type": "Bearer",
  "username": "johndoe"
}
```

#### Protected Endpoints

**GET** `/api/protected/dashboard`
- Access protected dashboard (requires JWT token)
- Header: `Authorization: Bearer <your-jwt-token>`

Response:
```json
{
  "message": "Welcome to the protected dashboard!",
  "user": "johndoe"
}
```

## 🗄️ Database Schema

The application uses an in-memory H2 database with the following main entity:

- **User**: Stores user information (username, email, password)

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

If you have any questions or need help, please open an issue on GitHub.

---

Made with ❤️ using Spring Boot</content>
<parameter name="filePath">C:\Users\harshit rana\IdeaProjects\Auth-App\README.md
