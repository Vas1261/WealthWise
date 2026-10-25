# Testing

WealthWise is verified in two ways: automated test suites that run from the command line, and the
manual test cases TC-01 to TC-06 defined in the Phase 1 report. Requirement IDs refer to that report.

## Automated tests

```sh
cd backend
.venv/bin/pytest                     # backend suite, including the architecture rules
.venv/bin/lint-imports               # architecture contracts on their own

cd frontend
npm test                             # Vitest
npm run lint && npm run build        # oxlint, type check and production build
```

| Suite | Tool | What it covers |
|---|---|---|
| Backend | pytest | Domain rules, adapters, services, repositories, API endpoints, migrations, reports |
| Architecture | import-linter (also run inside pytest) | The business layer imports no framework, database or API client; each layer only uses the layers below it |
| Frontend | Vitest, Testing Library | Pages, API client, formatting and chart data |

Opt-in checks, skipped by default:

| Check | How to run | Needs |
|---|---|---|
| Live Upstox prices | `RUN_LIVE_UPSTOX=1 .venv/bin/pytest` | `UPSTOX_ANALYTICS_TOKEN` and network access |
| Live Frankfurter rates | `RUN_LIVE_FRANKFURTER=1 .venv/bin/pytest` | Network access |
| Performance (NFR-01, NFR-02) | `RUN_PERFORMANCE=1 .venv/bin/pytest -m performance -s tests/test_performance.py` | Nothing extra; prices and rates are in-memory stand-ins |
| Real broker files | Runs automatically when the private sample files are present | The git-ignored files in `sample_data/` |
| PostgreSQL | `TEST_DATABASE_URL=postgresql://user@host/empty_db .venv/bin/pytest` | An empty PostgreSQL database |

Last full run (22 October 2026, SQLite):

| Suite | Result |
|---|---|
| Backend | 973 passed, 35 skipped (the opt-in checks above) |
| Architecture | 2 contracts kept, 0 broken |
| Frontend | 115 passed in 11 files; lint and production build passed |
| NFR-01 | Dashboard data for 5,000 entries and 500 holdings: 0.67 s first view (target 3 s) |
| NFR-02 | 10,000-row import: 7.63 s Zerodha equity, 4.12 s Groww mutual fund orders (target 30 s) |

Timings depend on the machine.

## Manual test cases

The Phase 1 test cases were written before implementation and assumed transaction files. They are
restated here for the implemented design (holdings statements, `.xlsx` only; see
[CHANGE_LOG.md](CHANGE_LOG.md), CR-02 and D-01). Each case lists the automated test that checks the
same rule. Use synthetic files only; never commit real broker statements.

### TC-01 – Passwords are stored only as a hash (FR-02)

- Preconditions: no account exists for `test@example.com`.
- Steps: register with `test@example.com` / `TestPass123!`; inspect the `users` table.
- Expected: `password_hash` holds a bcrypt hash (`$2b$…`); the plain password appears nowhere.
- Automated: `test_auth.py::test_password_stored_as_bcrypt_hash`

### TC-02 – Two broker formats import into one schema (FR-07, FR-08)

- Preconditions: logged in; a Zerodha equity holdings statement and a Groww equity holdings statement (`.xlsx`).
- Steps: upload both on the Imports page; open the Portfolio page.
- Expected: both imports are recognised by content and show *Current*; holdings from both brokers appear with the same columns.
- Automated: `test_zerodha_equity_adapter.py`, `test_groww_equity_adapter.py`, `test_import_service.py`

### TC-03 – An invalid row is rejected, valid rows are kept (FR-09)

- Preconditions: logged in; a Zerodha equity statement with 10 holding rows, one of them with an invalid quantity.
- Steps: upload the file; read the import result.
- Expected: 9 rows imported, 1 row reported with its row number and the field at fault; the snapshot is stored with the 9 valid rows.
- Automated: `test_zerodha_equity_adapter.py::test_invalid_value_is_a_row_error_and_other_rows_still_parse`, `test_import_service.py::test_partially_failed_import_becomes_current_with_valid_rows`

### TC-04 – Weighted average purchase price (FR-14)

- Preconditions: logged in; a Groww mutual fund order history with two purchases of one scheme: 10 units at NAV 100 and 10 units at NAV 120.
- Steps: upload the file; open the Portfolio page.
- Expected: one holding of 20 units with an average buy price of 110 and an invested value of 2,200.
- Automated: `test_groww_mutual_fund_adapter.py::test_b_multiple_purchases_weighted_by_units`
- Equity holdings take the average price from the broker's statement, so this case uses mutual funds.

### TC-05 – A pinned historical rate is unaffected by later rate changes (FR-20)

- Preconditions: logged in; reporting currency set to EUR; an imported INR holding whose statement date is at least 30 days in the past.
- Steps: note the holding's cost at the pinned rate and the currency gain; refresh prices after the live INR/EUR rate has changed; view the portfolio again.
- Expected: the cost at the pinned rate is unchanged; only the current value, market gain and currency gain move with the live rate.
- Automated: `test_fx_pinning.py`, `test_portfolio_fx.py`

### TC-06 – Net worth equals portfolio value plus cash (FR-22)

- Preconditions: logged in; at least one priced holding and at least one income and one expense entry.
- Steps: note the portfolio value (priced holdings) and the cash position (income minus expenses); view net worth on the Dashboard.
- Expected: net worth equals the sum of the two noted values; mutual funds valued at cost are shown separately and are not included.
- Automated: `test_finance_api.py::test_net_worth_is_portfolio_plus_cash_in_inr`, `test_finance_api.py::test_net_worth_in_eur_with_fund_floor_kept_separate`
