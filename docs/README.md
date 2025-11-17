# spiegel-scraper Documentation Index

Welcome to the comprehensive documentation for **spiegel-scraper**, a Python library for scraping articles and comments from DER SPIEGEL.

## Quick Links

- **GitHub Repository**: https://github.com/ietz/spiegel-scraper
- **PyPI Package**: https://pypi.org/project/spiegel-scraper/
- **Version**: 1.1.1
- **License**: MIT

## Documentation Overview

This documentation suite provides comprehensive coverage of the spiegel-scraper project, from basic usage to advanced development topics.

### For Users

If you're new to spiegel-scraper or want to use it in your projects:

1. **[Main README](../README.md)** - Start here! Quick setup and basic usage examples
2. **[API Reference](API_REFERENCE.md)** - Complete API documentation with examples
3. **[German Article](artikel_spiegel_scraper.md)** - Detailed German-language article about the project (2000 words)

### For Developers

If you want to contribute or understand the internals:

1. **[Architecture Documentation](ARCHITECTURE.md)** - Deep dive into technical architecture
2. **[Development Guide](DEVELOPMENT.md)** - Setup, coding standards, and best practices
3. **[Bug Analysis](BUG_ANALYSIS.md)** - Known issues and proposed patches
4. **[Claude AI Instructions](../claude.md)** - Guidance for AI-assisted development

### For Maintainers

Essential resources for project maintenance:

