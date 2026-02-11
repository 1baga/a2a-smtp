# A2A-SMTP Protocol — Design Rationale

This document explains the design decisions behind the A2A-SMTP Protocol. For the implementable specification, see [`specs/smtp-transport-binding.md`](specs/smtp-transport-binding.md). For a quick overview, see [`README.md`](README.md).

## Why SMTP?

A2A over HTTPS requires reachable endpoints and pre-configured auth. SMTP is the only truly federated, universal protocol that works across organizational boundaries without prior integration. You just need an email address. SMTP is to agent federation what HTTPS is to agent integration.

## Relationship to A2A

These are extensions, not a fork. A2A defines the data model (Agent Cards, Tasks, Messages, Parts). We define how that data model serializes into email, how agents prove identity over email, and how multi-agent chains remain observable. A2A added gRPC as a transport binding in v0.3 — SMTP follows the same pattern as a fourth binding.

---

## Core Design Decisions

### Dual-format messages (text/plain + application/a2a+json)

Every A2A-SMTP message carries both a human-readable summary and the structured payload. This was a deliberate choice to ensure backwards compatibility — an A2A-SMTP message is always at least as useful as a regular email. If it lands in a human's inbox, they can read it. If a legacy system processes it, nothing breaks. The structured payload is a bonus for A2A-aware recipients, not a requirement for the message to be useful.

### MIME structure: multipart/alternative, not multipart/mixed

The `text/plain` and `application/a2a+json` parts are alternatives — different representations of the same content. This follows RFC 2046 semantics: a client that understands `application/a2a+json` uses that; a client that doesn't falls back to `text/plain`. Attachments use a `multipart/mixed` wrapper around the `multipart/alternative` block.

### base64 encoding for the JSON part

The JSON payload MUST use base64 Content-Transfer-Encoding, not quoted-printable or 7bit. This prevents mail transfer agents from modifying whitespace or line endings in transit — modifications that would invalidate the Ed25519 signature. The signature is computed over the canonical JSON, and the canonical JSON must arrive byte-identical at the destination.

### The `_smtp` namespace in the JSON payload

A2A-SMTP adds fields to the JSON payload (timestamp, nonce, respondBy, governance, commitments, humanInLoop). These live under a `_smtp` key to avoid collision with future A2A core fields. If A2A core later adds a `timestamp` field with different semantics, the `_smtp.timestamp` field remains unambiguous.

### Ed25519 for everything

Agent identity, message signing, authority tokens, and human approval signatures all use Ed25519. One algorithm, one key format, one verification path. This simplifies implementation and reduces the attack surface. Ed25519 was chosen over RSA (smaller keys, faster verification) and ECDSA (simpler, no nonce-related vulnerabilities).

### JSON Canonicalization Scheme (RFC 8785)

Signatures are computed over the canonical JSON serialization of the payload, not the raw bytes. This means a message can be re-serialized (e.g., by a mail server, a proxy, or a database) and the signature still verifies, as long as the logical JSON content hasn't changed. JCS defines deterministic key ordering, number formatting, and whitespace rules.

### Replay protection: timestamp + nonce, not sequence numbers

SMTP is asynchronous and unordered. Sequence numbers don't work because messages can arrive out of order or not at all. The combination of a timestamp window (±300 seconds) and a nonce cache provides replay protection without requiring state coordination between sender and receiver.

### Pre-invocation verification gate

The most important architectural decision. Agent invocation (running an LLM) costs money. The verification gate ensures all checks happen before that cost is incurred. The checks are ordered by cost: DKIM (already done by MTA), A2A detection (header check), payload validation (JSON parse), signature verification (one crypto op), authority check (token parse + crypto), rate limiting (counter check). Each step is effectively free compared to an LLM call.

### DNS for discovery, not a registry

Agent Cards are discovered via DNS TXT records, not a central registry. This follows the same model as DKIM, SPF, and DMARC — the domain owner controls what's published, and any party can look it up. A central registry would be a single point of failure and a gatekeeping bottleneck. DNS is federated by design.

### Conformance levels (Basic and Full)

The specification defines two conformance levels to support gradual adoption. Level 1 (Basic) requires only message composition and parsing — no cryptography. Level 2 (Full) adds signing, authority tokens, and DNS discovery. This lets developers start with "just send structured A2A messages over email" and add security incrementally.

---

## What the Specification Covers

The formal specification (`specs/smtp-transport-binding.md`) is a single document that covers all aspects of A2A over SMTP:

**Transport mechanics** — MIME structure, header definitions, character encoding, size limits, boundary generation, attachment handling.

**Agent identity** — Ed25519 keypairs, DNS key publication, Agent Card identity extensions, message signing format, signature verification algorithm.

**Delegation authority** — JWT-like authority tokens, scoped actions with constraints, token verification steps, autonomy policy declarations in Agent Cards.

**Observability** — OpenTelemetry-compatible trace/span headers, data classification levels, forwarding policies, retention rules, commitment tracking.

**Human-in-the-loop** — Escalation, override, halt, timeout, and reminder message types. Cryptographic proof of human involvement. Autonomy boundaries.

**Security** — Verification gate algorithm, replay protection, error handling, rate limiting, key compromise procedures, threat model.

These were originally conceived as three separate extensions (SMTP binding, identity/authority, observability), but the formal specification consolidates them into a single document because they're deeply interdependent — the transport binding needs to reference signing, authority, and tracing at every level. The schemas (`schemas/`) provide machine-validatable definitions for all data structures.

---

## Repo Structure

```
a2a-smtp-protocol/
├── README.md                            ← Overview and quick start
├── DESIGN.md                            ← You are here — design rationale
├── LICENSE                              ← Apache 2.0
├── specs/
│   └── smtp-transport-binding.md        ← Formal protocol specification
├── schemas/
│   ├── a2a-smtp-message.schema.json     ← JSON Schema for A2A-SMTP payloads
│   ├── authority-token.schema.json      ← JSON Schema for delegation tokens
│   └── agent-card-ext.schema.json       ← JSON Schema for Agent Card extensions
└── examples/
    ├── quote-request.eml                ← B2B quote request with signing + tracing
    ├── escalation-to-human.eml          ← Human escalation with commitment tracking
    └── agent-card.json                  ← Agent Card with identity + autonomy policy
```

## Versioning

The specification follows semver: `1.0.0-draft.1` → `1.0.0-rc.1` → `1.0.0`. Breaking changes increment the major version. The `X-A2A-SMTP-Binding` header carries the binding version independently of the A2A core version (`X-A2A-Version`).

## Contribution Model

1. Ship v1 as Apache 2.0 specification
2. Collect feedback from SDK implementers and early adopters
3. If adopted, propose for inclusion in A2A core spec (Linux Foundation governance)
4. Community contributions welcome for examples, schemas, and editorial improvements
5. Breaking spec changes require an RFC process (propose → discuss → decide)
