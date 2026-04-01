# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

This is the architecture documentation repository for a cryptocurrency data platform. The system consists of:

- **Frontend**: Laptop and Smartphone clients
- **Backend**: Python service that fetches data from external crypto APIs, aggregates it, performs calculations, and exposes a unified REST API to the frontends
- **External Services**: CoinDesk, CoinAPI.io, CryptoAPIs — all providing historical market data

The architecture diagram is maintained in `architecture.graphml` (yEd) and exported as `architecture.svg`.

## Team

- **Marcel** (Software Engineer) — technical implementation decisions
- **Fabian** (Domain Expert, "Fabi") — cryptocurrency domain and business decisions

## Architecture Decision Records (ADRs)

ADRs live in `ADR/` and follow the MADR format. When creating a new ADR:

- Use `ADR/templates/adr-template-bare.md` for a clean starting point
- Use `ADR/templates/adr-template.md` for the full template with inline guidance
- Name files `ADR-NNNN-short-title.md` (zero-padded to 4 digits, kebab-case)
- Set `decision-makers` to the relevant team members from the list above
- Valid statuses: `proposed`, `accepted`, `rejected`, `deprecated`, `superseded by ADR-NNN`

The `README.md` serves as the arc42 architecture documentation template — fill it in as the system matures.
