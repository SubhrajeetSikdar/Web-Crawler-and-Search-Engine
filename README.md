🔎 PySearch

<p align="center">
<img src="https://img.shields.io/badge/Python-3.11%2B-blue?logo=python" alt="Python 3.11+">
<img src="https://img.shields.io/badge/FastAPI-Async-green?logo=fastapi" alt="FastAPI">
<img src="https://img.shields.io/badge/Database-SQLite-blue?logo=sqlite" alt="SQLite">
<img src="https://img.shields.io/badge/Tests-Pytest-orange?logo=pytest" alt="Pytest">
<img src="https://img.shields.io/badge/Status-Active-success" alt="Project Status">
<img src="https://img.shields.io/badge/License-MIT-yellow" alt="MIT License">
</p>

<p align="center">
<strong>A Lightweight Asynchronous Web Crawler & Full-Text Search Engine Built from Scratch in Python.</strong>
</p>

PySearch is an asynchronous web crawler and full-text search engine built using Python 3.11+, asyncio, aiohttp, SQLite, and FastAPI.

It crawls websites politely, extracts and indexes web content, and retrieves relevant documents using Okapi BM25 ranking.

The project combines asynchronous web crawling, network security, persistent indexing, and information retrieval into one lightweight application accessible through a CLI, REST API, and browser-based search interface.

📑 Table of Contents
✨ Features
🖥️ Demo
🏗️ Architecture
🧠 Design Principles
⚙️ Installation & Quick Start
🔧 Configuration
💻 CLI Usage
🌐 REST API
🔍 Search Engine Internals
🛡️ Security & SSRF Protection
🤖 robots.txt Compliance
📈 Ranking & Search Quality
⚡ Performance & Scalability
🐳 Docker
📁 Project Structure
🧪 Testing
⚖️ Limitations & Trade-offs
📝 Changelog
🗺️ Roadmap
🤝 Contributing
📄 License
✨ Features
⚡ 1. Asynchronous Web Crawling
Asynchronous crawling using asyncio and aiohttp.
Worker pool with a breadth-first URL frontier.
Configurable maximum pages, crawl depth, and concurrency.
Automatic link extraction and discovery.
URL normalization and duplicate detection.
Configurable request timeouts and response size limits.
🤝 2. Polite Crawling
robots.txt support following RFC 9309.
Disallow and Crawl-delay handling.
Per-host rate limiting.
Retry mechanism with exponential backoff.
Configurable crawler identification through a custom User-Agent.
🛡️ 3. Security & SSRF Protection
Blocks localhost, .local, and .internal hostnames.
Blocks private, loopback, link-local, CGNAT, and multicast addresses.
Detects IPv4-mapped IPv6 addresses.
Rejects alternative numeric IP encodings.
Custom DNS resolver to defend against DNS rebinding.
Environment proxies disabled using trust_env=False.
Manual redirect handling with pre-request validation.
Same-site redirect restrictions, ignoring www. differences.
Validates target robots.txt permissions before following redirects.
💾 4. Transactional Search Index
SQLite-based inverted index.
Write-Ahead Logging (WAL) mode.
Exact duplicate detection.
Transaction-safe document re-indexing.
Automatic stale-entry removal on noindex, HTTP 404, and HTTP 410.
Consistent document lengths and term postings.
Indexed text capped at 100,000 characters.
🔍 5. Search & Ranking
Okapi BM25 relevance ranking.
Title boosting (3x).
Full-query-match bonus (1.25x).
Stopword removal and lightweight stemming.
Stem-aware highlighted snippets.
Configurable result limits and pagination.
📊 6. Search Quality Evaluation

Supports standard information retrieval metrics:

Precision@k
Recall@k
Mean Reciprocal Rank (MRR)
Normalized Discounted Cumulative Gain (NDCG@k)
Per-query evaluation reports.
🧰 7. Developer Experience
Command-line interface.
FastAPI JSON REST API.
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
🏗️ Architecture

PySearch follows a modular architecture that separates crawling, fetching, parsing, indexing, ranking, and API responsibilities.

1. Crawl, Index & Query Flow
mermaid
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

