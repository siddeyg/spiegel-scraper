# Development Guide

## Development Setup

### Prerequisites

- Python 3.8 or higher
- pip package manager
- git

### Clone and Install

```bash
# Clone the repository
git clone https://github.com/ietz/spiegel-scraper.git
cd spiegel-scraper

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install in development mode
pip install -e .

# Install development dependencies (if available)
pip install pytest requests-mock
```

## Project Structure

```
spiegel-scraper/
├── spiegel_scraper/         # Main package directory
│   ├── __init__.py          # Package initialization
│   ├── archive.py           # Archive scraping module
│   ├── article.py           # Article scraping module
│   ├── comments.py          # Comments retrieval module
│   └── constants.py         # Configuration constants
├── docs/                    # Documentation (generated)
├── setup.py                 # Package configuration
└── README.md               # Main documentation
```

## Code Style and Conventions

### Python Style Guide

This project follows PEP 8 with the following specifics:

- **Indentation**: 4 spaces
- **Line length**: Flexible (no strict limit observed)
- **Imports**: Standard library first, then third-party
- **Type hints**: Used for function parameters

### Naming Conventions

- **Functions**: `snake_case`
- **Variables**: `snake_case`
- **Constants**: `UPPER_SNAKE_CASE`
- **Private functions**: Prefix with underscore (e.g., `_parse_date`)

### Example Code Style

```python
import datetime as dt
import requests
import lxml.html

def by_url(article_url: str):
    """Fetch and parse article by URL.

    Args:
        article_url: Full URL to the article

    Returns:
        Dictionary containing article data
    """
    html = html_by_url(article_url)
    return scrape_html(html)

def _parse_date(date_string: str, relative_base: dt.datetime):
    """Private helper for date parsing."""
    return dateparser.parse(
        date_string=date_string,
        languages=['de'],
        settings={
            'RELATIVE_BASE': relative_base,
        },
    )
```

## Adding New Features

### Adding a New Module

To add support for scraping a new content type (e.g., videos, podcasts):

1. **Create new module file**: `spiegel_scraper/new_feature.py`

2. **Follow the standard pattern**:
```python
import requests
import lxml.html

def by_identifier(identifier: str):
    """High-level entry point."""
    html = html_by_identifier(identifier)
    return scrape_html(html)

def html_by_identifier(identifier: str):
    """Fetch HTML from source."""
    url = f'https://www.spiegel.de/...'
    return requests.get(url).text

def scrape_html(html: str):
    """Parse HTML and extract data."""
    doc = lxml.html.fromstring(html)
    # Extraction logic here
    return {
        'field1': '...',
        'field2': '...',
    }
```

3. **Update `__init__.py`**:
```python
from spiegel_scraper import archive, article, comments, new_feature
```

4. **Document in README.md** with usage examples

### Extending Existing Modules

To add new fields to existing scrapers:

**Example: Adding image URLs to articles**

1. Edit `spiegel_scraper/article.py`
2. Find the scraping logic in `scrape_html()`
3. Add extraction code:
```python
def scrape_html(article_html: str):
    doc = lxml.html.fromstring(html)
    # ... existing code ...

    # Add new field
    images = doc.cssselect('main img[src]')
    image_urls = [img.get('src') for img in images]

    return {
        # ... existing fields ...
        'images': image_urls,  # New field
    }
```

## Testing

### Manual Testing

Create a test script to verify functionality:

```python
# test_manual.py
from datetime import date
import spiegel_scraper as spon

def test_archive():
    """Test archive scraping."""
    print("Testing archive...")
    articles = spon.archive.by_date(date(2020, 1, 31))
    assert len(articles) > 0, "No articles found"
    assert 'url' in articles[0], "Missing URL field"
    print(f"✓ Found {len(articles)} articles")

def test_article():
    """Test article scraping."""
    print("Testing article...")
    # Use a known stable URL
    url = 'https://www.spiegel.de/...'
    article = spon.article.by_url(url)
    assert 'id' in article, "Missing ID field"
    assert 'text' in article, "Missing text field"
    print(f"✓ Scraped article: {article['headline']['main']}")

def test_comments():
    """Test comment retrieval."""
    print("Testing comments...")
    # First get an article with comments
    articles = spon.archive.by_date(date(2020, 1, 31))
    for article_meta in articles:
        article = spon.article.by_url(article_meta['url'])
        if article['comments_enabled']:
            comments = spon.comments.by_article_id(article['id'])
            print(f"✓ Retrieved {len(comments)} comments")
            break

if __name__ == '__main__':
    test_archive()
    test_article()
    test_comments()
    print("\nAll tests passed!")
```

