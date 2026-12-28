# AuthTrace

**Evidence-first SSO troubleshooting and authentication-flow diagnosis.**

AuthTrace is an engineering project designed to help IAM engineers investigate authentication problems using browser-network evidence and captured sign-in flows.

Instead of treating every HTTP error or incomplete trace as a confirmed authentication failure, AuthTrace aims to reconstruct the observed flow, identify evidence-supported problems, and explain when the available evidence is insufficient.

> **Project status:** Active development Ã¢â‚¬â€ Phase 175 baseline. This is a technical portfolio project, not a production-certified commercial service.

## The problem

SSO failures can involve several systems working together:

- The user's browser
- The application or Service Provider (SP)
- The Identity Provider (IdP)
- Authentication and token endpoints
- Browser cookies and application sessions
- MFA and authorization decisions

A login failure visible to an end user does not always reveal where the flow broke.

AuthTrace is being developed to make this investigation more structured and evidence-driven.

## What AuthTrace does

### 1. Authentication-flow analysis

Analyzes captured browser/HAR evidence to help reconstruct authentication activity and identify relevant failure points.

### 2. Protocol-aware investigation

Includes protocol analysis modules for:

- SAML
- OAuth 2.0
- OpenID Connect (OIDC)

### 3. Evidence-first diagnosis

The analysis approach emphasizes:

- Distinguishing observed facts from inferred causes.
- Avoiding unsupported failure conclusions.
- Identifying the earliest evidence-supported failure.
- Reporting insufficient evidence when a complete conclusion cannot be established.
- Treating intermediate authentication steps, such as MFA prompts, appropriately.

### 4. Interactive browser capture

The project includes a Playwright-based live-capture workflow designed to:

1. Start an isolated browser context.
2. Navigate to a target application.
3. Allow a user to complete a sign-in flow.
4. Capture browser-network evidence.
5. Submit the resulting capture for analysis.
6. Present the investigation result.

Browser captures can contain authentication material. Only use accounts and environments where capture is explicitly authorized.

### 5. Investigation interface

The React interface presents investigation results, authentication status, and supporting technical information.

## Architecture at a glance

```text
                  AuthTrace
                      |
          +-----------+-----------+
          |                       |
     React UI                Python Backend
          |                       |
          |                 Capture Services
          |                       |
          |                 HAR / Browser Data
          |                       |
          |                 Evidence Processing
          |                       |
          |                 Protocol Analysis
          |                       |
          |                 Diagnosis / Reasoning
          |                       |
          +--------------- Investigation Result
```

See [Architecture Overview](docs/architecture.md) for more detail.

## Technology stack

| Area | Technology |
|---|---|
| Backend | Python |
| Frontend | React |
| Frontend tooling | Vite |
| Browser automation | Playwright |
| Protocol analysis | SAML, OAuth 2.0, OIDC |
| XML processing | lxml, defusedxml |
| Cryptographic utilities | cryptography |
| Optional persistence | PostgreSQL |

## Engineering focus

The project explores practical IAM and authentication engineering topics:

- SSO troubleshooting
- Authentication-flow reconstruction
- HAR and browser evidence analysis
- SAML and OAuth/OIDC protocol behavior
- Session and cookie continuity
- MFA and authorization-related outcomes
- Deterministic, evidence-bounded diagnosis
- Browser automation and capture isolation
- Modular backend design

## Current status and limitations

AuthTrace is under active development.

The Phase 175 baseline represents a development checkpoint, not a production release.

Some deployment, scalability, operational-security, and frontend validation work remains. Live capture and analysis behavior should be tested in the intended environment before relying on it operationally.

No claim of production certification, commercial deployment, or enterprise adoption is made.

## Screenshots

Product screenshots will be added here as the public showcase is prepared.

## Repository structure

```text
AuthTrace-Public/
Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ README.md
Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ docs/
Ã¢â€â€š   Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ architecture.md
Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ screenshots/
```

This repository is a curated public portfolio and documentation project. The full development repository is maintained separately.

## Author's project objective

To build a practical engineering tool that makes complex SSO investigations easier to understand through structured browser evidence, protocol-aware analysis, and explainable diagnostic results.
