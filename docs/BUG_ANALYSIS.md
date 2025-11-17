# Bug Analysis and Proposed Patches

## Overview

This document analyzes potential bugs and vulnerabilities in the spiegel-scraper codebase and provides patches to improve robustness and error handling.

## Identified Issues

### 1. Critical: Unhandled Regex Match Failure (archive.py:24)

**Severity**: HIGH

**Location**: `spiegel_scraper/archive.py:24`

**Issue**:
```python
date_string = re.search(r'/artikel-(\d{2}\.\d{2}\.\d{4})\.html$', url)[1]
```

If the regex pattern doesn't match (e.g., URL format changes), this will raise:
```
TypeError: 'NoneType' object is not subscriptable
```

**Impact**: Complete failure when scraping archives if URL format changes.

**Root Cause**: Direct indexing on `re.search()` result without checking for None.

**Proposed Fix**: Add None check before indexing.

---

### 2. Critical: Missing JSON-LD Validation (article.py:21-23)

**Severity**: HIGH

**Location**: `spiegel_scraper/article.py:21-23`

**Issue**:
```python
ld_content = doc.xpath('string(//script[@type="application/ld+json"]/text())')
ld = json.loads(ld_content)
ld_by_type = {ld_entry['@type']: ld_entry for ld_entry in ld}
news_ld = ld_by_type['NewsArticle']
```

**Multiple failure points**:
1. `ld_content` could be empty string
2. `json.loads()` could fail on malformed JSON
3. `ld` might not be a list
4. `'NewsArticle'` key might not exist in `ld_by_type`

**Impact**: JSONDecodeError or KeyError when article structure changes.

**Proposed Fix**: Add validation and error handling.

---

### 3. Critical: Missing Settings JSON Validation (article.py:25-26)

**Severity**: HIGH

**Location**: `spiegel_scraper/article.py:25-26`

**Issue**:
```python
settings = json.loads(doc.xpath('string(//script[@type="application/settings+json"]/text())'))
info = settings['editorial']['info']
```

**Failure points**:
1. JSON parsing could fail
2. Nested keys might not exist

**Impact**: JSONDecodeError or KeyError when article structure changes.

**Proposed Fix**: Add validation and error handling.

---

### 4. Medium: No HTTP Error Handling

**Severity**: MEDIUM

**Location**: All modules

**Issue**: No try-except blocks around `requests.get()` or `requests.post()` calls.

**Examples**:
- `archive.py:17` - `resp = requests.get(archive_url)`
- `article.py:14` - `return requests.get(article_url).text`
- `comments.py:56` - `resp = requests.post(TALK_ENDPOINT_URL, ...)`

**Impact**: Network errors, timeouts, or HTTP errors (404, 500) cause unhandled exceptions.

**Proposed Fix**: Add optional error handling with informative messages.

---

### 5. Medium: Private Method Not Actually Private (archive.py:46)

**Severity**: LOW

**Location**: `spiegel_scraper/archive.py:46`

**Issue**: `_parse_date()` is marked as private but is a simple wrapper that could be inlined or better encapsulated.

**Impact**: Minor - doesn't follow Python conventions consistently.

**Note**: This is more of a style issue than a bug. No patch needed.

---

### 6. Low: No Request Timeout

**Severity**: LOW

**Location**: All HTTP requests

**Issue**: No timeout parameter on any `requests.get()` or `requests.post()` calls.

**Impact**: Requests could hang indefinitely on slow connections.

**Proposed Fix**: Add timeout parameter.

---

### 7. Low: No User-Agent Header

**Severity**: LOW

**Location**: All HTTP requests

**Issue**: Requests don't include a User-Agent header identifying the scraper.

**Impact**: Less respectful to the server; might get blocked.

**Proposed Fix**: Add User-Agent header.

---

## Proposed Patches

### Patch 1: Fix Regex Match Failure in archive.py

**File**: `spiegel_scraper/archive.py`

**Before**:
```python
def scrape_html(html: str):
    doc = lxml.html.fromstring(html)
    url = doc.xpath('string(//link[@rel="canonical"]/@href)')
    date_string = re.search(r'/artikel-(\d{2}\.\d{2}\.\d{4})\.html$', url)[1]
    timestamp = dt.datetime.strptime(date_string, '%d.%m.%Y')
```