Run with:
```bash
python test_manual.py
```

### Unit Testing with pytest

Create `tests/test_scraper.py`:

```python
import pytest
from datetime import date
import spiegel_scraper as spon

class TestArchive:
    def test_by_date(self):
        articles = spon.archive.by_date(date(2020, 1, 31))
        assert isinstance(articles, list)
        assert len(articles) > 0

    def test_article_structure(self):
        articles = spon.archive.by_date(date(2020, 1, 31))
        article = articles[0]
        assert 'url' in article
        assert 'headline' in article
        assert 'is_paid' in article
        assert 'date_published' in article
        assert 'channel' in article

# Run with: pytest tests/
```

### Testing with Mocked HTTP Requests

Use `requests-mock` to test without network calls:

```python
import requests_mock
import spiegel_scraper as spon

def test_scrape_html_with_mock():
    # Load sample HTML
    with open('tests/fixtures/archive_sample.html', 'r') as f:
        sample_html = f.read()

    with requests_mock.Mocker() as m:
        m.get('https://www.spiegel.de/nachrichtenarchiv/artikel-31.01.2020.html',
              text=sample_html)

        articles = spon.archive.by_date(date(2020, 1, 31))
        assert len(articles) > 0
```

## Debugging

### Inspecting HTML Structure

When SPIEGEL changes their website structure, you may need to debug scraping logic:

```python
import lxml.html
import spiegel_scraper as spon
from datetime import date

# Fetch HTML
html = spon.archive.html_by_date(date(2020, 1, 31))

# Parse and inspect
doc = lxml.html.fromstring(html)

# Test XPath selectors
articles = doc.xpath('//article')
print(f"Found {len(articles)} article elements")

# Inspect first article
if articles:
    first = articles[0]
    print("First article HTML:")
    print(lxml.html.tostring(first, pretty_print=True).decode())

    # Test specific selectors
    url = first.xpath('string(.//a/@href)')
    print(f"URL: {url}")
```

### Logging HTTP Requests

Add logging to see all HTTP requests:

```python
import logging
import http.client

# Enable HTTP debugging
http.client.HTTPConnection.debuglevel = 1

# Enable requests logging
logging.basicConfig()
logging.getLogger().setLevel(logging.DEBUG)
requests_log = logging.getLogger("requests.packages.urllib3")
requests_log.setLevel(logging.DEBUG)
requests_log.propagate = True

# Now run your scraping code
import spiegel_scraper as spon
articles = spon.archive.by_date(date(2020, 1, 31))
```

## Release Process

### Version Bumping

1. Update version in `setup.py`:
```python
setup(
    name='spiegel-scraper',
    version='1.2.0',  # Bump version
    # ...
)
```

2. Update version in `spiegel_scraper/__init__.py`:
```python
__version__ = '1.2.0'
```

3. Commit changes:
```bash
git add setup.py spiegel_scraper/__init__.py
git commit -m "Bump to v1.2.0"
git tag v1.2.0
git push origin main --tags
```

### Publishing to PyPI

```bash
# Install build tools
pip install build twine

# Build distribution
python -m build

# Upload to PyPI
python -m twine upload dist/*
```

## Common Development Tasks

### Adding a New Dependency

1. Add to `setup.py` in `install_requires`:
```python
install_requires=[
    'cssselect',
    'dateparser',
    'lxml',
    'requests',
    'tldextract',
    'new-dependency',  # Add here
],
```

2. Reinstall in development mode:
```bash
pip install -e .
```

### Updating for Website Changes

When SPIEGEL updates their website:

1. **Identify what broke**: Run tests or manual checks
2. **Fetch new HTML sample**: Save recent HTML for analysis
3. **Update selectors**: Modify XPath/CSS selectors in scraping functions
4. **Test thoroughly**: Verify old and new content both work
5. **Consider backward compatibility**: If possible, support both old and new formats

**Example: Updating article text selector**

