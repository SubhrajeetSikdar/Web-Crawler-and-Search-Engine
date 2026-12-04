🔎 PySearch

<p align="center">
<img src="https://img.shields.io/badge/Python-3.11%2B-blue?logo=python" alt="Python">
<img src="https://img.shields.io/badge/FastAPI-Async-green?logo=fastapi" alt="FastAPI">
<img src="https://img.shields.io/badge/Database-SQLite-blue?logo=sqlite" alt="SQLite">
<img src="https://img.shields.io/badge/Tests-Pytest-orange?logo=pytest" alt="Pytest">
<img src="https://img.shields.io/badge/Status-Active-success" alt="Project Status">
</p>

PySearch is an asynchronous web crawler and full-text search engine written from scratch in Python. It crawls websites politely, builds a transactional inverted index in SQLite, and ranks search results using Okapi BM25.

It combines asynchronous crawling, network security, persistent indexing, and information retrieval in one lightweight application accessible through a CLI, FastAPI JSON API, and a web interface.

📑 Table of Contents
Features
Demo
Architecture & Data Flow
Design Principles
Quick Start
Configuration
CLI Usage
API Endpoints
Search Engine Internals
Security & SSRF Protection
robots.txt Handling (RFC 9309)
Ranking & Search Quality
Performance & Scalability
Docker
Project Layout
Testing
Limitations & Trade-offs
Changelog
Roadmap
Contributing
License
🚀 Features
⚡ Asynchronous Web Crawling
Async crawler using asyncio and aiohttp.
Worker pool with a breadth-first URL frontier.
Configurable maximum pages, crawl depth, and concurrency.
URL normalization and duplicate detection.
Automatic link extraction and discovery.
🤝 Polite Crawling
robots.txt support following RFC 9309.
Disallow and Crawl-delay handling.
Per-host rate limiting.
Configurable request timeouts.
Retry mechanism with exponential backoff.
Response size limits.
🛡️ Security & SSRF Protection
Blocks localhost, .local, and .internal hostnames.
Blocks loopback, RFC 1918 private, link-local, CGNAT, and multicast addresses.
Blocks IPv4-mapped IPv6 and alternative numeric IP encodings.
Custom DNS resolver to defend against DNS rebinding.
Environment proxies disabled using trust_env=False.
Manual redirect handling with pre-request validation.
Same-site redirect restrictions, ignoring www. differences.
Target robots.txt validation before each redirect request.
💾 Transactional Search Index
SQLite inverted index using WAL mode.
Exact duplicate detection.
Transaction-safe document re-indexing.
Automatic stale-entry removal on noindex, 404, and 410.
Consistent document lengths and term postings.
Indexed text capped at 100,000 characters.
🔍 Search & Ranking
Okapi BM25 ranking.
Title boosting (3x).
Full-query-match bonus (1.25x).
Stopword removal and lightweight stemming.
Stem-aware highlighted snippets.
Configurable result limits and pagination.
📊 Search Quality Evaluation
Precision@k.
Recall@k.
Mean Reciprocal Rank (MRR).
Normalized Discounted Cumulative Gain (NDCG@k).
Per-query evaluation reports.
🧰 Developer Experience
Command-line interface.
FastAPI JSON API.
Lightweight browser-based search interface.
Interactive OpenAPI documentation.
Offline-ready test suite.
Docker support.
🖥️ Demo

PySearch provides three ways to interact with the search engine.

Interface	Description
CLI	Crawl websites, search documents, and inspect index statistics.
REST API	Access ranked search results through HTTP endpoints.
Web UI	Search indexed content through a browser interface.
Example Search
bash
pysearch search "async programming in python"

Example API Request
bash
curl "http://127.0.0.1:8000/search?q=python&limit=5"

Application URLs

Once the server is running:

Resource	URL
Web Interface	http://127.0.0.1:8000
API Documentation	http://127.0.0.1:8000/docs
Health Check	http://127.0.0.1:8000/health
🏗️ Architecture & Data Flow
Crawl, Index & Query Flow
mermaid
flowchart LR
    Seeds([Seed URLs]) --> Frontier[(URL Frontier)]
    Frontier --> Workers[Async Workers]
    Workers --> Robots[robots.txt Cache]
    Workers --> Fetcher[HTTP Fetcher + DNS Guard]
    Fetcher --> Parser[HTML Parser]
    Parser -->|Normalized Links| Frontier
    Parser -->|Title + Text| Index[(SQLite WAL Index)]

    Query([Search Query]) --> Engine[BM25 Engine]
    Index --> Engine
    Engine --> CLI[CLI]
    Engine --> API[FastAPI + UI]