2. Redirect & SSRF Validation Flow
mermaid
flowchart TD
    A[Target URL / Redirect Hop] --> B{Redirect Hops <= 5?}
    B -->|No| C[Reject Request]
    B -->|Yes| D[Public IP Validation]
    D -->|Private / Rebound| C
    D -->|Public IP| E[Same-Site Validation]
    E --> F[robots.txt Validation]
    F -->|Disallowed| C
    F -->|Allowed| G[Send HTTP Request]

3. System Components
Component	Responsibility
Crawler	Workers, frontier, politeness, retries, and crawl depth.
Fetcher	HTTP requests, redirects, and DNS validation.
Security	SSRF protection and network destination validation.
Robots	robots.txt parsing, enforcement, and caching.
Parser	HTML extraction, title, text, links, and robots directives.
URLs	URL normalization and canonicalization.
Tokenizer	Tokenization, stopwords, and stemming.
Index	SQLite inverted index and transactions.
Search	BM25 ranking and highlighted snippets.
Evaluation	Precision, Recall, MRR, and NDCG.
API	FastAPI application and browser interface.
CLI	Command-line operations.
🧠 Design Principles

PySearch is built around the following engineering principles:

Principle	Implementation
Security First	Treat every URL and redirect as untrusted input.
Polite Crawling	Respect robots.txt and apply per-host rate limits.
Consistency	Use SQLite transactions to prevent partially updated index records.
Asynchronous I/O	Use asyncio and aiohttp for concurrent network operations.
Deterministic Testing	Use injectable fetchers and local HTTP test servers.
Lightweight Architecture	Avoid requiring Elasticsearch or external search infrastructure.
Measurable Search Quality	Evaluate ranking using standard information retrieval metrics.
⚙️ Installation & Quick Start
Requirements
Python 3.11+
pip
Git
Step 1: Clone the Repository
bash
git clone https://github.com/YOUR_USERNAME/pysearch.git

cd pysearch

Step 2: Create a Virtual Environment
bash
python -m venv .venv


Linux / macOS

bash
source .venv/bin/activate


Windows

powershell
.venv\Scripts\activate

Step 3: Install Dependencies
bash
pip install -e ".[dev]"

Step 4: Crawl a Website
bash
pysearch crawl https://docs.python.org/3/tutorial/ \
    --max-pages 50 \
    --max-depth 2

Step 5: Search Indexed Documents
bash
pysearch search "list comprehension"

Step 6: Start the Server
bash
pysearch serve


Open your browser:

text
http://127.0.0.1:8000


Note: Only crawl websites you are permitted to crawl. Configure a real contact URL in CrawlConfig.user_agent.

🔧 Configuration

PySearch provides configurable crawling and indexing behavior through CrawlConfig.

Important Configuration Options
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

Refer to the CrawlConfig implementation for supported defaults and additional options.

💻 CLI Usage

PySearch provides a command-line interface for managing crawling, searching, indexing, and evaluation.

Crawl Websites
bash
pysearch crawl https://example.com \
    --max-pages 100 \
    --max-depth 3

Search Documents
bash
pysearch search "machine learning"

View Index Statistics
bash
pysearch stats

Start API & Web UI
bash
pysearch serve

Evaluate Search Quality
bash
pysearch eval my_judgments.json --k 10 --per-query

🌐 REST API

PySearch exposes a lightweight REST API using FastAPI.

Available Endpoints
Method	Endpoint	Description
GET	/search?q=...&limit=10&offset=0	Ranked BM25 search results with highlighted snippets.
GET	/stats	Indexed document count, distinct terms, and average document length.
GET	/health	Service liveness check.
GET	/docs	Interactive OpenAPI documentation.
Example: Search Request
bash
curl "http://127.0.0.1:8000/search?q=python&limit=10&offset=0"

Example: Statistics Request
bash
curl "http://127.0.0.1:8000/stats"

Example: Health Check
bash
curl "http://127.0.0.1:8000/health"

🔍 Search Engine Internals

PySearch implements a traditional information retrieval pipeline using an inverted index and BM25 scoring.

1. Indexing Pipeline
Extract page title and visible text from HTML.
Normalize and tokenize extracted content.
Remove common stopwords.
Apply lightweight stemming.
Generate term-frequency postings.
Store document metadata and postings in SQLite.
Maintain document statistics for BM25 scoring.
2. Query Pipeline
Normalize the incoming search query.
Tokenize and stem query terms.
Retrieve matching documents from the inverted index.
Calculate BM25 relevance scores.
Apply title and full-query-match boosts.
Generate highlighted text snippets.
Return results ordered by relevance.
3. Why BM25?

