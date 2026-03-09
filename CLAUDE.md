# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Repository Overview

**DJ_Repo** is a minimal educational/presentation repository containing introductory materials for Apache Spark. It is not a software development project and has no source code, build system, or test suite.

### Contents

| File | Size | Description |
|------|------|-------------|
| `demo.yml` | 16 bytes | Minimal YAML file with a single key-value pair (`greeting: Howdy`) |
| `intro-to-spark.pptx` | ~13.5 MB | PowerPoint presentation introducing Apache Spark |

## Repository Structure

```
DJ_Repo/
├── CLAUDE.md               # This file
├── demo.yml                # Demo YAML configuration
└── intro-to-spark.pptx     # Apache Spark introduction slides
```

## Git History

- **Initial commit** (Oct 27, 2015): Added `demo.yml`
- **Second commit** (Aug 13, 2016): Uploaded `intro-to-spark.pptx`

## Branches

- `master` — primary branch with the original content
- `claude/add-claude-documentation-kDoRP` — branch used to add this documentation

## Key Conventions

Since this repository contains only static content (no code), the following conventions apply:

- **YAML files**: Use standard YAML formatting. Keys are lowercase, values are plain strings.
- **Presentations**: PowerPoint (`.pptx`) format is used for slide decks.
- **No build steps**: There is nothing to compile, install, or run.
- **No tests**: There is no test suite.
- **No CI/CD**: There are no automated workflows or pipelines.

## Working with This Repository

### Adding Content

When adding new files to this repository, follow these guidelines:

- **YAML files**: Keep them simple and well-structured. Use `.yml` extension.
- **Presentations**: Store as `.pptx` files. Large binary files (>10 MB) should be committed with care.
- **Documentation**: Use Markdown (`.md`) for any text-based documentation.

### Git Operations

```bash
# Clone the repository
git clone <repo-url>

# Switch to master
git checkout master

# Add and commit new files
git add <file>
git commit -m "Descriptive commit message"

# Push changes
git push -u origin <branch-name>
```

## Notes for AI Assistants

- This repository has **no executable code** — do not attempt to run, build, or test anything.
- The `demo.yml` file is intentionally minimal; it is not a configuration for any application.
- The `.pptx` file is a binary file and cannot be meaningfully read as text.
- When making changes, commit with clear and descriptive messages.
- All development branches should follow the naming pattern: `claude/<description>-<session-id>`.
