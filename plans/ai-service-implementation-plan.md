# Production-Ready AI/LLM Service Implementation Plan

## Executive Summary

This document outlines a comprehensive plan to integrate the Local LLM AI features as a new standalone microservice within the existing microservices architecture. The implementation follows cloud-native best practices using Spring Boot 3.2.3, Spring Cloud, and containerization with Docker.

---

## 1. Architecture Overview

### 1.1 Current State Analysis

**Existing LLM Features (from Local_LLM_AI_Features):**
- Password Analysis Service - AI-powered password strength analysis
- Smart Vault Categorization - Auto-tagging credentials
- Security Chatbot - Interactive security Q&A
- Ollama integration with phi3 model (3.8B parameters)

**Current Microservices Architecture:**
- Eureka Server (Service Discovery) - Port 8761
- Config Server (Configuration Management) - Port 8888
- API Gateway - Port 8080
- User Service - Port 8081
- Vault Service - Port 8082
- Generator Service - Port 8083
- Security Service - Port 8084
- Notification Service - Port 8085

### 1.2 Target Architecture

```mermaid
flowchart TB
    subgraph External["External Services"]
        Frontend[Angular Frontend - Port 80]
        Ollama[Ollama LLM - Port 11434]
    end

    subgraph Infrastructure["Infrastructure"]
        MySQL[(MySQL - Port 3307)]
        Redis[(Redis - Port 6380)]
        Eureka[Eureka Server - 8761]
        Config[Config Server - 8888]
        Gateway[API Gateway - 8080]
    end

    subgraph Microservices["Microservices"]
        UserSvc[User Service - 8081]
        VaultSvc[Vault Service - 8082]
        GenSvc[Generator Service - 8083]
        SecSvc[Security Service - 8084]
        NotifSvc[Notification Service - 8085]
        AISvc[NEW: AI Service - 8086]
    end

    Frontend --> Gateway
    Gateway --> UserSvc
    Gateway --> VaultSvc
    Gateway --> GenSvc
    Gateway --> SecSvc
    Gateway --> NotifSvc
    Gateway --> AISvc
    
    AISvc --> Ollama
    AISvc --> VaultSvc
    AISvc --> SecSvc
    
    UserSvc --> MySQL
    VaultSvc --> MySQL
    GenSvc --> MySQL
    SecSvc --> MySQL
    NotifSvc --> MySQL
    AISvc --> MySQL
    
    UserSvc --> Redis
    Redis --> SecSvc
```

---

## 2. Implementation Phases

### Phase 1: Service Foundation

#### 1.1 Create AI Service Module Structure

Create the following directory structure in `manager/microservices/ai-service/`:

```
ai-service/
├── pom.xml
├── Dockerfile
├── src/
│   └── main/
│       ├── java/com/revature/ai/
│       │   ├── AiServiceApplication.java
│       │   ├── config/
│       │   │   ├── LlmConfig.java
│       │   │   ├── OkHttpClientConfig.java
│       │   │   └── OpenApiConfig.java
│       │   ├── controller/
│       │   │   ├── AiController.java
│       │   │   └── InternalAiController.java
│       │   ├── dto/
│       │   │   ├── request/
│       │   │   │   ├── AnalyzePasswordRequest.java
│       │   │   │   ├── CategorizeEntryRequest.java
│       │   │   │   └── ChatRequest.java
│       │   │   └── response/
│       │   │       ├── PasswordAnalysisResponse.java
│       │   │       ├── CategorizationResponse.java
│       │   │       ├── ChatResponse.java
│       │   │       ├── SecurityInsightResponse.java
│       │   │       └── AiHealthResponse.java
│       │   ├── service/
│       │   │   ├── LlmClientService.java
│       │   │   ├── PasswordAnalysisService.java
│       │   │   ├── SmartVaultCategorizationService.java
│       │   │   ├── SecurityChatbotService.java
│       │   │   ├── SecurityInsightService.java
│       │   │   └── ChatSessionService.java
│       │   ├── exception/
│       │   │   ├── LlmCommunicationException.java
│       │   │   ├── LlmTimeoutException.java
│       │   │   └── InvalidRequestException.java
│       │   ├── client/
│       │   │   ├── VaultClient.java
│       │   │   └── SecurityClient.java
│       │   └── model/
│       │       ├── ChatSession.java
│       │       └── ChatMessage.java
│       └── resources/
│           ├── application.yml
│           └── bootstrap.yml
└── src/test/java/com/revature/ai/
    └── service/
        ├── LlmClientServiceTest.java
        └── PasswordAnalysisServiceTest.java
```

