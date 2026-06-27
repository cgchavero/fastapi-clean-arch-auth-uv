## Project Overview

FastAPI application with Clean Architecture principles, focused on authentication and user management. Uses `uv` for Python dependency management.

Based on the "You're Probably Building FASTAPI Apps WRONG (Clean Architecture)" Eric Roby video tutorial
https://youtu.be/H9Blu0kWdZE

**Tech Stack:**
- Python 3.13
- FastAPI (web framework)
- uv (dependency management and virtual environments)
- Clean Architecture (layered architecture pattern)

## Development Commands

### Environment Setup
```bash
# Install dependencies
uv sync

# Activate virtual environment (if needed)
source .venv/bin/activate
```

### Running the Application
```bash
# Run main entry point
uv run python main.py

# Run FastAPI development server (once implemented)
uv run uvicorn app.main:app --reload
```

### Testing
```bash
# Run all tests
uv run pytest

# Run specific test file
uv run pytest tests/test_file.py

# Run with coverage
uv run pytest --cov=app --cov-report=html
```

### Code Quality
```bash
# Format code (expected tool: ruff or black)
uv run ruff format .

# Lint code
uv run ruff check .

# Type checking (if using mypy)
uv run mypy app/
```

### Dependency Management
```bash
# Add a new dependency
uv add <package-name>

# Add a dev dependency
uv add --dev <package-name>

# Update dependencies
uv sync
```

## Architecture

This project follows **Clean Architecture** principles with clear separation of concerns:

### Expected Layer Structure
- **Domain Layer** (`domain/`): Core business entities, value objects, and business rules. No external dependencies.
- **Application Layer** (`application/`): Use cases, application services, DTOs. Orchestrates domain logic.
- **Infrastructure Layer** (`infrastructure/`): Database implementations, external services, frameworks. Depends on domain interfaces.
- **Presentation Layer** (`presentation/` or `api/`): FastAPI routes, request/response models, controllers.

### Dependency Rule
Dependencies flow inward: Presentation → Application → Domain. Inner layers know nothing about outer layers.

### Authentication Module
The auth module should follow Clean Architecture:
- Domain: User entity, authentication rules
- Application: Login/register use cases, JWT token generation
- Infrastructure: Database repositories, password hashing
- Presentation: Auth endpoints (/login, /register, /me)

## Project Conventions

### Adding Dependencies
Always use `uv add` to maintain consistent lock file. FastAPI-related packages to consider:
- `fastapi` - web framework
- `uvicorn[standard]` - ASGI server
- `pydantic` - data validation (included with FastAPI)
- `sqlalchemy` - ORM
- `alembic` - database migrations
- `python-jose[cryptography]` - JWT tokens
- `passlib[bcrypt]` - password hashing
- `python-multipart` - form data support

### Configuration
Use environment variables for configuration (database URLs, secret keys, etc.). Consider `pydantic-settings` for typed configuration.

### Database
When implementing persistence, use repository pattern in infrastructure layer with interfaces defined in domain layer.
