# API Reference

## Installation

```bash
pip install spiegel-scraper
```

## Quick Start

```python
from datetime import date
import spiegel_scraper as spon

# Get articles from a specific date
articles = spon.archive.by_date(date(2020, 1, 31))

# Scrape a specific article
article = spon.article.by_url(articles[0]['url'])

# Get all comments for the article
comments = spon.comments.by_article_id(article['id'])
```

## Module: `spiegel_scraper.archive`

Provides functionality to retrieve article listings from DER SPIEGEL's daily archive pages.

### Functions

#### `by_date(date: datetime.date) -> list[dict]`

Retrieves all articles published on a specific date from the archive.

**Parameters**:
- `date` (datetime.date): The date for which to retrieve articles

**Returns**:
- `list[dict]`: List of article metadata dictionaries

**Return Dictionary Structure**:
```python
{
    'url': str,              # Full URL to the article
    'headline': str,         # Article headline/title
    'is_paid': bool,         # True if article requires SPIEGEL Plus subscription
    'date_published': datetime,  # Publication date and time
    'channel': str,          # Content channel (e.g., "Politik", "Wirtschaft")
}
```

**Example**:
```python
from datetime import date
import spiegel_scraper as spon

articles = spon.archive.by_date(date(2020, 1, 31))
for article in articles:
    print(f"{article['headline']} - {article['url']}")
```

**Raises**:
- `requests.RequestException`: If the HTTP request fails
- `AttributeError`: If expected HTML elements are not found
- `ValueError`: If date parsing fails

---

#### `html_by_date(date: datetime.date) -> str`

Fetches the raw HTML of the archive page for a specific date.

**Parameters**:
- `date` (datetime.date): The date for which to retrieve the archive page

**Returns**:
- `str`: Raw HTML content of the archive page

**Example**:
```python
from datetime import date
import spiegel_scraper as spon

html = spon.archive.html_by_date(date(2020, 1, 31))
# Save for later processing
with open('archive_2020-01-31.html', 'w', encoding='utf-8') as f:
    f.write(html)
```

**Use Case**:
Useful for caching HTML content for later reprocessing or archival purposes.

---

#### `scrape_html(html: str) -> list[dict]`

Parses archive HTML and extracts article metadata.

**Parameters**:
- `html` (str): Raw HTML content of an archive page

**Returns**:
- `list[dict]`: List of article metadata dictionaries (same structure as `by_date()`)

**Example**:
```python
import spiegel_scraper as spon

# Load previously saved HTML
with open('archive_2020-01-31.html', 'r', encoding='utf-8') as f:
    html = f.read()

articles = spon.archive.scrape_html(html)
```

**Use Case**:
Enables re-parsing of cached HTML with updated extraction logic or for reproducible research.

---

## Module: `spiegel_scraper.article`

Provides functionality to scrape complete article content and metadata from individual article pages.

### Functions

#### `by_url(article_url: str) -> dict`

Scrapes a complete article from its URL.

**Parameters**:
- `article_url` (str): Full URL to a SPIEGEL article

**Returns**:
- `dict`: Comprehensive article data dictionary

**Return Dictionary Structure**:
```python
{
    'url': str,                    # Canonical article URL
    'id': str,                     # Unique article ID (for comment retrieval)
    'channel': str,                # Main channel (e.g., "Politik")
    'subchannel': str,             # Subchannel (e.g., "Deutschland")
    'headline': {
        'main': str,               # Main headline
        'social': str              # Social media optimized headline
    },
    'intro': str,                  # Article introduction/summary
    'text': str,                   # Full article text (newline-separated paragraphs)
    'topics': list[str],           # List of topic tags
    'author': dict,                # Author information (structure varies)
    'comments_enabled': bool,      # Whether comments are enabled for this article
    'date_created': str,           # ISO 8601 datetime string
    'date_modified': str,          # ISO 8601 datetime string
    'date_published': str,         # ISO 8601 datetime string
    'breadcrumbs': list[str],      # Navigation breadcrumbs
}
```

**Example**:
```python
import spiegel_scraper as spon

article = spon.article.by_url('https://www.spiegel.de/...')
print(f"Title: {article['headline']['main']}")
print(f"Author: {article['author']}")
print(f"Text: {article['text'][:200]}...")  # First 200 characters
```

