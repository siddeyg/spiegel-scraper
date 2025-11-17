# spiegel-scraper Architecture Documentation

## Overview

spiegel-scraper is a Python library designed to extract article metadata and comments from DER SPIEGEL, one of Germany's most prominent news publications. The library provides a clean, pythonic interface for accessing archived articles, scraping article content, and retrieving user comments.

## Project Structure

```
spiegel-scraper/
├── spiegel_scraper/
│   ├── __init__.py          # Package initialization and version
│   ├── archive.py           # Archive scraping functionality
│   ├── article.py           # Article scraping functionality
│   ├── comments.py          # Comments retrieval via GraphQL
│   └── constants.py         # API endpoints and constants
├── setup.py                 # Package configuration
└── README.md                # User documentation
```

## Core Modules

### 1. Archive Module (`archive.py`)

**Purpose**: Scrapes article listings from DER SPIEGEL's daily archive pages.

**Key Functions**:
- `by_date(date: dt.date)` - Main entry point for retrieving articles by date
- `html_by_date(date: dt.date)` - Fetches raw HTML from archive page
- `scrape_html(html: str)` - Parses HTML to extract article metadata

**Technical Implementation**:
- Uses `requests` library for HTTP requests
- Constructs archive URLs in format: `https://www.spiegel.de/nachrichtenarchiv/artikel-DD.MM.YYYY.html`
- Employs XPath selectors via `lxml.html` for DOM traversal
- Filters out external domains (e.g., Bento, Manager Magazin) using `tldextract`
- Parses German date strings using `dateparser` library

**Data Extracted**:
- Article URL
- Headline
- Paid content flag (SPIEGEL Plus articles)
- Publication date
- Content channel

### 2. Article Module (`article.py`)

**Purpose**: Extracts complete article content and metadata from individual article pages.

**Key Functions**:
- `by_url(article_url: str)` - Main entry point for scraping article by URL
- `html_by_url(article_url: str)` - Fetches raw HTML from article page
- `scrape_html(article_html: str)` - Parses HTML to extract comprehensive article data

**Technical Implementation**:
- Leverages JSON-LD structured data embedded in article pages
- Extracts editorial settings from `application/settings+json` script tag
- Uses CSS selectors (via `lxml.cssselect`) for text content extraction
- Normalizes whitespace in article text using regex

**Data Extracted**:
- Article ID (for comment retrieval)
- URL (canonical)
- Channel and subchannel
- Multiple headline variants (main, social media)
- Introduction/summary
- Full article text
- Topics/tags
- Author information
- Comments enabled flag
- Publication, creation, and modification timestamps
- Breadcrumb navigation

### 3. Comments Module (`comments.py`)

**Purpose**: Retrieves all comments for a given article using DER SPIEGEL's GraphQL API.

**Key Functions**:
- `by_article_id(article_id: str, page_size_limit: int = 1000)` - Fetches all comments for an article

**Technical Implementation**:
- Uses GraphQL query against Coral Talk API endpoint
- Implements cursor-based pagination to retrieve all comments
- Constructs nested reply structure from flat comment array
- Uses `defaultdict` for efficient reply aggregation

**Data Extracted per Comment**:
- Comment ID
- Parent comment reference (for threading)
- Comment body (plain text and rich text)
- User information (ID, username, role)
- Moderation tags
- Status (published, rejected, etc.)
- Created and updated timestamps
- Edit history
- Highlighted text ranges

**GraphQL Query Features**:
- Deep comment fetching (includes all nested replies)
- Chronological sorting (CREATED_AT ascending)
- Configurable page size (default 1000 comments per request)
- Comprehensive comment metadata

## Design Patterns

### Separation of Concerns

Each module follows a consistent three-function pattern:
1. **High-level function** (`by_date`, `by_url`, `by_article_id`) - User-facing API
2. **HTML fetching function** (`html_by_date`, `html_by_url`) - Network operations
3. **Parsing function** (`scrape_html`) - Data extraction

This separation enables:
- **Caching**: Users can save HTML for later processing
- **Testing**: Parsing logic can be tested without network requests
- **Replicability**: Historical data can be re-parsed with updated scraping logic

### Error Handling Philosophy

The library currently adopts a "fail-fast" approach:
- Network errors propagate to caller
- Missing HTML elements raise exceptions
- Invalid JSON structures cause failures

This design choice prioritizes:
- Awareness of scraping failures (website changes)
- Clean code without extensive error handling
- Explicit failure over silent data corruption

## Dependencies

### Production Dependencies