Okapi BM25 is a probabilistic information retrieval algorithm that provides a strong balance between:

Term frequency.
Inverse document frequency.
Document length normalization.

Unlike simple keyword matching, BM25 reduces the influence of repeated terms and accounts for differences in document length.

🛡️ Security & SSRF Protection

Because the crawler fetches arbitrary URLs, all network destinations are treated as untrusted input.

Address Filtering

PySearch rejects:

Loopback addresses.
RFC 1918 private addresses.
Link-local addresses, including cloud metadata address ranges.
Carrier-grade NAT (CGNAT).
Multicast addresses.
IPv4-mapped IPv6 addresses.
localhost, .local, and .internal hostnames.
Alternative numeric IP encodings.
Redirect Validation

Redirects are followed manually with a maximum of five hops.

Before each redirect request, PySearch validates:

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

The --allow-private option can be used when crawling a local development server.

Warning: Never expose this flag through a service accepting untrusted external crawl requests.

🤖 robots.txt Compliance

PySearch implements robots.txt handling following RFC 9309 with explicit failure policies.

Response Handling
robots.txt Response	Behavior
HTTP 200	Rules such as Disallow and Crawl-delay are parsed and enforced. Cached for 24 hours.
HTTP 4xx (missing)	All paths allowed.
HTTP 5xx	Treated as disallow-all; re-checked after 5 minutes.
HTTP 429	Treated as disallow-all; re-checked after 5 minutes.
Network Error	Treated as disallow-all; re-checked after 5 minutes.

This approach prevents unnecessary requests to websites experiencing temporary failures.

📈 Ranking & Search Quality
1. BM25 Scoring

For each query term 
𝑡
, the document score is computed as:

𝐵
𝑀
25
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
𝐼
𝐷
𝐹
(
𝑡
)
⋅
𝑡
𝑓
(
𝑡
,
𝐷
)
(
𝑘
1
+
1
)
𝑡
𝑓
(
𝑡
,
𝐷
)
+
𝑘
1
(
1
−
𝑏
+
𝑏
∣
𝐷
∣
𝑎
𝑣
𝑔
𝑑
𝑙
)

Where:

Parameter	Description

𝑡
𝑓
(
𝑡
,
𝐷
)
	Frequency of term 
𝑡
 in document 
