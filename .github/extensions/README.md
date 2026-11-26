# Custom Agent Instructions for OptigoUtils

This directory contains custom instructions for Copilot agents working on the OptigoUtils project.

## Files

- **custom-instructions.md** — Comprehensive guide for agents on working with XVI video format and PPTX utilities

## How Copilot Uses These Instructions

When you open this workspace in VS Code with GitHub Copilot:

1. **Automatic Loading:** Copilot automatically discovers and loads instructions from `.github/extensions/`
2. **Guidance:** These instructions guide agent behavior for:
   - Understanding XVI binary format (frames, headers, time-tags, annotation rows)
   - Implementing reader/writer operations with correct byte-order handling
   - Large file handling (64-bit offsets for files > 2 GiB)
   - PPTX slide generation with python-pptx
   - Code quality checks and testing workflows

3. **Verification:** To verify instructions are loaded:
   - Open the **Customizations** panel in Copilot (Chat title bar → Open Customizations)
   - Look for project instructions listed (they may show as "Project custom instructions" or in details)

## Using the Instructions

### For Developers

Agents will apply these instructions automatically to:
- Code reviews (quality checklist items)
- Bug fixes (awareness of known limitations)
- Feature development (consistent style and patterns)
- Testing (recommended test commands)

### For Tasks

When asking an agent to work on XVI or PPTX features, it will have access to:
- **Exact file format knowledge** from XVI_FORMAT.md
- **Code examples** (reading/writing frames, creating presentations)
- **Quality criteria** (byte-order, bit-depth validation, etc.)
- **Known issues** (annotation decoding gap, WriteTimeTag() missing, etc.)

## Maintaining Instructions

When the codebase changes:

1. **XVI format updates** → Update the XVI Format Context section
2. **New modules added** → Add to Code Style & Conventions or Common Tasks
3. **Known issues resolved** → Remove from Known Limitations table
4. **Dependencies change** → Update Development Workflow section
5. **API changes** → Update method signatures in Common XVI/PPTX Tasks

---

**Last Updated:** 2026-11-26
**Version:** 1.0
**Applies to:** OptigoUtils v3.3+