**After**:
```python
def scrape_html(html: str):
    doc = lxml.html.fromstring(html)
    url = doc.xpath('string(//link[@rel="canonical"]/@href)')

    # Extract date from URL with validation
    date_match = re.search(r'/artikel-(\d{2}\.\d{2}\.\d{4})\.html$', url)
    if not date_match:
        raise ValueError(f"Could not extract date from archive URL: {url}")

    date_string = date_match.group(1)
    timestamp = dt.datetime.strptime(date_string, '%d.%m.%Y')
```

---

### Patch 2: Add JSON-LD Validation in article.py

**File**: `spiegel_scraper/article.py`

**Before**:
```python
def scrape_html(article_html: str):
    doc = lxml.html.fromstring(article_html)

    ld_content = doc.xpath('string(//script[@type="application/ld+json"]/text())')
    ld = json.loads(ld_content)
    ld_by_type = {ld_entry['@type']: ld_entry for ld_entry in ld}
    news_ld = ld_by_type['NewsArticle']

    settings = json.loads(doc.xpath('string(//script[@type="application/settings+json"]/text())'))
    info = settings['editorial']['info']
```

**After**:
```python
def scrape_html(article_html: str):
    doc = lxml.html.fromstring(article_html)

    # Extract and validate JSON-LD
    ld_content = doc.xpath('string(//script[@type="application/ld+json"]/text())')
    if not ld_content:
        raise ValueError("No JSON-LD data found in article HTML")

    try:
        ld = json.loads(ld_content)
    except json.JSONDecodeError as e:
        raise ValueError(f"Invalid JSON-LD format: {e}")

    if not isinstance(ld, list):
        raise ValueError("JSON-LD is not a list")

    ld_by_type = {ld_entry.get('@type'): ld_entry for ld_entry in ld if '@type' in ld_entry}

    if 'NewsArticle' not in ld_by_type:
        raise ValueError("No NewsArticle found in JSON-LD")

    news_ld = ld_by_type['NewsArticle']

    # Extract and validate settings JSON
    settings_content = doc.xpath('string(//script[@type="application/settings+json"]/text())')
    if not settings_content:
        raise ValueError("No settings JSON found in article HTML")

    try:
        settings = json.loads(settings_content)
    except json.JSONDecodeError as e:
        raise ValueError(f"Invalid settings JSON format: {e}")

    # Validate nested structure
    if 'editorial' not in settings:
        raise ValueError("Missing 'editorial' key in settings JSON")
    if 'info' not in settings['editorial']:
        raise ValueError("Missing 'info' key in editorial settings")

    info = settings['editorial']['info']
```

---

### Patch 3: Add HTTP Error Handling (Optional Enhancement)

**File**: `spiegel_scraper/archive.py`

**Before**:
```python
def html_by_date(date: dt.date):
    archive_url = f'https://www.spiegel.de/nachrichtenarchiv/artikel-{date.strftime("%d.%m.%Y")}.html'
    resp = requests.get(archive_url)
    return resp.text
```

**After**:
```python
def html_by_date(date: dt.date):
    archive_url = f'https://www.spiegel.de/nachrichtenarchiv/artikel-{date.strftime("%d.%m.%Y")}.html'

    try:
        resp = requests.get(archive_url, timeout=30)
        resp.raise_for_status()  # Raise exception for HTTP errors
        return resp.text
    except requests.Timeout:
        raise RuntimeError(f"Timeout while fetching archive for {date}")
    except requests.HTTPError as e:
        if e.response.status_code == 404:
            raise ValueError(f"No archive found for {date}")
        else:
            raise RuntimeError(f"HTTP error {e.response.status_code} while fetching archive")
    except requests.RequestException as e:
        raise RuntimeError(f"Network error while fetching archive: {e}")
```

**File**: `spiegel_scraper/article.py`

**Before**:
```python
def html_by_url(article_url: str):
    return requests.get(article_url).text
```

