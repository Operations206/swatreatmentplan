# CLAUDE.md

This file provides guidance for AI assistants working on the **swatreatmentplan** repository.

## Project Overview

- **Repository**: Operations206/swatreatmentplan
- **Status**: Early-stage — the project has been initialized but contains no source code, dependencies, or build configuration yet.
- **Current contents**: Only a placeholder `README.md`.

## Repository Structure

```
swatreatmentplan/
├── CLAUDE.md          # AI assistant guidance (this file)
└── README.md          # Project readme (placeholder)
```

## Development Setup

No build system, package manager, or language runtime has been configured yet. When the project is scaffolded, update this section with:

- Language and runtime version requirements
- Package manager and install commands
- Environment variable setup (`.env` files, secrets)
- Database or external service dependencies

## Build & Run Commands

_None configured yet._ Update this section once a build system is in place.

<!-- Example entries to fill in later:
- **Install dependencies**: `npm install` / `pip install -r requirements.txt`
- **Run dev server**: `npm run dev` / `python manage.py runserver`
- **Build for production**: `npm run build`
- **Run all tests**: `npm test` / `pytest`
- **Run a single test**: `npm test -- --grep "test name"` / `pytest tests/test_file.py::test_name`
- **Lint**: `npm run lint` / `flake8 .`
- **Format**: `npm run format` / `black .`
-->

## Testing

No test framework or test files exist yet. When tests are added, document:

- Testing framework (e.g., Jest, pytest, Go testing)
- How to run the full test suite
- How to run a single test file or test case
- Test file naming conventions and directory structure

## Code Conventions

No conventions have been established yet. When code is added, document:

- Language style guide and formatting rules
- File and directory naming conventions
- Module/component organization patterns
- Error handling patterns
- Logging conventions

## Git Workflow

- **Default branch**: `master`
- **Branch naming**: Feature branches use the pattern `claude/<description>-<session-id>` for AI-assisted work.
- Write clear, descriptive commit messages.
- Keep commits focused on a single logical change.

## Key Guidelines for AI Assistants

1. **Read before writing** — Always read existing files before modifying them.
2. **Minimal changes** — Only make changes that are directly requested. Avoid unnecessary refactoring or over-engineering.
3. **No guessing** — If the project structure or conventions are unclear, ask the user rather than assuming.
4. **Security first** — Do not introduce vulnerabilities (injection, XSS, hardcoded secrets, etc.).
5. **Update this file** — When significant project infrastructure is added (build system, test framework, CI/CD, etc.), update this CLAUDE.md to reflect the current state.
