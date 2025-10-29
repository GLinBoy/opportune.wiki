This project uses environment-specific `.env` files to manage configuration across different profiles (dev, test, prod).

## 📁 File Structure

```
.env.example      # Template file (committed to git)
.env.dev          # Development environment (gitignored)
.env.test         # Test environment (gitignored)
.env.prod         # Production environment template (gitignored)
```

## 🚀 Getting Started

1. **Copy the example file** to create your environment file:
   ```bash
   cp .env.example .env.dev
   ```

2. **Edit the file** with your specific values:
   ```bash
   nano .env.dev  # or use your preferred editor
   ```

3. **Run the application** with the desired profile:
   ```bash
   # Development (default)
   ./gradlew bootRun

   # Or explicitly specify profile
   ./gradlew bootRun -Pprofile=dev
   ```

## 📋 Available Profiles

### Development Profile (dev)
- Uses `.env.dev`
- Default profile if none specified
- H2 in-memory database
- Mail server on localhost:1025 (use MailHog or similar)

```bash
./gradlew bootRun
# or
./gradlew bootRun -Pprofile=dev
```

### Test Profile (test)
- Uses `.env.test`
- Automatically loaded when running tests
- Optimized for integration and unit tests

```bash
./gradlew test
# or
./gradlew test -Pprofile=test
```

### Production Profile (prod)
- Uses `.env.prod`
- Used when building production artifacts
- **⚠️ IMPORTANT:** Never commit actual production secrets to git

```bash
./gradlew bootJar -Pprofile=prod
```

## 🔐 Environment Variables

### Mail Configuration
```bash
OPPORTUNE_MAIL_HOST=smtp.example.com      # SMTP server host
OPPORTUNE_MAIL_PORT=587                   # SMTP server port
OPPORTUNE_MAIL_USERNAME=your-username     # SMTP username
OPPORTUNE_MAIL_PASSWORD=your-password     # SMTP password
OPPORTUNE_MAIL_FROM=noreply@opportune.com # From email address
```

### Web Configuration
```bash
OPPORTUNE_WEB_ADDRESS=http://localhost:8080  # Base URL of the application
```

### Database Configuration (Optional)
These override the values in `application-{profile}.yml`:
```bash
OPPORTUNE_DB_URL=jdbc:postgresql://localhost:5432/opportune
OPPORTUNE_DB_USERNAME=opportune_user
OPPORTUNE_DB_PASSWORD=secure_password
```

### JWT Configuration (Optional)
```bash
OPPORTUNE_JWT_SECRET=your-base64-encoded-secret
OPPORTUNE_JWT_TOKEN_VALIDITY=86400  # in seconds
```

## 🔧 How It Works

The Gradle build script automatically:

1. **Detects the active profile** from:
   - `-Pprofile=xxx` command line argument
   - `SPRING_PROFILES_ACTIVE` environment variable
   - Defaults to `dev` for bootRun, `test` for tests, `prod` for bootJar

2. **Loads the corresponding `.env.{profile}` file**

3. **Sets variables as system properties** for Spring Boot to use

4. **Expands variables in YAML** files using Spring's `${VARIABLE_NAME:default}` syntax

## 📝 Using Variables in Spring Configuration

In your `application.yml` or `application-{profile}.yml` files:

```yaml
spring:
  mail:
    host: ${OPPORTUNE_MAIL_HOST:localhost}
    port: ${OPPORTUNE_MAIL_PORT:1025}
    username: ${OPPORTUNE_MAIL_USERNAME:}
    password: ${OPPORTUNE_MAIL_PASSWORD:}
    properties:
      mail:
        smtp:
          from: ${OPPORTUNE_MAIL_FROM:noreply@localhost}
```

The syntax `${VARIABLE_NAME:default_value}` means:
- Use the environment variable `VARIABLE_NAME` if set
- Otherwise, use `default_value`

## 🐳 Docker / Production Deployment

For production deployments, **do not rely on `.env` files**. Instead:

### Docker Compose
```yaml
services:
  opportune:
    image: opportune:latest
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - OPPORTUNE_MAIL_HOST=smtp.sendgrid.net
      - OPPORTUNE_MAIL_PORT=587
      - OPPORTUNE_MAIL_USERNAME=${MAIL_USERNAME}
      - OPPORTUNE_MAIL_PASSWORD=${MAIL_PASSWORD}
```

### Kubernetes
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: opportune-secrets
type: Opaque
stringData:
  mail-password: your-secure-password
---
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      containers:
      - name: opportune
        env:
        - name: OPPORTUNE_MAIL_PASSWORD
          valueFrom:
            secretKeyRef:
              name: opportune-secrets
              key: mail-password
```

### Cloud Platforms
Most cloud platforms (Heroku, AWS, Azure, Google Cloud) provide native ways to set environment variables:
- **Heroku:** `heroku config:set OPPORTUNE_MAIL_HOST=smtp.sendgrid.net`
- **AWS ECS:** Use environment variables in task definitions
- **Azure App Service:** Application Settings in the portal
- **Google Cloud Run:** Environment variables in service configuration

## 🔍 Troubleshooting

### Variables not loading
1. Check that the `.env.{profile}` file exists
2. Verify the profile name matches exactly (case-sensitive)
3. Look for the console message: `✓ Loaded environment variables from .env.{profile}`
4. Check for syntax errors in the `.env` file (no spaces around `=`)

### Variables not being used by Spring
1. Ensure variables are referenced correctly in YAML files: `${VAR_NAME}`
2. Check that Spring Boot can access system properties
3. Verify the profile is active: check startup logs for `The following profiles are active: xxx`

### File format issues
The `.env` files should follow this format:
```bash
# Comments start with #
VARIABLE_NAME=value
ANOTHER_VAR=another value

# Empty lines are ignored
# No spaces around the = sign
# Values don't need quotes (but can have them if needed)
```

## 🔒 Security Best Practices

1. ✅ **DO:** Keep `.env.example` up to date with all required variables (using dummy values)
2. ✅ **DO:** Add `.env*` to `.gitignore` (already done)
3. ✅ **DO:** Use different secrets for each environment
4. ✅ **DO:** Rotate secrets regularly, especially after team member changes
5. ❌ **DON'T:** Commit actual `.env.dev`, `.env.test`, or `.env.prod` files
6. ❌ **DON'T:** Share `.env` files via email or chat
7. ❌ **DON'T:** Use production credentials in development

## 📚 Additional Resources

- [Spring Boot Externalized Configuration](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.external-config)
- [Gradle Documentation](https://docs.gradle.org/)
- [12 Factor App - Config](https://12factor.net/config)