**Raises**:
- `requests.RequestException`: If the HTTP request fails
- `json.JSONDecodeError`: If JSON-LD or settings JSON is malformed
- `KeyError`: If expected JSON fields are missing

---

#### `html_by_url(article_url: str) -> str`

Fetches the raw HTML of an article page.

**Parameters**:
- `article_url` (str): Full URL to a SPIEGEL article

**Returns**:
- `str`: Raw HTML content of the article page

**Example**:
```python
import spiegel_scraper as spon

html = spon.article.html_by_url('https://www.spiegel.de/...')
with open('article.html', 'w', encoding='utf-8') as f:
    f.write(html)
```

---

#### `scrape_html(article_html: str) -> dict`

Parses article HTML and extracts comprehensive metadata and content.

**Parameters**:
- `article_html` (str): Raw HTML content of an article page

**Returns**:
- `dict`: Comprehensive article data (same structure as `by_url()`)

**Example**:
```python
import spiegel_scraper as spon

with open('article.html', 'r', encoding='utf-8') as f:
    html = f.read()

article = spon.article.scrape_html(html)
```

---

## Module: `spiegel_scraper.comments`

Provides functionality to retrieve user comments for articles using DER SPIEGEL's GraphQL API.

### Functions

#### `by_article_id(article_id: str, page_size_limit: int = 1000) -> list[dict]`

Retrieves all comments for a specific article, organized in a nested reply structure.

**Parameters**:
- `article_id` (str): Unique article identifier (obtained from `article.by_url()['id']`)
- `page_size_limit` (int, optional): Number of comments to fetch per API request. Default: 1000

**Returns**:
- `list[dict]`: List of top-level comment dictionaries with nested replies

**Return Dictionary Structure**:
```python
{
    'id': str,                     # Unique comment ID
    'body': str,                   # Plain text comment body
    'richTextBody': str,           # Rich text comment body (may contain HTML/formatting)
    'user': {
        'id': str,                 # User ID
        'username': str,           # Display username
        'role': str                # User role (e.g., "COMMENTER", "STAFF", "ADMIN")
    },
    'status': str,                 # Comment status (e.g., "APPROVED", "REJECTED")
    'created_at': str,             # ISO 8601 datetime string
    'updated_at': str,             # ISO 8601 datetime string
    'editing': {
        'edited': bool             # Whether comment has been edited
    },
    'tags': list[dict],            # Moderation tags (e.g., featured, off-topic)
    'highlights': list[dict],      # Highlighted text ranges
    'replies': list[dict]          # Nested list of reply comments (same structure)
}
```

**Example**:
```python
import spiegel_scraper as spon

# First get the article
article = spon.article.by_url('https://www.spiegel.de/...')

# Then get comments using the article ID
comments = spon.comments.by_article_id(article['id'])

# Print comment tree
def print_comments(comments, indent=0):
    for comment in comments:
        print('  ' * indent + f"{comment['user']['username']}: {comment['body'][:50]}...")
        print_comments(comment['replies'], indent + 1)

print_comments(comments)
```

**Example - Custom Page Size**:
```python
# Fetch with smaller page size (useful for rate limiting)
comments = spon.comments.by_article_id(article_id, page_size_limit=100)
```

**Raises**:
- `requests.RequestException`: If the GraphQL request fails
- `json.JSONDecodeError`: If the API response is malformed
- `KeyError`: If expected response fields are missing

**Performance Note**:
This function makes multiple API requests if the total number of comments exceeds `page_size_limit`. For articles with thousands of comments, this may take several seconds.

---

## Module: `spiegel_scraper.constants`

Contains API endpoints and configuration constants.

### Constants

#### `TALK_ENDPOINT_URL`

GraphQL endpoint URL for the Coral Talk comment system.

**Value**: `'https://prod.talk.spiegel.de/api/v1/graph/ql'`

**Usage**:
```python
from spiegel_scraper.constants import TALK_ENDPOINT_URL
import requests

# Use in custom GraphQL queries
response = requests.post(TALK_ENDPOINT_URL, json={'query': '...'})
```