```python
# Old selector (no longer works)
text_nodes = doc.cssselect('main .article-text p')

# New selector (updated for new layout)
text_nodes = doc.cssselect('main .word-wrap > p')
```

### Handling Rate Limiting

Add delays between requests to be respectful:

```python
import time
import spiegel_scraper as spon

articles_meta = spon.archive.by_date(date(2020, 1, 31))

for article_meta in articles_meta:
    article = spon.article.by_url(article_meta['url'])
    # Process article...

    time.sleep(1)  # 1 second delay between requests
```

Or create a rate-limited wrapper:

```python
import time
from functools import wraps

def rate_limit(delay=1.0):
    """Decorator to rate limit function calls."""
    def decorator(func):
        last_called = [0.0]

        @wraps(func)
        def wrapper(*args, **kwargs):
            elapsed = time.time() - last_called[0]
            if elapsed < delay:
                time.sleep(delay - elapsed)
            result = func(*args, **kwargs)
            last_called[0] = time.time()
            return result
        return wrapper
    return decorator

# Apply to functions
import spiegel_scraper.article as article_module
article_module.by_url = rate_limit(1.0)(article_module.by_url)
```

## Troubleshooting

### Import Errors

```
ImportError: cannot import name 'archive' from 'spiegel_scraper'
```

**Solution**: Ensure you've installed the package:
```bash
pip install -e .
```

### HTTP Errors

```
requests.exceptions.HTTPError: 404 Client Error
```

**Solution**: Check if URL format has changed or if article has been removed.

### Parsing Errors

```
KeyError: 'NewsArticle'
```

**Solution**: SPIEGEL may have changed their JSON-LD structure. Inspect the HTML and update parsing logic.

### lxml Errors

```
ImportError: lxml.etree missing
```

**Solution**: Reinstall lxml with proper dependencies:
```bash
pip uninstall lxml
pip install lxml
```

On some systems you may need development packages:
```bash
# Ubuntu/Debian
sudo apt-get install libxml2-dev libxslt-dev python3-dev

# macOS
brew install libxml2 libxslt
```

## Contributing Guidelines

### Before Submitting a Pull Request

1. **Test your changes**: Ensure existing functionality still works
2. **Update documentation**: Add docstrings and update README if needed
3. **Follow code style**: Match existing conventions
4. **Keep it simple**: Maintain the library's minimalist philosophy
5. **Add examples**: Show how to use new features

### Git Workflow

```bash
# Create feature branch
git checkout -b feature/new-feature

# Make changes and commit
git add .
git commit -m "Add new feature: description"

# Push to fork
git push origin feature/new-feature

# Open pull request on GitHub
```

## Performance Optimization

### Parallel Article Scraping

Use `concurrent.futures` for parallel processing:

```python
from concurrent.futures import ThreadPoolExecutor
import spiegel_scraper as spon
from datetime import date

def scrape_article_safe(url):
    try:
        return spon.article.by_url(url)
    except Exception as e:
        print(f"Error scraping {url}: {e}")
        return None

# Get article URLs
articles_meta = spon.archive.by_date(date(2020, 1, 31))
urls = [a['url'] for a in articles_meta]

# Scrape in parallel (max 5 concurrent requests)
with ThreadPoolExecutor(max_workers=5) as executor:
    articles = list(executor.map(scrape_article_safe, urls))

# Filter out failed scrapes
articles = [a for a in articles if a is not None]
```

### Memory-Efficient Comment Processing

For articles with many comments, process them incrementally:

```python
def process_comments_recursive(comments, processor):
    """Process comments without loading all into memory at once."""
    for comment in comments:
        processor(comment)
        process_comments_recursive(comment['replies'], processor)

# Usage
comments = spon.comments.by_article_id(article_id)

def save_comment(comment):
    # Save to database, write to file, etc.
    print(f"Processing comment {comment['id']}")

process_comments_recursive(comments, save_comment)
```

## Resources

- **GitHub Repository**: https://github.com/ietz/spiegel-scraper
- **PyPI Package**: https://pypi.org/project/spiegel-scraper/
- **lxml Documentation**: https://lxml.de/
- **requests Documentation**: https://requests.readthedocs.io/
- **XPath Tutorial**: https://www.w3schools.com/xml/xpath_intro.asp
- **CSS Selectors**: https://www.w3schools.com/cssref/css_selectors.asp
