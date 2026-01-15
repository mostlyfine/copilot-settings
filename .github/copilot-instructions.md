# Copilot Instructions for Python Projects

## Directory Structure

Standard directory structure for Python projects:

```
./
  +-- src/        # Source code
  +-- tests/      # Test code
  +-- docs/       # Documentation
  +-- scripts/    # Scripts
  +-- README.md
```

## Environment Setup
- Use uv for environment setup.
- Do not use requirements.txt; manage dependencies with pyproject.toml.
- Create virtual environment in the .venv directory directly under the project root.
- Use Python version 3.11 or higher.
- Manage development dependencies (testing, code quality tools, etc.) in the [project.optional-dependencies] section as dev in pyproject.toml.
- Create virtual environment and install dependencies using the `uv sync` command.

### Libraries
- Environment Management
  - uv
- Testing Framework
  - pytest
- Linting and Formatting
  - ruff
- Type checking
  - ty
- SQL formatting
  - sqlfluff

### Environment Variable Management
- Create a `.env` file and set required environment variables. Do not commit it.

**.env:**
```
APP_ENV=development
DEBUG=true
API_PORT=8000
```

## Git Commit Message Convention

Follow the Conventional Commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**type:**
- `feat`: New feature
- `fix`: Bug fix
- `test`: Add or modify tests
- `refactor`: Refactoring
- `docs`: Documentation update
- `chore`: Package management, etc.
- `ci`: CI/CD configuration

**Example:**
```
feat(api): add user authentication endpoint

Implement JWT-based authentication with refresh tokens.
Includes comprehensive unit and integration tests.

Closes #123
```
