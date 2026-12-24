---
name: codevasp-core
description: Guide CodeVASP Travel Rule integration and compliance. Use for deposit and withdrawal flows, VASP discovery and display rules, transfer authorization, Cipher, ID Connect, transfers with Binance/GTR and VerifyVASP members, and IVMS101 payload generation or validation.
metadata: 
  tags: ["codevasp", "travel-rule", "IVMS101", "compliance"]
  author: "CodeVASP"
  version: "1.1.0"
  
---

# CodeVASP Travel Rule Integration & Compliance Guide

## Overview
This skill provides the AI agent with the necessary procedures, references, and validation instructions to assist developers integrating with the CodeVASP network. It handles Travel Rule compliance, API implementation, FAQ responses, and detailed IVMS101 payload structuring.

## Documentation Source

Guides and API references are **not bundled** with this skill. They live at [docs.codevasp.com](https://docs.codevasp.com), which is the single source of truth. Fetch only the page(s) needed for the current question.

- **How to fetch**: Prefer `curl -fsSL <url>` so you get the raw Markdown verbatim. If only a web-fetch tool is available, ask it to return the page content verbatim, not a summary — field names, required flags, and enum values must be exact.
- **Choose the docs language first**: The Korean and English docs are maintained separately and can differ in content, not just wording.
  - **Korean-speaking user** (writes in Korean): use the Korean pages. Replace `/api/markdown/en/` with `/api/markdown/ko/` in the links below; the rest of the path is the same.
  - **Any other user**: use the English pages as linked below.
  - Decide from the language the user writes in, not from code, payloads, or names. Follow an explicit request for the other version. Keep to one version for the whole answer, and do not fill gaps in one from the other.
  - GTR (including Binance), VerifyVASP, and ID Connect are documented only in Korean because only VASPs registered in South Korea can use them. Do not bring them up with other users. If such a user asks about them, explain this limit, and use the pages in section 3 only if their VASP is registered in South Korea.
  - The rule for entering a beneficiary's name (`06-Verify-Names`) is different in each version. Apply only the rule from the version you chose.
- **Page not listed below?** Fetch `https://docs.codevasp.com/llms.txt` (index of every page) and use the entries under `## English` → `Travel Rule`, or for Korean-speaking users `## 한국어` → `트래블룰` and `ID Connect`.
- **Don't know which page covers a topic?** Search the docs: `curl -fsSL 'https://docs.codevasp.com/.well-known/search?q=<query>&lang=en'` returns matching pages with their Markdown URLs. Use `lang=ko` for Korean-speaking users. Use it to locate pages, then fetch the page itself for the full text.
- **Fetch failed** (no network, blocked, 404): tell the user you could not load the official documentation and name the page you tried. Do not answer from memory as if it were verified.

## Resource Map

Be explicit in your responses about which page or file you are referencing.

### 1. Guides (remote)

- **01-General/**
  - [`01-Integration-Process`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/01-General/01-Integration-Process): Step-by-step CodeVASP onboarding.
  - [`02-Communication-Scenarios`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/01-General/02-Communication-Scenarios): VASP interactions and legal entity selection across protocols.
  - [`03-Transaction-Flow`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/01-General/03-Transaction-Flow): Withdrawal and deposit flows, including optional discovery paths.
  - [`04-General-FAQ`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/01-General/04-General-FAQ): Integration and policy questions, with interactive deposit and withdrawal screen examples.
  - [`05-Technical-FAQ`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/01-General/05-Technical-FAQ): Cipher requirements, VASP list caching, and IVMS101 `accountNumber`. The Korean page also compares CodeVASP and GTR data requests.
- **02-Development/**
  - [`01-Dev-Environment-Setup`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/01-Dev-Environment-Setup): Initial technical configuration.
  - [`02-Encryption-Decryption`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/02-Encryption-Decryption): Detailed logic for secured payloads.
  - [`03-Header-Parameter`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/03-Header-Parameter): Required headers, timestamp expiry, and nonce checks.
  - [`04-1-IVMS101-Objects-and-Types`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/04-1-IVMS101-Objects-and-Types): IVMS101 objects, field types, and codes.
  - [`04-2-IVMS101-Required-Fields-by-Case`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/04-2-IVMS101-Required-Fields-by-Case): Required fields by VASP role and person type.
  - [`04-3-IVMS101-Messages-by-API`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/04-3-IVMS101-Messages-by-API): Request and response objects for Asset Transfer Authorization and Asset Transfer Data Request.
  - [`05-Verifying-Wallet-Address`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/05-Verifying-Wallet-Address): Logic for address validation.
  - [`06-Verify-Names`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/06-Verify-Names): How to enter and compare names. The beneficiary name rule differs between the English and Korean pages.
  - [`07-Developing-the-Response-Process`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/07-Developing-the-Response-Process): VASP-side response implementation.
  - [`08-Developing-the-Request-Process`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/08-Developing-the-Request-Process): VASP-side request implementation.
  - [`09-Asset-Transfer-Status-Management`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/09-Asset-Transfer-Status-Management): State machine for transfers.
  - [`10-Returning-Errors`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/10-Returning-Errors): Error code reference and handling.
  - [`11-CodeVASP-Cipher-Server-Module-Guide`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/11-CodeVASP-Cipher-Server-Module-Guide): Cipher setup, cryptography, terms of use, data processing responsibilities, and private key storage.
  - [`12-Interoperability-with-Other-Protocols`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/12-Interoperability-with-Other-Protocols): Requirements for other protocols (Sygna) and `network` values by coin. The Korean page adds GTR.
  - [`13-Travel-Rule-for-API-Deposits-and-Withdrawals`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/13-Travel-Rule-for-API-Deposits-and-Withdrawals): Design patterns for Travel Rule compliance when the VASP exposes its own deposit/withdrawal API (VASP list API, beneficiary parameters, deposit status lookup).
  - [`14-Go-Live-Preparation`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/14-Go-Live-Preparation): Final checklist for production deployment.
  - [`15-Withdrawal-VASP-List`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/02-Development/15-Withdrawal-VASP-List) — Back-office sync, launch criteria, and enabling destinations after due diligence.
- **03-Corporate-Travel-Rule/**
  - [`01-Policy`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/03-Corporate-Travel-Rule/01-Policy): Policy framework for corporate accounts.
  - [`02-Comprehensive-Guide`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/03-Corporate-Travel-Rule/02-Comprehensive-Guide): End-to-end integration for Legal Entities.
  - [`03-Creating-Travel-Rule-Objects`](https://docs.codevasp.com/api/markdown/en/travel-rule/guides/03-Corporate-Travel-Rule/03-Creating-Travel-Rule-Objects): Constructing corporate IVMS101 objects.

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
  - [`13-Asset-Transfer-Data-Request`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/03-Request-API/13-Asset-Transfer-Data-Request): Counterparty is a CodeVASP member. For GTR members, see section 3.
- **04-CodeVASP-Cipher/**
  - [`01-Create-Header-Payload-1-Core`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/04-CodeVASP-Cipher/01-Create-Header-Payload-1-Core)
  - [`02-Create-Header-Payload-2-Addon`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/04-CodeVASP-Cipher/02-Create-Header-Payload-2-Addon)
  - [`03-Encrypt`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/04-CodeVASP-Cipher/03-Encrypt)
  - [`04-Decrypt`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/04-CodeVASP-Cipher/04-Decrypt)
  - [`05-Health-Check`](https://docs.codevasp.com/api/markdown/en/travel-rule/api-reference/04-CodeVASP-Cipher/05-Health-Check)

### 3. Korean-only pages (remote, for Korean-speaking users)
These pages have no English version. The features they cover require a VASP registered in South Korea.
- **GTR, Binance, and VerifyVASP**
  - [`14-Asset-Transfer-Data-Request-GTR`](https://docs.codevasp.com/api/markdown/ko/travel-rule/api-reference/03-Request-API/14-Asset-Transfer-Data-Request-GTR): Data request to a GTR member — same endpoint as `13`, different behavior.
  - [`04-Communicating-With-Binance`](https://docs.codevasp.com/api/markdown/ko/travel-rule/guides/03-Corporate-Travel-Rule/04-Communicating-With-Binance): Binance prerequisites (GTR due diligence approval), required fields, and corporate deposit and withdrawal flows.
  - [`92-Testing-VerifyVASP`](https://docs.codevasp.com/api/markdown/ko/travel-rule/guides/02-Development/92-Testing-VerifyVASP): Sending a request to a VerifyVASP member.
  - [`93-Testing-GTR`](https://docs.codevasp.com/api/markdown/ko/travel-rule/guides/02-Development/93-Testing-GTR): GTR (Binance) test data and expected results in the development environment.
- **ID Connect** — Checks that an individual user owns both accounts. Used for transfers with Binance.
  - [`id-connect/guides/01-Overview`](https://docs.codevasp.com/api/markdown/ko/id-connect/guides/01-Overview): What it verifies, supported transfers, and flows.
  - [`id-connect/guides/02-Integration-Guide`](https://docs.codevasp.com/api/markdown/ko/id-connect/guides/02-Integration-Guide): Integration order, name input, result handling, and deposit flow.
  - [`id-connect/guides/03-Testing`](https://docs.codevasp.com/api/markdown/ko/id-connect/guides/03-Testing): Test requests with and without Cipher.
  - [`id-connect/api-reference/01-VASP-List`](https://docs.codevasp.com/api/markdown/ko/id-connect/api-reference/01-VASP-List)
  - [`id-connect/api-reference/02-Create-Hash`](https://docs.codevasp.com/api/markdown/ko/id-connect/api-reference/02-Create-Hash)
  - [`id-connect/api-reference/03-Verify-Identity`](https://docs.codevasp.com/api/markdown/ko/id-connect/api-reference/03-Verify-Identity)
  - [`id-connect/api-reference/04-Error-Codes`](https://docs.codevasp.com/api/markdown/ko/id-connect/api-reference/04-Error-Codes)

### 4. IVMS101 Examples (remote, [codevasp-lab/IVMS101](https://github.com/codevasp-lab/IVMS101))
Fetch these JSON files the same way as the docs pages. For IVMS101 concepts and message rules, also see [`README.md`](https://raw.githubusercontent.com/codevasp-lab/IVMS101/main/README.md). If the README or an example differs from docs.codevasp.com, for example on which name goes into `nameIdentifier`, follow docs.codevasp.com.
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

### 5. Implementation Samples (local, `references/samples/`)
- **nodejs/**: Example code for authentication, encryption, and API calls in JavaScript, including ID Connect (`withCipher/id_connect*.js`).
- **python/**: Example code for authentication, encryption, and API calls in Python.
- **java/**: Example code for authentication, encryption, and API calls in Java.
- **go/**: Example code for authentication, encryption, and API calls in Go.

### 6. IVMS101 Schema (remote)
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
   - To limit a TXID search to specific VASPs, use `targetVaspEntityIds` per `11-Search-VASP-by-TXID-Request`. With Cipher, this needs the latest image: older versions ignore the field without an error and search all VASPs.
   - For an Asset Transfer Data Request to a CodeVASP member, use `13-Asset-Transfer-Data-Request` to retrieve originator information.
   - If the originating VASP cancels after a `verified` response, or the on-chain transaction fails, it must call `10-Finish-Transfer`.
   - **Korean docs only**: Check the counterparty’s `allianceName` in the VASP list. For `gtr` (including Binance):
     - Read section 3-2 of the Korean `12-Interoperability-with-Other-Protocols` first. Binance accepts requests only from VASPs that passed GTR’s due diligence.
     - Supply both `currency` and `network` in TXID searches; otherwise GTR members are not searched.
     - Use `14-Asset-Transfer-Data-Request-GTR`. GTR members verify the originator information you send and do not return it.
     - `10-Finish-Transfer` is not available. Mark only your own record as `canceled` and do not retry.
     - For an individual’s transfer between their own accounts, use ID Connect, starting with `id-connect/guides/01-Overview`. Take `vaspEntityId` from the ID Connect VASP list, not the Travel Rule one: the values differ.
2. **Provide templates** by fetching the IVMS101 example matching the operation, message direction, and person types.
3. **Explain mandatory fields** using the relevant API reference, and `06-Verify-Names` for names. Account for information the originating VASP may lack about the beneficiary at request time.
4. **Provide code samples** from `references/samples/` in the developer’s preferred language. Verify fields against the current API reference.
   - For Cipher `POST /api/v1/code/api-payloads` samples, always include `"allianceName": "CODE"` at the top level of the request body.

### Workflow 3: JSON Payload Validation
If the user provides a JSON payload to validate:
1. **Schema Check**: Fetch `json-schema.json` and validate the payload against it. If a JSON Schema validator is available (e.g. `python -m jsonschema`, `npx ajv-cli`), run it for a deterministic result; otherwise compare field by field.
2. **Rule Check**: Check formatting, required fields, and message direction in `04-1-IVMS101-Objects-and-Types`, `04-2-IVMS101-Required-Fields-by-Case`, `04-3-IVMS101-Messages-by-API`, and the applicable API reference. Check names against `06-Verify-Names` in the docs language you chose. When supplied, each party’s `accountNumber` must use the deposit address its VASP assigned to that user. See `05-Technical-FAQ` for the distinction from an outgoing hot wallet and `05-Verifying-Wallet-Address` for tags and memos.
3. **Provide Feedback**: Identify errors with line-item precision.

## Compliance Constraints
- **Do not invent instructions.** If something is not covered in the CodeVASP documentation (docs.codevasp.com), the IVMS101 repository, or the local `references/samples/`, inform the user that you cannot verify that specific detail and they should check the official CodeVASP Alliance documentation.
- Always refer to the network strictly as **CodeVASP**.
