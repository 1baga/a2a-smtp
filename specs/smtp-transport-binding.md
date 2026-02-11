# Extension 1: SMTP Transport Binding for A2A Protocol

**Version:** 1.0.0-draft.1
**Status:** Draft
**License:** Apache 2.0
**Date:** 2026-02-11
**Authors:** A2A-SMTP Contributors

## Abstract

This specification defines how Google's Agent-to-Agent (A2A) protocol messages serialize into standard MIME email for transport over SMTP. It enables AI agents to communicate using structured, verifiable messages across organizational boundaries without requiring pre-integrated infrastructure — using only an email address.

This is a transport binding for A2A, following the same pattern as the gRPC binding added in A2A v0.3. The A2A data model (Agent Cards, Tasks, Messages, Parts) is unchanged. This specification defines only how that data model is carried inside email.

## 1. Conventions and Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://www.rfc-editor.org/info/bcp14) [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when, they appear in all capitals, as shown here.

### 1.1 Definitions

**A2A Message:** A structured message conforming to the A2A protocol specification, serialized as JSON-RPC 2.0.

**A2A-SMTP Message:** An email (MIME message) that carries an A2A payload as defined by this specification.

**Agent:** A software process that sends or receives A2A messages on behalf of a person or organization.

**Agent Card:** A JSON metadata document describing an agent's identity, capabilities, and endpoints, as defined by A2A core.

**Agent Instance:** A single, ephemeral execution of an agent. Agent instances are not persistent — they are created to process messages and cease to exist after processing.

**Canonical JSON:** A deterministic JSON serialization as defined by [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) (JSON Canonicalization Scheme, JCS). Used for signing payloads.

**Receiving Agent:** The agent whose email address appears in the `To` header.

**Sending Agent:** The agent whose email address appears in the `From` header.

**Plain Email:** A standard email that does not carry an A2A payload. May be from a human or a non-A2A system.

**Invocation:** The act of starting an Agent Instance to process an incoming message. Invocation typically incurs computational cost (LLM token usage).

### 1.2 Relationship to A2A Core

This specification extends A2A. It does not modify, replace, or redefine any concept from the A2A core specification. Specifically:

- The A2A data model (Message, Part, Task, Artifact, Agent Card) is used as-is.
- The JSON-RPC 2.0 envelope format is used as-is.
- A2A operations (`SendMessage`, `CancelTask`, etc.) retain their core semantics.
- This specification defines only: (a) how A2A payloads are carried in MIME, (b) which email headers carry A2A metadata, (c) how agents are discovered via DNS, (d) which A2A operations are available over SMTP, and (e) how the pre-invocation verification gate works.

Where this specification conflicts with A2A core, A2A core takes precedence for the data model, and this specification takes precedence for SMTP-specific transport behavior.

### 1.3 Notation

