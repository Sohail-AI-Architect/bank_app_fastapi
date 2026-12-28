<div align="center">

# Bank API — FastAPI

**Explore authenticated transfers and exact balances through a local FastAPI banking simulation.**

[![CI](https://github.com/Sohail-AI-Architect/bank_app_fastapi/actions/workflows/ci.yml/badge.svg)](https://github.com/Sohail-AI-Architect/bank_app_fastapi/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.121.2-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Pydantic v2](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[Overview](#overview) · [Architecture](#architecture) · [API Reference](#api-reference) · [Quick Start](#quick-start) · [Quality Gates](#quality-gates) · [Limitations and Roadmap](#limitations-and-roadmap)

</div>

---

## What to try

Open the local interactive docs, authenticate with a sample account and transfer a small amount. Check both balances, then test an overdraft. State is process-local and temporary.

[Inspect CI runs](https://github.com/Sohail-AI-Architect/bank_app_fastapi/actions)

## Overview

**Bank API** is a compact, production-minded reference implementation of a retail banking backend built with **FastAPI**, **Pydantic v2**, and **PyJWT**. It keeps the original project's four-endpoint scope (`/authenticate`, `/deposit`, `/bank-transfer`, and a health check) while replacing every prototype shortcut with defensive engineering:

- **No plaintext PINs in source or storage.** Demo PINs are stored only as salted PBKDF2-HMAC-SHA256 hashes (600,000 iterations) and verified in constant time.
- **Token-based authorization.** `POST /authenticate` verifies credentials and issues a short-lived HS256 bearer token. `POST /deposit` and `POST /bank-transfer` derive the acting account exclusively from that token; client-supplied sender identities are rejected as unknown fields.
- **Exact money arithmetic.** Amounts are validated as positive, finite `Decimal` values with at most two decimal places, converted to integer cents, and stored as cents. There is no binary floating-point drift and no partial mutation on failed validation.
- **Fail-closed input validation.** Strict Pydantic models forbid extra fields, enforce strict integer PIN types, bound names, cap amount size, and reject `NaN`, `Infinity`, zero, negative, and over-precision amounts before any ledger write.
- **Serialized state mutations.** Every balance read-modify-write executes under a single `threading.Lock`, preventing lost updates under concurrent requests.
- **Safer transfer semantics.** Self-transfers are rejected, insufficient funds leave both balances untouched, and the response no longer leaks the recipient's balance.
- **International-grade repository hygiene.** Pinned dependencies, a 3-job GitHub Actions pipeline, a custom hygiene gate, Ruff, strict Mypy, and a pytest suite covering contracts, security, precision, and concurrency.

> **Demo scope:** The ledger is intentionally in-memory. It is ideal for deterministic demos, tests, and as a security baseline, but it is not a real bank or a substitute for a persistent, audited ledger. See [Limitations and Roadmap](#limitations-and-roadmap).

---

## Architecture

```mermaid
flowchart LR
    Client["Client / Swagger UI"] -->|"Credentials"| Auth["POST /authenticate<br/>PIN verification"]
    Client -->|"Bearer token + amount"| Deposit["POST /deposit"]
    Client -->|"Bearer token + recipient + amount"| Transfer["POST /bank-transfer"]
    Auth --> PinHash["PBKDF2-SHA256<br/>salted PIN hashes"]
    PinHash --> Seed["Seeded accounts<br/>mohsin, ali, hamza"]
    Auth --> Token["HS256 JWT<br/>short-lived bearer token"]
    Token --> Guard["Bearer token guard<br/>derives sender identity"]
    Deposit --> Guard
    Transfer --> Guard
    Guard --> Lock["threading.Lock<br/>serialized mutations"]
    Lock --> Ledger["In-memory ledger<br/>integer cents"]
```

**Request flow**

1. A client authenticates against `POST /authenticate`. The API looks up the account, verifies the PIN against its salted PBKDF2 hash, reads the balance under the ledger lock, and signs a short-lived HS256 token.
2. `POST /deposit` and `POST /bank-transfer` require `Authorization: Bearer <token>`. The dependency verifies the signature, issuer, timestamps, required claims, and account existence, then returns the authenticated account name.
3. The endpoint validates the request body, converts the amount to exact integer cents, and performs all checks and balance updates inside one critical section.
4. Responses are typed Pydantic models, so Swagger UI and `/openapi.json` stay in sync with the runtime contract.

---

## API Reference

- **Base URL (local):** `http://127.0.0.1:8000`
- **Interactive docs:** `http://127.0.0.1:8000/docs`
- **OpenAPI schema:** `http://127.0.0.1:8000/openapi.json`

All errors use JSON. Domain and auth errors have the shape `{"detail": {"error": "message"}}`; validation errors use FastAPI's standard `422` detail array.

| Method | Path | Auth | Request body | Success response | Error responses |
|---|---|---|---|---|---|
| `GET` | `/` | Public | None | `200` `{"message": "Bank API running"}` | — |
| `POST` | `/authenticate` | Public | `name` (bounded string), `pin_number` (strict 4-digit integer) | `200` `name`, `bank_balance`, `access_token`, `token_type: "bearer"`, `expires_in` | `401` invalid credentials; `422` validation error |
| `POST` | `/deposit` | Bearer token | `amount` (positive `Decimal`, max 2 decimal places) | `200` `name`, `bank_balance` | `401` missing/invalid/expired token; `400` invalid money; `422` validation error |
| `POST` | `/bank-transfer` | Bearer token | `recipient_name` (bounded string), `amount` (positive `Decimal`, max 2 decimal places) | `200` `message`, `recipient_name`, `sender_balance` | `401` missing/invalid/expired token; `404` recipient not found; `400` self-transfer, invalid money, or insufficient funds; `422` validation error |

### `POST /authenticate`

Verifies a seeded account's PIN and returns a signed bearer token. The token TTL defaults to **900 seconds** and is configurable with `BANK_TOKEN_TTL_SECONDS`.

```bash
# Replace <demo-pin> with the PIN for the seeded account you are using.
curl -sS -X POST http://127.0.0.1:8000/authenticate \
  -H "Content-Type: application/json" \
  -d '{"name": "mohsin", "pin_number": <demo-pin>}'
```

```json
{
  "name": "mohsin",
  "bank_balance": 5000.0,
  "access_token": "<signed-jwt>",
  "token_type": "bearer",
  "expires_in": 900
}
```

The three seeded accounts are `mohsin`, `ali`, and `hamza`. Their demo PINs are stored only as precomputed PBKDF2-SHA256 hashes and are intentionally not repeated in this README. In any shared environment, replace them with your own 4-digit PIN hashes generated by `main.hash_pin(pin)` through the `BANK_PIN_HASH_*` environment variables.

### `POST /deposit`

Credits the authenticated account. The actor comes from the token, not the request body.

```bash
export TOKEN="<access_token>"

curl -sS -X POST http://127.0.0.1:8000/deposit \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"amount": 125.50}'
```

```json
{
  "name": "mohsin",
  "bank_balance": 5125.5
}
```

### `POST /bank-transfer`

Debits the authenticated sender and credits `recipient_name`. The response includes only the sender's updated balance.

```bash
export TOKEN="<access_token>"

curl -sS -X POST http://127.0.0.1:8000/bank-transfer \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"recipient_name": "hamza", "amount": 50.25}'
```

```json
{
  "message": "Transfer successful",
  "recipient_name": "hamza",
  "sender_balance": 5075.25
}
```

### Contract notes

- **Unknown fields are rejected.** Sending `sender_name`, `sender_pin`, `name`, `role`, or any other undeclared field with `/deposit` or `/bank-transfer` returns `422`.
- **Money precision is exact.** Request amounts accept at most two decimal places. Internally every balance is an integer number of cents; `0.10 + 0.20` yields `0.30`, never `0.30000000000000004`. Non-finite values (`NaN`, `Infinity`, `-Infinity`) and values with more than two decimal places are rejected before state changes.
- **Auth failures are uniform.** Missing, malformed, expired, wrongly signed, wrongly issued, or unknown-subject tokens all return `401` with `WWW-Authenticate: Bearer`. Failed logins return `401` with the same message for unknown users and wrong PINs.
- **Names are trimmed and bounded.** Account and recipient names are stripped of surrounding whitespace and limited to 64 characters; matching is case-sensitive.

---

<details>
<summary>Blank configuration checklist</summary>

Copy only the settings you need into local environment files. Keep credentials outside Git.

| Template | Variable | Local value |
| --- | --- | --- |
| [.env.example](.env.example) | `BANK_JWT_SECRET` | |
| [.env.example](.env.example) | `BANK_TOKEN_TTL_SECONDS` | |

</details>

## Quick Start

**Prerequisites:** Python **3.11+** and `git`.

```bash
git clone https://github.com/Sohail-AI-Architect/bank_app_fastapi.git
cd bank_app_fastapi

python3.11 -m venv .venv
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Windows cmd:        .venv\Scripts\activate.bat

python -m pip install --upgrade pip
python -m pip install -r requirements-dev.txt

cp .env.example .env
# Windows: copy .env.example .env

uvicorn main:app --reload
```

Open **http://127.0.0.1:8000/docs** to explore and call every endpoint from Swagger UI. With `.env.example` copied unchanged, `BANK_JWT_SECRET` is blank, so the app generates an ephemeral development secret at startup; tokens become invalid when the process restarts. Set a real secret of at least 32 characters in `.env` (or the process environment) for stable tokens and any deployed environment.

You can also load the app programmatically:

```python
from fastapi.testclient import TestClient

from main import app

client = TestClient(app)
response = client.get("/")
assert response.json() == {"message": "Bank API running"}
```

---

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `BANK_JWT_SECRET` | Production: yes | Ephemeral random value | HS256 signing secret. Must be at least 32 characters when set. If unset or blank, a random per-process development secret is generated and never logged. |
| `BANK_TOKEN_TTL_SECONDS` | No | `900` | Bearer token lifetime in seconds; integer between `30` and `3600`. |
| `BANK_PIN_HASH_MOHSIN` | No | Built-in salted hash | Optional replacement PBKDF2-SHA256 hash for the seeded `mohsin` account. |
| `BANK_PIN_HASH_ALI` | No | Built-in salted hash | Optional replacement PBKDF2-SHA256 hash for the seeded `ali` account. |
| `BANK_PIN_HASH_HAMZA` | No | Built-in salted hash | Optional replacement PBKDF2-SHA256 hash for the seeded `hamza` account. |

`python-dotenv` loads a local `.env` file if present without overriding already-exported environment variables. `.env` is gitignored; `.env.example` contains placeholders only. Generate replacement PIN hashes in a private shell with `main.hash_pin(pin)` and pass only the resulting hash to the environment. The hash format is `pbkdf2_sha256$<iterations>$<salt-hex>$<digest-hex>`.

---

## Quality Gates

Every push to `main` and every pull request runs the three-job workflow in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) on **Python 3.11** with read-only repository permissions and superseded-run cancellation.

| Gate | Local command | What it proves |
|---|---|---|
| **Repository hygiene** | `python scripts/ci_hygiene.py` | UTF-8 without BOM, LF-only line endings, final newlines, no trailing whitespace, no conflict markers, no tracked virtualenvs/caches/bytecode/real `.env` files, and no likely hardcoded secrets. |
| **Static & lint checks** | `ruff check .`<br>`ruff format --check .`<br>`mypy .` | Lint, formatting, and strict static typing across the app, tests, and hygiene script. |
| **Backend tests** | `pytest -q` | Endpoint contracts plus hardening regressions: auth requirements, invalid/expired token handling, strict schemas, exact cent math, non-finite rejection without state corruption, self-transfer rejection, sender spoofing rejection, and concurrent deposit safety. |

Run the full gate locally in one pass:

```bash
python scripts/ci_hygiene.py
ruff check .
ruff format --check .
mypy .
pytest -q
```

---

## Project Structure

```text
bank_app_fastapi/
├── .env.example                  # Placeholder-only environment template
├── .gitattributes                # Enforced LF line endings
├── .github/workflows/ci.yml      # 3-job CI pipeline
├── .gitignore                    # Ignores venvs, caches, bytecode, .env
├── .editorconfig                 # UTF-8 / LF editor defaults
├── GEMINI.md                     # Repository guidance for AI coding agents
├── LICENSE                       # MIT License
├── README.md                     # This document
├── main.py                       # FastAPI app, auth, schemas, ledger logic
├── pyproject.toml                # Ruff, Mypy, and Pytest configuration
├── requirements.txt              # Pinned runtime dependencies
├── requirements-dev.txt          # Pinned runtime + development dependencies
├── scripts/
│   └── ci_hygiene.py             # Repository hygiene and secret-pattern gate
└── tests/
    └── test_bank_api.py          # Contract, security, precision, concurrency tests
```

---

## Limitations and Roadmap

**Intentional limitations**

- **No persistence.** The ledger is an in-memory dictionary seeded at startup. Restarts reset balances, and separate workers or replicas do not share state.
- **No token revocation list.** Access tokens are stateless HS256 JWTs. They expire quickly, but rotating `BANK_JWT_SECRET` is the only way to invalidate all active tokens at once.
- **Fixed demo accounts.** There is no registration, account closure, admin interface, or multi-currency support.
- **No idempotency keys.** A retried deposit or transfer is processed as a new request.
- **No built-in rate limiting or audit log.** Use a gateway or shared store for login throttling, lockout, and immutable audit trails in any real deployment.

**Roadmap**

- [x] Salted PBKDF2-SHA256 PIN hashes with constant-time verification
- [x] Short-lived HS256 bearer tokens with issuer, expiry, and required claims
- [x] Strict Pydantic request models with extra-field rejection
- [x] Integer-cent ledger with thread-safe mutations
- [x] Safe error contracts and recipient-balance privacy
- [x] Pytest security/precision/concurrency suite, Ruff, strict Mypy, hygiene gate, and 3-job CI
- [ ] Durable SQLite/PostgreSQL storage with transactional ledger entries and migration tooling
- [ ] Refresh-token rotation, revocation, and per-account login rate limiting
- [ ] Idempotency keys, transaction history endpoints, and immutable audit events
- [ ] Structured logging, metrics, health/readiness probes, container image, and hosted deployment

---

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Sohail Nawaz.
