# AnchorClaim

**AI-powered demurrage audit and programmable maritime settlement.**

AnchorClaim turns a charter party, voyage records, and independent operational evidence into an explainable demurrage calculation and an auditable escrow settlement. It is designed for shipowners and charterers who currently spend days or weeks reconciling contract clauses, Statements of Facts, AIS timelines, weather events, and payment instructions.

Built for **NTU InnovateX Hackathon 2026**:

- Track 2 — AI Agents & Real-World Use Cases

> The project runs end to end without external services. When no model, evidence API, or blockchain credentials are configured, AnchorClaim uses deterministic offline evidence and a mock settlement transaction. Live integrations can be enabled independently.

## Product tour

### Voyage command center

Select a voyage, verify the funding terms, and inspect the same claim from the shipowner or charterer perspective.

![AnchorClaim voyage audit command center](docs/screenshots/audit-overview.png)

### Evidence-backed calculation

Every amount is traceable from the contract clause to the evidence decision and deterministic calculation. For the current MV Ocean Star sample:

```text
99h gross time
- 6h corroborated weather suspension
= 93h counted laytime
- 48h contract allowance
= 45h excess

45 / 24 x $25,000 per day = $46,875 demurrage
```

![AnchorClaim multi-source verification and laytime calculation](docs/screenshots/audit-result.png)

![AnchorClaim agent reasoning and settlement result](docs/screenshots/settlement-result.png)

### Fleet overview

The fleet view rolls up 42 deterministic sample voyages into demurrage exposure, escrow totals, result distribution, and port-level concentration.

![AnchorClaim fleet overview](docs/screenshots/fleet-overview.png)

## How it works

```text
Charter party + voyage records
              |
              v
1. Parse contract terms
   laytime, rate, exclusions, confidence
              |
              v
2. Gather independent evidence
   AIS, weather, satellite, PCS, NOR, public notices
              |
              v
3. Reason and vote
   configured agents evaluate each disputed claim
              |
              v
4. Calculate deterministically
   gross - corroborated exclusions - allowance = excess
              |
              v
5. Settle through escrow
   evidence hash + actual hours + amount
```

### 1. Contract parsing

The parser extracts structured fields from a free-text charter party:

- allowed laytime
- demurrage rate per day
- contractual suspension conditions
- vessel name
- confidence per extracted field

The first configured model performs the extraction. If no provider is available, a regex parser reads the actual contract text so the demo remains functional offline.

### 2. Multi-source verification

AnchorClaim does not treat one operational record as ground truth. The evidence layer currently models six signals:

| Source                  | What it verifies                                           |
| ----------------------- | ---------------------------------------------------------- |
| AIS                     | Independent in-port duration versus the submitted port log |
| Weather                 | Whether a claimed weather suspension occurred              |
| Satellite               | Whether the vessel occupied the claimed berth window       |
| Port Community System   | Official berth and departure timestamps                    |
| Notice of Readiness     | The timestamp that starts the laytime clock                |
| News and public notices | Strikes, closures, and congestion claims                   |

Each adapter is shaped for a live API but has a deterministic fallback for the hackathon demo.

### 3. Agent reasoning

Every configured provider reviews the same contract and evidence. A claim is accepted only when it receives a strict majority of the agents that returned a valid result.

When no model providers are configured, the UI displays a simulated three-voice vote derived from one deterministic evidence rule. This fallback demonstrates the intended interaction, but it is not presented as three independent live model opinions.

### 4. Deterministic calculation

The LLM does **not** decide the payment amount. Once the accepted terms and evidence-backed exclusions are known, Python performs the arithmetic:

```text
counted laytime = verified gross hours - corroborated exclusions
excess hours    = max(counted laytime - allowed laytime, 0)
demurrage       = excess hours / 24 x daily rate
```

If the submitted Statement of Facts is voted unreliable, the calculator uses the independently verified AIS hours and records the override in the result.

### 5. Escrow settlement

`AnchorClaimEscrow.sol` is an ERC-20 escrow designed for USDC:

1. The charterer funds freight plus a security deposit.
2. An authorized attestor submits the verified hours, demurrage amount, and evidence hash.
3. The contract caps demurrage at the deposit.
4. The shipowner receives freight plus the penalty.
5. The remaining deposit is refunded to the charterer.

Detailed evidence stays off-chain; only the compact evidence hash and settlement facts need to be written on-chain.

## Architecture

| Layer              | Implementation                                                                |
| ------------------ | ----------------------------------------------------------------------------- |
| Web client         | Responsive HTML, CSS, and vanilla JavaScript                                  |
| API                | Python and Flask                                                              |
| Agent pipeline     | Python modules with concurrent provider calls                                 |
| Model connectivity | OpenAI-compatible Chat Completions, Anthropic Messages, and Gemini HTTPS APIs |
| Evidence           | Six provider adapters with live-ready interfaces and offline fallbacks        |
| Calculation        | Deterministic Python laytime and demurrage engine                             |
| Settlement         | Solidity 0.8.24, OpenZeppelin, Web3.py, USDC-style ERC-20                     |
| Target network     | Base Sepolia                                                                  |
| Deployment         | Flask locally; Vercel Python serverless entry for the hosted UI/API           |
| Cache              | Input-hash-keyed JSON audit cache with serverless temp-directory fallback     |

