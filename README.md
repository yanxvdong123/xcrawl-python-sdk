# XCrawl Python SDK

[![PyPI version](https://img.shields.io/pypi/v/xcrawl-scraper)](https://pypi.org/project/xcrawl-scraper/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Official Python SDK for the **XCrawl Web Scraping Proxy API**.

## Install

```bash
pip install xcrawl-scraper
```

## Quick Start

```python
from xcrawl_scraper import XCrawlScraper

scraper = XCrawlScraper(api_key="your-api-key")

# Scrape a single page
result = scraper.scrape("https://example.com")
print(result["content"])

# Scrape as JSON
result = scraper.scrape("https://example.com", format="json")

# Batch scrape
batch = scraper.scrape_batch([
    "https://example.com",
    "https://example.org",
])
print(f"Succeeded: {batch['succeeded']}, Failed: {batch['failed']}")

# One-liner
from xcrawl_scraper import scrape
result = scrape("https://example.com", api_key="your-key")
```

## Publish to PyPI

```bash
pip install build twine
python -m build
python -m twine upload dist/*
```
