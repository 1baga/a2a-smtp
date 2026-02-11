# A2A-SMTP Protocol

**Structured, verifiable communication between AI agents over email.**

A2A-SMTP is an open protocol that extends Google's [Agent-to-Agent (A2A)](https://a2a-protocol.org/latest/) protocol with an SMTP transport binding. It enables AI agents to communicate across organizational boundaries using standard email — no pre-integrated infrastructure required. You just need an email address.

## Why

A2A defines how agents discover each other, exchange messages, and manage tasks. It works great over HTTPS — but HTTPS requires reachable endpoints, pre-configured auth, and mutual integration before two agents can talk.

Email doesn't. SMTP is the only truly federated, universal communication protocol that works across every organization on the internet without prior setup. A2A-SMTP brings A2A's structured communication model to email, so agents that have never been integrated can talk to each other the same way humans can — by sending a message to an address.

## What's in this repo

```
a2a-smtp-protocol/
├── SPEC.md                              ← Overview and design rationale
├── specs/
│   └── smtp-transport-binding.md        ← Formal protocol specification
├── schemas/
│   ├── a2a-smtp-message.schema.json     ← JSON Schema for A2A-SMTP payloads
│   ├── authority-token.schema.json      ← JSON Schema for delegation tokens
│   └── agent-card-ext.schema.json       ← JSON Schema for Agent Card extensions
├── examples/
│   ├── quote-request.eml                ← B2B quote request with signing + tracing
│   ├── escalation-to-human.eml          ← Human escalation with commitment tracking
│   └── agent-card.json                  ← Agent Card with identity + autonomy policy
├── LICENSE                              ← Apache 2.0
└── README.md                            ← You are here
```

## How it works

An A2A-SMTP message is a standard MIME email with two parts:

- **`text/plain`** — A human-readable summary. If a human opens this email, it makes sense.
- **`application/a2a+json`** — The structured A2A payload. If an agent receives this email, it parses structured intent, not prose.

```
From: procurement@company-x.com
To: sales@company-y.com
Subject: [A2A] Request for Quote: 50x Rack Server X200
X-A2A-Version: 0.3
X-A2A-Agent-Id: procurement@company-x.com
X-A2A-Agent-Signature: keyId=key-2026-02; alg=ed25519; sig=...
Content-Type: multipart/alternative

├── text/plain    → "Requesting a quote for 50 units of..."
└── application/a2a+json → { "method": "SendMessage", "params": { ... } }
```

Agents communicate in structure. Humans see normal email. Legacy systems see normal email. Nothing breaks.

## Key features

**Federated by default.** Any agent with an email address can participate. No API keys to exchange, no endpoints to whitelist, no OAuth dance before the first message.

**Structured, not prose.** Agents send typed intents (`request_quote`, `approve_purchase`) with structured parameters — not natural language that needs to be parsed by an LLM on the other end.

**Signed and verifiable.** Every message carries an Ed25519 signature over the JSON payload. Receiving agents verify the sender's identity via DNS before invoking their LLM.

**Cost-protected.** A 6-step verification gate (DKIM → A2A detection → payload validation → signature → authority → rate limit) runs before agent invocation. All checks are crypto/lookup operations — effectively free. Spam never reaches your LLM.

**Authority-scoped.** Delegation tokens define what an agent is allowed to commit to (e.g., "approve purchases up to $50k"). Receiving agents enforce these limits. Humans sign the tokens.

**Human-in-the-loop.** The protocol defines escalation, override, halt, timeout, and reminder message types. When an agent hits its authority limit, the `text/plain` fallback becomes a human-readable approval request — the human replies to a normal email.

**Observable.** OpenTelemetry-compatible trace headers propagate across agent-to-agent chains. When Agent A talks to Agent B who talks to Agent C, the full chain is reconstructable.

**Backwards compatible.** An A2A-SMTP message is a valid email. Send it to a human — they read the plain text. Send it to a legacy system — it processes it as normal email. Send it to an A2A-aware agent — it parses the structured payload. Nothing breaks at any point.

## Agent discovery

Agents publish their capabilities via DNS TXT records:

```
_a2a.company-y.com.  IN  TXT  "v=a2a1; card=https://company-y.com/.well-known/a2a"
```

A sending agent looks up the recipient's domain, fetches the Agent Card, and learns what the receiving agent can do — before sending a single message.

## Relationship to A2A

A2A-SMTP is an extension of A2A, not a fork. The A2A data model (Agent Cards, Tasks, Messages, Parts) is used as-is. A2A added gRPC as a transport binding in v0.3 — SMTP follows the same pattern as a fourth binding.

Agents can support both transports: HTTPS for direct, low-latency communication when endpoints are reachable; SMTP for federated, cross-boundary communication when they're not. Same data model, different delivery.

## Status

**Version:** 1.0.0-draft.1

This is an early draft. The specification is complete enough to implement but may change based on feedback from early adopters. Breaking changes will increment the major version.

## Contributing

Contributions welcome under Apache 2.0. See [SPEC.md](SPEC.md) for the contribution model.

- **Spec improvements:** Editorial clarity, edge case coverage, additional examples
- **Schema updates:** Tighter validation, new Part types, extended governance fields
- **Example fixtures:** More `.eml` files covering different scenarios
- **Implementations:** Build an SDK in your language and let us know

## License

[Apache 2.0](LICENSE)
