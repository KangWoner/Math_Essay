# CLAUDE.md - AI Assistant Guide for Math_Essay Repository

**Last Updated:** 2026-01-10
**Repository:** Math_Essay
**Purpose:** Mathematical essay documentation and content management

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Status](#repository-status)
3. [Codebase Structure](#codebase-structure)
4. [Development Workflows](#development-workflows)
5. [Key Conventions](#key-conventions)
6. [Git Practices](#git-practices)
7. [File Organization Guidelines](#file-organization-guidelines)
8. [Common Tasks](#common-tasks)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## 🎯 Project Overview

### Project Type
Mathematical essay repository - designed for creating, organizing, and managing mathematical essays, proofs, and related documentation.

### Technology Stack
- **Frontend:** HTML5, CSS3, JavaScript (vanilla)
- **Math Rendering:** MathJax 3
- **Hosting:** GitHub Pages
- **Documentation:** Markdown for essays
- **Optional:** LaTeX for complex mathematical typesetting
- **Optional:** Python for computational mathematics
- **Optional:** Jupyter notebooks for interactive content

### Project Goals
- Organize mathematical essays and content
- Maintain clear documentation structure
- Support collaborative mathematical writing
- Enable version control for mathematical content
- Provide a public-facing website for showcasing mathematical essays

### Website
**Live Website:** https://kangwoner.github.io/Math_Essay/

The repository includes a static website built with HTML, CSS, and JavaScript that showcases the mathematical essays and provides an accessible interface for visitors.

---

## 📊 Repository Status

**Current State:** Initialized with foundational documentation and website infrastructure

### Branch Information
- **Main Branch:** Not yet established
- **Current Branch:** `claude/claude-md-miabhm2nsatavui7-01HpyRhwNAw9WVH8uuPQyHJQ`
- **Remote:** `http://local_proxy@127.0.0.1:38607/git/KangWoner/Math_Essay`

### Git Configuration
- **User:** Claude (noreply@anthropic.com)
- **Signing:** SSH key signing enabled
- **Status:** Clean (1 commit - initial documentation)
- **Latest Commit:** `53053a4` - "docs: Initialize repository with comprehensive documentation"

---

## 📁 Codebase Structure

### Recommended Directory Structure

```
Math_Essay/
├── .git/                      # Git version control
├── index.html                 # Main website homepage
├── css/                       # Website stylesheets
│   └── style.css
├── js/                        # JavaScript files
│   └── main.js
├── essays/                    # Main essay content
│   ├── calculus/             # Essays by topic
│   ├── algebra/
│   ├── geometry/
│   └── analysis/
├── drafts/                   # Work in progress
├── resources/                # Supporting materials
│   ├── images/              # Figures and diagrams
│   ├── data/                # Datasets for analysis
│   └── references/          # Bibliography and citations
├── templates/                # Document templates
├── scripts/                  # Utility scripts
├── notebooks/               # Jupyter notebooks (if applicable)
├── docs/                    # Additional documentation
├── _config.yml              # GitHub Pages configuration
├── .nojekyll                # Disable Jekyll processing
├── .gitignore              # Git ignore rules
├── README.md               # Project introduction
├── CLAUDE.md               # This file - AI assistant guide
└── LICENSE                 # License information
```

### Key Directories (to be created as needed)

| Directory | Purpose | Conventions |
|-----------|---------|-------------|
| `css/` | Website stylesheets | Modern, responsive CSS |
| `js/` | JavaScript files | Vanilla JS for interactivity |
| `essays/` | Published or near-complete essays | Organized by mathematical topic |
| `drafts/` | Works in progress | Use descriptive filenames with dates |
| `resources/` | Supporting files | Keep organized by type (images, data, etc.) |
| `templates/` | Reusable document templates | LaTeX, Markdown, or other formats |
| `scripts/` | Automation and utilities | Include README for each script |

---

## 🔄 Development Workflows

### Standard Workflow for Adding Content

1. **Create/Switch to Feature Branch**
   ```bash
   git checkout -b feature/essay-name
   ```

2. **Add Content**
   - Create essay file in appropriate directory
   - Add supporting resources
   - Update documentation if needed

3. **Review and Test**
   - Check LaTeX/Markdown rendering
   - Verify image links and references
   - Run any validation scripts

4. **Commit Changes**
   ```bash
   git add .
   git commit -m "Add essay on [topic]: [brief description]"
   ```

5. **Push to Remote**
   ```bash
   git push -u origin feature/essay-name
   ```

### Branch Naming Conventions

- Feature branches: `feature/descriptive-name`
- Essay drafts: `draft/essay-topic`
- Fixes: `fix/issue-description`
- Documentation: `docs/update-description`
- Claude branches: `claude/claude-md-*` (AI assistant work)

---

## 📝 Key Conventions

### File Naming

**Essays:**
- Use descriptive names: `fundamental-theorem-calculus.md`
- Include dates for drafts: `2026-01-10-limits-continuity.md`
- Use lowercase with hyphens (kebab-case)

**Images/Figures:**
- Descriptive names: `graph-sine-function.png`
- Include context: `proof-diagram-pythagoras.svg`
- Version if needed: `function-plot-v2.png`

### Document Format Standards

**Markdown Essays:**
```markdown
# Essay Title

**Author:** [Name]
**Date:** YYYY-MM-DD
**Topic:** [Mathematical Area]

## Abstract
Brief summary...

## Introduction
...

## Main Content
...

## Conclusion
...

## References
...
```

**LaTeX Documents:**
- Use standard article/report class
- Include bibliography management
- Comment complex mathematical derivations

### Mathematical Notation

- Use consistent notation throughout project
- Document custom notation in each essay
- Maintain a notation glossary if needed

---

## 🔧 Git Practices

### Commit Message Format

```
<type>: <subject>

<body>

<footer>
```

**Types:**
- `essay:` - New essay content
- `draft:` - Work in progress updates
- `fix:` - Corrections to existing content
- `docs:` - Documentation changes
- `refactor:` - Restructuring without content changes
- `resources:` - Adding images, data, etc.

**Examples:**
```
essay: Add introduction to real analysis

Covers basic topology, sequences, and limits.
Includes 5 worked examples and 3 diagrams.

essay: Add proof of fundamental theorem of calculus

draft: Continue work on Fourier series essay

fix: Correct equation (3.14) in limits essay

The limit should approach infinity, not zero.

docs: Update README with project structure
```

### Protected Branches

- Main branch should require pull requests
- No direct commits to main
- Peer review for mathematical accuracy

### Git Hooks (Recommended)

- Pre-commit: Check LaTeX syntax
- Pre-commit: Validate Markdown formatting
- Pre-commit: Check for large binary files

---

## 📂 File Organization Guidelines

### General Principles

1. **One Essay Per File:** Keep essays in individual files
2. **Supporting Files Together:** Group related images/data near essays
3. **Clear Hierarchy:** Use subdirectories for topic organization
4. **Avoid Duplication:** Link to shared resources rather than copying
5. **Archive Old Versions:** Use git history, don't keep old files

### Resource Management

**Images:**
- Store in `resources/images/[topic]/`
- Use relative paths in essays
- Prefer vector formats (SVG) for diagrams
- Compress large images

**Data Files:**
- Store in `resources/data/`
- Include README describing data source
- Use standard formats (CSV, JSON)

**Bibliography:**
- Maintain central BibTeX file or per-essay files
- Use consistent citation keys

---

## ⚙️ Common Tasks

### Creating a New Essay

```bash
# Create branch
git checkout -b essay/topic-name

# Create essay file
mkdir -p essays/calculus
touch essays/calculus/new-topic.md

# Add template content
# ... edit file ...

# Commit
git add essays/calculus/new-topic.md
git commit -m "essay: Add [topic name]"

# Push
git push -u origin essay/topic-name
```

### Adding Images to Essay

```bash
# Create image directory
mkdir -p resources/images/calculus

# Add image
cp /path/to/image.png resources/images/calculus/diagram.png

# Reference in essay
![Diagram description](../resources/images/calculus/diagram.png)

# Commit
git add resources/images/calculus/diagram.png
git commit -m "resources: Add diagram for calculus essay"
```

### Converting Draft to Published Essay

```bash
# Move file
git mv drafts/topic.md essays/topic-area/topic.md

# Update metadata
# ... edit file ...

# Commit
git add essays/topic-area/topic.md
git commit -m "essay: Publish [topic] essay"
```

---

## 🤖 AI Assistant Guidelines

### When Working on This Repository

1. **Always Check Current State First**
   - Run `git status` to see current branch and changes
   - Check for uncommitted work
   - Verify you're on the correct Claude branch

2. **Use TodoWrite for Complex Tasks**
   - Break down multi-step operations
   - Track progress on essay creation/editing
   - Mark tasks complete as you finish them

3. **Follow Branch Naming**
   - Claude branches: `claude/claude-md-[session-id]`
   - Always push to the designated Claude branch
   - Never push directly to main

4. **Commit Practices**
   - Use descriptive commit messages
   - Follow the commit format above
   - Commit related changes together
   - Don't commit work in progress without clear indication

5. **File Operations**
   - Always read files before editing
   - Preserve formatting and structure
   - Use Edit tool for modifications, not Write (unless new file)
   - Verify changes with git diff before committing

6. **Mathematical Content**
   - Verify mathematical accuracy when possible
   - Preserve LaTeX formatting carefully
   - Check equation numbering and references
   - Maintain consistent notation

7. **Push Operations**
   - Always use `git push -u origin <branch-name>`
   - Retry up to 4 times with exponential backoff on network errors
   - Verify branch name starts with 'claude/' and matches session ID

8. **Documentation**
   - Update CLAUDE.md when project structure changes
   - Keep README.md current
   - Document any new conventions or workflows

### Common AI Assistant Tasks

- **Creating essays:** Use templates, follow naming conventions
- **Editing content:** Read first, preserve structure, commit clearly
- **Organizing files:** Follow directory structure, update docs
- **Adding resources:** Place in correct directory, use relative paths
- **Refactoring:** Preserve content accuracy, test references

### What to Avoid

- ❌ Don't commit without reviewing changes
- ❌ Don't modify mathematical content without verification
- ❌ Don't create files in root directory (use appropriate subdirs)
- ❌ Don't use git commands with `-i` flag (interactive mode)
- ❌ Don't force push to main/master
- ❌ Don't skip git hooks without explicit permission
- ❌ Don't batch multiple unrelated changes in one commit

### Error Handling

- **LaTeX errors:** Validate syntax before committing
- **Broken references:** Check all links and citations
- **Git conflicts:** Resolve carefully, preserve mathematical content
- **Push failures:** Retry with exponential backoff, verify branch name

---

## 🚀 Getting Started (For AI Assistants)

When starting a new task in this repository:

1. **Read this file completely**
2. **Check git status** and current branch
3. **Verify you're on the correct Claude branch**
4. **Use TodoWrite** to plan multi-step tasks
5. **Explore the codebase** if needed to understand context
6. **Follow conventions** outlined in this document
7. **Commit and push** work to the designated branch
8. **Update this file** if you discover new conventions or patterns

---

## 📚 Additional Resources

### Documentation

- **README.md:** Project introduction and quick start
- **CLAUDE.md:** This file - comprehensive AI assistant guide
- **docs/:** Additional technical documentation (to be created)

### External References

- LaTeX documentation: https://www.latex-project.org/help/documentation/
- Markdown guide: https://www.markdownguide.org/
- Mathematical writing best practices: [To be added]

---

## 📝 Version History

| Date | Version | Changes |
|------|---------|---------|
| 2025-11-18 | 1.0.0 | Initial creation of CLAUDE.md for empty repository |
| 2025-11-22 | 1.0.1 | Updated with current repository state: branch info, remote URL, commit status |
| 2026-01-10 | 1.1.0 | Comprehensive review and updates: corrected dates, improved consistency between documents |

---

## 🔄 Maintenance

**This file should be updated when:**
- Project structure changes significantly
- New conventions are established
- New workflows are introduced
- Technology stack is defined or changes
- Common issues and solutions are discovered

**Maintained by:** AI assistants and project contributors

---

*This document serves as the primary guide for AI assistants working on the Math_Essay repository. Keep it updated and comprehensive to ensure smooth collaboration.*
