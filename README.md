# Math_Essay

**Last Updated:** 2026-01-10

A repository for organizing and managing mathematical essays, proofs, and related documentation.

**🌐 Website:** [https://kangwoner.github.io/Math_Essay/](https://kangwoner.github.io/Math_Essay/)

## 📖 About

This repository serves as a structured collection of mathematical essays covering various topics in mathematics. It provides a version-controlled environment for collaborative mathematical writing and documentation.

## 🚀 Getting Started

### For Contributors

1. **Clone the repository**
   ```bash
   git clone http://local_proxy@127.0.0.1:38607/git/KangWoner/Math_Essay
   cd Math_Essay
   ```

2. **Create a new branch for your work**
   ```bash
   git checkout -b feature/your-essay-name
   ```

3. **Add your content**
   - Place essays in appropriate topic directories under `essays/`
   - Add supporting resources (images, data) to `resources/`
   - Follow the naming conventions outlined in CLAUDE.md

4. **Commit and push**
   ```bash
   git add .
   git commit -m "essay: Add [your essay title]"
   git push -u origin feature/your-essay-name
   ```

### For AI Assistants

**📋 Important:** Read [CLAUDE.md](./CLAUDE.md) first! It contains comprehensive guidelines for:
- Repository structure and organization
- Development workflows
- Git practices and branch conventions
- File naming and organization rules
- Common tasks and examples

## 📁 Repository Structure

```
Math_Essay/
├── index.html       # Main website homepage
├── css/             # Website stylesheets
│   └── style.css
├── js/              # JavaScript files
│   └── main.js
├── essays/          # Published essays organized by topic
├── drafts/          # Works in progress
├── resources/       # Supporting materials (images, data, references)
├── templates/       # Document templates
├── scripts/         # Utility scripts
├── docs/            # Additional documentation
├── _config.yml      # GitHub Pages configuration
├── .nojekyll        # Disable Jekyll processing
├── CLAUDE.md        # AI assistant guide
└── README.md        # This file
```

## 📝 Contributing

### Essay Format

Essays should include:
- Title and metadata (author, date, topic)
- Abstract or summary
- Main content with clear sections
- References and citations

### Supported Formats

- **Markdown** (`.md`) - For general essays and documentation
- **LaTeX** (`.tex`) - For complex mathematical typesetting
- **Jupyter Notebooks** (`.ipynb`) - For interactive mathematical content

## 🔧 Conventions

### File Naming
- Use lowercase with hyphens: `fundamental-theorem-calculus.md`
- Include dates for drafts: `2026-01-10-draft-topic.md`
- Be descriptive and specific

### Commit Messages
```
<type>: <subject>

<body>
```

Types: `essay:`, `draft:`, `fix:`, `docs:`, `resources:`

### Branch Naming
- Features: `feature/descriptive-name`
- Essays: `essay/topic-name`
- Drafts: `draft/essay-topic`
- Fixes: `fix/issue-description`

## 📚 Topics

Essays are organized by mathematical topics:

- **Calculus** - Limits, derivatives, integrals, sequences, series
- **Algebra** - Groups, rings, fields, linear algebra
- **Geometry** - Euclidean, non-Euclidean, differential geometry
- **Analysis** - Real analysis, complex analysis, functional analysis
- **Topology** - Point-set, algebraic topology
- **Number Theory** - Prime numbers, modular arithmetic
- **Combinatorics** - Counting, graph theory
- **Applied Mathematics** - Differential equations, optimization

## 🤝 Collaboration

This repository supports collaborative mathematical writing:

- Use branches for individual work
- Submit pull requests for review
- Discuss mathematical content in PR comments
- Maintain clear commit history

## 📖 Resources

- **Website:** [https://kangwoner.github.io/Math_Essay/](https://kangwoner.github.io/Math_Essay/)
- [CLAUDE.md](./CLAUDE.md) - Comprehensive guide for AI assistants
- LaTeX documentation: https://www.latex-project.org/
- Markdown guide: https://www.markdownguide.org/

## 📄 License

[To be determined - add LICENSE file]

## 👥 Contributors

- AI Assistant: Claude (noreply@anthropic.com)
- [Additional contributors to be listed]

## 📧 Contact

For questions or suggestions, please open an issue in the repository.

---

**Repository Status:** Initialized with foundational documentation. Ready for content development.

**Note:** This repository is actively maintained. Structure and conventions will evolve as the project grows. See CLAUDE.md for the most up-to-date guidelines and comprehensive AI assistant instructions.
