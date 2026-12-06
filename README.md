<h1 align="center">PySearch</h1>

<p align="center">
  <strong>A lightweight asynchronous web crawler and full-text search engine built from scratch in Python.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-blue?logo=python" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/FastAPI-Async-green?logo=fastapi" alt="FastAPI">
  <img src="https://img.shields.io/badge/Database-SQLite-blue?logo=sqlite" alt="SQLite">
  <img src="https://img.shields.io/badge/Tests-Pytest-orange?logo=pytest" alt="Pytest">
  <img src="https://img.shields.io/badge/Status-Active-success" alt="Project Status">
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="MIT License">
</p>

---

## Overview

PySearch is an asynchronous web crawler and full-text search engine built with Python 3.11+, `asyncio`, `aiohttp`, SQLite, and FastAPI. It crawls websites politely, extracts and indexes page content, and retrieves relevant documents using Okapi BM25 ranking.

The project combines asynchronous crawling, network security, persistent indexing, and information retrieval in a single lightweight application, accessible through a **CLI**, a **REST API**, and a **browser-based search interface**.

## Table of Contents

1. [Features](#features)
2. [Demo](#demo)
3. [Architecture](#architecture)
4. [Design Principles](#design-principles)
5. [Installation & Quick Start](#installation--quick-start)
6. [Configuration](#configuration)
7. [CLI Usage](#cli-usage)
8. [REST API](#rest-api)
9. [Search Engine Internals](#search-engine-internals)
10. [Security & SSRF Protection](#security--ssrf-protection)
11. [robots.txt Compliance](#robotstxt-compliance)
12. [Ranking & Search Quality](#ranking--search-quality)
13. [Performance & Scalability](#performance--scalability)
14. [Docker](#docker)
15. [Project Structure](#project-structure)
16. [Testing](#testing)
17. [Limitations & Trade-offs](#limitations--trade-offs)
18. [Changelog](#changelog)
19. [Roadmap](#roadmap)
20. [Contributing](#contributing)
21. [License](#license)

---

## Features

### Asynchronous Web Crawling
- Concurrent crawling built on `asyncio` and `aiohttp`.
- Worker pool with a breadth-first URL frontier.
- Configurable maximum pages, crawl depth, and concurrency.
- Automatic link extraction and discovery.
- URL normalization and duplicate detection.
- Configurable request timeouts and response size limits.

### Polite Crawling
- `robots.txt` support following RFC 9309, including `Disallow` and `Crawl-delay`.
- Per-host rate limiting.
- Retry mechanism with exponential backoff.
- Configurable crawler identification via a custom `User-Agent`.

### Security & SSRF Protection
- Blocks `localhost`, `.local`, and `.internal` hostnames.
- Blocks private, loopback, link-local, CGNAT, and multicast addresses.
- Detects IPv4-mapped IPv6 addresses and rejects alternative numeric IP encodings.
- Custom DNS resolver to defend against DNS rebinding.
- Environment proxies disabled via `trust_env=False`.
- Manual redirect handling with pre-request validation.
- Same-site redirect restriction (ignoring `www.` differences).
- Validates target `robots.txt` permissions before following redirects.

### Transactional Search Index
- SQLite-based inverted index running in Write-Ahead Logging (WAL) mode.
- Exact duplicate detection.
- Transaction-safe document re-indexing.
- Automatic stale-entry removal on `noindex`, HTTP 404, and HTTP 410.
- Consistent document lengths and term postings.
- Indexed text capped at 100,000 characters.

### Search & Ranking
- Okapi BM25 relevance ranking.
- Title boosting (3x) and full-query-match bonus (1.25x).
- Stopword removal and lightweight stemming.
- Stem-aware highlighted snippets.
- Configurable result limits and pagination.

### Search Quality Evaluation
- Standard information retrieval metrics: Precision@k, Recall@k, Mean Reciprocal Rank (MRR), and NDCG@k.
- Per-query evaluation reports.

### Developer Experience
- Command-line interface.
- FastAPI JSON REST API with interactive OpenAPI documentation.
- Lightweight browser-based search interface.
- Offline-ready test suite.
- Docker support.

---

## Demo

PySearch provides three ways to interact with the search engine.

| Interface | Description |
|-----------|-------------|
| **CLI** | Crawl websites, search documents, and inspect index statistics. |
| **REST API** | Access ranked search results through HTTP endpoints. |
| **Web UI** | Search indexed content through a browser interface. |

**Example CLI search**

```bash
pysearch search "async programming in python"
```

**Example API request**

```bash
curl "http://127.0.0.1:8000/search?q=python&limit=5"
```

**Application URLs** (once the server is running)

| Resource | URL |
|----------|-----|
| Web Interface | http://127.0.0.1:8000 |
| API Documentation | http://127.0.0.1:8000/docs |
| Health Check | http://127.0.0.1:8000/health |

---

## Architecture

PySearch uses a modular architecture that separates crawling, fetching, parsing, indexing, ranking, and API responsibilities.

### Crawl, Index & Query Flow

```mermaid
flowchart LR
    A([Seed URLs]) --> B[(URL Frontier)]
    B --> C[Async Workers]
    C --> D[robots.txt Cache]
    D --> E[HTTP Fetcher + DNS Guard]
    E --> F[HTML Parser]
    F -->|Normalized Links| B
    F -->|Title + Text| G[(SQLite WAL Index)]

    H([Search Query]) --> I[BM25 Engine]
    G --> I
    I --> J[CLI]
    I --> K[FastAPI + Web UI]
```

### Redirect & SSRF Validation Flow

```mermaid
flowchart TD
    A[Target URL / Redirect Hop] --> B{Redirect Hops <= 5?}
    B -->|No| C[Reject Request]
    B -->|Yes| D[Public IP Validation]
    D -->|Private / Rebound| C
    D -->|Public IP| E[Same-Site Validation]
    E --> F[robots.txt Validation]
    F -->|Disallowed| C
    F -->|Allowed| G[Send HTTP Request]
```

### System Components

| Component | Responsibility |
|-----------|----------------|
| Crawler | Workers, frontier, politeness, retries, and crawl depth. |
| Fetcher | HTTP requests, redirects, and DNS validation. |
| Security | SSRF protection and network destination validation. |
| Robots | `robots.txt` parsing, enforcement, and caching. |
| Parser | HTML extraction: title, text, links, and robots directives. |
| URLs | URL normalization and canonicalization. |
| Tokenizer | Tokenization, stopwords, and stemming. |
| Index | SQLite inverted index and transactions. |
| Search | BM25 ranking and highlighted snippets. |
| Evaluation | Precision, Recall, MRR, and NDCG. |
| API | FastAPI application and browser interface. |
| CLI | Command-line operations. |

---

## Design Principles

| Principle | Implementation |
|-----------|----------------|
| Security First | Treat every URL and redirect as untrusted input. |
| Polite Crawling | Respect `robots.txt` and apply per-host rate limits. |
| Consistency | Use SQLite transactions to prevent partially updated index records. |
| Asynchronous I/O | Use `asyncio` and `aiohttp` for concurrent network operations. |
| Deterministic Testing | Use injectable fetchers and local HTTP test servers. |
| Lightweight Architecture | Avoid requiring Elasticsearch or external search infrastructure. |
| Measurable Search Quality | Evaluate ranking using standard information retrieval metrics. |

---

## Installation & Quick Start

### Requirements

- Python 3.11 or later
- pip
- Git

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/pysearch.git
cd pysearch
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

**Windows (PowerShell)**

```powershell
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -e ".[dev]"
```

### 4. Crawl a website

```bash
pysearch crawl https://docs.python.org/3/tutorial/ \
    --max-pages 50 \
    --max-depth 2
```

### 5. Search indexed documents

```bash
pysearch search "list comprehension"
```

### 6. Start the server

```bash
pysearch serve
```

Then open <http://127.0.0.1:8000> in your browser.

> **Note:** Only crawl websites you are permitted to crawl. Configure a real contact URL in `CrawlConfig.user_agent`.

---

## Configuration

Crawling and indexing behavior is configured through `CrawlConfig`.

| Setting | Description |
|---------|-------------|
| `concurrency` | Maximum number of concurrent crawler workers. |
| `max_pages` | Maximum number of pages to crawl. |
| `max_depth` | Maximum link traversal depth. |
| `max_bytes` | Maximum accepted response size. |
| `timeout` | HTTP request timeout. |
| `user_agent` | Custom crawler identification. |
| `allow_private` | Development-only private network override. |
| `retry_count` | Maximum retry attempts. |
| `crawl_delay` | Per-host crawling delay. |

Configuration values are validated, and a `ValueError` is raised for invalid settings. See the `CrawlConfig` implementation for defaults and additional options.

---

## CLI Usage

| Task | Command |
|------|---------|
| Crawl a website | `pysearch crawl https://example.com --max-pages 100 --max-depth 3` |
| Search documents | `pysearch search "machine learning"` |
| View index statistics | `pysearch stats` |
| Start API and web UI | `pysearch serve` |
| Evaluate search quality | `pysearch eval my_judgments.json --k 10 --per-query` |

---

## REST API

PySearch exposes a lightweight REST API built with FastAPI.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/search?q=...&limit=10&offset=0` | Ranked BM25 search results with highlighted snippets. |
| `GET` | `/stats` | Indexed document count, distinct terms, and average document length. |
| `GET` | `/health` | Service liveness check. |
| `GET` | `/docs` | Interactive OpenAPI documentation. |

**Examples**

```bash
# Search
curl "http://127.0.0.1:8000/search?q=python&limit=10&offset=0"

# Index statistics
curl "http://127.0.0.1:8000/stats"

# Health check
curl "http://127.0.0.1:8000/health"
```

---

## Search Engine Internals

PySearch implements a traditional information retrieval pipeline using an inverted index and BM25 scoring.

### Indexing Pipeline

1. Extract the page title and visible text from HTML.
2. Normalize and tokenize the extracted content.
3. Remove common stopwords.
4. Apply lightweight stemming.
5. Generate term-frequency postings.
6. Store document metadata and postings in SQLite.
7. Maintain document statistics for BM25 scoring.

### Query Pipeline

1. Normalize the incoming query.
2. Tokenize and stem query terms.
3. Retrieve matching documents from the inverted index.
4. Calculate BM25 relevance scores.
5. Apply title and full-query-match boosts.
6. Generate highlighted text snippets.
7. Return results ordered by relevance.

### Why BM25?

Okapi BM25 is a probabilistic ranking function that balances:

- **Term frequency** — how often a query term appears in a document.
- **Inverse document frequency** — how rare the term is across the corpus.
- **Document length normalization** — how document length affects scoring.

Unlike simple keyword matching, BM25 reduces the influence of repeated terms and accounts for differences in document length.

---

## Security & SSRF Protection

Because the crawler fetches arbitrary URLs, all network destinations are treated as untrusted input.

### Address Filtering

PySearch rejects:

- Loopback addresses.
- RFC 1918 private addresses.
- Link-local addresses, including cloud metadata ranges.
- Carrier-grade NAT (CGNAT) addresses.
- Multicast addresses.
- IPv4-mapped IPv6 addresses.
- `localhost`, `.local`, and `.internal` hostnames.
- Alternative numeric IP encodings.

### Redirect Validation

Redirects are followed manually, up to a maximum of five hops. Before each redirect request, PySearch validates:

- The resolved IP address.
- Public address eligibility.
- The same-site boundary (ignoring `www.` differences).
- Target `robots.txt` permissions.

Any validation failure stops the request before the target is contacted.

### DNS Rebinding & Proxy Isolation

- A custom DNS resolver discards non-public answers.
- Environment proxies are disabled using `aiohttp`'s `trust_env=False`.
- Redirect destinations are validated independently.

### Local Development Override

The `--allow-private` option permits crawling a local development server.

> **Warning:** Never expose this flag through a service that accepts untrusted external crawl requests.

---

## robots.txt Compliance

PySearch implements `robots.txt` handling per RFC 9309, with explicit failure policies.

| Response | Behavior |
|----------|----------|
| HTTP 200 | Rules such as `Disallow` and `Crawl-delay` are parsed and enforced. Cached for 24 hours. |
| HTTP 4xx (missing) | All paths allowed. |
| HTTP 5xx | Treated as disallow-all; re-checked after 5 minutes. |
| HTTP 429 | Treated as disallow-all; re-checked after 5 minutes. |
| Network error | Treated as disallow-all; re-checked after 5 minutes. |

This approach avoids unnecessary requests to websites experiencing temporary failures.

---

## Ranking & Search Quality

### BM25 Scoring

For a query $Q$ and document $D$, the score is:

$$
\mathrm{BM25}(D, Q) = \sum_{t \in Q} \mathrm{IDF}(t) \cdot \frac{tf(t, D)\,(k_1 + 1)}{tf(t, D) + k_1 \left(1 - b + b \cdot \frac{|D|}{avgdl}\right)}
$$

| Symbol | Description |
|--------|-------------|
| $tf(t, D)$ | Frequency of term $t$ in document $D$. |
| $\lvert D \rvert$ | Length of document $D$. |
| $avgdl$ | Average document length in the indexed corpus. |
| $k_1$ | Term frequency saturation parameter. |
| $b$ | Document length normalization parameter. |
| $\mathrm{IDF}(t)$ | Inverse document frequency of term $t$. |

### Ranking Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `k1` | 1.5 | Term frequency saturation. |
| `b` | 0.75 | Document length normalization. |
| Title boost | 3x | Title tokens contribute more toward term frequency. |
| Full-match bonus | 1.25x | Applied when a document matches every query term. |

### Relevance Evaluation

Unit tests verify correctness but do not measure search relevance. PySearch supports relevance evaluation using human-labeled judgments.

**1. Create a judgments file** mapping queries to expected URLs and graded relevance scores (`my_judgments.json`):

```json
{
  "python tutorial": {
    "https://docs.python.org/3/tutorial/": 3,
    "https://example.com/python-guide": 2
  },
  "async programming": {
    "https://example.com/async-python": 3
  }
}
```

**2. Run the evaluation:**

```bash
pysearch eval my_judgments.json --k 10 --per-query
```

**Illustrative output:**

```text
queries=120
P@10=0.412
R@10=0.780
MRR=0.655
NDCG@10=0.701
latency=1.8 ms
```

> **Note:** These values are illustrative and are not measured PySearch benchmark results. For meaningful evaluation, use a human-labeled dataset of 100+ queries, and re-run the evaluation after ranking changes such as stemming, field weighting, or hybrid search.

---

## Performance & Scalability

PySearch is a lightweight, single-node search engine with asynchronous crawling and persistent indexing.

### Performance Considerations

- Concurrent HTTP fetching using asynchronous workers.
- Efficient URL frontier management.
- Persistent SQLite indexing with WAL mode.
- Transaction-safe document updates.
- Inverted-index retrieval with BM25 ranking, rather than scanning every document.
- Bounded response sizes and indexed document lengths.

### Benchmarking Metrics

| Metric | What It Measures |
|--------|------------------|
| Crawl throughput | Pages processed per second. |
| Fetch latency | Average HTTP request duration. |
| Indexing throughput | Documents indexed per second. |
| Search latency | Time required to retrieve ranked results. |
| Memory usage | Memory consumed during crawling and indexing. |
| Database size | Storage required by the indexed corpus. |

Benchmark reports should include machine specifications, corpus size, concurrency settings, and test conditions.

---

## Docker

**1. Build the image**

```bash
docker build -t pysearch .
```

**2. Run the container**

```bash
docker run -p 8000:8000 \
    -v pysearch-data:/data \
    pysearch
```

**3. Access the application** at <http://127.0.0.1:8000>.

The named volume persists data across container restarts, provided the application is configured to store its database in `/data`.

---

## Project Structure

```text
pysearch/
├── src/
│   └── pysearch/
│       ├── crawler.py       # Workers, frontier, politeness, retries
│       ├── fetcher.py       # HTTP fetching, redirects, DNS resolver
│       ├── security.py      # SSRF checks for hosts and URLs
│       ├── robots.py        # robots.txt cache and RFC 9309 handling
│       ├── parser.py        # HTML extraction and robots directives
│       ├── urls.py          # URL normalization
│       ├── tokenizer.py     # Tokenization, stopwords, stemming
│       ├── index.py         # SQLite inverted index
│       ├── evaluation.py    # Precision, Recall, MRR, NDCG
│       ├── search.py        # BM25 ranking and snippets
│       ├── api.py           # FastAPI application and UI
│       └── cli.py           # CLI commands
├── tests/
│   ├── test_crawler.py
│   ├── test_fetcher.py
│   ├── test_security.py
│   ├── test_robots.py
│   ├── test_index.py
│   └── test_search.py
├── examples/
│   └── judgments.example.json
├── Dockerfile
├── pyproject.toml
├── README.md
└── .gitignore
```

---

## Testing

PySearch includes an offline-ready test suite built from injectable fetchers, unit tests, and local HTTP server integration tests.

```bash
pytest -q
```

| Area | Coverage |
|------|----------|
| URL handling | Normalization and duplicate detection. |
| Security | SSRF protection and DNS validation. |
| Redirects | Redirect policy and validation. |
| robots.txt | Parsing, enforcement, and caching. |
| HTTP | Failures, retries, and response size limits. |
| Database | SQLite indexing, transactions, and duplicate handling. |
| Search | BM25 ranking and snippets. |
| Evaluation | Precision, Recall, MRR, and NDCG. |

Local HTTP server tests verify crawler behavior without depending on external websites.

---

## Limitations & Trade-offs

PySearch is a lightweight, single-node search engine, not a distributed web-scale platform. Current limitations:

| Area | Limitation |
|------|------------|
| Database scalability | SQLite may become a bottleneck under heavy concurrent indexing. |
| Search relevance | Ranking quality depends on corpus quality and human relevance judgments. |
| Language processing | Lightweight stemming does not provide full linguistic analysis. |
| JavaScript rendering | Not supported unless rendered HTML is supplied to the parser. |
| Distributed processing | Distributed crawling and indexing are not implemented. |
| Semantic search | Ranking relies on lexical matching, not semantic understanding. |

These trade-offs keep the architecture simple and maintainable, and suitable for experimentation and small-to-medium search workloads.

---

## Changelog

### Version 0.2.1

- Enforced redirect policy (same-site and `robots.txt`) before requesting each redirect hop, via a validator callback.
- Flagged responses exceeding `max_bytes` as `too_large` and skipped them instead of indexing truncated data.
- Read response streams chunk by chunk, since `StreamReader.read(n)` can return fewer than `n` bytes.
- Made `Crawler` instances reusable across runs with fresh stats, frontier, and `robots.txt` cache.
- Prevented concurrent or overlapping runs on the same crawler instance.
- Capped indexed text at 100,000 characters.
- Added `pysearch eval`.
- Added local HTTP server integration tests for redirects, caching, `robots.txt` failures, and size limits.
- Added `examples/judgments.example.json`.

### Version 0.2.0

- Added SSRF protection, pre-hop redirect checks, and DNS rebinding defenses.
- Wrapped URL re-indexing in a single transaction.
- Removed previously indexed records on `noindex`, HTTP 404, and HTTP 410.
- Changed `robots.txt` 5xx, 429, and network error handling from allow-all to temporary disallow-all.
- Raised `ValueError` on invalid configuration values.
- Updated snippets to match by stem and highlight matches using safe DOM rendering in the UI.
- Added retries with exponential backoff.
- Added `www.`-insensitive same-site matching.

---

## Roadmap

### Search
- [ ] Hybrid BM25 and vector search
- [ ] Semantic query understanding
- [ ] Phrase queries using term positions
- [ ] Field-weighted ranking (H1, H2, meta description, URL)
- [ ] Query autocomplete and suggestions
- [ ] Search result deduplication
- [ ] Improved relevance evaluation

### Crawler
- [ ] `sitemap.xml` discovery
- [ ] Incremental crawling using `ETag` and `Last-Modified`
- [ ] JavaScript-rendered page support
- [ ] Improved canonical URL detection
- [ ] Configurable crawl scheduling

### Infrastructure
- [ ] Redis-backed distributed frontier
- [ ] Distributed crawling workers
- [ ] Search index backup and restoration
- [ ] Performance monitoring and metrics
- [ ] Configurable database backend

---

## Contributing

Contributions, bug reports, and feature suggestions are welcome.

### Development Setup

```bash
git clone https://github.com/YOUR_USERNAME/pysearch.git
cd pysearch
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

### Run Tests

```bash
pytest -q
```

### Guidelines

- Keep changes focused and maintainable.
- Add tests for new functionality.
- Preserve existing SSRF protections.
- Ensure crawler behavior respects `robots.txt`.
- Avoid introducing unnecessary dependencies.
- Run the complete test suite before submitting a pull request.

For significant changes, please open an issue first to discuss the proposed implementation.

---

## License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Built with Python, asyncio, aiohttp, SQLite, and FastAPI.
</p>
