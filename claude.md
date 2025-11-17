# Claude AI Instructions for spiegel-scraper

This document provides guidance for Claude AI when working with the spiegel-scraper project.

## Project Overview

**spiegel-scraper** is a Python library for scraping articles and comments from DER SPIEGEL (www.spiegel.de), one of Germany's leading news publications.

**Version**: 1.1.1
**License**: MIT
**Language**: Python 3.8+
**Author**: Tim Pietz

## Project Structure

```
spiegel-scraper/
├── spiegel_scraper/          # Main package
│   ├── __init__.py           # Package initialization
│   ├── archive.py            # Archive scraping (by date)
│   ├── article.py            # Article scraping (by URL)
│   ├── comments.py           # Comment retrieval (GraphQL API)
│   └── constants.py          # API endpoints
├── docs/                     # Documentation
│   ├── ARCHITECTURE.md       # Technical architecture
│   ├── API_REFERENCE.md      # Complete API reference
│   ├── DEVELOPMENT.md        # Development guide
│   └── BUG_ANALYSIS.md       # Bug analysis and patches
├── patches/                  # Bug fix patches
├── setup.py                  # Package configuration
└── README.md                 # User-facing documentation
```

## Key Concepts

### Three-Function Pattern

Each module follows a consistent pattern:

1. **High-level function**: `by_*(identifier)` - Fetches and parses in one call
2. **HTML fetching**: `html_by_*(identifier)` - Returns raw HTML
3. **Parsing function**: `scrape_html(html)` - Parses HTML to extract data

This enables caching, testing, and replicability.

### Data Sources

1. **Archive pages**: Structured HTML pages listing articles by date
2. **Article pages**: Individual article pages with JSON-LD and settings JSON
3. **Comments API**: GraphQL endpoint for Coral Talk comment system

## Common Tasks

### Understanding the Code

When asked to explain the code:
- Reference the modular structure (archive/article/comments)
- Explain the three-function pattern
- Highlight the use of XPath, CSS selectors, and JSON-LD
- Note the lack of error handling (by design for simplicity)

### Adding Features

When asked to add features:
1. Check which module is appropriate (archive/article/comments)
2. Follow the existing three-function pattern
3. Use lxml for HTML parsing
4. Use XPath or CSS selectors for data extraction
5. Return standard Python dicts/lists
6. Keep it simple - no heavy error handling unless requested

### Debugging Issues

When debugging:
1. Check if SPIEGEL changed their HTML structure
2. Inspect XPath/CSS selectors in scraping functions
3. Verify JSON-LD and settings JSON structure
4. Test with sample HTML from the live site

### Improving Robustness

Known issues (see docs/BUG_ANALYSIS.md):
- No validation on regex matches (archive.py:24)
- No validation on JSON-LD structure (article.py:21-23)
- No HTTP error handling
- No request timeouts
- No User-Agent header

Patches are available in `patches/` directory.

## Dependencies

- **requests**: HTTP client for web scraping
- **lxml**: Fast HTML/XML parsing with XPath support
- **cssselect**: CSS selector support for lxml
- **dateparser**: German date parsing
- **tldextract**: Domain extraction for filtering

## Testing Guidance

### Manual Testing

```python
from datetime import date
import spiegel_scraper as spon

# Test archive
articles = spon.archive.by_date(date(2020, 1, 31))
print(f"Found {len(articles)} articles")

# Test article
article = spon.article.by_url(articles[0]['url'])
print(f"Article: {article['headline']['main']}")

# Test comments
if article['comments_enabled']:
    comments = spon.comments.by_article_id(article['id'])
    print(f"Comments: {len(comments)}")
```

### What to Test After Changes

1. Archive scraping for various dates
2. Article scraping for both free and paid articles
3. Comment retrieval for articles with many comments
4. Error cases (invalid URLs, missing data)

## Code Style

- Follow PEP 8
- Use 4 spaces for indentation
- Use type hints for function parameters
- Keep functions simple and focused
- Minimal error handling (fail-fast philosophy)
- No logging (keeps code clean)

## Common Questions

### Why no error handling?

**Design choice**: The library adopts a fail-fast approach. Errors indicate website changes that require code updates. Silent failures would be worse than explicit errors.

### Why separate HTML fetching from parsing?

**Caching and replicability**: Users can save HTML for later processing or archive it for research reproducibility.

### Why use XPath instead of BeautifulSoup?