#### 1.2 Create pom.xml for AI Service

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.revature.microservices</groupId>
        <artifactId>password-manager-microservices</artifactId>
        <version>1.0.0</version>
    </parent>

    <artifactId>ai-service</artifactId>
    <name>AI Service</name>
    <description>LLM-powered AI features for password manager</description>

    <dependencies>
        <!-- Spring Boot Starters -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-aop</artifactId>
        </dependency>

        <!-- Spring Cloud -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-config</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-openfeign</artifactId>
        </dependency>

        <!-- Database -->
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- LLM/AI Dependencies -->
        <dependency>
            <groupId>com.squareup.okhttp3</groupId>
            <artifactId>okhttp</artifactId>
            <version>4.12.0</version>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webflux</artifactId>
        </dependency>

        <!-- Utilities -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        
        <dependency>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
            <version>33.0.0-jre</version>
        </dependency>

        <!-- OpenAPI / Swagger -->
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>2.5.0</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

### Phase 2: Core Service Implementation

#### 2.1 LLM Configuration

Create [`LlmConfig.java`](manager/microservices/ai-service/src/main/java/com/revature/ai/config/LlmConfig.java):

```java
@Configuration
@ConfigurationProperties(prefix = "llm")
@Data
public class LlmConfig {
    private String baseUrl;
    private String model;
    private double temperature = 0.7;
    private int timeoutSeconds = 60;
    private int maxRetries = 3;
    private boolean streamEnabled = false;
}
```

#### 2.2 LLM Client Service

Migrate and enhance [`LlmClientService.java`](manager/microservices/ai-service/src/main/java/com/revature/ai/service/LlmClientService.java):

- Connect to Ollama API
- Handle JSON and text responses
- Implement retry logic with exponential backoff
- Add health check for Ollama connectivity
- Support streaming for chatbot responses

#### 2.3 AI Feature Services

| Service | Description | Endpoints |
|---------|-------------|-----------|
| PasswordAnalysisService | Analyzes password strength with AI | POST /api/ai/analyze-password |
| SmartVaultCategorizationService | Auto-categorizes vault entries | POST /api/ai/categorize-entry |
| SecurityChatbotService | Interactive security Q&A | POST /api/ai/chat |
| SecurityInsightService | Vault-wide security analysis | GET /api/ai/security-insights |

#### 2.4 Controller Implementation

Create [`AiController.java`](manager/microservices/ai-service/src/main/java/com/revature/ai/controller/AiController.java) with endpoints:

```java
@RestController
@RequestMapping("/api/ai")
@RequiredArgsConstructor
public class AiController {
    
    // Endpoints:
    // GET  /api/ai/health           - Health check
    // POST /api/ai/analyze-password  - Password analysis
    // POST /api/ai/categorize-entry  - Entry categorization
    // POST /api/ai/chat             - Security chatbot
    // GET  /api/ai/security-insights - Vault security insights
    // GET  /api/ai/suggestions       - Contextual suggestions
    // POST /api/ai/generate-password - AI password generation
    // DELETE /api/ai/session         - Clear chat session
}
```

### Phase 3: Service Integration

#### 3.1 Feign Clients for Inter-Service Communication

Create clients to communicate with other services:

```java
@FeignClient(name = "vault-service")
public interface VaultClient {
    @GetMapping("/api/vault/entries")
    List<VaultEntryResponse> getAllEntries(@RequestHeader("Authorization") String token);
    
    @GetMapping("/api/vault/entries/{id}")
    VaultEntryResponse getEntry(@PathVariable Long id, @RequestHeader("Authorization") String token);
}

@FeignClient(name = "security-service")
public interface SecurityClient {
    @GetMapping("/api/dashboard/metrics")
    SecurityMetricsResponse getMetrics(@RequestHeader("Authorization") String token);
}
```

#### 3.2 Update Parent POM

