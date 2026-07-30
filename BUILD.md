# PrivateMind — Build Plan

_The site is the spec. Every promise in **How it works** and the **Security Architecture** maps to a component we either already have or need to build. This is the living plan — edit this file and the `/build.html` view updates._

---

## Status legend

- 🟢 **Have it** — exists in Raoul's stack, reusable as-is or with light glue
- 🟡 **Partial** — pieces exist; needs assembly/productizing
- 🔴 **Net-new** — must be built; where the risk *and* the differentiation live

---

## Component backlog

| # | Site promise | Component | Status |
|---|---|---|---|
| 1 | "Map your knowledge" (docs, folders, email, records) | **Ingestion + connectors** — parse PDF/DOCX/XLSX/OCR; pull from folders, email (IMAP/Gmail), records | 🟡 Partial |
| 2 | "Indexed into a local, searchable memory" | **Local vector store + local embeddings** (vectors never leave) | 🟢 Have it (**QMD**) |
| 3 | Step 2: "Local model finds the relevant slice" | **Local RAG retrieval** (embed query → top-k local) | 🟢 Have it (QMD) |
| 4 | Step 3: "Local redaction + tokenization" | **Reversible PII/entity tokenizer** | 🔴 **Net-new (the moat)** |
| 5 | Step 4: "Claude reasons over placeholders (your key, zero-retention)" | **LLM routing + tokenized-prompt assembly + key/zero-retention config** | 🟡 Partial |
| 6 | Step 5: "Local re-hydration" | **Reverse-substitution** into the answer | 🔴 Net-new (pairs with #4) |
| 7 | "Fully local AI" mode | **Ollama + capable local model**, wired as an alternate route | 🟡 Partial |
| 8 | "You set the dial" | **Privacy-routing config** — per source/entity: local-only \| tokenize \| pass-through | 🔴 Net-new |
| 9 | "Ask it anything" | **Owner-facing local UI** (localhost chat) | 🟡 Build (small) |
| 10 | "Runs on your machine / a small box" | **Packaging/installer** (+ appliance for top tier) | 🔴 Net-new |
| 11 | "Keep it sharp" (care plan) | **Re-ingest + re-index + monitoring** | 🟡 Manual first |

## Reusable vs net-new (the headline)

**Not starting from zero.** The RAG brain (**QMD** from the memory vault) and Claude orchestration (**Mission Control / Agent SDK / skills**) already work and are reusable. The genuinely **net-new** work is:

1. **The reversible tokenizer + re-hydration** (#4, #6) — the moat, and the one thing that can't be faked. **Build this first.**
2. **Packaging** so a non-technical owner can run it (#10).
3. **Owner UI + privacy-dial config** (#9, #8).

---

## MVP critical path (first client, e.g. Reyn / Esco Laundry)

The **Starter tier** is the MVP. It skips the two heaviest bits (appliance + fully-local mode) and runs on the client's existing PC:

```
ingest docs  →  local index (REUSE QMD)  →  retrieve slice
   →  TOKENIZE (build)  →  Claude via client key  →  RE-HYDRATE (build)
   →  localhost chat UI (build-light)
```

Four reused/light pieces + **one hard new piece (the tokenizer)**. Build the tokenizer, glue it to what exists, demo it on Reyn's PC — no appliance, no local-LLM hardware.

> Note: a laundromat is a lighter-data business (invoices, vendor/equipment records, schedules) — great to prove the pipeline, but a document-heavy business or the special-needs vertical would showcase more.

## Phases

- **Phase 0 — Prove the moat:** standalone tokenizer (detect → tokenize → re-hydrate) as a CLI/service; validate on real business docs.
- **Phase 1 — MVP:** the critical path above, one client, hybrid mode on their PC.
- **Phase 2 — Productize:** connectors (email/records), privacy-dial config, packaging/installer.
- **Phase 3 — Premium:** fully-local mode (Ollama), on-prem appliance, care-plan automation.

---

## The tokenizer — detailed spec (net-new core)

**Purpose:** before any text (the question + retrieved context) leaves the machine for the cloud LLM, replace sensitive entities with stable, reversible placeholders; after the LLM answers, substitute the real values back. **The mapping never leaves the machine.**

### Entity types (detect → placeholder)
`PERSON_n`, `ORG_n`/`CUSTOMER_n`, `AMT_n` (money), `DATE_n`, `PHONE_n`, `EMAIL_n`, `ADDR_n`, `ID_n` (invoice/account #), `GOVID_n` (SSN/EIN), plus **client-defined dictionaries** (their customer names, project names, SKUs) — configurable.

### Reversible mapping (data model)
- **Request-scoped map**: `placeholder ↔ { original, entityType, spans[] }`, held in memory locally for the call's duration.
- **Consistency within a request**: same original → same placeholder (so the LLM can correlate "PERSON_1 owes AMT_1").
- **Regenerated per request** by default (don't leak stable tokens across calls); optional per-session persistence for multi-turn continuity, gated by the privacy dial.
- Placeholder format that won't collide with real content or get reformatted by the model: `⟦PERSON_1⟧`.

### Flow (redact → call → re-hydrate)
1. Assemble outgoing payload = question + retrieved chunks.
2. **Detect** entities (Presidio analyzers + custom recognizers/dictionaries).
3. **Replace** spans → placeholders; build the mapping.
4. Send tokenized payload to Claude (**client's key, zero-retention**).
5. Receive answer (contains placeholders).
6. **Re-hydrate**: substitute placeholders → originals from the mapping.
7. Discard the mapping (or persist per dial).

### Hard parts / edge cases
- **Recall gaps = leakage.** Detection misses leak. Mitigate: conservative defaults, client dictionaries, and an optional **"review before send"** for high-sensitivity data.
- **Over-redaction = uselessness.** Tokenizing a date the model needs to reason about breaks the answer. → the **privacy dial** picks which entity types to tokenize per source.
- **Math on amounts.** If the LLM must compute on `$` values, tokenizing kills it. Option: **do arithmetic locally** and pass results, or accept sending amounts. Per-dial choice.
- **Cross-chunk consistency** so entities correlate.
- **Placeholder fidelity.** Instruct the model to keep placeholders verbatim; re-hydrate with tolerant matching in case it reformats.

### The privacy dial
Per source (or per entity type): `local_only` (never send) \| `tokenize` \| `passthrough`. Keep the most sensitive records local-only; tokenize the middle; send routine questions straight through.

### Tech choice
**Microsoft Presidio** (`presidio-analyzer` + `presidio-anonymizer`) in a small **local Python service** (FastAPI), called by the Node orchestration layer. Add custom recognizers for business entities + client dictionaries. Everything runs locally.

### Prompt contract with Claude
> "You will receive text containing placeholder tokens like `⟦PERSON_1⟧`. Treat each as an opaque, stable identifier. Reason over them normally, but **reproduce placeholders exactly** in your answer — never invent or guess their real values."

---

## Open questions / risks
- **Detection recall** on real business docs — needs testing on Reyn's actual data before promising airtight.
- **Amount arithmetic** — decide the local-math approach vs. sending values.
- **Packaging for non-technical owners** (#10) is underestimated — installer/appliance is real work.
- **Hardware** for the fully-local tier (Phase 3) — capable, costly; pin the appliance spec later.
- **Client Claude/Codex key** — set zero-retention/no-training; key stays local; handle securely.