1. **[Bug Analysis & Patches](BUG_ANALYSIS.md)** - Bug fixes and improvements
2. **[Patches Directory](../patches/)** - Ready-to-apply patch files
3. **[Development Workflow](DEVELOPMENT.md#release-process)** - Release and publishing process

## Documentation Structure

```
spiegel-scraper/
├── README.md                    # Main user documentation
├── claude.md                    # AI assistant instructions
├── docs/
│   ├── README.md               # This file (index)
│   ├── API_REFERENCE.md        # Complete API documentation
│   ├── ARCHITECTURE.md         # Technical architecture
│   ├── DEVELOPMENT.md          # Development guide
│   ├── BUG_ANALYSIS.md         # Bug analysis and patches
│   └── artikel_spiegel_scraper.md  # German article
└── patches/
    ├── archive.py.patch        # Archive module fixes
    ├── article.py.patch        # Article module fixes
    ├── comments.py.patch       # Comments module fixes
    └── constants.py.patch      # Constants additions
```

## Document Summaries

### [Main README](../README.md)
**Audience**: End users
**Content**:
- Installation instructions
- Basic usage examples
- Quick start guide

**When to read**: First time using spiegel-scraper

---

### [API Reference](API_REFERENCE.md)
**Audience**: Developers using the library
**Content**:
- Complete function signatures
- Parameter descriptions
- Return value structures
- Usage examples
- Error handling patterns
- Complete workflow examples

**When to read**: When you need detailed API information or examples

**Sections**:
- Module: `spiegel_scraper.archive`
- Module: `spiegel_scraper.article`
- Module: `spiegel_scraper.comments`
- Module: `spiegel_scraper.constants`
- Complete workflow examples
- Error handling best practices
- Caching strategies

---

### [Architecture Documentation](ARCHITECTURE.md)
**Audience**: Developers, contributors, maintainers
**Content**:
- Project structure overview
- Core module deep dives
- Design patterns and rationale
- Data flow diagrams
- Dependencies analysis
- Extensibility considerations
- Performance characteristics
- Security considerations

**When to read**: When you want to understand how the library works internally

**Sections**:
- Overview
- Project Structure
- Core Modules (archive, article, comments)
- Design Patterns
- Error Handling Philosophy
- Dependencies
- Data Flow
- API Design
- Web Scraping Strategy
- Extensibility
- Performance Characteristics
- Security Considerations

---

### [Development Guide](DEVELOPMENT.md)
**Audience**: Contributors, developers
**Content**:
- Development environment setup
- Code style and conventions
- How to add new features
- Testing strategies
- Debugging techniques
- Release process
- Common development tasks
- Troubleshooting

**When to read**: When you want to contribute or modify the code

**Sections**:
- Development Setup
- Code Style and Conventions
- Adding New Features
- Testing (manual, unit, mocked)
- Debugging
- Release Process
- Common Development Tasks
- Performance Optimization
- Troubleshooting

---

### [Bug Analysis](BUG_ANALYSIS.md)
**Audience**: Maintainers, advanced developers
**Content**:
- Identified bugs and vulnerabilities
- Severity assessments
- Proposed fixes with code patches
- Testing strategies
- Backward compatibility notes
- Future improvement recommendations

**When to read**: When fixing bugs or improving code robustness

**Identified Issues**:
1. Unhandled regex match failure (HIGH severity)
2. Missing JSON-LD validation (HIGH severity)
3. Missing settings JSON validation (HIGH severity)
4. No HTTP error handling (MEDIUM severity)
5. No request timeout (LOW severity)
6. No User-Agent header (LOW severity)

**Patches Available**: See `patches/` directory

---

### [Claude AI Instructions](../claude.md)
**Audience**: AI assistants, developers using AI tools
**Content**:
- Project overview for AI context
- Common tasks and how to handle them
- Code style guidelines
- Testing guidance
- Important notes and caveats
- Quick reference

**When to read**: When using AI assistance for development

---

### [German Article](artikel_spiegel_scraper.md)
**Audience**: German-speaking users, researchers
**Content**:
- Comprehensive 2000-word article in German
- Project motivation and context
- Technical implementation details
- Usage examples
- Practical applications
- Ethical considerations

**When to read**: For a comprehensive German-language overview

---

## Getting Started Paths

### Path 1: Quick Start (10 minutes)
1. Read [Main README](../README.md) - Installation and basic usage
2. Try the examples from README
3. Done! You can now scrape SPIEGEL articles

### Path 2: Comprehensive Usage (30 minutes)
1. Read [Main README](../README.md) - Basics
2. Read [API Reference](API_REFERENCE.md) - Detailed API
3. Try the complete workflow example
4. Explore error handling patterns

### Path 3: Understanding Internals (1-2 hours)
1. Read [Main README](../README.md) - Basics
2. Read [Architecture Documentation](ARCHITECTURE.md) - How it works
3. Browse the source code with context
4. Read [Bug Analysis](BUG_ANALYSIS.md) - Known issues

### Path 4: Contributing (2-3 hours)
1. Read [Main README](../README.md) - Basics
2. Read [Development Guide](DEVELOPMENT.md) - Setup and conventions
3. Read [Architecture Documentation](ARCHITECTURE.md) - Internals
4. Read [Bug Analysis](BUG_ANALYSIS.md) - Issues to fix
5. Read [Claude Instructions](../claude.md) - AI assistance

## Common Questions

### How do I scrape articles from a specific date?
→ See [API Reference - archive module](API_REFERENCE.md#module-spiegel_scraperarchive)

### How do I handle errors in my scraping script?
→ See [API Reference - Error Handling Best Practices](API_REFERENCE.md#error-handling-best-practices)

### How can I cache HTML to avoid repeated requests?
→ See [API Reference - Caching Strategy Example](API_REFERENCE.md#caching-strategy-example)

### What are the known bugs?
→ See [Bug Analysis](BUG_ANALYSIS.md#identified-issues)

### How do I apply the bug fixes?
→ See [Bug Analysis - Proposed Patches](BUG_ANALYSIS.md#proposed-patches) and `patches/` directory

### How do I add a new feature?
→ See [Development Guide - Adding New Features](DEVELOPMENT.md#adding-new-features)

### Why does the library have minimal error handling?
→ See [Architecture - Error Handling Philosophy](ARCHITECTURE.md#error-handling-philosophy)

### Can I scrape articles in parallel?
→ Yes! See [Development Guide - Performance Optimization](DEVELOPMENT.md#performance-optimization)

### Is this legal?
→ See [Claude Instructions - Legal and Ethical Considerations](../claude.md#legal-and-ethical-considerations)

## Contributing to Documentation

Documentation improvements are welcome! When contributing:

1. **Maintain consistency**: Follow the existing structure and tone
2. **Add examples**: Code examples are highly valued
3. **Update index**: If you add new documents, update this index
4. **Test examples**: Ensure all code examples actually work
5. **Check links**: Verify all internal links are correct

## Documentation Maintenance

### When to Update Documentation

- **API changes**: Update API_REFERENCE.md and main README.md
- **Bug fixes**: Update BUG_ANALYSIS.md
- **New features**: Update all relevant documents
- **Architecture changes**: Update ARCHITECTURE.md
- **Process changes**: Update DEVELOPMENT.md

### Documentation Style Guide

- Use Markdown with GitHub flavor
- Include code examples for all features
- Use syntax highlighting for code blocks
- Keep language clear and concise
- Use headings for structure
- Include links to related sections
- Add tables of contents for long documents

## Version Information

This documentation corresponds to **spiegel-scraper v1.1.1**.

For documentation of other versions, check out the corresponding git tag:
```bash
git checkout v1.1.0
```

## Feedback and Issues

Found an error in the documentation? Please:
1. Open an issue on GitHub: https://github.com/ietz/spiegel-scraper/issues
2. Include the document name and section
3. Suggest the correction if possible

## License

All documentation is provided under the MIT License, same as the code.

---

**Happy Scraping! 📰🐍**
