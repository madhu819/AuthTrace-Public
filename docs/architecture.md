# AuthTrace — Architecture Overview

## 1. Architectural objective

AuthTrace is designed around an evidence-first investigation pipeline.

Its objective is to analyze observed authentication activity, organize relevant evidence, and produce a diagnosis that does not claim more than the available evidence supports.

## 2. High-level architecture

```mermaid
flowchart TD
    A[User / IAM Engineer] --> B[React Investigation UI]
    B --> C[Python API Layer]

    C --> D[HAR Analysis]
    C --> E[Live Browser Capture]

    E --> F[Playwright Isolated Browser]
    F --> G[Browser Network Evidence]
    G --> D

    D --> H[Evidence Processing]
    H --> I[Protocol Analysis]

    I --> J[SAML]
    I --> K[OAuth 2.0]
    I --> L[OpenID Connect]

    J --> M[Diagnosis and Reasoning]
    K --> M
    L --> M

    M --> N[Investigation Result]
    N --> B
```

## 3. Main architectural areas

The backend is organized into separate modules.

| Area | Responsibility |
|---|---|
| `analysis` | Analysis orchestration and outcome processing |
| `api` | Application API and job-facing services |
| `capture` | Browser capture functionality |
| `captures` | Capture-related data and workflows |
| `diagnosis` | Diagnostic classification |
| `domain` | Domain-level models and concepts |
| `evidence` | Evidence representation and processing |
| `foundation` | Shared foundational functionality |
| `integrations` | Integration-related components |
| `integrity` | Integrity-related functionality |
| `knowledge` | Knowledge resources |
| `protocols` | Protocol-specific analysis |
| `provenance` | Evidence provenance |
| `reasoning` | Diagnostic reasoning |
| `replay` | Replay-related functionality |
| `repositories` | Persistence and repository abstractions |

## 4. Evidence and analysis flow

The intended investigation pipeline is:

1. Receive a HAR file or browser-capture result.
2. Normalize the captured information.
3. Extract relevant network and browser observations.
4. Identify protocol-specific evidence.
5. Evaluate authentication and application-session behavior.
6. Identify supported failure conditions or unresolved evidence gaps.
7. Return a structured investigation result to the frontend.

An HTTP status code, endpoint name, or isolated browser observation should not automatically be treated as proof of an authentication root cause.

## 5. Protocol analysis

The current codebase contains separate protocol modules for:

- SAML
- OAuth 2.0
- OpenID Connect

The separation allows protocol-specific behavior to be analyzed without treating all authentication flows as identical.

## 6. Live browser capture

The live-capture workflow uses Playwright to launch an isolated browser context.

```text
Investigation UI
      |
      v
Start capture request
      |
      v
Isolated browser context
      |
      v
User completes sign-in
      |
      v
Capture network evidence
      |
      v
Finish capture
      |
      v
HAR submitted to analysis service
      |
      v
Investigation result
```

The isolated context is separate from the user's normal browser profile. However, HAR files and browser evidence may still contain sensitive authentication material and must be handled accordingly.

## 7. Frontend

The frontend is implemented using React and Vite.

Its responsibility is to provide the investigation workflow and display the structured results returned by the backend.

## 8. Design principles

### Evidence before conclusions

Diagnosis should be based on observed evidence rather than assumptions based on a single status code or URL.

### Explicit uncertainty

When evidence is incomplete, the system should communicate that limitation instead of inventing a root cause.

### Protocol separation

SAML, OAuth 2.0, and OIDC have different protocol behaviors and should be analyzed with their relevant semantics.

### Separation of responsibilities

Capture, evidence processing, protocol analysis, diagnosis, and presentation are separate architectural concerns.

### Explainable results

An investigation should help an engineer understand what was observed, what conclusion is supported, and what additional evidence may be required.

## 9. Development status

This document describes the Phase 175 development architecture.

It is an overview rather than a complete implementation specification. Module responsibilities and deployment behavior may evolve as development continues.
