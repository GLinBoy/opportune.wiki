This guide shows how to use the environment variables from your `.env` files in Spring Boot configuration files.

## 📝 Basic Syntax

Spring Boot supports property placeholders in YAML files:

```yaml
# ${VARIABLE_NAME} - Required variable (app fails if not set)
# ${VARIABLE_NAME:default} - Optional with default value
# ${VARIABLE_NAME:} - Optional, empty string if not set
```

## 📧 Example: Mail Configuration

### In your `.env.dev` file:
```bash
OPPORTUNE_MAIL_HOST=localhost
OPPORTUNE_MAIL_PORT=1025
OPPORTUNE_MAIL_USERNAME=
OPPORTUNE_MAIL_PASSWORD=
OPPORTUNE_MAIL_FROM=noreply@opportune.local
```

### In `application-dev.yml`:
```yaml
spring:
  mail:
    host: ${OPPORTUNE_MAIL_HOST}              # Required
    port: ${OPPORTUNE_MAIL_PORT}              # Required
    username: ${OPPORTUNE_MAIL_USERNAME}      # Required (can be empty)
    password: ${OPPORTUNE_MAIL_PASSWORD}      # Required (can be empty)
    protocol: smtp
    properties:
      mail:
        smtp:
          from: ${OPPORTUNE_MAIL_FROM:noreply@localhost}  # Optional with default
          auth: true
          starttls.enable: true
          ssl.trust: ${OPPORTUNE_MAIL_HOST}
```

## 🗄️ Example: Database Configuration

### In your `.env.prod` file:
```bash
OPPORTUNE_DB_URL=jdbc:postgresql://db.example.com:5432/opportune
OPPORTUNE_DB_USERNAME=opportune_user
OPPORTUNE_DB_PASSWORD=secure_password_here
OPPORTUNE_DB_POOL_SIZE=20
```

### In `application-prod.yml`:
```yaml
spring:
  datasource:
    url: ${OPPORTUNE_DB_URL}
    username: ${OPPORTUNE_DB_USERNAME}
    password: ${OPPORTUNE_DB_PASSWORD}
    hikari:
      maximum-pool-size: ${OPPORTUNE_DB_POOL_SIZE:10}
      minimum-idle: ${OPPORTUNE_DB_POOL_MIN:5}
      connection-timeout: ${OPPORTUNE_DB_TIMEOUT:30000}
  jpa:
    hibernate:
      ddl-auto: ${OPPORTUNE_DDL_AUTO:validate}
    show-sql: ${OPPORTUNE_SHOW_SQL:false}
```

## 🔐 Example: Security Configuration

### In your `.env` file:
```bash
OPPORTUNE_JWT_SECRET=your-base64-encoded-secret-key-here
OPPORTUNE_JWT_TOKEN_VALIDITY=86400
OPPORTUNE_JWT_REMEMBER_ME_VALIDITY=2592000
OPPORTUNE_CORS_ALLOWED_ORIGINS=http://localhost:3000,https://app.example.com
```

### In `application.yml`:
```yaml
application:
  security:
    authentication:
      jwt:
        base64-secret: ${OPPORTUNE_JWT_SECRET}
        token-validity-in-seconds: ${OPPORTUNE_JWT_TOKEN_VALIDITY:86400}
        token-validity-in-seconds-for-remember-me: ${OPPORTUNE_JWT_REMEMBER_ME_VALIDITY:2592000}
    cors:
      allowed-origins: ${OPPORTUNE_CORS_ALLOWED_ORIGINS:http://localhost:8080}
```

## 🌐 Example: Application URLs

### In your `.env` file:
```bash
OPPORTUNE_WEB_ADDRESS=https://opportune.example.com
OPPORTUNE_API_VERSION=v1
```

### In `application.yml`:
```yaml
application:
  info:
    website: ${OPPORTUNE_WEB_ADDRESS:http://localhost:${server.port}}
    api-version: ${OPPORTUNE_API_VERSION:v1}
  urls:
    frontend: ${OPPORTUNE_WEB_ADDRESS}
    api: ${OPPORTUNE_WEB_ADDRESS}/api/${OPPORTUNE_API_VERSION}
```

## 🔧 Advanced Patterns

### Conditional Configuration
```yaml
spring:
  profiles: prod
  datasource:
    url: ${OPPORTUNE_DB_URL:jdbc:postgresql://localhost:5432/opportune}
    # Use environment variable in prod, default for dev
```

### Multiple Variables in One Value
```yaml
application:
  callback-url: ${OPPORTUNE_WEB_ADDRESS}/auth/callback
  # Combines OPPORTUNE_WEB_ADDRESS with a static path
```

### Nested Properties
```yaml
application:
  external-api:
    base-url: ${EXTERNAL_API_URL:https://api.example.com}
    api-key: ${EXTERNAL_API_KEY}
    timeout: ${EXTERNAL_API_TIMEOUT:5000}
    retry-count: ${EXTERNAL_API_RETRIES:3}
```

### List/Array Values
```yaml
# In .env file:
OPPORTUNE_ALLOWED_HOSTS=localhost,example.com,app.example.com

# In YAML:
application:
  security:
    allowed-hosts: ${OPPORTUNE_ALLOWED_HOSTS:localhost}
    # Spring Boot will split by comma automatically
```

## 📚 Complete Example Configuration

