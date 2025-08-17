# User Management Service

A comprehensive user management microservice built with Spring Boot 3.5.4 and JDK 21, designed for deployment on AWS ECS with full observability and distributed tracing capabilities.

## Features

- **Full CRUD Operations**: Create, read, update, and delete users
- **Spring Boot 3.5.4**: Latest Spring Boot with JDK 21 support
- **JPA Integration**: Hibernate with H2 database (configurable for other databases)
- **Input Validation**: Comprehensive validation using Bean Validation
- **Security**: Spring Security with BCrypt password encoding
- **Observability**: Distributed tracing with Micrometer and Zipkin
- **Metrics**: Prometheus metrics integration
- **Health Checks**: Spring Boot Actuator with custom health indicators
- **API Documentation**: OpenAPI 3 with Swagger UI
- **Docker Support**: Multi-stage Dockerfile optimized for production
- **ECS Ready**: Complete ECS deployment configuration

## Quick Start

### Prerequisites

- JDK 21
- Maven 3.6+
- Docker (optional, for containerization)
- AWS CLI (for ECS deployment)

### Local Development

1. **Clone and build the project:**
   ```bash
   git clone <repository-url>
   cd user-management-service
   ./mvnw clean compile
   ```

2. **Run the application:**
   ```bash
   ./mvnw spring-boot:run
   ```

3. **Access the application:**
   - Application: http://localhost:8080
   - Health Check: http://localhost:8080/actuator/health
   - API Documentation: http://localhost:8080/swagger-ui.html
   - H2 Console: http://localhost:8080/h2-console

### Configuration

The application supports multiple environments through Spring profiles:

#### Development Profile (`application-dev.properties`)
- H2 in-memory database
- Debug logging enabled
- H2 console enabled
- Full tracing enabled

#### Production Profile (`application-prod.properties`)
- Environment variable-based configuration
- Optimized logging levels
- Security hardened
- Reduced tracing sampling

### Environment Variables

For production deployment, configure these environment variables:

```bash
# Database Configuration
DATABASE_URL=jdbc:h2:mem:userdb-prod
DATABASE_USERNAME=sa
DATABASE_PASSWORD=your-secure-password

# Security Configuration
ADMIN_USERNAME=admin
ADMIN_PASSWORD=your-admin-password

# Observability
ZIPKIN_ENDPOINT=http://your-zipkin-server:9411/api/v2/spans

# Server Configuration
PORT=8080
```

## Docker Deployment

### Build Docker Image

```bash
docker build -t user-management-service:latest .
```

### Run with Docker Compose

```bash
docker-compose up -d
```

This starts:
- User Management Service on port 8080
- Zipkin for tracing on port 9411
- Prometheus for metrics on port 9090

## AWS ECS Deployment

### Prerequisites

1. **Create ECR Repository:**
   ```bash
   aws ecr create-repository --repository-name user-management-service
   ```

2. **Set Environment Variables:**
   ```bash
   export AWS_ACCOUNT_ID=your-account-id
   export AWS_REGION=us-east-1
   ```

3. **Deploy to ECS:**
   ```bash
   ./deploy-to-ecs.sh
   ```

### ECS Configuration Files

- `ecs-task-definition.json`: ECS task definition template
- `ecs-service-definition.json`: ECS service configuration template
- `deploy-to-ecs.sh`: Automated deployment script

## API Endpoints

### User Management

- `POST /api/v1/users` - Create a new user
- `GET /api/v1/users/{id}` - Get user by ID
- `GET /api/v1/users` - Get all users (paginated)
- `PUT /api/v1/users/{id}` - Update user
- `DELETE /api/v1/users/{id}` - Delete user (soft delete)

### Health and Monitoring

- `GET /actuator/health` - Application health status
- `GET /actuator/health/readiness` - Readiness probe
- `GET /actuator/health/liveness` - Liveness probe
- `GET /actuator/metrics` - Application metrics
- `GET /actuator/prometheus` - Prometheus metrics endpoint

## Observability

### Distributed Tracing

The application includes distributed tracing with:
- **Micrometer Tracing**: Automatic trace generation
- **Zipkin Integration**: Trace collection and visualization
- **AWS X-Ray Support**: For ECS environments
- **Correlation IDs**: In logs and HTTP responses

### Metrics

Prometheus metrics are exposed at `/actuator/prometheus` including:
- JVM metrics (memory, GC, threads)
- HTTP request metrics
- Database connection pool metrics
- Custom business metrics

### Logging

Structured JSON logging with:
- Correlation IDs for request tracing
- Security-conscious log filtering
- Environment-specific log levels
- CloudWatch integration for ECS

## Security

- **Password Hashing**: BCrypt with configurable strength
- **Input Validation**: Comprehensive validation at all layers
- **Security Headers**: HSTS, CSP, X-Frame-Options
- **SQL Injection Prevention**: Parameterized queries
- **XSS Prevention**: Input sanitization

## Testing

Run tests with:

```bash
# Unit tests
./mvnw test

# Integration tests
./mvnw verify

# With coverage
./mvnw test jacoco:report
```

## Development

### Project Structure

```
src/
├── main/
│   ├── java/dev/snaik/kiro/
│   │   └── KiroApplication.java
│   └── resources/
│       ├── application.properties
│       ├── application-dev.properties
│       └── application-prod.properties
└── test/
    └── java/dev/snaik/kiro/
        └── KiroApplicationTests.java
```

### Adding New Features

1. Follow the existing package structure
2. Use BDD-style test naming conventions
3. Implement proper validation and error handling
4. Add appropriate metrics and logging
5. Update API documentation

## Monitoring and Troubleshooting

### Health Checks

The application provides comprehensive health checks:
- Database connectivity
- Disk space
- Application readiness/liveness

### Common Issues

1. **Database Connection Issues**: Check DATABASE_URL and credentials
2. **Memory Issues**: Adjust JVM settings in Dockerfile or ECS task definition
3. **Tracing Issues**: Verify ZIPKIN_ENDPOINT configuration

### Performance Tuning

- **JVM Settings**: Configured for containerized environments
- **Connection Pooling**: HikariCP with optimized settings
- **Caching**: Application-level caching for read operations
- **Database Indexing**: Optimized queries for common operations

## Contributing

1. Follow Spring Boot best practices
2. Maintain test coverage above 80%
3. Use BDD naming conventions for tests
4. Update documentation for new features
5. Ensure security best practices

## License

[Add your license information here]# Kiro_Demo