𝐷
.
(	D

𝑎
𝑣
𝑔
𝑑
𝑙
	Average document length in the indexed corpus.

𝑘
1
	Term frequency saturation parameter.

𝑏
	Document length normalization parameter.

𝐼
𝐷
𝐹
(
𝑡
)
	Inverse document frequency of term 
𝑡
.
2. Ranking Parameters
Parameter	Value	Description
k1	1.5	Term frequency saturation.
b	0.75	Document length normalization.
Title Boost	3x	Title tokens contribute more toward term frequency.
Full-Match Bonus	1.25x	Applied when documents match every query term.
3. Relevance Evaluation

Unit tests verify correctness, but they do not necessarily measure search relevance.

PySearch supports relevance evaluation using human-labeled judgments.

Create a JSON file mapping queries to expected URLs and graded relevance scores.

Example: my_judgments.json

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


Run the evaluation:

bash
pysearch eval my_judgments.json --k 10 --per-query


Illustrative output:

text
queries=120
P@10=0.412
R@10=0.780
MRR=0.655
NDCG@10=0.701
latency=1.8 ms


These values are illustrative and are not measured PySearch benchmark results.

For meaningful evaluation, use a human-labeled dataset of 100+ queries.

Re-run the evaluation after ranking changes such as stemming, field weighting, and hybrid search.

⚡ Performance & Scalability

PySearch is designed as a lightweight single-node search engine with asynchronous crawling and persistent indexing.

Performance Considerations
Concurrent HTTP fetching using asynchronous workers.
Efficient URL frontier management.
Persistent SQLite indexing with WAL mode.
Transaction-safe document updates.
Inverted-index-based retrieval.
BM25 ranking instead of scanning every document.
Bounded response sizes and indexed document lengths.
Benchmarking Metrics

For meaningful performance measurements, evaluate:

Metric	What It Measures
Crawl Throughput	Pages processed per second.
Fetch Latency	Average HTTP request duration.
Indexing Throughput	Documents indexed per second.
Search Latency	Time required to retrieve ranked results.
Memory Usage	Memory consumed during crawling and indexing.
Database Size	Storage required by the indexed corpus.

Benchmark reports should include machine specifications, corpus size, concurrency settings, and test conditions.

🐳 Docker

PySearch supports Docker for containerized deployment.

1. Build the Docker Image
bash
docker build -t pysearch .

2. Run the Container
bash
docker run -p 8000:8000 \
    -v pysearch-data:/data \
    pysearch

3. Access the Application
text
http://127.0.0.1:8000


The named Docker volume allows persistent data storage across container restarts, provided the application is configured to store its database in /data.

📁 Project Structure

The following is the intended project organization:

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


Note: Keep the entries that match your actual repository structure.

🧪 Testing

PySearch includes an offline-ready test suite using injectable fetchers, unit tests, and local HTTP server integration tests.

Run the Complete Test Suite
bash
pytest -q

Testing Coverage
Area	Tests
URL Handling	URL normalization and duplicate detection.
Security	SSRF protection and DNS validation.
Redirects	Redirect policy and validation.
robots.txt	Parsing, enforcement, and caching.
HTTP	Failures, retries, and response size limits.
Database	SQLite indexing, transactions, and duplicate handling.
Search	BM25 ranking and snippets.
Evaluation	Precision, Recall, MRR, and NDCG.

Local HTTP server tests help verify crawler behavior without depending on external websites.

⚖️ Limitations & Trade-offs

PySearch is designed as a lightweight, single-node search engine rather than a distributed web-scale search platform.

Current limitations include:

Database scalability: SQLite may become a bottleneck under heavy concurrent indexing workloads.
Search relevance: Ranking quality depends on corpus quality and human relevance judgments.
Language processing: Lightweight stemming does not provide full linguistic analysis.
JavaScript rendering: JavaScript-rendered content is not currently supported unless rendered HTML is supplied to the parser.
Distributed processing: Distributed crawling and indexing are not currently implemented.
Semantic search: Search ranking currently relies on lexical matching rather than semantic understanding.

These trade-offs keep the architecture simple, maintainable, and suitable for experimentation and small-to-medium search workloads.

📝 Changelog
Version 0.2.1
Enforced redirect policy (same-site and robots.txt) before requesting each redirect hop through a validator callback.
Flagged responses exceeding max_bytes as too_large and skipped them instead of indexing truncated data.
Read response streams chunk-by-chunk because StreamReader.read(n) can return fewer than n bytes.
Made Crawler instances reusable across runs with fresh stats, frontier, and robots.txt cache.
Prevented concurrent or overlapping runs on the same crawler instance.
Capped indexed text at 100,000 characters.
Added pysearch eval.
Added local HTTP server integration tests for redirects, caching, robots.txt failures, and size limits.
Added examples/judgments.example.json.
Version 0.2.0
Added SSRF protection, pre-hop redirect checks, and DNS rebinding defenses.
Wrapped URL re-indexing in a single transaction.
Removed previously indexed records on noindex, HTTP 404, and HTTP 410.
Updated robots.txt 5xx, 429, and network error handling from allow-all to temporary disallow-all.
Raised ValueError on invalid configuration values.
Updated snippets to match by stem and highlight matches using safe DOM rendering in the UI.
Added retries with exponential backoff.
Added www.-insensitive same-site matching.
🗺️ Roadmap

The following improvements are planned for future releases.

🔍 Search Improvements
Hybrid BM25 and vector search.
Semantic query understanding.
Phrase queries using term positions.
Field-weighted ranking (H1, H2, meta description, URL).
Query autocomplete and suggestions.
Search result deduplication.
Improved relevance evaluation.
🕷️ Crawler Improvements
sitemap.xml discovery.
Incremental crawling using ETag and Last-Modified.
JavaScript-rendered page support.
Improved canonical URL detection.
Configurable crawl scheduling.
🏗️ Infrastructure Improvements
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
<strong>Built with Python, asyncio, aiohttp, SQLite, and FastAPI.</strong>
<br>
Made with ❤️ for search engines and open-source development.
</p>