### `.env.prod` file:
```bash
# Server
OPPORTUNE_SERVER_PORT=8080

# Database
OPPORTUNE_DB_URL=jdbc:postgresql://db.example.com:5432/opportune
OPPORTUNE_DB_USERNAME=opportune_user
OPPORTUNE_DB_PASSWORD=secure_password

# Mail
OPPORTUNE_MAIL_HOST=smtp.sendgrid.net
OPPORTUNE_MAIL_PORT=587
OPPORTUNE_MAIL_USERNAME=apikey
OPPORTUNE_MAIL_PASSWORD=SG.xxxxxxxxxxxxx
OPPORTUNE_MAIL_FROM=noreply@opportune.com

# Application
OPPORTUNE_WEB_ADDRESS=https://opportune.example.com
OPPORTUNE_JWT_SECRET=your-production-secret-base64-encoded

# Monitoring
OPPORTUNE_ACTUATOR_ENABLED=true
OPPORTUNE_METRICS_ENABLED=true

# Logging
OPPORTUNE_LOG_LEVEL=INFO
```

### `application-prod.yml`:
```yaml
server:
  port: ${OPPORTUNE_SERVER_PORT:8080}

spring:
  datasource:
    url: ${OPPORTUNE_DB_URL}
    username: ${OPPORTUNE_DB_USERNAME}
    password: ${OPPORTUNE_DB_PASSWORD}

  mail:
    host: ${OPPORTUNE_MAIL_HOST}
    port: ${OPPORTUNE_MAIL_PORT}
    username: ${OPPORTUNE_MAIL_USERNAME}
    password: ${OPPORTUNE_MAIL_PASSWORD}
    properties:
      mail:
        smtp:
          from: ${OPPORTUNE_MAIL_FROM}

management:
  endpoints:
    web:
      exposure:
        include: ${OPPORTUNE_ACTUATOR_ENDPOINTS:health,info}
  metrics:
    enabled: ${OPPORTUNE_METRICS_ENABLED:false}

application:
  info:
    website: ${OPPORTUNE_WEB_ADDRESS}
  security:
    authentication:
      jwt:
        base64-secret: ${OPPORTUNE_JWT_SECRET}

logging:
  level:
    ROOT: ${OPPORTUNE_LOG_LEVEL:WARN}
    com.glinboy.opportune: ${OPPORTUNE_LOG_LEVEL:INFO}
```

## 🎯 Best Practices

### 1. Always Provide Defaults for Non-Sensitive Values
```yaml
# ✅ Good
server:
  port: ${OPPORTUNE_SERVER_PORT:8080}

# ❌ Avoid
server:
  port: ${OPPORTUNE_SERVER_PORT}  # Fails if not set
```

### 2. Never Put Defaults for Secrets
```yaml
# ✅ Good
spring:
  datasource:
    password: ${OPPORTUNE_DB_PASSWORD}  # No default, must be provided

# ❌ Bad
spring:
  datasource:
    password: ${OPPORTUNE_DB_PASSWORD:defaultPassword123}  # Security risk!
```

### 3. Use Consistent Naming Convention
```bash
# ✅ Good - Prefixed with project name
OPPORTUNE_MAIL_HOST=smtp.example.com
OPPORTUNE_DB_URL=jdbc:postgresql://...
OPPORTUNE_JWT_SECRET=xxx

# ❌ Avoid - Generic names that might conflict
MAIL_HOST=smtp.example.com
DATABASE_URL=jdbc:postgresql://...
JWT_SECRET=xxx
```

### 4. Document Required Variables
Add comments in your YAML files:
```yaml
spring:
  mail:
    # Required: SMTP server hostname (set in .env file)
    host: ${OPPORTUNE_MAIL_HOST}
    # Optional: SMTP port (default: 587)
    port: ${OPPORTUNE_MAIL_PORT:587}
```

### 5. Validate Configuration at Startup
Create a configuration properties class:
```kotlin
@ConfigurationProperties(prefix = "application.mail")
@Validated
data class MailProperties(
    @field:NotBlank
    val host: String,

    @field:Min(1)
    @field:Max(65535)
    val port: Int,

    @field:Email
    val from: String
)
```

## 🐛 Troubleshooting

### Variable Not Being Replaced
```yaml
# ❌ Wrong - Escaped in YAML files (processed by build.gradle.kts)
host: \${OPPORTUNE_MAIL_HOST}

# ✅ Correct - Not escaped in application YAML files
host: ${OPPORTUNE_MAIL_HOST}

# Note: In build.gradle.kts, you DO need to escape them:
# filesMatching("config/**") {
#     expand(project.properties)  # Don't expand env vars here
# }
```

### Application Fails to Start
Check that all required variables are set:
```bash
# Test which variables are loaded
./gradlew bootRun -Pprofile=dev --info | grep "OPPORTUNE"
```

### Wrong Profile Active
Verify the active profile:
```bash
# Check startup logs for:
# "The following profiles are active: dev"
```

## 🔗 Related Files

- [ENV_SETUP.md](ENV_SETUP.md) - Complete environment setup guide
- [QUICKSTART_ENV.md](QUICKSTART_ENV.md) - Quick start guide
- [ENV_SOLUTION_COMPARISON.md](ENV_SOLUTION_COMPARISON.md) - Solution comparison
- `.env.example` - Template for environment variables

