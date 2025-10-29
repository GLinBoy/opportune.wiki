## Setup (First Time)
```bash
# 1. Copy the example environment file
cp .env.example .env.dev

# 2. Edit with your values
nano .env.dev  # or use your favorite editor

# 3. Run the application
./gradlew bootRun
```

## Common Commands

### Run with different profiles
```bash
# Development (default)
./gradlew bootRun

# Test profile
./gradlew bootRun -Pprofile=test

# Production profile (for testing)
./gradlew bootRun -Pprofile=prod
```

### Build for production
```bash
# Build with production profile
./gradlew bootJar -Pprofile=prod

# The resulting JAR will be in: build/libs/opportune-0.0.1-SNAPSHOT.jar
```

### Run tests
```bash
# Tests automatically use .env.test
./gradlew test
```

## Example .env.dev file
```bash
# Mail Configuration
OPPORTUNE_MAIL_HOST=localhost
OPPORTUNE_MAIL_PORT=1025
OPPORTUNE_MAIL_USERNAME=
OPPORTUNE_MAIL_PASSWORD=
OPPORTUNE_MAIL_FROM=noreply@opportune.local

# Web Configuration
OPPORTUNE_WEB_ADDRESS=http://localhost:8080
```

For detailed documentation, see [ENV_SETUP.md](ENV_SETUP.md)

