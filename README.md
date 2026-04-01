# Cryptocurrency Data Platform — Architecture Documentation

*arc42 Version 9.0-EN*

# Introduction and Goals

## Requirements Overview

The platform provides historical cryptocurrency market data to end-user clients. It aggregates data from multiple external providers, performs calculations, and exposes a unified API.

Core functional requirements:
- Fetch historical cryptocurrency market data from external providers (CoinDesk, CoinAPI.io, CryptoAPIs)
- Aggregate and process data from multiple sources into a consistent model
- Expose a unified REST API consumed by Laptop and Smartphone clients
- Cache fetched historical data to avoid redundant API calls (see [ADR-0001](ADR/ADR-0001-caching-of-fetched-data.md))

## Quality Goals

| Priority | Quality Goal | Motivation |
|----------|-------------|------------|
| 1 | Cost efficiency | External APIs charge per call; historical data is immutable and must not be re-fetched |
| 2 | Performance | Frontend clients expect responsive data access |
| 3 | Extensibility | Python backend chosen to allow future AI/ML model integration |

## Stakeholders

| Role/Name | Expectations |
|-----------|-------------|
| Marcel (Software Engineer) | Clean, maintainable architecture; clear technical decisions |
| Fabian (Domain Expert) | Correct handling of cryptocurrency domain logic; business requirements respected |

# Architecture Constraints

- The backend is implemented in Python to allow future extensibility with AI models.
- Historical cryptocurrency market data is the primary data type; live/streaming data is out of scope.
- The system depends on three external data providers with rate limits and per-call pricing: CoinDesk, CoinAPI.io, and CryptoAPIs.

# Context and Scope

## Business Context

The platform aggregates historical cryptocurrency market data from multiple external sources and serves it to end-user clients on Laptop and Smartphone.

![Architecture Overview](architecture.svg)

**External interfaces:**

| External System | Direction | Description |
|----------------|-----------|-------------|
| CoinDesk | Backend → CoinDesk | Provides historical cryptocurrency market data |
| CoinAPI.io | Backend → CoinAPI.io | Provides historical cryptocurrency market data |
| CryptoAPIs | Backend → CryptoAPIs | Provides historical cryptocurrency market data |
| Laptop Client | Laptop → Backend | Consumes the unified REST API |
| Smartphone Client | Smartphone → Backend | Consumes the unified REST API |

## Technical Context

Frontend clients communicate with the Backend over REST/HTTP. The Backend reaches external services over the public Internet via HTTPS.

| Channel | Protocol | Description |
|---------|----------|-------------|
| Frontend → Backend | REST/HTTP | Clients request cryptocurrency data from the backend |
| Backend → External Services | HTTPS (via Internet) | Backend fetches historical data from CoinDesk, CoinAPI.io, CryptoAPIs |

# Solution Strategy

| Goal | Approach |
|------|---------|
| Avoid redundant external API calls | Persist fetched historical data in a database (ADR-0001) |
| Unified data model | Backend aggregates data from multiple providers and exposes one REST API |
| Extensibility | Python backend allows future integration of AI/ML models |

# Building Block View

## Whitebox Overall System

![Architecture Overview](architecture.svg)

The system comprises three groups — **Frontend**, **Backend**, and **External Services** — connected via the Internet.

| Building Block | Responsibility |
|---------------|----------------|
| Frontend (Laptop, Smartphone) | End-user clients; consume the Backend REST API |
| Backend | Fetches, aggregates, calculates, caches, and serves cryptocurrency data |
| External Services | Third-party providers of historical cryptocurrency market data |

### Frontend

End-user clients (Laptop and Smartphone) that request historical cryptocurrency data via the Backend's REST API. Read-only consumers with no write access.

**Interface:** REST API exposed by the Backend (HTTP).

### Backend