Pre-Request Redirect & SSRF Guard
mermaid
flowchart TD
    Req[Target URL / Redirect Hop] --> HopCap{Redirect Hops <= 5?}
    HopCap -- No --> Block[Reject / Abort Hop]
    HopCap -- Yes --> Addr[Public IP Check & Custom DNS]
    Addr -- Private / Rebound --> Block
    Addr -- Public IP --> Policy[Same-Site Rule & robots.txt]
    Policy -- Disallowed --> Block
    Policy -- Allowed --> Fetch[Send HTTP Request]

System Components
Component	Responsibility
Crawler	Manages workers, frontier, politeness, depth, and page limits.
Fetcher	Handles HTTP requests, redirects, and DNS validation.
Robots	Parses and caches crawling rules.
Parser	Extracts titles, text, links, and robots directives.
Tokenizer	Handles tokenization, stopwords, and stemming.
Index	Maintains the persistent SQLite inverted index.
Search	Implements BM25 ranking and snippets.
Evaluation	Calculates search relevance metrics.
API	Provides FastAPI endpoints and web interface.
CLI	Provides command-line operations.
🧠 Design Principles

PySearch follows several engineering principles:

Security First: Treat every URL and redirect as untrusted input. Validate network destinations before making requests.
Polite Crawling: Respect website crawling policies, apply per-host rate limits, and avoid overwhelming remote servers.
Consistency: Use SQLite transactions to prevent partially updated or stale search index records.
Asynchronous I/O: Use asyncio and aiohttp to efficiently manage concurrent network operations.
Deterministic Testing: Support injected fetchers and local HTTP test servers to test crawler behavior without relying on external websites.
Lightweight Architecture: Avoid requiring Elasticsearch or other external search infrastructure.
Measurable Search Quality: Evaluate retrieval performance using standard information retrieval metrics.
⚙️ Quick Start
Requirements
Python 3.11+
pip
Git
1. Clone the Repository
bash
git clone https://github.com/YOUR_USERNAME/pysearch.git

cd pysearch

2. Create a Virtual Environment
bash
python -m venv .venv


Linux / macOS:

bash
source .venv/bin/activate


Windows:

powershell
.venv\Scripts\activate

3. Install Dependencies
bash
pip install -e ".[dev]"

4. Crawl a Website
bash
pysearch crawl https://docs.python.org/3/tutorial/ \
    --max-pages 50 \
    --max-depth 2

5. Search Indexed Documents
bash
pysearch search "list comprehension"

6. Start the Server
bash
pysearch serve


Open your browser:

text
http://127.0.0.1:8000

Note: Only crawl websites you are permitted to crawl. Configure a real contact URL in CrawlConfig.user_agent.
🔧 Configuration

PySearch provides configurable crawling and indexing behavior.

Important configuration options include:

Setting	Description
concurrency	Maximum number of concurrent crawler workers.
max_pages	Maximum number of pages to crawl.
max_depth	Maximum link traversal depth.
max_bytes	Maximum response size accepted.
timeout	HTTP request timeout.
user_agent	Custom crawler identification.
allow_private	Development-only private network override.
retry_count	Maximum retry attempts.
crawl_delay	Per-host crawling delay.

Configuration values are validated to prevent invalid crawler configurations.

See the CrawlConfig implementation for supported defaults and additional options.

💻 CLI Usage

PySearch provides a command-line interface for managing crawling, searching, and index statistics.

Crawl
bash
pysearch crawl https://example.com \
    --max-pages 100 \
    --max-depth 3

Search
bash
pysearch search "machine learning"

Statistics
bash
pysearch stats

Start API and Web UI
bash
pysearch serve

Evaluate Search Quality
bash
pysearch eval my_judgments.json --k 10 --per-query

🌐 API Endpoints

PySearch exposes a lightweight REST API using FastAPI.

Endpoint	Description
GET /search?q=...&limit=10&offset=0	Ranked BM25 results with highlighted snippets.
GET /stats	Indexed document count, distinct terms, and average document length.
GET /health	Service liveness check.
GET /docs	Interactive OpenAPI documentation.
Example Search Request
bash
curl "http://127.0.0.1:8000/search?q=python&limit=10&offset=0"

Example Statistics Request
bash
curl "http://127.0.0.1:8000/stats"

Example Health Check
bash
curl "http://127.0.0.1:8000/health"

🔎 Search Engine Internals

PySearch implements a traditional information retrieval pipeline using an inverted index and BM25 scoring.