## Quick start

### Requirements

- Python 3.9+
- `pip`

### Run the web application

```bash
python -m pip install -r requirements.txt
python backend/server.py
```

Open [http://localhost:8788](http://localhost:8788).

The default setup requires no API keys and runs with deterministic fallbacks.

### Run from the command line

```bash
python agent/run_pipeline.py
python agent/audit_pipeline.py
```

## Enable model providers

Open **AI provider settings** in the UI and add one or more providers. The application supports:

- OpenAI and OpenAI-compatible endpoints such as OpenRouter, Ollama, vLLM, or a custom gateway
- Anthropic Claude
- Gemini through environment configuration

The settings page can test every configured connection. Saved API keys are masked in API responses and are never echoed back to the browser.

Environment variables are also supported:

```dotenv
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini

ANTHROPIC_API_KEY=
ANTHROPIC_MODEL=claude-haiku-4-5-20251001

GEMINI_API_KEY=
GEMINI_MODEL=gemini-2.0-flash
```

For a production deployment, store credentials in the platform secret manager rather than the repository or a user-editable settings file.

## Enable live on-chain settlement

Install Web3.py and configure the escrow deployment:

```bash
python -m pip install web3
```

```dotenv
RPC_URL=https://sepolia.base.org
ESCROW_ADDR=0xYourDeployedEscrow
ATTESTOR_KEY=0xYourTestnetPrivateKey
```

Without `web3`, `ESCROW_ADDR`, or `ATTESTOR_KEY`, the pipeline returns the exact transaction parameters it would submit and labels the result as `mock`.

## Demo voyages

| Voyage          | Evidence outcome                                    | Result                                          |
| --------------- | --------------------------------------------------- | ----------------------------------------------- |
| MV Ocean Star   | AIS/SoF aligned; 6h weather suspension corroborated | 45h excess; **$46,875 demurrage**               |
| MV Nord Wind    | Weather and congestion suspensions corroborated     | Counted time within allowance; **no demurrage** |
| MV Delta Spirit | AIS/SoF aligned; no suspension claimed              | 18h excess; **$22,500 demurrage**               |

The separate fleet view generates 42 deterministic voyages for portfolio-scale visualization. Those voyages are a simulation, not live shipping traffic.

## API

| Method     | Endpoint                    | Purpose                                      |
| ---------- | --------------------------- | -------------------------------------------- |
| `GET`      | `/api/voyages`              | List the three primary demo voyages          |
| `GET`      | `/api/voyage/<id>`          | Get voyage inputs                            |
| `GET`      | `/api/audit/<id>`           | Run or retrieve a cached audit               |
| `GET`      | `/api/audit/<id>?refresh=1` | Force a fresh audit                          |
| `POST`     | `/api/audit/<id>`           | Re-audit edited contract text                |
| `GET`      | `/api/fund/<id>`            | Get the funding template and signature state |
| `POST`     | `/api/fund/<id>/sign`       | Add a demo party signature                   |
| `DELETE`   | `/api/fund/<id>`            | Reset demo signatures                        |
| `GET`      | `/api/fleet`                | Return the 42-voyage fleet roll-up           |
| `POST`     | `/api/qna`                  | Ask the project and blockchain assistant     |
| `GET/POST` | `/api/settings`             | Read or update masked provider settings      |
| `POST`     | `/api/settings/test`        | Test configured providers                    |
| `DELETE`   | `/api/cache`                | Clear cached audit results                   |

Example edited-contract audit:

```bash
curl -X POST http://localhost:8788/api/audit/0xVOYAGE_OCEANSTAR \
  -H "Content-Type: application/json" \
  -d '{"contract_text":"..."}'
```

## Project structure

```text
agent/
  audit_pipeline.py           end-to-end orchestration
  step1_parse_contract.py     LLM extraction with regex fallback
  evidence_sources.py         six evidence adapters
  step2b_reason_evidence.py   agent reasoning and strict-majority vote
  step2_calculate.py          deterministic demurrage calculation
  step3_settle_onchain.py     Web3 settlement or mock transaction
  lifecycle.py                demo verification, signatures, and monitoring
  fleet.py                    deterministic fleet-scale simulation
  qna_agent.py                project and blockchain assistant

backend/
  server.py                   Flask API and static UI server

frontend/
  index.html                  complete web console

contracts/
  AnchorClaimEscrow.sol       USDC-style escrow smart contract

api/
  index.py                    Vercel serverless entry
```

## Prototype boundaries

AnchorClaim is a hackathon prototype, not a production claims or payment system.

- Funding signatures in `lifecycle.py` are simulated and stored in process memory.
- Evidence sources use deterministic sample data unless their live integrations are implemented and configured.
- Offline agent votes are simulated from a deterministic rule.
- Settlement is a mock transaction unless Web3.py and valid testnet credentials are configured.
- The attestor is a single authorized address. A production version should use signed source data, threshold attestations or multisig control, a dispute window, durable storage, monitoring, and external smart-contract audits.

## License

Licensed under the [Apache License 2.0](LICENSE).