Central Python service responsible for:
- Fetching historical data from external cryptocurrency APIs
- Aggregating data from multiple providers into a unified model
- Performing calculations on the aggregated data
- Caching fetched data in a persistent database to avoid redundant requests
- Serving a unified REST API to frontend clients

**Interface (inbound):** REST API consumed by Frontend clients.
**Interface (outbound):** HTTPS requests to CoinDesk, CoinAPI.io, and CryptoAPIs via the Internet.

### External Services

Three third-party providers of historical cryptocurrency market data:

| Service | Notes |
|---------|-------|
| CoinDesk | Historical market data; rate limits apply |
| CoinAPI.io | Historical market data; per-call pricing |
| CryptoAPIs | Historical market data; per-call pricing |

All are accessed by the Backend via the public Internet.

## Level 2

*To be elaborated as the backend implementation matures.*

# Runtime View

## Frontend Data Request

1. A Frontend client (Laptop or Smartphone) sends a REST request to the Backend for historical cryptocurrency data.
2. The Backend checks its persistent cache.
   - **Cache hit:** Returns the cached data directly to the client.
   - **Cache miss:** Fetches the data from the relevant external service(s) via the Internet, stores it in the cache, then returns it to the client.

*Detailed runtime diagrams to be added.*

# Deployment View

## Infrastructure Level 1

*Deployment topology to be defined. The Backend and its persistent database run as a single deployable unit; specifics (cloud provider, containerization, etc.) are TBD.*

| Component | Deployment |
|-----------|-----------|
| Frontend (Laptop) | End-user device |
| Frontend (Smartphone) | End-user device |
| Backend | TBD |
| Persistent Cache/Database | Co-located with Backend (TBD) |

# Cross-cutting Concepts

## Data Caching

Historical cryptocurrency data is immutable once a time period has passed. The Backend caches all fetched data in a persistent database so that the same data point is never requested from an external service twice. See [ADR-0001](ADR/ADR-0001-caching-of-fetched-data.md).

## External API Constraints

All three external services impose rate limits and/or charge per API call. The Backend must respect these constraints and minimize unnecessary outbound requests.

# Architecture Decisions

See the `ADR/` directory for all Architecture Decision Records.

| ADR | Title | Status |
|-----|-------|--------|
| [ADR-0001](ADR/ADR-0001-caching-of-fetched-data.md) | Cache Data Fetched from External Services | proposed |

# Quality Requirements

## Quality Requirements Overview

| Quality Goal | Description |
|-------------|-------------|
| Cost efficiency | Minimize external API calls by caching immutable historical data |
| Performance | Frontend clients receive fast responses, especially for cached data |
| Extensibility | Python backend can be extended with AI/ML models in the future |
| Reliability | System handles rate-limit responses from external services gracefully |

## Quality Scenarios

*To be elaborated.*

# Risks and Technical Debts

| Risk / Debt | Description | Mitigation |
|-------------|-------------|-----------|
| External service dependency | The system depends on three external APIs; if any becomes unavailable or changes its schema, data gaps may occur | Consider fallback logic or multi-source redundancy |
| Database schema migrations | As the cache schema evolves, a migration strategy is needed | Plan migrations before any breaking schema changes |
| Rate limit handling | External services may throttle the Backend if limits are exceeded | Implement per-service rate limiting and exponential back-off |

# Glossary

| Term | Definition |
|------|-----------|
| Historical market data | Cryptocurrency price and market statistics for past time periods; immutable once the period has passed |
| REST API | Representational State Transfer API; the HTTP interface between Frontend clients and the Backend |
| Rate limit | A cap on the number of API calls allowed per unit of time, imposed by external services |
| CoinDesk | External provider of historical cryptocurrency market data |
| CoinAPI.io | External provider of historical cryptocurrency market data |
| CryptoAPIs | External provider of historical cryptocurrency market data |
| ADR | Architecture Decision Record; a document capturing a significant architectural decision |
| MADR | Markdown Architectural Decision Records; the ADR format used in this project |