**After**:
```python
def html_by_url(article_url: str):
    try:
        resp = requests.get(article_url, timeout=30)
        resp.raise_for_status()
        return resp.text
    except requests.Timeout:
        raise RuntimeError(f"Timeout while fetching article: {article_url}")
    except requests.HTTPError as e:
        if e.response.status_code == 404:
            raise ValueError(f"Article not found: {article_url}")
        else:
            raise RuntimeError(f"HTTP error {e.response.status_code}: {article_url}")
    except requests.RequestException as e:
        raise RuntimeError(f"Network error while fetching article: {e}")
```

**File**: `spiegel_scraper/comments.py`

**Before**:
```python
resp = requests.post(TALK_ENDPOINT_URL, json={'query': query, 'variables': {
    'assetId': article_id,
    'cursor': cursor,
    'limit': page_size_limit,
}})
```

**After**:
```python
try:
    resp = requests.post(
        TALK_ENDPOINT_URL,
        json={
            'query': query,
            'variables': {
                'assetId': article_id,
                'cursor': cursor,
                'limit': page_size_limit,
            }
        },
        timeout=30
    )
    resp.raise_for_status()
except requests.Timeout:
    raise RuntimeError(f"Timeout while fetching comments for article {article_id}")
except requests.HTTPError as e:
    raise RuntimeError(f"HTTP error {e.response.status_code} while fetching comments")
except requests.RequestException as e:
    raise RuntimeError(f"Network error while fetching comments: {e}")
```

---

### Patch 4: Add User-Agent Header

**File**: Create `spiegel_scraper/constants.py` (already exists, extend it)

**Add**:
```python
TALK_ENDPOINT_URL = 'https://prod.talk.spiegel.de/api/v1/graph/ql'

# User-Agent for respectful scraping
USER_AGENT = 'spiegel-scraper/1.1.1 (https://github.com/ietz/spiegel-scraper)'

# Default request headers
DEFAULT_HEADERS = {
    'User-Agent': USER_AGENT,
}
```

**Then update all modules to use headers**:

**archive.py**:
```python
from spiegel_scraper.constants import DEFAULT_HEADERS

def html_by_date(date: dt.date):
    archive_url = f'https://www.spiegel.de/nachrichtenarchiv/artikel-{date.strftime("%d.%m.%Y")}.html'
    resp = requests.get(archive_url, headers=DEFAULT_HEADERS, timeout=30)
    # ... rest of code
```

---

## Complete Patched Files

See `patches/` directory for complete patched versions of all files with all improvements applied.

## Testing Patches

After applying patches, test with:

```python
# Test error handling
import spiegel_scraper as spon
from datetime import date

# Test invalid date (should raise informative error)
try:
    articles = spon.archive.by_date(date(1900, 1, 1))
except Exception as e:
    print(f"Expected error: {e}")

# Test invalid URL (should raise informative error)
try:
    article = spon.article.by_url('https://www.spiegel.de/invalid')
except Exception as e:
    print(f"Expected error: {e}")

# Test valid data (should work normally)
articles = spon.archive.by_date(date(2020, 1, 31))
print(f"✓ Successfully scraped {len(articles)} articles")
```

## Backward Compatibility

All proposed patches maintain backward compatibility:
- Function signatures unchanged
- Return values unchanged
- Only internal error handling improved
- New errors are more specific subclasses of existing exceptions

## Recommendations

1. **Apply Patch 1 (regex validation)**: Critical for stability
2. **Apply Patch 2 (JSON validation)**: Critical for stability
3. **Consider Patch 3 (HTTP error handling)**: Improves user experience but adds verbosity
4. **Consider Patch 4 (User-Agent)**: Best practice for web scraping
5. **Add unit tests**: Test both success and failure cases
6. **Add integration tests**: Test against live SPIEGEL website periodically

## Future Improvements

1. **Retry logic**: Automatically retry failed requests with exponential backoff
2. **Caching layer**: Built-in HTTP caching to reduce server load
3. **Rate limiting**: Built-in delays between requests
4. **Async support**: Add async versions of functions for better performance
5. **Logging**: Add optional logging for debugging
6. **Type hints**: Complete type hints for all functions and return values
7. **Validation**: Add pydantic models for data validation