Indexing Pipeline
Extract page title and visible text from HTML.
Normalize and tokenize extracted content.
Remove common stopwords.
Apply lightweight stemming.
Generate term-frequency postings.
Store document metadata and postings in SQLite.
Maintain document statistics for BM25 scoring.
Query Pipeline
Normalize the incoming search query.
Tokenize and stem query terms.
Retrieve matching documents from the inverted index.
Calculate BM25 relevance scores.
Apply title and full-query-match boosts.
Generate highlighted text snippets.
Return results ordered by relevance.
Why BM25?

BM25 provides a strong balance between term frequency, inverse document frequency, and document length normalization.

Unlike simple keyword matching, it reduces the influence of repeated terms and accounts for differences in document length.

🛡️ Security & SSRF Protection

Because the crawler fetches arbitrary URLs, all network targets are treated as untrusted.

Address Filtering

Rejects:

Loopback addresses.
RFC 1918 private addresses.
Link-local addresses (169.254.169.254).
Carrier-grade NAT (CGNAT).
Multicast addresses.
IPv4-mapped IPv6 addresses.
localhost, .local, and .internal hostnames.
Alternative numeric IP encodings such as 2130706433 and 0x7f.0.0.1.
Pre-Request Redirect Policy

Redirects are followed manually up to a maximum of five hops.

Before each hop is issued, a validator callback verifies:

Resolved IP address.
Public address eligibility.
Same-site boundary, ignoring www. differences.
Target robots.txt permissions.

Any validation failure stops the request before contacting the target.

DNS Rebinding & Proxy Isolation
Custom DNS resolver discards non-public answers.
Environment proxies are disabled using aiohttp's trust_env=False.
Redirect destinations are independently validated.
Local Development Override

Pass --allow-private only when crawling a local development server.

Warning: Never expose this flag on a service accepting untrusted external crawl requests.
🤖 robots.txt Handling (RFC 9309)

PySearch implements robots.txt handling with explicit failure policies.

robots.txt Response	Behavior
200	Rules (Disallow, Crawl-delay) are parsed and enforced; cached for 24 hours.
4xx (missing)	All paths allowed.
5xx, 429, or network error	Treated as disallow-all; re-checked after 5 minutes.

This approach helps prevent unnecessary requests to websites experiencing temporary failures.

📈 Ranking & Search Quality
BM25 Scoring

For each query term 
𝑡
, the document score is computed as:

score
(
𝐷
,
𝑄
)
=
∑
𝑡
∈
𝑄
idf
(
𝑡
)
⋅
tf
⋅
(
𝑘
1
+
1
)
tf
+
𝑘
1
(
1
−
𝑏
+
𝑏
⋅
∣
𝐷
∣
avgdl
)
Parameters
Parameter	Value	Description
k1	1.5	Term frequency saturation.
b	0.75	Document length normalization.
Title boost	3x	Title tokens contribute more toward term frequency.
Full-match bonus	1.25x	Applied when documents match every query term.
Relevance Evaluation

Unit tests verify correctness, not retrieval relevance.

Create a judgments JSON file mapping queries to expected URLs or graded relevance scores ({url: grade}).

Example:

json
{
  "python tutorial": {
    "https://docs.python.org/3/tutorial/": 3,
    "https://example.com/python-guide": 2
  },
  "async programming": {
    "https://example.com/async-python": 3
  }
}


Run evaluation:

bash
pysearch eval my_judgments.json --k 10 --per-query


Example output:

text
queries=120
P@10=0.412
R@10=0.780
MRR=0.655
NDCG@10=0.701
latency=1.8 ms

Note: The values above are illustrative, not measured PySearch benchmark results.

Re-run pysearch eval after ranking changes such as stemming, field weights, and hybrid search.

For meaningful evaluation, use a human-labeled dataset of 100+ queries.

⚡ Performance & Scalability

PySearch is designed as a lightweight search engine with asynchronous crawling and persistent indexing.

Its architecture focuses on:

Concurrent HTTP fetching using asynchronous workers.
Efficient URL frontier management.
Persistent SQLite indexing with WAL mode.
Transaction-safe document updates.
Inverted-index-based retrieval.
BM25 ranking instead of scanning every document.
Bounded response sizes and indexed document lengths.
Benchmarking

For meaningful performance measurements, evaluate:

Metric	What It Measures
Crawl throughput	Pages processed per second.
Fetch latency	Average HTTP request duration.
Indexing throughput	Documents indexed per second.
Search latency	Time required to retrieve ranked results.
Memory usage	Memory consumed during crawling and indexing.
Database size	Storage required by the indexed corpus.

Benchmark results should include machine specifications, corpus size, concurrency settings, and test conditions.

🐳 Docker
Build the Docker Image
bash
docker build -t pysearch .

