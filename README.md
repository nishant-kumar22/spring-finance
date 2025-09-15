# Expense Tracker Application

A Spring Boot application for tracking expenses with JWT authentication and MongoDB integration.

## Setup Instructions

### 1. Database Configuration

1. Copy the template configuration file:
   ```bash
   cp src/main/resources/application.properties.template src/main/resources/application.properties
   ```

2. Update `src/main/resources/application.properties` with your MongoDB Atlas credentials:
   ```properties
   spring.data.mongodb.uri=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@YOUR_CLUSTER.mongodb.net/YOUR_DATABASE?retryWrites=true&w=majority
   ```

3. Set a secure JWT secret key (at least 256 bits):
   ```properties
   app.jwtSecret=YOUR_SECURE_JWT_SECRET_KEY_HERE
   ```

### 2. Running the Application

```bash
./mvnw spring-boot:run
```

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/signin` - Login user (sets JWT cookie)
- `POST /api/auth/signout` - Logout user (clears JWT cookie)

### Protected Endpoints
- `GET /api/user/profile` - Get user profile (requires authentication)

### Public Endpoints
- `GET /hello` - Hello world endpoint
- `GET /health` - Health check endpoint

## Security Notes

- JWT tokens are stored in HTTP-only cookies for security
- The `application.properties` file is gitignored to prevent committing secrets
- Always use environment variables or secure configuration management in production