Add ai-service module to [`pom.xml`](manager/microservices/pom.xml):

```xml
<modules>
    <module>eureka-server</module>
    <module>config-server</module>
    <module>api-gateway</module>
    <module>user-service</module>
    <module>vault-service</module>
    <module>generator-service</module>
    <module>security-service</module>
    <module>notification-service</module>
    <module>ai-service</module>  <!-- NEW -->
</modules>
```

### Phase 4: Configuration Management

#### 4.1 Create AI Service Configuration

Create [`ai-service.yml`](manager/microservices/config-server/src/main/resources/config-repo/ai-service.yml):

```yaml
server:
  port: 8086

spring:
  application:
    name: ai-service
  datasource:
    url: jdbc:mysql://mysql:3306/${MYSQL_DATABASE}?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
    username: ${MYSQL_USER}
    password: ${MYSQL_PASSWORD}
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect

llm:
  base-url: ${LLM_BASE_URL:http://host.docker.internal:11434}
  model: ${LLM_MODEL:phi3}
  temperature: 0.7
  timeout-seconds: 60
  max-retries: 3
  stream-enabled: false

eureka:
  client:
    service-url:
      defaultZone: ${EUREKA_SERVER_URL:http://eureka-server:8761/eureka/}
  instance:
    prefer-ip-address: true

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
```

#### 4.2 Update .env File

Add to [`manager/microservices/.env`](manager/microservices/.env):

```env
# AI Service Configuration
LLM_BASE_URL=http://host.docker.internal:11434
LLM_MODEL=phi3
AI_SERVICE_PORT=8086
```

### Phase 5: API Gateway Integration

#### 5.1 Add Route for AI Service

Update [`api-gateway/src/main/resources/application.yml`](manager/microservices/api-gateway/src/main/resources/application.yml):

```yaml
- id: ai-service
  uri: lb://ai-service
  predicates:
    - Path=/api/ai/**
  filters:
    - StripPrefix=0
```

### Phase 6: Docker Compose Integration

#### 6.1 Add AI Service to docker-compose.yml

Add to [`manager/microservices/docker-compose.yml`](manager/microservices/docker-compose.yml):

```yaml
  # -----------------------------------------------------------------
  # AI SERVICE (NEW)
  # -----------------------------------------------------------------
  ai-service:
    build:
      context: .
      dockerfile: ai-service/Dockerfile
    container_name: ai-service
    restart: unless-stopped
    ports:
      - "8086:8086"
    environment:
      SPRING_PROFILES_ACTIVE: docker
      SPRING_CONFIG_SERVER_URL: http://config-server:8888
      EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka-server:8761/eureka/
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/${MYSQL_DATABASE:-rev_password_manager}?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true&createDatabaseIfNotExist=true
      SPRING_DATASOURCE_USERNAME: ${MYSQL_USER}
      SPRING_DATASOURCE_PASSWORD: ${MYSQL_PASSWORD}
      LLM_BASE_URL: ${LLM_BASE_URL:-http://host.docker.internal:11434}
      LLM_MODEL: ${LLM_MODEL:-phi3}
    volumes:
      - ./ai-service/src/main/resources/application.yml:/app/config/application.yml:ro
    networks:
      - microservices-network
    depends_on:
      mysql:
        condition: service_healthy
      config-server:
        condition: service_healthy

  # -----------------------------------------------------------------
  # OLLAMA (LLM Runtime)
  # -----------------------------------------------------------------
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: unless-stopped
    ports:
      - "11434:11434"
    volumes:
      - ollama-models:/root/.ollama
    networks:
      - microservices-network
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    environment:
      OLLAMA_HOST: 0.0.0.0

volumes:
  ollama-models:
    driver: local
```

### Phase 7: Frontend Integration

#### 7.1 Update API Service

The existing frontend already has the AI service API client at:
[`Local_LLM_AI_Features/frontend/src/app/core/api/api/aIPasswordAssistant.service.ts`](Local_LLM_AI_Features/frontend/src/app/core/api/api/aIPasswordAssistant.service.ts)

This needs to be copied to the main frontend at:
[`manager/microservices/frontend/src/app/core/api/api/`](manager/microservices/frontend/src/app/core/api/api/)

#### 7.2 Update Environment Configuration

