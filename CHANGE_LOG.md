# Change Log

Formal record of decisions made or revised after Phase 1 (Conception), as defined in the Phase 1
report: any change to an approved requirement, design decision or technology is logged here as a
Change Request (CR). Smaller deviations from the Phase 1 plan that did not change a requirement's
intent are listed separately below.

Requirement IDs (FR-xx, NFR-xx) refer to the Phase 1 report.

## Change Requests

### CR-01 – Market data provider: Twelve Data replaced by Upstox

| | |
|---|---|
| Affects | FR-18 (retrieve current market prices); technology stack |
| Phase 1 decision | Twelve Data API for market prices |
| Change | Upstox Market Quote API, looked up by ISIN, NSE price preferred, else BSE |
| Reason | The available Twelve Data plan returned `not_entitled` for NSE/BSE listings, so Indian holdings could not be priced |
| Impact | Twelve Data integration removed; migration `0007_upstox_price_cache` replaces the symbol and price caches with an ISIN-keyed price cache; optional `UPSTOX_ANALYTICS_TOKEN` setting |
| Implemented | Module 6 first used Twelve Data (commit `8eddf29`, 2 Oct 2026); replaced in commit `edecc1c` (18 Oct 2026) |

### CR-02 – CSV statement import deferred to future scope

| | |
|---|---|
| Affects | FR-06 (upload CSV/XLSX transaction file) |
| Phase 1 decision | Accept CSV and XLSX uploads |
| Change | Only `.xlsx` statements are accepted in v1; CSV import moves to future scope |
| Reason | The supported broker exports (Zerodha equity holdings, Groww equity holdings, Groww mutual fund order history) are all `.xlsx` |
| Impact | Upload endpoint accepts `.xlsx` only (other files are rejected with HTTP 415); README lists CSV import under future scope |
| Implemented | From Module 3 onwards (2 Oct 2026) |

### CR-03 – Scope limited to Indian brokers and exchanges

| | |
|---|---|
| Affects | FR-07, FR-18; project scope |
| Phase 1 decision | Broker-independent design without a market restriction |
| Change | v1 supports Indian brokers (Zerodha, Groww) and Indian exchanges (NSE, BSE) only; global exchanges move to future scope |
| Reason | Follows from CR-01: the price provider that could serve the target users covers Indian listings |
| Impact | Holdings are priced from NSE/BSE only; a reporting currency other than INR is still supported through Frankfurter exchange rates |
| Implemented | Commit `edecc1c` (18 Oct 2026) |

## Other deviations from the Phase 1 plan

| ID | Area | Phase 1 plan | As implemented | Reason |
|---|---|---|---|---|
| D-01 | Import model (FR-06, FR-08, FR-10, FR-14, FR-17) | Import broker transactions and derive positions | Import each broker's holdings statement as a snapshot; positions are not reconstructed from trades. Groww mutual funds are the exception: Groww exports only an order history, which is aggregated into units and a weighted average purchase price | Holdings statements are what the brokers export for equities and carry the broker's own positions |
| D-02 | Duplicate imports (FR-10) | Reject overlapping uploads | A snapshot is identified by user, broker, asset class and statement date: re-importing the same statement replaces it, a newer one becomes current, an older one is kept as history | Follows from D-01 |
| D-03 | Historical FX pinning (FR-20) | Pin the rate of each transaction date at import | Rates are pinned to each holding's cost dates: the statement date for equities, each purchase date for mutual funds | Follows from D-01 |
| D-04 | Frontend styling | Bootstrap | Plain CSS | The interface needed no component library |
| D-05 | File processing | Pandas and OpenPyXL | OpenPyXL only | Statements are read cell by cell; Pandas was not needed |
| D-06 | Release plan | GitHub releases v0.1.0 to v0.2.9 per milestone, then v1.0.0 | Tag `v0.3.0` (feature-complete before deployment) and release `v1.0.0` (deployed version) | Milestone releases were not published during development |
