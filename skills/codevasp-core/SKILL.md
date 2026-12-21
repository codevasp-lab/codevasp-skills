---
name: codevasp-core
description: Guide CodeVASP Travel Rule integration and compliance. Use for deposit and withdrawal flows, VASP discovery and display rules, transfer authorization, Cipher, and IVMS101 payload generation or validation.
metadata: 
  tags: ["codevasp", "travel-rule", "IVMS101", "compliance"]
  author: "CodeVASP"
  version: "1.0.0"
  
---

# CodeVASP Travel Rule Integration & Compliance Guide

## Overview
This skill provides the AI agent with the necessary procedures, references, and validation instructions to assist developers integrating with the CodeVASP network. It handles Travel Rule compliance, API implementation, FAQ responses, and detailed IVMS101 payload structuring.

## Documentation Source

Guides and API references are **not bundled** with this skill. They live at [docs.codevasp.com](https://docs.codevasp.com), which is the single source of truth. Fetch only the page(s) needed for the current question.

- **How to fetch**: Prefer `curl -fsSL <url>` so you get the raw Markdown verbatim. If only a web-fetch tool is available, ask it to return the page content verbatim, not a summary — field names, required flags, and enum values must be exact.
- **Page not listed below?** Fetch `https://docs.codevasp.com/llms.txt` (index of every page) and use the entries under `## English` → `Travel Rule`.
- **Don't know which page covers a topic?** Search the docs: `curl -fsSL 'https://docs.codevasp.com/.well-known/search?q=<query>&lang=en'` returns matching pages with their Markdown URLs. Use it to locate pages, then fetch the page itself for the full text.
- **Fetch failed** (no network, blocked, 404): tell the user you could not load the official documentation and name the page you tried. Do not answer from memory as if it were verified.

## Resource Map

Be explicit in your responses about which page or file you are referencing.

### 1. Guides (remote)

- **01-General/**
  - [`01-Integration-Process`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/01-General/01-Integration-Process): Step-by-step CodeVASP onboarding.
  - [`02-Communication-Scenarios`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/01-General/02-Communication-Scenarios): VASP interactions and legal entity selection across protocols.
  - [`03-Transaction-Flow`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/01-General/03-Transaction-Flow): Withdrawal and deposit flows, including optional discovery paths.
  - [`04-General-FAQ`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/01-General/04-General-FAQ): Integration and policy questions, with interactive deposit and withdrawal screen examples.
  - [`05-Technical-FAQ`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/01-General/05-Technical-FAQ): Cipher requirements, VASP list caching, IVMS101 `accountNumber`, and CodeVASP vs. GTR data requests.
- **02-Development/**
  - [`01-Dev-Environment-Setup`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/01-Dev-Environment-Setup): Initial technical configuration.
  - [`02-Encryption-Decryption`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/02-Encryption-Decryption): Detailed logic for secured payloads.
  - [`03-Header-Parameter`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/03-Header-Parameter): Required headers, timestamp expiry, and nonce checks.
  - [`04-IVMS101-part1`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/04-IVMS101-part1): IVMS101 base objects and structures.
  - [`04-IVMS101-part2`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/04-IVMS101-part2): Required fields by VASP role and person type.
  - [`04-IVMS101-part3`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/04-IVMS101-part3): Request and response objects for Asset Transfer Authorization and Asset Transfer Data Request.
  - [`05-Verifying-Wallet-Address`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/05-Verifying-Wallet-Address): Logic for address validation.
  - [`06-Verify-Names`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/06-Verify-Names): Guidelines for KYC name matching.
  - [`07-Developing-the-Response-Process`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/07-Developing-the-Response-Process): VASP-side response implementation.
  - [`08-Developing-the-Request-Process`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/08-Developing-the-Request-Process): VASP-side request implementation.
  - [`09-Asset-Transfer-Status-Management`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/09-Asset-Transfer-Status-Management): State machine for transfers.
  - [`10-Returning-Errors`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/10-Returning-Errors): Error code reference and handling.
  - [`11-CodeVASP-Cipher-Server-Module-Guide`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/11-CodeVASP-Cipher-Server-Module-Guide): Cipher setup, cryptography, terms of use, data processing responsibilities, and private key storage.
  - [`12-Interoperability-with-Other-Protocols`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/12-Interoperability-with-Other-Protocols): Cross-protocol (GTR, etc.) guidance.
  - [`13-Travel-Rule-for-API-Deposits-and-Withdrawals`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/13-Travel-Rule-for-API-Deposits-and-Withdrawals): Design patterns for Travel Rule compliance when the VASP exposes its own deposit/withdrawal API (VASP list API, beneficiary parameters, deposit status lookup).
  - [`14-Go-Live-Preparation`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/14-Go-Live-Preparation): Final checklist for production deployment.
  - [`15-Withdrawal-VASP-List`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/15-Withdrawal-VASP-List) — Back-office sync, launch criteria, and enabling destinations after due diligence.
- **03-Corporate-Travel-Rule/**
  - [`01-Policy`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/03-Corporate-Travel-Rule/01-Policy): Policy framework for corporate accounts.
  - [`02-Comprehensive-Guide`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/03-Corporate-Travel-Rule/02-Comprehensive-Guide): End-to-end integration for Legal Entities.
  - [`03-Creating-Travel-Rule-Objects`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/03-Corporate-Travel-Rule/03-Creating-Travel-Rule-Objects): Constructing corporate IVMS101 objects.
  - [`04-Communicating-With-Other-Protocols`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/03-Corporate-Travel-Rule/04-Communicating-With-Other-Protocols): Corporate interoperability details.

### 2. API Reference (remote)
- **01-Intro/**
  - [`01-CodeVASP-Introduction`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/01-Intro/01-CodeVASP-Introduction)
- **02-Response-API/**
  - [`01-Getting-Started`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/02-Response-API/01-Getting-Started)
  - [`02-Virtual-Asset-Address-Search`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/02-Response-API/02-Virtual-Asset-Address-Search)
  - [`03-Asset-Transfer-Authorization`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/02-Response-API/03-Asset-Transfer-Authorization)
  - [`04-Report-Transfer-Result`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/02-Response-API/04-Report-Transfer-Result)
  - [`05-Transaction-Status-Search`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/02-Response-API/05-Transaction-Status-Search)
  - [`06-Finish-Transfer`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/02-Response-API/06-Finish-Transfer)
  - [`07-Search-VASP-by-TXID`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/02-Response-API/07-Search-VASP-by-TXID)
  - [`08-Asset-Transfer-Data-Request`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/02-Response-API/08-Asset-Transfer-Data-Request)
  - [`09-Health-Check`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/02-Response-API/09-Health-Check)
- **03-Request-API/**
  - [`01-VASP-List-Search`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/01-VASP-List-Search) — Connected VASPs. See `15-Withdrawal-VASP-List` for withdrawal eligibility.
  - [`02-Public-Key-Search`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/02-Public-Key-Search)
  - [`03-Networks-by-Coin`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/03-Networks-by-Coin)
  - [`04-Search-VASP-by-Wallet-Request`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/04-Search-VASP-by-Wallet-Request)
  - [`05-Search-VASP-by-Wallet-Result`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/05-Search-VASP-by-Wallet-Result)
  - [`06-Virtual-Asset-Address-Search`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/06-Virtual-Asset-Address-Search)
  - [`07-Asset-Transfer-Authorization`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/07-Asset-Transfer-Authorization)
  - [`08-Report-Transfer-Result`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/08-Report-Transfer-Result)
  - [`09-Transaction-Status-Search`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/09-Transaction-Status-Search)
  - [`10-Finish-Transfer`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/10-Finish-Transfer)
  - [`11-Search-VASP-by-TXID-Request`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/11-Search-VASP-by-TXID-Request)
  - [`12-Search-VASP-by-TXID-Result`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/12-Search-VASP-by-TXID-Result)
  - [`13-Asset-Transfer-Data-Request`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/13-Asset-Transfer-Data-Request): Counterparty is a CodeVASP member.
  - [`14-Asset-Transfer-Data-Request-GTR`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/14-Asset-Transfer-Data-Request-GTR): Counterparty is a GTR member — same endpoint, different behavior.
- **04-CodeVASP-Cipher/**
  - [`01-Create-Header-Payload-1-Core`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/04-CodeVASP-Cipher/01-Create-Header-Payload-1-Core)
  - [`02-Create-Header-Payload-2-Addon`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/04-CodeVASP-Cipher/02-Create-Header-Payload-2-Addon)
  - [`03-Encrypt`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/04-CodeVASP-Cipher/03-Encrypt)
  - [`04-Decrypt`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/04-CodeVASP-Cipher/04-Decrypt)
  - [`05-Health-Check`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/04-CodeVASP-Cipher/05-Health-Check)

### 3. IVMS101 Examples (remote, [codevasp-lab/IVMS101](https://github.com/codevasp-lab/IVMS101))
Fetch these JSON files the same way as the docs pages. For IVMS101 concepts and message rules, also see [`README.md`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/README.md).
- [`asset-transfer-authorization-request-legal-2-legal-example.json`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/asset-transfer-authorization-request-legal-2-legal-example.json)
- [`asset-transfer-authorization-request-legal-2-natural-example.json`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/asset-transfer-authorization-request-legal-2-natural-example.json)
- [`asset-transfer-authorization-request-natural-2-legal-example.json`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/asset-transfer-authorization-request-natural-2-legal-example.json)
- [`asset-transfer-authorization-request-natural-2-natural-example.json`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/asset-transfer-authorization-request-natural-2-natural-example.json)
- [`asset-transfer-authorization-response-legal-2-legal-example.json`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/asset-transfer-authorization-response-legal-2-legal-example.json)
- [`asset-transfer-authorization-response-legal-2-natural-example.json`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/asset-transfer-authorization-response-legal-2-natural-example.json)
- [`asset-transfer-authorization-response-natural-2-legal-example.json`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/asset-transfer-authorization-response-natural-2-legal-example.json)
- [`asset-transfer-authorization-response-natural-2-natural-example.json`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/asset-transfer-authorization-response-natural-2-natural-example.json)
- [`complete-example-legal-person.json`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/complete-example-legal-person.json)
- [`complete-example.json`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/complete-example.json)
- [`virtual-asset-address-search-request-example.json`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/virtual-asset-address-search-request-example.json)

### 4. Implementation Samples (local, `references/samples/`)
- **nodejs/**: Example code for authentication, encryption, and API calls in JavaScript.
- **python/**: Example code for authentication, encryption, and API calls in Python.
- **java/**: Example code for authentication, encryption, and API calls in Java.
- **go/**: Example code for authentication, encryption, and API calls in Go.

### 5. IVMS101 Schema (remote)
- [`json-schema.json`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/json-schema.json): The definitive JSON schema for IVMS101 validation.

---

## Instructions

When the user requests assistance with CodeVASP integrations, adhere rigorously to the following workflows:

### Workflow 1: Answering FAQ & Conceptual Questions
1. Always start by fetching `04-General-FAQ` (and `05-Technical-FAQ` for technical questions) and, where relevant, the IVMS101 guides in `02-Development/` to find authoritative answers.
2. If the user asks about rules, alliances, or standards, retrieve the exact details (and any provided URLs) from the guides.
3. For Cipher requirements, check `05-Technical-FAQ`. For deployment, key storage, and responsibilities, use `11-CodeVASP-Cipher-Server-Module-Guide`.
4. Keep answers concise and link relevant examples. For deposit or withdrawal UI questions, share the matching HTML example from `04-General-FAQ`. Each VASP sets its own limit on corporate representatives.

### Workflow 2: Implementing the CodeVASP Protocol
Follow the developer’s existing codebase when implementing Travel Rule flows for natural persons (KYC) and legal persons (KYB).

1. **Explain the flow** using the guides and API references relevant to the request.
   - For deposits and withdrawals, start with `03-Transaction-Flow`. Withdrawals begin with user input and deposits begin with on-chain monitoring. Search VASP by Wallet is optional.
   - For withdrawal destinations, use `01-VASP-List-Search` with `15-Withdrawal-VASP-List`. Sync the full list periodically. Store visibility per `vaspEntityId`, default new entries to off, and preserve existing settings on refresh. Follow the guide’s launch and due diligence criteria before displaying destinations. For multiple entities under one exchange name, see `02-Communication-Scenarios`.
   - If the VASP offers deposits or withdrawals through its own API, also use `13-Travel-Rule-for-API-Deposits-and-Withdrawals`.
   - For an Asset Transfer Data Request, check the counterparty’s `allianceName` in the VASP list. Use `13-Asset-Transfer-Data-Request` to retrieve originator information from CodeVASP members or `14-Asset-Transfer-Data-Request-GTR` to have GTR members verify it. To include GTR members in TXID searches, supply both `currency` and `network` per `11-Search-VASP-by-TXID-Request`.
2. **Provide templates** by fetching the IVMS101 example matching the operation, message direction, and person types.
3. **Explain mandatory fields** using the relevant API reference. Account for information the originating VASP may lack about the beneficiary at request time.
4. **Provide code samples** from `references/samples/` in the developer’s preferred language. Verify fields against the current API reference.
   - For Cipher `POST /api/v1/code/api-payloads` samples, always include `"allianceName": "CODE"` at the top level of the request body.

### Workflow 3: JSON Payload Validation
If the user provides a JSON payload to validate:
1. **Schema Check**: Fetch `json-schema.json` and validate the payload against it. If a JSON Schema validator is available (e.g. `python -m jsonschema`, `npx ajv-cli`), run it for a deterministic result; otherwise compare field by field.
2. **Rule Check**: Check formatting, required fields, and message direction in `04-IVMS101-part1`–`part3` and the applicable API reference. When supplied, each party’s `accountNumber` must use the deposit address its VASP assigned to that user. See `05-Technical-FAQ` for the distinction from an outgoing hot wallet and `05-Verifying-Wallet-Address` for tags and memos.
3. **Provide Feedback**: Identify errors with line-item precision.

## Compliance Constraints
- **Do not invent instructions.** If something is not covered in the CodeVASP documentation (docs.codevasp.com), the IVMS101 repository, or the local `references/samples/`, inform the user that you cannot verify that specific detail and they should check the official CodeVASP Alliance documentation.
- Always refer to the network strictly as **CodeVASP**.