Update [`manager/microservices/frontend/src/environments/environment.ts`](manager/microservices/frontend/src/environments/environment.ts):

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8080/api'
};
```

---

## 3. Implementation Checklist

### Backend Implementation
- [ ] Create ai-service module with pom.xml
- [ ] Implement LlmConfig with configuration properties
- [ ] Implement LlmClientService with retry logic
- [ ] Implement PasswordAnalysisService
- [ ] Implement SmartVaultCategorizationService
- [ ] Implement SecurityChatbotService
- [ ] Implement SecurityInsightService
- [ ] Implement AiController with all endpoints
- [ ] Implement InternalAiController for inter-service calls
- [ ] Add Feign clients (VaultClient, SecurityClient)
- [ ] Add exception handlers
- [ ] Add unit tests

### Configuration
- [ ] Add ai-service to parent pom.xml modules
- [ ] Create ai-service.yml in config-repo
- [ ] Update .env with LLM configuration
- [ ] Add AI service route to API Gateway

### Docker & Deployment
- [ ] Create ai-service Dockerfile
- [ ] Add ai-service to docker-compose.yml
- [ ] Add Ollama service to docker-compose.yml

### Frontend Integration
- [ ] Copy AI service API client to main frontend
- [ ] Add AI features to vault component
- [ ] Test integration with new service

---

## 4. API Endpoints Summary

| Method | Endpoint | Description | Auth Required |
|--------|----------|--------------|---------------|
| GET | /api/ai/health | Check AI service and LLM health | No |
| POST | /api/ai/analyze-password | Analyze password strength | Yes |
| POST | /api/ai/categorize-entry | Auto-categorize vault entry | Yes |
| POST | /api/ai/chat | Security chatbot conversation | Yes |
| GET | /api/ai/security-insights | Get vault security insights | Yes |
| GET | /api/ai/suggestions | Get contextual suggestions | Yes |
| POST | /api/ai/generate-password | Generate contextual password | Yes |
| DELETE | /api/ai/session | Clear chat session | Yes |

---

## 5. Security Considerations

1. **Authentication**: All AI endpoints (except /health) require JWT authentication
2. **Rate Limiting**: Implement rate limiting to prevent LLM abuse
3. **Input Validation**: Sanitize all user inputs before sending to LLM
4. **LLM Safety**: Use system prompts with security guidelines
5. **Session Management**: Store chat sessions with expiration
6. **Ollama Network**: Secure Ollama within Docker network

---

## 6. Production Considerations

1. **Scaling**: AI service can be scaled independently
2. **Caching**: Cache common LLM responses with Redis
3. **Monitoring**: Add actuator health checks and metrics
4. **Logging**: Implement structured logging with correlation IDs
5. **Circuit Breaker**: Add resilience patterns for LLM calls
6. **Database**: Use separate schema for AI service data

---

## 7. Migration Path from Monolith

If migrating from the existing Local_LLM_AI_Features:

1. Deploy new ai-service alongside existing backend
2. Update API Gateway routes to point to new service
3. Migrate frontend to use new service endpoints
4. Once validated, remove old AI code from monolith
5. Deprecate old backend's AI endpoints

---

## 8. File Structure Summary

```
manager/
├── microservices/
│   ├── pom.xml                          # Add ai-service module
│   ├── docker-compose.yml              # Add ai-service & ollama
│   ├── .env                            # Add LLM config
│   ├── api-gateway/
│   │   └── src/main/resources/
│   │       └── application.yml          # Add AI route
│   ├── config-server/
│   │   └── src/main/resources/config-repo/
│   │       └── ai-service.yml           # NEW - AI config
│   └── ai-service/                     # NEW - Complete service
│       ├── pom.xml
│       ├── Dockerfile
│       └── src/main/
│           ├── java/com/revature/ai/
│           └── resources/
│               └── application.yml
└── plans/
    └── ai-service-implementation-plan.md
```

---

## 9. Next Steps

1. **Review and Approve**: Get stakeholder approval for this plan
2. **Phase 1**: Create service foundation and core implementation
3. **Phase 2**: Configuration and Gateway integration
4. **Phase 3**: Docker deployment
5. **Phase 4**: Frontend integration and testing
6. **Phase 5**: Production hardening
