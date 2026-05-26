# Evidence Bundle v0.1

A portable format for shipping **evidence packets** between systems: RAG citation packs, audit excerpts, signed compliance disclosures, incident-response artifacts, regulatory submissions.

> Status: v0.1 draft. JSON Schema at [`evidence-bundle.schema.json`](./evidence-bundle.schema.json). Examples at [`examples/`](./examples).

## Goals

1. **One directory** = one bundle. Anything else is wrong.
2. **One manifest** at the root tells you everything: what's in it, where it came from, what's related to what, and who signed it.
3. **Every item is hashed.** The manifest carries sha256 + size for every file under `content/`. Tampering with a file invalidates the manifest. Tampering with the manifest invalidates the signature.
4. **No magic.** Pure JSON Schema, pure files. Anyone can parse a bundle without our code.

## Filesystem layout

```
my-bundle/
  manifest.json          <- conforms to evidence-bundle.schema.json
  content/
    source-a.pdf
    source-b.json
    summary.md
    …
```

`manifest.json` is required. Everything else lives under `content/`. The format is intentionally agnostic about whether the directory is shipped as a `.tar`, a `.zip`, an OCI artifact, or just pushed to S3 — that's a transport choice.

## Manifest shape

A manifest has five top-level sections:

| Section | Required? | Purpose |
|---|---|---|
| `evidence_bundle_version` | yes | Always `"0.1"` for this draft. |
| `bundle` | yes | Identity + audit metadata (id, subject, purpose, created_at, creator, expires_at, labels). |
| `items[]` | yes | One entry per file under `content/`: `id`, `path`, `media_type`, `sha256`, `size_bytes`, optional `source_uri` + `retrieved_at`. |
| `relationships[]` | optional | Typed edges between items: `cites`, `supersedes`, `derived-from`, `contradicts`, `summarizes`, `redaction-of`. Each is `{ subject, predicate, object }`. |
| `provenance` | optional | Cross-spec references: agent card URI, tool card URI, prompt-provenance URI, OTel trace id, model id, retrieval query. |
| `signature` | optional | `{ algorithm, signer, value, signed_at }`. Covers the canonical JSON of the manifest minus the `signature` block itself. |

See the [JSON Schema](./evidence-bundle.schema.json) for the normative constraints.

## Hash & signature canonicalization

- `sha256` values cover the **bytes on disk** of the item file, lowercase hex.
- The signature, when present, covers the **canonical JSON serialization** of the manifest **with the `signature` field removed**, hashed with sha256, then signed using the named algorithm.
- Canonical JSON = sorted object keys, no insignificant whitespace, UTF-8 (per [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) JCS conventions).

## Purposes

The `bundle.purpose` enum gives downstream consumers a fast routing hint:

- `rag-citation-pack` — the sources that backed an LLM answer
- `audit-evidence` — files supporting a finding in an audit report
- `compliance-disclosure` — what a vendor sends for a SOC2 / HIPAA-readiness review
- `incident-response` — artifacts gathered during an IR ticket
- `due-diligence` — vendor procurement packet
- `regulatory-submission` — what gets uploaded to a regulator portal
- `other` — escape hatch

## Composes with

- [**`prompt-provenance-spec`**](https://github.com/mizcausevic-dev/prompt-provenance-spec) — reference a prompt-provenance doc via `provenance.prompt_provenance_uri`.
- [**`agent-cards-spec`**](https://github.com/mizcausevic-dev/agent-cards-spec) — reference the producing agent via `provenance.agent_card_uri`.
- [**`mcp-tool-card-spec`**](https://github.com/mizcausevic-dev/mcp-tool-card-spec) — reference the producing tool via `provenance.tool_card_uri`.
- [**`hash-attestation-rs`**](https://github.com/mizcausevic-dev/hash-attestation-rs) — sign the manifest using ed25519 over canonical JSON.
- [**`bls-attestation-broker`**](https://github.com/mizcausevic-dev/bls-attestation-broker) — multi-signer attestation via BLS12-381 aggregation.

## What we are NOT doing

- We do not define a transport (tar / zip / OCI / S3 — pick yours).
- We do not define an encryption format (use whatever your transport supports).
- We do not assert a retention policy — that's the consumer's call, but `bundle.expires_at` can hint.
- We do not define a tool API — the spec is bytes on disk.

## License

[AGPL-3.0-or-later](./LICENSE)