Run the Container
bash
docker run -p 8000:8000 \
    -v pysearch-data:/data \
    pysearch

Access the Application
text
http://127.0.0.1:8000


The named Docker volume allows persistent data storage across container restarts, provided the application is configured to store its database in /data.

📁 Project Layout
text
pysearch/
│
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
│
├── tests/
│   ├── test_crawler.py
│   ├── test_fetcher.py
│   ├── test_security.py
│   ├── test_robots.py
│   ├── test_index.py
│   └── test_search.py
│
├── examples/
│   └── judgments.example.json
│
├── Dockerfile
├── pyproject.toml
├── README.md
└── .gitignore

The layout above is illustrative. Keep the entries that match your actual repository.
🧪 Testing

PySearch includes an offline-ready test suite using an injectable Fetcher, unit tests, crawler tests, and local HTTP server integration tests.

Run the Complete Test Suite
bash
pytest -q

Testing Coverage
URL normalization.
SSRF protection.
DNS validation.
Redirect handling.
robots.txt parsing and caching.
HTTP failures and retries.
Response size limits.
SQLite indexing and transactions.
Duplicate document handling.
BM25 ranking and snippets.
Search evaluation metrics.

Local HTTP server tests help verify crawler behavior without depending on external websites.

⚖️ Limitations & Trade-offs

PySearch is designed as a lightweight, single-node search engine rather than a distributed web-scale search platform.

Current limitations include:

SQLite may become a bottleneck under heavy concurrent indexing workloads.
Search relevance depends on corpus quality and human relevance judgments.
Lightweight stemming does not provide full linguistic analysis.
JavaScript-rendered content is not currently supported unless rendered HTML is supplied to the parser.
Distributed crawling and indexing are not currently implemented.
Search ranking currently relies on lexical matching rather than semantic understanding.

These trade-offs keep the architecture simple, maintainable, and suitable for experimentation and small-to-medium search workloads.

📝 Changelog
Version 0.2.1
Enforced redirect policy (same-site, robots.txt) before requesting each redirect hop via a validator callback.
Flagged responses exceeding max_bytes as too_large and skipped them instead of indexing truncated data.
Read response streams chunk-by-chunk since StreamReader.read(n) can return fewer than n bytes.
Made Crawler instances reusable across runs with fresh stats, frontier, and robots.txt cache.
Prevented concurrent or overlapping runs on the same crawler instance.
Capped indexed text at 100,000 characters.
Added pysearch eval.
Added local HTTP server integration tests for redirects, caching, robots.txt failures, and size limits.
Added examples/judgments.example.json.
Version 0.2.0
Added SSRF protection, pre-hop redirect checks, and DNS rebinding defenses.
Wrapped URL re-indexing in a single transaction.
Removed previously indexed records on noindex, 404, and 410.
Updated robots.txt 5xx / 429 / network error handling from allow-all to temporary disallow-all.
Raised ValueError on invalid configuration values.
Updated snippets to match by stem and highlight matches using safe DOM rendering in the UI.
Added retries with exponential backoff.
Added www.-insensitive same-site matching.
🗺️ Roadmap
Search Improvements
Hybrid BM25 and vector search.
Semantic query understanding.
Phrase queries using term positions.
Field-weighted ranking (h1, h2, meta description, URL).
Query autocomplete and suggestions.
Search result deduplication.
Improved relevance evaluation.
Crawler Improvements
sitemap.xml discovery.
Incremental crawling using ETag and Last-Modified.
JavaScript-rendered page support.
Improved canonical URL detection.
Configurable crawl scheduling.
Infrastructure
Redis-backed distributed frontier.
Distributed crawling workers.
Search index backup and restoration.
Performance monitoring and metrics.
Configurable database backend.
🤝 Contributing

Contributions, bug reports, and feature suggestions are welcome!

Development Setup
bash
git clone https://github.com/YOUR_USERNAME/pysearch.git

cd pysearch

python -m venv .venv

source .venv/bin/activate

pip install -e ".[dev]"

Run Tests
bash
pytest -q

Contribution Guidelines
Keep changes focused and maintainable.
Add tests for new functionality.
Preserve existing SSRF protections.
Ensure crawler behavior respects robots.txt.
Avoid introducing unnecessary dependencies.
Run the complete test suite before submitting a pull request.

For significant changes, consider opening an issue first to discuss the proposed implementation.

📄 License

This project is distributed under the MIT License.

See the LICENSE file for details.

<p align="center">
<b>Built with Python, asyncio, aiohttp, SQLite, and FastAPI.</b>
<br>
Made with ❤️ for search engines and open-source development.
</p>