**Performance**: lxml with XPath is faster and more powerful than BeautifulSoup for this use case.

### Can this scraper handle dynamic JavaScript content?

**No**: This scraper only processes static HTML. Fortunately, SPIEGEL serves most content as server-rendered HTML with embedded JSON-LD.

## Important Notes for Claude

### When Modifying Code

1. **Preserve the API**: Don't break the three-function pattern
2. **Keep it simple**: Match the existing minimalist style
3. **Test before committing**: Verify against live SPIEGEL website
4. **Update docs**: If you change functionality, update README.md

### When Writing Tests

1. Use real dates (2020-01-31 is a reliable test date)
2. Be aware tests may break if SPIEGEL changes their site
3. Consider using saved HTML fixtures for stability

### When Debugging

1. Fetch fresh HTML from SPIEGEL to compare
2. Use browser dev tools to inspect current HTML structure
3. Check if XPath/CSS selectors still match
4. Verify JSON-LD and settings JSON schema

### Legal and Ethical Considerations

- **Respect robots.txt**: SPIEGEL allows crawling with limitations
- **Rate limiting**: Add delays between requests to be respectful
- **Terms of Service**: Scraping for personal research/analysis is generally acceptable
- **Commercial use**: Users should review SPIEGEL's ToS for commercial applications
- **User-Agent**: Should identify the scraper (see patches for implementation)

## Version History Context

- **v1.1.1** (current): Made internal method private
- **v1.1.0**: Added missing lxml.cssselect dependency
- Earlier versions had dependency issues

## Quick Reference

### Archive Module

```python
spon.archive.by_date(date)           # Get articles for a date
spon.archive.html_by_date(date)      # Get raw archive HTML
spon.archive.scrape_html(html)       # Parse archive HTML
```

### Article Module

```python
spon.article.by_url(url)             # Get article by URL
spon.article.html_by_url(url)        # Get raw article HTML
spon.article.scrape_html(html)       # Parse article HTML
```

### Comments Module

```python
spon.comments.by_article_id(id)      # Get all comments for article
spon.comments.by_article_id(id, page_size_limit=500)  # Custom page size
```

## File-Specific Notes

### archive.py
- Line 24: Regex match needs validation (see BUG_ANALYSIS.md)
- Uses German date parsing with dateparser
- Filters out external domains (Bento, Manager Magazin)

### article.py
- Lines 21-26: JSON parsing needs validation (see BUG_ANALYSIS.md)
- Extracts from both JSON-LD and settings JSON
- Text extraction uses CSS selectors for specific node types

### comments.py
- Uses GraphQL for Coral Talk API
- Implements cursor-based pagination
- Builds nested reply structure from flat array

### constants.py
- Currently only contains TALK_ENDPOINT_URL
- Should be extended with DEFAULT_HEADERS (see patches)

## When User Asks For...

### "Explain how this works"
→ Describe the three-module architecture and data flow (see ARCHITECTURE.md)

### "Add feature X"
→ Determine which module, follow the pattern, keep it simple

### "Fix bugs"
→ Reference BUG_ANALYSIS.md, apply patches if requested

### "Write tests"
→ Create simple test cases using real dates and URLs

### "Improve error handling"
→ Reference patches/ directory for robust versions

### "Add documentation"
→ Update README.md for user-facing, add to docs/ for technical

### "How do I scrape X from SPIEGEL?"
→ Identify if it's archive/article/comment data, suggest appropriate module

## Development Workflow

1. Make changes to source files
2. Test manually with live SPIEGEL website
3. Update version in setup.py and __init__.py
4. Update README.md if API changed
5. Commit with descriptive message
6. Tag release: `git tag v1.x.x`
7. Push: `git push origin main --tags`
8. Publish to PyPI: `python -m build && twine upload dist/*`

## Resources

- GitHub: https://github.com/ietz/spiegel-scraper
- PyPI: https://pypi.org/project/spiegel-scraper/
- SPIEGEL: https://www.spiegel.de
- lxml docs: https://lxml.de/
- XPath reference: https://www.w3schools.com/xml/xpath_intro.asp

## Summary

spiegel-scraper is a minimalist, well-designed scraping library that prioritizes:
- **Simplicity**: Clean code, minimal dependencies
- **Reliability**: Uses structured data (JSON-LD) where possible
- **Replicability**: Separates fetching from parsing
- **Performance**: Uses fast lxml parser

When working with this project, maintain these principles and match the existing code style.