---

## Complete Workflow Example

Here's a complete example demonstrating all modules:

```python
from datetime import date, timedelta
import spiegel_scraper as spon
import json

# 1. Get all articles from yesterday
yesterday = date.today() - timedelta(days=1)
articles = spon.archive.by_date(yesterday)

print(f"Found {len(articles)} articles from {yesterday}")

# 2. Filter for non-paywalled articles
free_articles = [a for a in articles if not a['is_paid']]

# 3. Scrape the first free article
if free_articles:
    article_meta = free_articles[0]
    article = spon.article.by_url(article_meta['url'])

    print(f"\nArticle: {article['headline']['main']}")
    print(f"Channel: {article['channel']} > {article['subchannel']}")
    print(f"Topics: {', '.join(article['topics'])}")
    print(f"\nIntro: {article['intro']}")
    print(f"\nText preview: {article['text'][:300]}...")

    # 4. Get comments if enabled
    if article['comments_enabled']:
        comments = spon.comments.by_article_id(article['id'])
        print(f"\nFound {len(comments)} top-level comments")

        # Count total comments including replies
        def count_comments(comment_list):
            total = len(comment_list)
            for comment in comment_list:
                total += count_comments(comment['replies'])
            return total

        total = count_comments(comments)
        print(f"Total comments (including replies): {total}")

        # Show first comment
        if comments:
            first = comments[0]
            print(f"\nFirst comment by {first['user']['username']}:")
            print(first['body'][:200])

    # 5. Save to JSON
    data = {
        'metadata': article_meta,
        'article': article,
        'comments': comments if article['comments_enabled'] else []
    }

    with open('article_data.json', 'w', encoding='utf-8') as f:
        json.dump(data, f, ensure_ascii=False, indent=2)

    print("\nData saved to article_data.json")
```

## Error Handling Best Practices

```python
import spiegel_scraper as spon
import requests
from datetime import date

def safe_scrape_article(url):
    """Safely scrape an article with error handling."""
    try:
        article = spon.article.by_url(url)
        return article
    except requests.RequestException as e:
        print(f"Network error: {e}")
        return None
    except (KeyError, ValueError, AttributeError) as e:
        print(f"Parsing error (website structure may have changed): {e}")
        return None
    except Exception as e:
        print(f"Unexpected error: {e}")
        return None

def safe_get_comments(article_id):
    """Safely retrieve comments with error handling."""
    try:
        comments = spon.comments.by_article_id(article_id)
        return comments
    except requests.RequestException as e:
        print(f"Network error fetching comments: {e}")
        return []
    except Exception as e:
        print(f"Error parsing comments: {e}")
        return []

# Usage
articles = spon.archive.by_date(date(2020, 1, 31))
for article_meta in articles[:5]:  # Process first 5
    article = safe_scrape_article(article_meta['url'])
    if article and article['comments_enabled']:
        comments = safe_get_comments(article['id'])
        print(f"Processed: {article['headline']['main']} ({len(comments)} comments)")
```

## Caching Strategy Example

```python
import spiegel_scraper as spon
from datetime import date
import os
import hashlib

def get_cached_or_fetch(url, cache_dir='cache'):
    """Fetch URL or use cached version if available."""
    os.makedirs(cache_dir, exist_ok=True)

    # Create cache filename from URL hash
    url_hash = hashlib.md5(url.encode()).hexdigest()
    cache_file = os.path.join(cache_dir, f'{url_hash}.html')

    if os.path.exists(cache_file):
        print(f"Using cached version for {url}")
        with open(cache_file, 'r', encoding='utf-8') as f:
            return f.read()
    else:
        print(f"Fetching {url}")
        html = spon.article.html_by_url(url)
        with open(cache_file, 'w', encoding='utf-8') as f:
            f.write(html)
        return html

# Usage
articles = spon.archive.by_date(date(2020, 1, 31))
for article_meta in articles:
    html = get_cached_or_fetch(article_meta['url'])
    article = spon.article.scrape_html(html)
    # Process article...
```

## Version Information

Access the library version:

```python
import spiegel_scraper
print(spiegel_scraper.__version__)  # '1.1.1'
```