Example email messages use the format defined in [RFC 5322](https://www.rfc-editor.org/rfc/rfc5322). MIME structure follows [RFC 2045](https://www.rfc-editor.org/rfc/rfc2045) through [RFC 2049](https://www.rfc-editor.org/rfc/rfc2049). JSON examples are informative unless otherwise noted.

---

## 2. MIME Message Format

### 2.1 Content Structure

An A2A-SMTP message MUST use one of the following MIME structures:

**Structure A — Message without attachments:**

```
Content-Type: multipart/alternative; boundary="<boundary>"

--<boundary>
Content-Type: text/plain; charset=utf-8
Content-Transfer-Encoding: quoted-printable

<human-readable summary>

--<boundary>
Content-Type: application/a2a+json; charset=utf-8
Content-Transfer-Encoding: base64

<A2A JSON-RPC payload, base64-encoded>

--<boundary>--
```

**Structure B — Message with attachments:**

```
Content-Type: multipart/mixed; boundary="<outer-boundary>"

--<outer-boundary>
Content-Type: multipart/alternative; boundary="<inner-boundary>"

--<inner-boundary>
Content-Type: text/plain; charset=utf-8
Content-Transfer-Encoding: quoted-printable

<human-readable summary>

--<inner-boundary>
Content-Type: application/a2a+json; charset=utf-8
Content-Transfer-Encoding: base64

<A2A JSON-RPC payload, base64-encoded>

--<inner-boundary>--

--<outer-boundary>
Content-Type: <attachment-mime-type>
Content-Disposition: attachment; filename="<filename>"
Content-Transfer-Encoding: base64

<attachment data>

--<outer-boundary>--
```

Implementations MUST support both structures. When no attachments are present, Structure A SHOULD be used.

### 2.2 The `text/plain` Part

The `text/plain` part MUST be present in every A2A-SMTP message. It serves three purposes:

1. **Human readability.** If the email is opened by a human (e.g., forwarded, CC'd, viewed in a legacy client), the content is understandable.
2. **Legacy compatibility.** Email clients that do not understand `application/a2a+json` will display the `text/plain` part.
3. **Archival.** Email archival systems index and search the `text/plain` content.

The `text/plain` part MUST be a reasonable natural-language summary of the A2A message content. It SHOULD be generated from the structured A2A payload, not written independently.

The `text/plain` part MUST NOT contain information that contradicts the `application/a2a+json` part. If there is any discrepancy, the `application/a2a+json` part is authoritative.

The `text/plain` part SHOULD include:
- A summary of the intent (e.g., "Request for quote: 50 rack servers, Q2 delivery, EMEA region")
- Any human-actionable information (e.g., approval requests, escalation notices)
- A footer indicating the message was composed by an AI agent and is machine-verifiable

The `text/plain` part MUST NOT exceed 100,000 characters. Implementations SHOULD keep it under 10,000 characters for typical messages.

The `text/plain` part MUST use `charset=utf-8`. Implementations SHOULD use `quoted-printable` Content-Transfer-Encoding for readability in raw form. `base64` encoding is also acceptable.

**Example `text/plain` content:**

```
Request for Quote — Procurement Agent (Company X)

Requesting a quote for 50 units of Rack Server X200 for Q2 2026 delivery
in the EMEA region.

Response requested by: 2026-02-12T14:00:00Z

---
This message was composed by an AI agent using the A2A-SMTP Protocol.
The structured payload is machine-verifiable.
Agent: procurement@company-x.com
Trace: abc123def456...
```

### 2.3 The `application/a2a+json` Part

The `application/a2a+json` part carries the canonical A2A payload. This is the authoritative content of the message.

The MIME type `application/a2a+json` is an unregistered media type. Implementations MUST accept it. Implementations SHOULD also accept `application/json` with an `X-A2A-Version` header present as an A2A payload (for compatibility with systems that reject unknown media types).

The content MUST be a valid JSON document conforming to the [A2A JSON-RPC 2.0 envelope](#3-a2a-json-rpc-payload-format).

The content MUST use `charset=utf-8`. No other character sets are permitted.

The content MUST use `base64` Content-Transfer-Encoding. This avoids corruption by mail transfer agents that modify whitespace or line endings in transit. Implementations MUST NOT use `7bit`, `8bit`, or `quoted-printable` encoding for the JSON part — these are vulnerable to in-transit modification that would invalidate signatures.

The JSON payload MUST NOT exceed 1,048,576 bytes (1 MiB) before base64 encoding. Implementations receiving a payload exceeding this limit MAY reject the message. For messages requiring larger data transfer, use attachments or out-of-band references (URIs in A2A `FilePart`).

### 2.4 The `text/html` Part (OPTIONAL)

Implementations MAY include a `text/html` part in the `multipart/alternative` block for richer human-facing rendering. If present, the MIME structure becomes:

```
multipart/alternative
├── text/plain        (REQUIRED)
├── text/html         (OPTIONAL)
└── application/a2a+json (REQUIRED)
```

The `text/html` part MUST NOT contain executable scripts. It SHOULD be limited to semantic HTML for formatting (headings, tables, lists, links). The same content rules as `text/plain` apply: it MUST NOT contradict the JSON payload, and the JSON payload is authoritative.

### 2.5 Attachments

Attachments are carried as additional MIME parts in a `multipart/mixed` wrapper (Structure B in §2.1).

Each attachment MUST include:
- `Content-Type` header with the correct MIME type
- `Content-Disposition: attachment; filename="<filename>"` header
- `Content-Transfer-Encoding: base64`

Each attachment SHOULD include:
- `Content-ID` header if referenced from within the A2A payload via `FilePart`

The A2A JSON payload MAY reference attachments using the `FilePart` type with a `cid:` URI scheme matching the attachment's `Content-ID`:

```json
{
  "type": "file",
  "mimeType": "application/pdf",
  "uri": "cid:quote-document-001@company-x.com"
}
```

The total message size (all parts combined) SHOULD NOT exceed 10,485,760 bytes (10 MiB). Implementations SHOULD be aware that many mail servers impose their own size limits (commonly 25 MiB, sometimes lower).

### 2.6 MIME Boundary Generation

MIME boundary strings MUST be generated as specified in [RFC 2046 §5.1.1](https://www.rfc-editor.org/rfc/rfc2046#section-5.1.1). Implementations SHOULD use randomly generated boundaries of at least 20 characters to avoid collision with message content. The boundary string MUST NOT appear in any of the enclosed parts.

### 2.7 Character Encoding

All textual content in an A2A-SMTP message MUST be encoded as UTF-8. Implementations MUST reject messages where the `application/a2a+json` part uses a charset other than `utf-8`.

---

## 3. A2A JSON-RPC Payload Format

### 3.1 Envelope

The A2A payload MUST be a valid JSON-RPC 2.0 request or response object as defined by A2A core.

**Request envelope (outbound message):**

```json
{
  "jsonrpc": "2.0",
  "method": "<A2A method>",
  "id": "<request-id>",
  "params": {
    <method-specific parameters>
  }
}
```

**Response envelope (reply to a previous request):**

```json
{
  "jsonrpc": "2.0",
  "id": "<original-request-id>",
  "result": {
    <method-specific result>
  }
}
```

**Error response envelope:**

```json
{
  "jsonrpc": "2.0",
  "id": "<original-request-id>",
  "error": {
    "code": <integer>,
    "message": "<human-readable description>",
    "data": { <optional structured error data> }
  }
}
```

The `id` field MUST be a string. Implementations MUST generate unique IDs. The RECOMMENDED format is `msg_` followed by 20 lowercase alphanumeric characters (e.g., `msg_a1b2c3d4e5f6g7h8i9j0`). UUIDs (lowercase, no dashes) are also acceptable.

The `jsonrpc` field MUST be the string `"2.0"`.

### 3.2 SendMessage Method

The primary operation over SMTP. Sends a structured message from one agent to another.

**Request params:**

```json
{
  "message": {
    "role": "user",
    "parts": [ <Part[]> ],
    "messageId": "<unique-message-id>",
    "metadata": { <optional key-value pairs> }
  },
  "configuration": {
    "contextId": "<conversation-id>",
    "taskId": "<task-id>",
    "acceptedOutputModes": ["text", "data", "file"],
    "historyLength": <integer>
  }
}
```

**Required fields:**
- `message` — MUST be present.
- `message.role` — MUST be `"user"` for messages sent to another agent.
- `message.parts` — MUST contain at least one Part. MUST NOT be empty.
- `message.messageId` — MUST be a unique string. Same format as the envelope `id`.

**Optional fields:**
- `configuration.contextId` — Identifies the conversation. If omitted, the receiving agent SHOULD treat this as a new conversation.
- `configuration.taskId` — Identifies a specific task within the conversation.
- `message.metadata` — Arbitrary key-value pairs. Keys MUST be strings. Values MUST be strings, numbers, booleans, or null.

### 3.3 Parts

A2A Messages contain typed Parts. The following Part types are defined by A2A core and MUST be supported:

**TextPart:**
```json
{
  "type": "text",
  "text": "<content>"
}
```
The `text` field MUST be a string. It MAY be empty.

**DataPart:**
```json
{
  "type": "data",
  "mimeType": "<media-type>",
  "data": { <structured JSON data> }
}
```
The `data` field MUST be a JSON object. For A2A-SMTP, the `data` field is where structured agent intent is carried. The `mimeType` field MUST be a valid IANA media type.

**FilePart:**
```json
{
  "type": "file",
  "mimeType": "<media-type>",
  "uri": "<uri>",
  "name": "<filename>"
}
```
For inline attachments, the `uri` field MUST use the `cid:` scheme referencing a MIME Content-ID (see §2.5). For external files, the `uri` field MUST use the `https:` scheme.

### 3.4 SMTP-Specific Payload Extensions

The A2A-SMTP binding adds the following OPTIONAL fields to the JSON payload under a top-level `_smtp` namespace to avoid collision with future A2A core fields:

```json
{
  "jsonrpc": "2.0",
  "method": "SendMessage",
  "id": "msg_a1b2c3d4e5f6g7h8i9j0",
  "params": { ... },
  "_smtp": {
    "bindingVersion": "1.0.0-draft.1",
    "timestamp": "2026-02-10T14:00:00Z",
    "nonce": "n_x7k2m9p4q1",
    "respondBy": "2026-02-12T14:00:00Z",
    "dataClassification": "confidential",
    "governance": {
      "forwarding": "trusted",
      "retention": {
        "maxDuration": "90d",
        "afterExpiry": "delete"
      }
    },
    "commitments": [ ... ],
    "humanInLoop": { ... }
  }
}
```

**`_smtp.bindingVersion`** — REQUIRED. The version of this SMTP binding specification. MUST be a semantic version string.

**`_smtp.timestamp`** — REQUIRED. The ISO 8601 UTC timestamp when the message was composed. Used for replay protection (see §10.1). MUST be in the format `YYYY-MM-DDTHH:MM:SSZ` (no fractional seconds, always UTC).

**`_smtp.nonce`** — REQUIRED. A unique random string for replay protection. MUST be at least 16 characters. The RECOMMENDED format is `n_` followed by 20 lowercase alphanumeric characters.

**`_smtp.respondBy`** — OPTIONAL. ISO 8601 UTC timestamp indicating the requested response deadline. This is advisory — the receiving agent is not obligated to meet it but SHOULD acknowledge if it cannot.

**`_smtp.dataClassification`** — OPTIONAL. One of: `"public"`, `"internal"`, `"confidential"`, `"restricted"`. Defaults to `"internal"` if omitted. See Extension 3 for semantics.

**`_smtp.governance`** — OPTIONAL. Forwarding and retention policies. See Extension 3 for semantics.

**`_smtp.commitments`** — OPTIONAL. Array of commitment records. See Extension 3 for format.

**`_smtp.humanInLoop`** — OPTIONAL. Human-in-the-loop status or action. See Extension 2 for format.

---

## 4. Email Header Definitions

### 4.1 Required Headers

The following headers MUST be present on every A2A-SMTP message:

| Header | Format | Description |
|--------|--------|-------------|
| `From` | RFC 5322 mailbox | The sending agent's email address. |
| `To` | RFC 5322 mailbox | The receiving agent's email address. |
| `Date` | RFC 5322 date-time | When the email was sent. |
| `Message-ID` | RFC 5322 msg-id | Unique message identifier. |
| `Subject` | RFC 5322 unstructured | Human-readable subject line. |
| `MIME-Version` | `1.0` | MIME version. Always `1.0`. |
| `Content-Type` | MIME media type | Top-level content type (see §2.1). |
| `X-A2A-Version` | `<major>.<minor>` | A2A core protocol version. Currently `0.3`. |
| `X-A2A-SMTP-Binding` | semver string | Version of this binding spec. |
| `X-A2A-Agent-Id` | email address or URI | Canonical identifier of the sending agent. |

**`X-A2A-Version`** — MUST match a supported A2A core version. Currently the only valid value is `0.3`. Receiving implementations MUST reject messages with unrecognized major versions. Minor version differences SHOULD be tolerated.

**`X-A2A-SMTP-Binding`** — MUST be a valid semantic version string (e.g., `1.0.0-draft.1`). Receiving implementations SHOULD accept messages with the same major version even if minor/patch versions differ.

**`X-A2A-Agent-Id`** — MUST uniquely identify the sending agent. The RECOMMENDED format is the agent's email address (e.g., `procurement@company-x.com`). If an agent has a separate identity URI, that MAY be used instead. This value MUST match the `sub` field in any accompanying authority token.

### 4.2 Conditional Headers

The following headers MUST be present when the specified condition applies:

| Header | Condition | Format | Description |
|--------|-----------|--------|-------------|
| `In-Reply-To` | Reply to a previous message | RFC 5322 msg-id | `Message-ID` of the message being replied to. |
| `References` | Part of an existing thread | RFC 5322 msg-id list | Chain of `Message-ID` values for the thread. |
| `X-A2A-Context-Id` | Continuing a conversation | `ctx_` + 20 alnum chars | A2A conversation identifier. |
| `X-A2A-Task-Id` | Operating on a task | `task_` + 20 alnum chars | A2A task identifier. |

**Threading rules:**
- When replying to a previous A2A-SMTP message, the implementation MUST set `In-Reply-To` to that message's `Message-ID` and MUST include all prior `Message-ID` values in `References`.
- When continuing a conversation, the implementation MUST include `X-A2A-Context-Id` with the same value used throughout the conversation.
- The first message in a conversation SHOULD generate a new `X-A2A-Context-Id`. The receiving agent MUST use this context ID in all replies within the same conversation.

### 4.3 Optional Headers

The following headers are OPTIONAL:

| Header | Format | Description |
|--------|--------|-------------|
| `X-A2A-Agent-Signature` | See §4.4 | Ed25519 signature of the JSON payload. |
| `X-A2A-Authority-Token` | Base64url-encoded JWT | Delegation authority token. |
| `X-A2A-Respond-By` | ISO 8601 UTC | Response SLA deadline. |
| `X-A2A-Data-Classification` | `public` \| `internal` \| `confidential` \| `restricted` | Data sensitivity level. |
| `X-A2A-Trace-Id` | 32 lowercase hex chars | OpenTelemetry trace ID. |
| `X-A2A-Span-Id` | 16 lowercase hex chars | OpenTelemetry span ID. |
| `X-A2A-Parent-Span-Id` | 16 lowercase hex chars | Parent span for distributed tracing. |
| `X-A2A-Trace-Flags` | 2 lowercase hex chars | Trace sampling flags. |

If `X-A2A-Respond-By` is present, it MUST be a valid ISO 8601 timestamp in UTC (ending in `Z`). The value MUST be in the future at the time of sending. This is advisory — it informs the receiving agent of the sender's expectations but does not create a contractual obligation.

If `X-A2A-Data-Classification` is present, it MUST be one of the four defined values. If absent, receiving agents SHOULD treat the message as `internal`.

If any `X-A2A-Trace-*` header is present, all trace headers SHOULD be present. Partial trace context is allowed but reduces observability.

### 4.4 Agent Signature Header Format

The `X-A2A-Agent-Signature` header carries a cryptographic signature over the A2A JSON payload. Its format is:

```
X-A2A-Agent-Signature: keyId=<key-identifier>; alg=ed25519; sig=<base64url-encoded-signature>
```

**Parameters (semicolon-separated):**

| Parameter | Required | Description |
|-----------|----------|-------------|
| `keyId` | REQUIRED | Identifier of the signing key. MUST match a key published in DNS or the agent's Agent Card. Format: alphanumeric with hyphens, max 64 characters. |
| `alg` | REQUIRED | Signing algorithm. MUST be `ed25519`. No other algorithms are defined by this specification. |
| `sig` | REQUIRED | The signature value, base64url-encoded (no padding). |
| `ts` | OPTIONAL | Signing timestamp as Unix epoch seconds. If present, MUST match `_smtp.timestamp` in the payload (±5 seconds). |

**Signature input:** The signature is computed over the **canonical JSON serialization** ([RFC 8785 / JCS](https://www.rfc-editor.org/rfc/rfc8785)) of the `application/a2a+json` payload. The canonical form is the deterministic serialization of the JSON value — sorted keys, no insignificant whitespace, specific number formatting as defined by JCS.

**Verification:** See §7 for the full verification algorithm.

### 4.5 Header Size Constraints

Individual header values SHOULD NOT exceed 998 characters (the RFC 5322 line length limit minus the header name and colon). Long values (particularly `X-A2A-Authority-Token`) MUST use header folding as defined in RFC 5322 §2.2.3.

Implementations MUST be prepared to handle folded headers and MUST unfold them before parsing.

### 4.6 Subject Line

The `Subject` header MUST be human-readable. It SHOULD summarize the message intent in under 200 characters.

Implementations SHOULD NOT embed structured data in the subject line. All structured data belongs in the A2A JSON payload.

The subject line SHOULD follow the pattern:
```
[A2A] <Intent Summary> — <Sending Agent Name>
```

Example:
```
Subject: [A2A] Request for Quote: 50x Rack Server X200 — Procurement Agent
```

The `[A2A]` prefix is RECOMMENDED for easy filtering but MUST NOT be relied upon for A2A detection. Detection MUST use the `X-A2A-Version` header (see §6.1).

---

## 5. Agent Card Discovery via DNS

### 5.1 DNS TXT Record Format

Agents publish their A2A capabilities through DNS TXT records. Two record types are defined:

**Agent Card Location Record:**

```
_a2a.<domain>.         IN  TXT  "v=a2a1; card=<url>"
_a2a.<agent>.<domain>. IN  TXT  "v=a2a1; card=<url>"
```

**Agent Public Key Record:**

```
_a2a-key.<agent>.<domain>. IN  TXT  "v=a2a1; k=ed25519; p=<base64url-public-key>; id=<key-id>"
```

### 5.2 Record Parameters

**Agent Card Location Record parameters:**

| Parameter | Required | Description |
|-----------|----------|-------------|
| `v` | REQUIRED | Version tag. MUST be `a2a1` for this specification version. |
| `card` | REQUIRED | HTTPS URL where the Agent Card JSON can be fetched. MUST use the `https` scheme. |

**Agent Public Key Record parameters:**

| Parameter | Required | Description |
|-----------|----------|-------------|
| `v` | REQUIRED | Version tag. MUST be `a2a1`. |
| `k` | REQUIRED | Key algorithm. MUST be `ed25519`. |
| `p` | REQUIRED | Base64url-encoded public key (no padding). |
| `id` | REQUIRED | Key identifier. MUST match the `keyId` used in `X-A2A-Agent-Signature` headers. |

### 5.3 Discovery Algorithm

Given a recipient email address (e.g., `sales@company-y.com`), the discovery algorithm is:

```
1. Extract the local part and domain: local="sales", domain="company-y.com"
2. Query DNS TXT: _a2a.sales.company-y.com
   → If record found: use it (agent-specific card)
   → If NXDOMAIN or no matching record: continue to step 3
3. Query DNS TXT: _a2a.company-y.com
   → If record found: use it (domain-level card)
   → If NXDOMAIN or no matching record: continue to step 4
4. No A2A capability discovered. Treat recipient as a non-A2A entity.
   → Send as plain email (no A2A payload) OR
   → Send as A2A-SMTP message anyway (the text/plain fallback ensures readability)
```

At step 2 or 3, if a `card=` URL is found:

```
5. Fetch the Agent Card via HTTPS GET to the card URL.
   → Request MUST include Accept: application/json
   → Response MUST be valid JSON conforming to the A2A Agent Card schema
6. Parse the Agent Card for capabilities, skills, authentication requirements,
   and any A2A-SMTP extensions (identity, autonomy policy).
7. Cache the Agent Card according to the HTTP Cache-Control headers,
   or for a maximum of 3600 seconds (1 hour) if no cache headers are present.
```

### 5.4 DNS Resolution Requirements

- DNS queries MUST use DNS-over-HTTPS (DoH) or DNS-over-TLS (DoT) when available. Plaintext DNS is acceptable as a fallback but is NOT RECOMMENDED for production deployments due to spoofing risk.
- DNS query timeouts SHOULD be set to 5 seconds. If a DNS query times out, the implementation SHOULD proceed as if no record was found (step 4).
- Implementations MUST cache DNS results. The cache TTL MUST respect the DNS record's TTL, with a minimum of 300 seconds (5 minutes) and a maximum of 86400 seconds (24 hours).
- If DNS resolution fails (SERVFAIL, network error), the implementation SHOULD retry once after 1 second. If the retry fails, proceed as if no record was found.

### 5.5 Agent Card Fetch Requirements

- The Agent Card URL MUST use HTTPS. HTTP URLs MUST be rejected.
- The fetch MUST include a `User-Agent` header identifying the implementation (e.g., `A2A-SMTP-SDK/1.0`).
- The fetch timeout SHOULD be 10 seconds.
- The response MUST have Content-Type `application/json`.
- The response body MUST be valid JSON and MUST conform to the A2A Agent Card schema with any A2A-SMTP extensions.
- Implementations MUST verify the TLS certificate of the Agent Card URL. Certificate validation failures MUST be treated as discovery failure.

### 5.6 Multiple Agents per Domain

A domain MAY host multiple agents. Each agent SHOULD have its own DNS record at `_a2a.<agent>.<domain>` pointing to its specific Agent Card.

If only a domain-level record exists (`_a2a.<domain>`), the Agent Card at that URL MAY describe multiple agents. The sending agent MUST match the recipient's local part against the Agent Card's listed agents to find the correct capabilities.

### 5.7 Discovery Caching

Implementations SHOULD maintain a discovery cache with the following entries:

| Key | Value | TTL |
|-----|-------|-----|
| `dns:<domain>` | DNS TXT record content | DNS record TTL (300s–86400s) |
| `card:<url>` | Parsed Agent Card | HTTP Cache-Control or 3600s |
| `key:<agent>:<keyId>` | Public key material | Same as Agent Card TTL |

Cache invalidation: When a signature verification fails for a previously-valid agent, the implementation SHOULD evict all cached entries for that agent's domain and re-discover.

---

## 6. A2A-SMTP Message Detection

### 6.1 Detection Algorithm

A receiving system MUST use the following algorithm to determine whether an incoming email is an A2A-SMTP message:

```
1. Check for X-A2A-Version header.
   → If absent: this is a plain email. Stop.
   → If present: continue.

2. Check the Content-Type header.
   → If multipart/alternative or multipart/mixed: continue.
   → If neither: this is a malformed A2A-SMTP message.
     Treat as plain email and log a warning.

3. Search MIME parts for a part with Content-Type matching
   "application/a2a+json" or "application/json".
   → If found: this is an A2A-SMTP message. Parse the JSON part.
   → If not found: this is a malformed A2A-SMTP message.
     Treat as plain email and log a warning.

4. Validate the JSON payload.
   → If valid JSON-RPC 2.0 with a recognized A2A method: process as A2A.
   → If invalid JSON or unrecognized format: treat as plain email
     and log a warning.
```

Implementations MUST NOT rely on the `[A2A]` subject prefix, the `X-A2A-Agent-Id` header, or any other signal for detection. The `X-A2A-Version` header is the sole detection mechanism.

### 6.2 Graceful Degradation

If any step in detection fails, the message MUST be treated as a plain email. The system MUST NOT reject, bounce, or silently drop the message due to A2A detection failures. This ensures that an A2A-SMTP message is always at least as deliverable as a regular email.

---

## 7. Pre-Invocation Verification Gate

### 7.1 Purpose

Agent invocation (running an LLM or executing agent logic) incurs computational cost. The verification gate is a chain of checks that MUST be performed **before** invocation. Each check is a low-cost operation (cryptographic verification, DNS lookup, allowlist check). The gate prevents spam, spoofed, or unauthorized messages from triggering expensive agent processing.

### 7.2 Verification Chain

The verification chain MUST be executed in the following order. Each step produces a result. The chain halts at the first `REJECT` result.

```
Step 1: DKIM Verification
  Input:  Raw email message
  Check:  Verify DKIM signature(s) per RFC 6376
  Pass:   DKIM signature valid → continue
  Fail:   No valid DKIM signature → result: REJECT (reason: "dkim_failed")
  Note:   This step MAY be performed by the MTA before the message reaches
          the agent's system. If the MTA has already verified DKIM and
          communicates the result (e.g., via Authentication-Results header),
          this step MAY use that cached result.

Step 2: A2A Detection
  Input:  Email headers and MIME structure
  Check:  Execute detection algorithm (§6.1)
  A2A:    Message is A2A → continue
  Plain:  Message is not A2A → result: PLAIN_EMAIL
          (process as regular email, skip remaining steps)

Step 3: JSON Payload Validation
  Input:  application/a2a+json MIME part
  Check:  (a) Valid JSON
          (b) Valid JSON-RPC 2.0 envelope
          (c) Recognized A2A method
          (d) _smtp.timestamp within acceptable window (see §7.3)
          (e) _smtp.nonce not in replay cache (see §7.3)
  Pass:   All checks pass → continue
  Fail:   Any check fails → result: REJECT (reason: "invalid_payload",
          detail: <specific failure>)

Step 4: Agent Signature Verification (if X-A2A-Agent-Signature present)
  Input:  X-A2A-Agent-Signature header + JSON payload
  Check:  (a) Parse header into keyId, alg, sig
          (b) Look up public key by keyId via DNS or Agent Card cache
          (c) If key not cached, query DNS: _a2a-key.<agent>.<domain>
          (d) Compute canonical JSON (RFC 8785) of the payload
          (e) Verify Ed25519 signature against canonical JSON using public key
  Pass:   Signature valid → continue
  Fail:   Signature invalid → result: REJECT (reason: "signature_invalid")
  Absent: No signature header → result depends on policy:
          - Strict mode:  REJECT (reason: "signature_required")
          - Permissive mode: continue with verification.agentSignature = null
  Note:   Implementations SHOULD support both modes. Strict mode is
          RECOMMENDED for production. Permissive mode allows gradual
          adoption of signing.

Step 5: Authority Token Verification (if X-A2A-Authority-Token present)
  Input:  X-A2A-Authority-Token header
  Check:  (a) Decode base64url token
          (b) Parse JWT-like structure (header.payload.signature)
          (c) Verify token signature against issuer's public key
          (d) Check token.sub matches X-A2A-Agent-Id
          (e) Check token.exp > current time
          (f) Check requested action (from A2A intent) is in token.scope.actions
          (g) Check action constraints are satisfied
  Pass:   All checks pass → continue
  Fail:   Any check fails → result: REJECT (reason: "authority_invalid",
          detail: <specific failure>)
  Absent: No authority token → result depends on policy:
          - If receiving agent requires authority for the requested action:
            REJECT (reason: "authority_required")
          - If action is in the receiving agent's "no authority needed" list:
            continue

Step 6: Allowlist and Rate Limiting
  Input:  Sending agent identity (X-A2A-Agent-Id), sending domain
  Check:  (a) Is the sending agent/domain on an explicit blocklist?
          (b) Is the sending agent/domain on an explicit allowlist?
              (If allowlist is enforced, unknown agents are rejected.)
          (c) Has the sending agent exceeded the rate limit?
  Pass:   Not blocked, within rate limits → continue
  Fail:   Blocked or rate-limited → result: REJECT
          (reason: "blocked" or "rate_limited")
```

**After all steps pass:** The message is verified. The implementation SHOULD invoke the agent with the parsed A2A payload and the verification result metadata.

### 7.3 Replay Protection

To prevent replay attacks (re-sending a validly signed message), implementations MUST enforce:

1. **Timestamp window:** The `_smtp.timestamp` field MUST be within ±300 seconds (5 minutes) of the receiving system's current UTC time. Messages outside this window MUST be rejected with reason `"timestamp_expired"`.

2. **Nonce deduplication:** The `_smtp.nonce` field MUST be checked against a cache of recently seen nonces. If the nonce has been seen within the timestamp window, the message MUST be rejected with reason `"replay_detected"`.

3. **Nonce cache:** Implementations MUST maintain a nonce cache with entries expiring after 600 seconds (10 minutes). The cache MAY be bounded by size; if bounded, implementations SHOULD use a minimum capacity of 100,000 entries.

Clock synchronization: Implementations SHOULD use NTP to keep system clocks accurate. The ±300 second window accommodates typical clock drift.

### 7.4 Verification Result

The verification gate produces a structured result that SHOULD be passed to the agent alongside the parsed message:

```json
{
  "verified": true,
  "dkim": {
    "status": "pass",
    "domain": "company-x.com"
  },
  "agentSignature": {
    "status": "pass",
    "keyId": "key-2026-02",
    "agentId": "procurement@company-x.com"
  },
  "authority": {
    "status": "pass",
    "issuer": "cfo@company-x.com",
    "scopes": ["request_quote", "negotiate_price", "approve_purchase"],
    "expiresAt": "2026-03-10T00:00:00Z"
  },
  "rateLimit": {
    "remaining": 94,
    "limit": 100,
    "resetAt": "2026-02-10T15:00:00Z"
  }
}
```

When verification fails, the result MUST include:

```json
{
  "verified": false,
  "failedStep": "signature_invalid",
  "failedReason": "Ed25519 signature does not match payload for keyId=key-2026-02",
  "completedSteps": ["dkim", "a2a_detection", "payload_validation"]
}
```

---

## 8. Operations Over SMTP

### 8.1 Supported Operations

SMTP is an asynchronous, fire-and-forget transport. Not all A2A operations map to it. The following table defines support levels:

| A2A Operation | SMTP Support | Notes |
|---------------|--------------|-------|
| `SendMessage` | **Full** | Core operation. Send a message; receive a reply as a separate email. |
| `SendMessage` (streaming) | **Not supported** | SMTP delivers complete messages. Use HTTPS for streaming. |
| `GetTask` | **Not supported** | Requires synchronous request-response. Use HTTPS. |
| `CancelTask` | **Partial** | Send a cancellation message. No synchronous confirmation. See §8.3. |
| `SubscribeToTask` | **Not supported** | Requires persistent connection. Use HTTPS. |
| `SetTaskPushNotificationConfig` | **Not supported** | Configuration action. Use HTTPS. |
| `ResubscribeToTask` | **Not supported** | Requires persistent connection. Use HTTPS. |

### 8.2 SendMessage

The `SendMessage` operation is the primary mechanism for A2A communication over SMTP. The flow is:

```
Sending Agent                    Receiving Agent
     │                                │
     │  compose A2A-SMTP message      │
     │  ─────────────────────────►    │
     │         (SMTP delivery)        │
     │                                │
     │                                │  detect → verify → invoke
     │                                │
     │    compose A2A-SMTP reply      │
     │  ◄─────────────────────────    │
     │         (SMTP delivery)        │
     │                                │
```

**Request:** The sending agent composes an email with `"method": "SendMessage"` in the JSON payload and sends it via SMTP.

**Response:** The receiving agent processes the message and sends a reply email. The reply:
- MUST include `In-Reply-To` referencing the original `Message-ID`
- MUST include the same `X-A2A-Context-Id` as the original
- MUST use a JSON-RPC response envelope (with `result` or `error`, not `method`)

**No response required:** If the A2A message is informational (no response expected), the sending agent SHOULD set `_smtp.respondBy` to `null` or omit it. The receiving agent MAY choose not to reply.

### 8.3 CancelTask

To cancel a task over SMTP, the sending agent sends a `SendMessage` with a special intent:

```json
{
  "jsonrpc": "2.0",
  "method": "SendMessage",
  "id": "msg_cancel_001",
  "params": {
    "message": {
      "role": "user",
      "parts": [
        {
          "type": "data",
          "mimeType": "application/json",
          "data": {
            "intent": "cancel_task",
            "taskId": "task_def456",
            "reason": "Budget freeze — all procurement paused"
          }
        }
      ],
      "messageId": "msg_cancel_001"
    },
    "configuration": {
      "contextId": "ctx_abc123",
      "taskId": "task_def456"
    }
  }
}
```

The receiving agent SHOULD acknowledge the cancellation with a reply, but the sending agent MUST NOT assume the cancellation was received or processed. For guaranteed cancellation, use HTTPS `CancelTask`.

### 8.4 HTTPS Fallback

Agents SHOULD advertise both SMTP and HTTPS endpoints in their Agent Card when both are supported:

```json
{
  "url": "https://company-x.com/a2a",
  "supportedTransports": [
    {
      "type": "https",
      "url": "https://company-x.com/a2a"
    },
    {
      "type": "smtp",
      "email": "procurement@company-x.com",
      "capabilities": ["SendMessage", "CancelTask"]
    }
  ]
}
```

When a sending agent needs an operation not supported over SMTP (e.g., `GetTask`), it SHOULD fall back to the HTTPS endpoint if advertised in the Agent Card.

---

## 9. Threading and Task Lifecycle

### 9.1 Conversation Threading

An A2A conversation maps to an email thread. The mapping is:

| A2A Concept | Email Equivalent |
|-------------|------------------|
| Context (conversation) | Email thread (linked by `References` header) |
| Context ID | `X-A2A-Context-Id` header |
| Message in context | Individual email in thread |

**New conversation:** The first message in a conversation MUST generate a new `X-A2A-Context-Id` and MUST NOT include `In-Reply-To` or `References`.

**Continuing conversation:** All subsequent messages in the conversation MUST include the same `X-A2A-Context-Id` and MUST use `In-Reply-To` and `References` for email threading.

### 9.2 Task Lifecycle Over SMTP

A2A tasks transition through states: `created → working → input_required | completed | failed | canceled`. Over SMTP, state transitions are communicated through message exchanges:

| A2A Task State | Communicated Via |
|----------------|------------------|
| `created` | Implicit — first message in a conversation. |
| `working` | No explicit message needed. The receiving agent is processing. |
| `input_required` | Reply email with structured request for additional input. |
| `completed` | Reply email with task result in the JSON payload. |
| `failed` | Reply email with JSON-RPC error response. |
| `canceled` | Reply acknowledging cancellation (see §8.3). |

**Long-running tasks:** For tasks that take longer than the `_smtp.respondBy` deadline, the receiving agent SHOULD send an interim status message:

```json
{
  "jsonrpc": "2.0",
  "id": "msg_a1b2c3d4e5f6g7h8i9j0",
  "result": {
    "status": "working",
    "estimatedCompletion": "2026-02-11T10:00:00Z",
    "progress": "Quote is being reviewed by the pricing team"
  }
}
```

---

## 10. Error Handling

### 10.1 Error Response Format

When an error occurs during processing of an A2A-SMTP message, the receiving agent SHOULD send an error reply email using the JSON-RPC error format:

```json
{
  "jsonrpc": "2.0",
  "id": "<original-request-id>",
  "error": {
    "code": <error-code>,
    "message": "<human-readable description>",
    "data": {
      "step": "<which processing step failed>",
      "detail": "<specific failure information>"
    }
  }
}
```

### 10.2 Error Codes

A2A-SMTP defines the following error codes, extending JSON-RPC 2.0 standard codes:

| Code | Name | Description |
|------|------|-------------|
| -32700 | Parse error | JSON payload is malformed. |
| -32600 | Invalid request | JSON-RPC envelope is invalid. |
| -32601 | Method not found | A2A method not recognized or not supported over SMTP. |
| -32602 | Invalid params | Method parameters are invalid or incomplete. |
| -32603 | Internal error | Receiving agent encountered an unexpected error. |
| -32000 | Authority required | Requested action requires an authority token. |
| -32001 | Authority exceeded | Action exceeds the authority token's scope or constraints. |
| -32002 | Task not found | Referenced task ID does not exist. |
| -32003 | Context not found | Referenced context ID does not exist. |
| -32004 | Rate limited | Sending agent has exceeded rate limits. |
| -32005 | Escalated to human | Request requires human approval. See `_smtp.humanInLoop`. |
| -32006 | Unsupported operation | Requested A2A operation is not available over SMTP. |

### 10.3 Silent vs. Explicit Rejection

**At the verification gate (§7):** Messages rejected during verification SHOULD NOT receive an error reply. This prevents information leakage to potential attackers and avoids backscatter spam. The rejection SHOULD be logged locally.

Exception: If the message passes DKIM and agent signature verification but fails authority checks, an error reply with code `-32000` (Authority required) or `-32001` (Authority exceeded) MAY be sent — the sender is verified as legitimate and may benefit from knowing why the request was rejected.

**After verification, during agent processing:** Errors during processing SHOULD receive an error reply to the sending agent.

### 10.4 Delivery Failures

SMTP delivery failures (bounces, NDRs) are handled by the email infrastructure, not the A2A protocol. If a sending agent receives a bounce, it SHOULD:

1. Check if the domain has an HTTPS endpoint in the cached Agent Card
2. If yes, retry the operation over HTTPS
3. If no, report the delivery failure to its human operator

---

## 11. Security Considerations

### 11.1 Threat Model

A2A-SMTP messages traverse the public internet. The following threats are in scope:

| Threat | Mitigation |
|--------|------------|
| **Email spoofing** | DKIM verification (§7.2 Step 1) |
| **Payload tampering** | Agent signature (§7.2 Step 4) |
| **Unauthorized actions** | Authority tokens (§7.2 Step 5) |
| **Replay attacks** | Timestamp + nonce (§7.3) |
| **Denial-of-wallet** | Verification gate — all checks before invocation (§7) |
| **Spam / unsolicited messages** | Allowlists, rate limiting (§7.2 Step 6) |
| **Man-in-the-middle** | DKIM + agent signatures provide end-to-end integrity (not confidentiality) |
| **Key compromise** | Key rotation (see §11.3) |

### 11.2 Limitations

A2A-SMTP does **NOT** provide:

- **End-to-end encryption.** Email content may be visible to mail servers in transit. For confidential data, agents SHOULD use S/MIME or PGP encryption of the `application/a2a+json` part, or transmit sensitive data over HTTPS instead of SMTP.
- **Non-repudiation.** Ed25519 signatures prove that the message was signed by the claimed key, but do not prove that the key's owner intended to send the message (the key could have been compromised). Authority tokens partially address this by requiring human-signed delegation.
- **Real-time revocation.** Key revocation relies on DNS propagation and cache invalidation, which are not instant.

### 11.3 Key Compromise Response

If an agent's private key is suspected to be compromised:

1. The operator MUST remove the public key from DNS immediately.
2. The operator MUST publish a new key with a new `keyId`.
3. The operator SHOULD update the Agent Card with the new key.
4. Receiving agents that cache the old key will continue to accept messages signed with the compromised key until the DNS cache expires. To mitigate this, the operator SHOULD contact known communication partners directly.

### 11.4 Rate Limiting Recommendations

Implementations SHOULD enforce rate limits at the verification gate:

| Limit Type | Recommended Default |
|------------|---------------------|
| Per-agent per-hour | 100 messages |
| Per-domain per-hour | 500 messages |
| Per-IP per-hour | 1000 messages |
| Burst (per-minute) | 10 messages per agent |

Rate limits SHOULD be configurable by the receiving agent's operator. Rate limit responses SHOULD include `Retry-After` semantics in the error response data:

```json
{
  "error": {
    "code": -32004,
    "message": "Rate limited",
    "data": {
      "retryAfter": "2026-02-10T15:05:00Z",
      "limit": 100,
      "remaining": 0,
      "resetAt": "2026-02-10T16:00:00Z"
    }
  }
}
```

---

## 12. Interoperability

### 12.1 A2A Core Compatibility

This specification targets A2A core version 0.3. Implementations MUST set `X-A2A-Version: 0.3` and MUST reject messages with `X-A2A-Version` values whose major version component differs.

When A2A core releases a new version, this binding specification will be updated accordingly. The `X-A2A-SMTP-Binding` header allows independent versioning of the SMTP binding.

### 12.2 Legacy Email Client Compatibility

An A2A-SMTP message is a valid MIME email. Legacy email clients:
- Will display the `text/plain` part (human-readable summary)
- Will ignore the `application/a2a+json` part (unknown MIME type)
- Will display attachments normally
- Will thread replies using standard `In-Reply-To` / `References` headers

This ensures A2A-SMTP messages are never "lost" — at worst, they're read by a human who can forward them or take manual action.

### 12.3 Version Negotiation

A2A-SMTP does not define a pre-communication version negotiation mechanism (SMTP is fire-and-forget). Instead:

1. The sending agent checks the receiving agent's Agent Card for supported binding versions.
2. If the Agent Card is unavailable, the sending agent SHOULD use the latest stable binding version.
3. If the receiving agent receives a message with an unsupported binding version, it SHOULD send an error reply with code `-32006` and a `data.supportedVersions` field listing its supported versions.

---

## 13. Conformance

### 13.1 Conformance Levels

This specification defines two conformance levels:

**Level 1 — Basic (REQUIRED for all implementations):**
- Compose and parse A2A-SMTP messages (§2, §3)
- Set and read all required headers (§4.1)
- Detect A2A-SMTP messages (§6)
- Support `SendMessage` operation (§8.2)
- Generate and verify `_smtp.timestamp` and `_smtp.nonce` (§7.3)
- Generate human-readable `text/plain` part (§2.2)

**Level 2 — Full (RECOMMENDED for production deployments):**
- All of Level 1, plus:
- Agent signature generation and verification (§4.4, §7.2 Step 4)
- Authority token generation and verification (§7.2 Step 5)
- DNS-based agent discovery (§5)
- Distributed tracing headers (§4.3)
- Full verification gate (§7)
- Attachment handling (§2.5)

An implementation MUST declare its conformance level in its Agent Card:

```json
{
  "supportedTransports": [
    {
      "type": "smtp",
      "email": "agent@example.com",
      "conformanceLevel": 2
    }
  ]
}
```

### 13.2 Implementation Requirements Summary

| Requirement | Level 1 | Level 2 |
|-------------|---------|---------|
| Compose A2A-SMTP messages | MUST | MUST |
| Parse A2A-SMTP messages | MUST | MUST |
| Generate `text/plain` fallback | MUST | MUST |
| Set required headers | MUST | MUST |
| Timestamp + nonce for replay protection | MUST | MUST |
| Agent signature (sign outbound) | MAY | MUST |
| Agent signature (verify inbound) | MAY | MUST |
| Authority tokens | MAY | MUST |
| DNS agent discovery | MAY | MUST |
| Verification gate (full chain) | SHOULD | MUST |
| Trace headers | MAY | SHOULD |
| Attachment handling | MAY | MUST |
| Error replies | SHOULD | MUST |

---

## 14. IANA Considerations

This specification uses an unregistered media type `application/a2a+json`. If this specification is adopted beyond draft status, registration with IANA per [RFC 6838](https://www.rfc-editor.org/rfc/rfc6838) SHOULD be pursued.

The `X-A2A-*` header prefix is used for all protocol-specific headers. Per [RFC 6648](https://www.rfc-editor.org/rfc/rfc6648), the `X-` prefix is deprecated for new headers, but is used here for practical compatibility with email infrastructure that may filter or reject non-standard headers without the `X-` prefix.

---

## 15. References

### 15.1 Normative References

- [RFC 2045](https://www.rfc-editor.org/rfc/rfc2045) — MIME Part One: Format of Internet Message Bodies
- [RFC 2046](https://www.rfc-editor.org/rfc/rfc2046) — MIME Part Two: Media Types
- [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) — Key words for use in RFCs to Indicate Requirement Levels
- [RFC 5322](https://www.rfc-editor.org/rfc/rfc5322) — Internet Message Format
- [RFC 6376](https://www.rfc-editor.org/rfc/rfc6376) — DomainKeys Identified Mail (DKIM) Signatures
- [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words
- [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) — JSON Canonicalization Scheme (JCS)
- [A2A Protocol Specification v0.3](https://a2a-protocol.org/latest/) — Agent-to-Agent Protocol
- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)

### 15.2 Informative References

- [RFC 6648](https://www.rfc-editor.org/rfc/rfc6648) — Deprecating the "X-" Prefix
- [RFC 6838](https://www.rfc-editor.org/rfc/rfc6838) — Media Type Specifications and Registration Procedures
- [OpenTelemetry Trace Context](https://www.w3.org/TR/trace-context/) — W3C Recommendation
- [Ed25519](https://ed25519.cr.yp.to/) — High-speed high-security signatures

---

## Appendix A: Complete Example — Quote Request

See `examples/quote-request.eml` for a complete, parseable example email demonstrating a B2B quote request with agent signature, authority token, and distributed tracing headers.

## Appendix B: Complete Example — Error Response

See `examples/error-response.eml` for a complete example of an error response to an unauthorized request.

## Appendix C: Changelog

### 1.0.0-draft.1 (2026-02-11)
- Initial draft specification.
