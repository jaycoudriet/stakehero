# CLAUDE.md — StakeHero

## Project Overview

StakeHero is a new project. This repository is currently in its initial setup phase with no source code yet.

**Repository**: `jaycoudriet/stakehero`

## Repository Status

This is a freshly initialized repository. As the project takes shape, update this file to reflect the actual technology stack, architecture, and conventions adopted.

## Development Workflow

### Branch Strategy

- Develop on feature branches prefixed with `claude/` when using AI-assisted development
- Keep commits atomic and descriptive
- Push to your feature branch; do not push directly to `main`

### Getting Started

1. Clone the repository
2. (Once established) Install dependencies per the chosen package manager
3. (Once established) Follow the build/run instructions below

## Conventions for AI Assistants

### General Rules

- Read files before modifying them — never propose blind changes
- Keep changes minimal and focused on the request
- Do not add unnecessary abstractions, comments, or over-engineering
- Do not introduce security vulnerabilities (XSS, injection, etc.)
- Prefer editing existing files over creating new ones
- Do not add features, refactoring, or "improvements" beyond what was asked

### Code Style

- Follow whatever linter/formatter configuration is added to the project
- Match the existing code style in surrounding files
- Use clear, descriptive variable and function names

### Commits

- Write concise commit messages that explain *why*, not just *what*
- One logical change per commit
- Do not commit secrets, credentials, or `.env` files

### Testing

- Run the full test suite before considering a task complete
- Add tests for new functionality when a test framework is present
- Do not mark a task as done if tests are failing

## Project Structure

```
stakehero/
├── CLAUDE.md          # This file — project guide for AI assistants
└── (project files to be added)
```

> **Note**: Update this section as directories and source files are added.

## Key Files & Configuration

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guide and project documentation |

> **Note**: Expand this table as `package.json`, config files, and source modules are introduced.

## Tech Stack

*To be determined.* Update this section once the project's technology choices are made (language, framework, database, hosting, etc.).

## Environment Variables

*None yet.* Document required environment variables here as they are added, including which are required vs. optional and example values (never real secrets).

## Useful Commands

*To be populated.* Once a build system and scripts are in place, list common commands here, e.g.:

```bash
# Install dependencies
# npm install

# Run development server
# npm run dev

# Run tests
# npm test

# Build for production
# npm run build

# Lint / format
# npm run lint
```

## Architecture Notes

*To be documented.* As the project grows, describe the high-level architecture, key design decisions, data flow, and any patterns adopted (e.g., MVC, hexagonal, event-driven).
