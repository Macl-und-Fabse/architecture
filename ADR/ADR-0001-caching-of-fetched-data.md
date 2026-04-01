---
status: proposed
date: 2026-04-01
decision-makers: Marcel
consulted: Fabian
---

# Cache Data Fetched from External Services

## Context and Problem Statement

The backend fetches historical cryptocurrency data from external services (CoinDesk, CoinAPI.io, CryptoAPIs) to aggregate, calculate, and expose it via a unified REST API to the frontends. These external services impose rate limits and charge per API call. Since historical data is immutable — past prices and market data can never change — repeated fetches for the same data points are wasteful. How should the backend avoid redundant requests to external services?

## Decision Drivers

* Reduce API costs by avoiding repeated fetches of the same historical data
* Avoid hitting rate limits imposed by external services
* Improve response times for the frontend clients (Laptop, Smartphone)
* Historical cryptocurrency data is immutable once a time period has passed

## Considered Options

* Cache fetched data in a persistent database
* Cache fetched data in memory only (process-local)
* No caching — always fetch live from external services

## Decision Outcome

Chosen option: "Cache fetched data in a persistent database", because it is the only option that survives backend restarts and avoids re-fetching already known historical data across sessions.

### Consequences

* Good, because API costs are reduced — already-fetched historical data is never requested again from external services.
* Good, because rate limiting is avoided for data points that have been cached previously.
* Good, because response latency for the frontends improves once data is in the cache.
* Bad, because a database must be provisioned and deployed as an additional infrastructure component, increasing operational complexity.
* Bad, because a cache invalidation or migration strategy is needed if the schema of stored data changes.

## Pros and Cons of the Options

### Cache fetched data in a persistent database

Store fetched data points in a database (e.g., SQLite for simplicity, PostgreSQL for production scale) keyed by service, asset, and time period.

* Good, because the cache survives backend restarts and redeployments.
* Good, because historical data is written once and read many times — a perfect fit for this access pattern.
* Bad, because it introduces a new infrastructure dependency: a database must be deployed alongside the backend.

### Cache fetched data in memory only (process-local)

Keep a dict or similar in-process structure mapping (service, asset, time range) → data.

* Good, because no additional infrastructure is required.
* Neutral, because works well for short-lived or development deployments.
* Bad, because the cache is lost on every backend restart, negating cost and rate-limit savings over time.

### No caching — always fetch live from external services

* Good, because simplest implementation with no extra components.
* Bad, because every request re-fetches data that cannot have changed, wasting API quota and incurring costs.
* Bad, because rate limits will be hit when the system processes larger historical ranges.