1. **requests** (HTTP client)
   - Purpose: Fetching HTML and API requests
   - Usage: All HTTP operations

2. **lxml** (HTML/XML parser)
   - Purpose: Fast, feature-rich HTML parsing
   - Usage: DOM traversal and XPath/CSS selection

3. **cssselect** (CSS selector support)
   - Purpose: CSS selector translation for lxml
   - Usage: Article text extraction

4. **dateparser** (Date parsing)
   - Purpose: Parsing German date strings
   - Usage: Archive date extraction with relative date support

5. **tldextract** (Domain extraction)
   - Purpose: Extracting registered domains from URLs
   - Usage: Filtering external content sources

## Data Flow

### Archive Scraping Flow
```
User Request (date)
    ↓
Construct archive URL
    ↓
HTTP GET request
    ↓
Parse HTML with lxml
    ↓
XPath: Extract article elements
    ↓
Filter by domain (spiegel.de only)
    ↓
Parse dates (German locale)
    ↓
Return list of article metadata
```

### Article Scraping Flow
```
User Request (URL)
    ↓
HTTP GET request
    ↓
Parse HTML with lxml
    ↓
Extract JSON-LD structured data
    ↓
Extract settings JSON
    ↓
CSS Select: Article text nodes
    ↓
Combine metadata from multiple sources
    ↓
Return comprehensive article data
```

### Comments Retrieval Flow
```
User Request (article_id)
    ↓
Initialize cursor = None
    ↓
GraphQL POST request
    ↓
Append comments to array
    ↓
Update cursor
    ↓
If hasNextPage → loop back
    ↓
Build parent-child structure
    ↓
Return nested comment tree
```

## API Design

### Consistent Interface

All modules expose a similar API pattern:
```python
# Direct usage (fetches and parses)
data = module.by_identifier(identifier)

# Two-step usage (for caching/replication)
html = module.html_by_identifier(identifier)
data = module.scrape_html(html)
```

### Type Hints

The library uses Python type hints for:
- Function parameters
- Return types are implicitly documented through usage examples

### Return Data Structures

All functions return standard Python dictionaries and lists, making the library framework-agnostic and easily serializable.

## Web Scraping Strategy

### Target Identification

1. **Archive Pages**: Structured archive pages with consistent URLs
2. **Structured Data**: JSON-LD and settings JSON for reliable extraction
3. **Public API**: Official GraphQL endpoint for comments

### Robustness Considerations

**Strengths**:
- Uses structured data (JSON-LD) over brittle CSS selectors where possible
- Filters content by domain to avoid scraping external sources
- Leverages official API for comments

**Vulnerabilities**:
- HTML structure changes could break XPath/CSS selectors
- JSON-LD schema changes would require updates
- No retry logic for transient network failures
- No rate limiting or request throttling

## Extensibility

### Adding New Data Fields

To extract additional fields from articles:
1. Inspect JSON-LD or settings JSON for availability
2. Add extraction in `article.scrape_html()`
3. Add field to returned dictionary

### Supporting New Content Types

The current architecture could be extended for:
- Video content metadata
- Image galleries
- Podcasts
- Live tickers

Each would follow the same module pattern: `by_*()`, `html_by_*()`, `scrape_html()`.

## Performance Characteristics

### Network-Bound Operations

All operations are I/O bound:
- Archive scraping: 1 HTTP request per date
- Article scraping: 1 HTTP request per article
- Comment retrieval: N requests (where N = total_comments / page_size_limit)

### Memory Usage

- Archive: Minimal (loads single HTML page)
- Article: Minimal (loads single HTML page)
- Comments: Linear with comment count (all comments loaded into memory)

### Optimization Opportunities

1. **Concurrent requests**: Use `asyncio` or threading for parallel article fetching
2. **Comment streaming**: Yield comments instead of loading all into memory
3. **Caching**: Add optional HTTP caching layer
4. **Rate limiting**: Implement respectful crawling delays

## Security Considerations

### Input Validation

- URLs are not validated before requests
- Date inputs are type-checked (Python `datetime.date`)
- Article IDs are passed directly to GraphQL (potential injection risk, mitigated by using POST with JSON)

### Data Sanitization

- No HTML sanitization is performed (raw content returned)
- Users should sanitize data before displaying in web contexts

### Network Security

- HTTPS used for all requests
- No authentication required (public content only)
- No sensitive data stored or transmitted

## Versioning

Current version: **1.1.1**

The package follows semantic versioning:
- Major: Breaking API changes
- Minor: New features, backward compatible
- Patch: Bug fixes

## License

MIT License - Allows commercial and private use, modification, and distribution.
