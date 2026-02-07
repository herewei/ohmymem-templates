# ohmymem-templates

This is the official template repository for [ohmymem-core](https://github.com/herewei/ohmymem-core).

## Overview

This repository contains a collection of memory templates that define coding conventions, best practices, and patterns for various programming languages, frameworks, and contexts. These templates are designed to work with the ohmymem-core system to provide AI assistants with structured context and guidelines.

## Repository Structure

```
.
├── bases/           # Base templates (common rules applicable to all projects)
├── contexts/        # Context templates (specific domains like databases, APIs)
├── frameworks/      # Framework templates (web frameworks, libraries)
└── languages/       # Language templates (programming languages)
```

### Template Types

| Type | Description | Example |
|------|-------------|---------|
| `base` | Universal rules applicable to all projects | `bases/common/` |
| `context` | Domain-specific patterns and conventions | `contexts/rest-api/`, `contexts/database-postgresql/` |
| `framework` | Framework-specific best practices | `frameworks/go-echo/` |
| `language` | Language-level conventions | `languages/go/` |

## Template Format

Each template consists of two files:

- **`meta.yaml`** - Metadata including name, type, detection rules, compatibility, and tags
- **`memory.md`** - The actual memory content with constraints, patterns, and anti-patterns

## Usage

These templates are automatically consumed by ohmymem-core to provide contextual guidance. For more information on how to use or extend these templates, please refer to the [ohmymem-core documentation](https://github.com/herewei/ohmymem-core).

## Contributing

Contributions are welcome! Please ensure your templates follow the established format and include both `meta.yaml` and `memory.md` files.

## License

See [LICENSE](./LICENSE) for details.
