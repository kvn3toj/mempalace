# TierraMadre Memory Layer — Design Spec

**Date:** 2026-04-13
**Status:** Approved (pending implementation plan)
**Scope:** Design of a memory layer backed by mempalace for TierraMadre's guest, user, multiplier, and product-view data.

---

## 1. Context

**TierraMadre** is a Colombian emerald sales platform. Its operational data lives in Google Sheets + Google Drive:

- Guest invitations (short-code + PIN, device-bound)
- Guest price **multipliers** (1.0–4.0 per invitation)
- Ambassador/asesor profiles
- Product view tracking (per guest, per invitation)
- Quotations and sales

**Mempalace** is a local-first memory system with:

- ChromaDB (verbatim drawers with semantic search)
- SQLite knowledge graph (temporal entities + triples with `valid_from`/`valid_to`)
- MCP server exposing tools to Claude

The goal is to give the asesor **a Claude-assisted memory** of each guest — preferences, interactions, decisions — without replacing Sheets as the operational source of truth.

---

## 2. Chosen approach

**Approach C — Mempalace as "the asesor's memory brain"**

Mempalace does **not** replace Sheets. It observes operational events and stores only what is *semantically useful*: guest profiles, interaction narratives, learned preferences, commercial decisions, and their justifications.

**Rejected alternatives:**

- **Approach A** (mempalace as the operational DB) — high business risk; ChromaDB/SQLite are not designed for transactional production writes at scale.
- **Approach B** (mempalace as a passive analytics sink) — wastes mempalace's strengths; produces duplicated raw data without context.

---

## 3. Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  TierraMadre (operational, unchanged)                         │
│    Google Sheets:  Invitations | ProductViews | Users | ...   │
│    Google Drive:   media                                      │
└─────────────────────────┬────────────────────────────────────┘
                          │ operational events
                          ▼
┌──────────────────────────────────────────────────────────────┐
│  Memory Extractor  (new component)                            │
│    - Pulls deltas from Sheets on a schedule                   │
│    - Applies "memorability" rules (not every event entered)   │
│    - Emits drawers + KG triples to mempalace                  │
└─────────────────────────┬────────────────────────────────────┘
                          │ filtered signals
                          ▼
┌──────────────────────────────────────────────────────────────┐
│  Mempalace — wing: tierra_madre                               │
│                                                               │
│    Knowledge Graph  (SQLite, temporal)                        │
│      entities: guest_*, asesor_*, product_item_*, invitation_*│
│      triples:  (guest, viewed, product, ts, multiplier)       │
│                (guest, prefers, tag, valid_from, confidence)  │
│                (asesor, created_invitation, invitation_X)     │
│                (guest, has_multiplier, "2.5", valid_from/to)  │
│                                                               │
│    Drawers  (ChromaDB, verbatim text)                         │
│      rooms: guests | interactions | preferences               │
│             | sales-context  (+ existing code rooms)          │
└─────────────────────────┬────────────────────────────────────┘
                          │ MCP queries
                          ▼
┌──────────────────────────────────────────────────────────────┐
│  Claude (MCP) — consulted by the asesor                       │
│    "Briefing on Juan before his Saturday visit"               │
│    "Why did I raise Juan's multiplier to 2.5?"                │
│    "Which guests need follow-up?"                             │
└──────────────────────────────────────────────────────────────┘
```

### Design principles

1. Sheets never changes — zero operational risk.
2. Mempalace is memory, not a ledger — stores what gives the asesor context, not every click.
3. Three kinds of signal flow in: **structured** (KG triples), **narrative** (drawers), **derived** (inferred preferences from patterns).
4. The Memory Extractor is the filtering brain — it decides what is *memorable*.

---

## 4. Knowledge Graph model

### Entity types

| Type | Name prefix | Example | Properties (JSON) |
|------|-------------|---------|-------------------|
| `asesor` | `asesor_` | `asesor_maria_lopez` | `{email, displayName, role, joinedDate, tmSlug}` |
| `guest` | `guest_` | `guest_juan_perez_a4b2` | `{displayName, contactType, contact, currencyMode}` |
| `product` | `product_` | `product_item_234` | `{item, nombre, peso, color, calidad, precioCOP}` |
| `invitation` | `invitation_` | `invitation_ABC123` | `{shortCode, pricingMode, durationHours, createdAt}` |
| `collection` | `collection_` | `collection_vault_verde` | `{name, isExclusive}` |

**Guest naming:** `guest_<slug>_<hash4>` to avoid collisions when two guests share a name. The hash is stable (derived from normalized contact).

**Lazy creation:** products become entities **only** when someone interacts with them. The full catalog stays in Sheets.

### Core predicates

**Persistent relationships:**

```
(asesor_maria, created_invitation, invitation_ABC123)
    valid_from: 2026-04-10T14:00

(invitation_ABC123, invited, guest_juan_a4b2)
    valid_from: 2026-04-10T14:05   # on activation

(guest_juan_a4b2, has_multiplier, "2.5")
    valid_from: 2026-04-10T14:00
    valid_to: 2026-04-10T20:00     # expires with the invitation
    source_closet: drawer_sales-context_<id>

(guest_juan_a4b2, prefers, "verde-muzo")
    valid_from: 2026-04-12T10:00
    confidence: 0.85
```

**Events (point-in-time triples):**

```
(guest_juan_a4b2, viewed, product_item_234)
    valid_from: 2026-04-10T14:30:15
    valid_to:   2026-04-10T14:30:15
    properties: {duration_sec: 45, currency: "COP", shown_price: 8500000}

(guest_juan_a4b2, favorited, product_item_234)
(guest_juan_a4b2, asked_about, product_item_234)
```

**Commercial decisions:**

```
(asesor_maria, increased_multiplier_for, guest_juan_a4b2)
    properties: {from: 2.0, to: 2.5, reason_closet: drawer_<id>}

(guest_juan_a4b2, bought, product_item_234)
    properties: {final_price_cop: 9200000, via: "cotizacion_xyz"}
```

### Why this works

- **Temporal native** — `valid_from`/`valid_to` is built into mempalace's KG; we know *when* Juan started preferring Muzo.
- **Multiplier as a time-bounded fact** — not a column, a fact with a lifetime; when the invitation expires, the triple expires.
- **Source closet** — each triple can link to the drawer justifying it (answers "why did Maria raise the multiplier?" with her own verbatim reasoning).
- **Confidence for inferred facts** — `prefers verde-muzo` with `confidence: 0.85` means "inferred from 8 views, not yet confirmed by the asesor."

### What we do NOT model as entities

- One entity per view (noise — each view is a triple).
- Untouched catalog products.
- Technical session artifacts (device tokens, PINs, IPs).

---

## 5. Drawer schema and rooms

Drawers store **verbatim text** (never summarized). KG stores structured facts; drawers hold the narrative context that gives those facts meaning.

### New rooms in `wing: tierra_madre`

| Room | Purpose | Written by |
|------|---------|------------|
| `guests` | Consolidated per-guest profile | Memory Extractor + asesor |
| `interactions` | Narrative of each session or contact | Asesor via MCP |
| `preferences` | Learned preferences with evidence | Memory Extractor |
| `sales-context` | Commercial decisions + justifications | Asesor via MCP |

These coexist with the already-mined code rooms (`frontend`, `backend`, etc.) in the same wing. Search filters by room.

### Drawer metadata

```python
{
  "wing": "tierra_madre",
  "room": "guests",
  "hall": "hall_profile",                     # optional sub-classification
  "content": "<verbatim text>",               # never summarized
  "source_file": "mcp://asesor_maria/guest_juan_a4b2",  # virtual
  "added_by": "mcp",
  "filed_at": ISO8601,
  # Business metadata (flat, str/int/float — ChromaDB constraint):
  "guest_id": "guest_juan_a4b2",
  "asesor_id": "asesor_maria",
  "invitation_id": "invitation_ABC123",       # when applicable
  "kind": "profile | session | preference | decision"
}
```

### Halls per room

| Room | Halls |
|------|-------|
| `guests` | `hall_profile`, `hall_relationship`, `hall_notes` |
| `interactions` | `hall_visit`, `hall_whatsapp`, `hall_meeting`, `hall_cotizacion` |
| `preferences` | `hall_confirmed`, `hall_inferred`, `hall_rejected` |
| `sales-context` | `hall_multiplier`, `hall_pricing`, `hall_objection`, `hall_closing` |

### Example drawers

**`guests/hall_profile`:**

```
Juan Perez, esposa Carla, 45 años.
Referido por Roberto Gomez (cliente 2024).
Vive en Cali, ejecutivo sector petrolero.
Busca anillo compromiso - renovacion votos 25 años.
Presupuesto mencionado: 15-25M COP.
Prefiere piedras con historia/certificacion clara.
Contacto: WhatsApp +57 300 123 4567.
```

**`interactions/hall_whatsapp`:**

```
2026-04-11 09:15 — WhatsApp:
Juan: "Buenos dias Maria, vi las esmeraldas que me mandaste.
La #234 me encanta pero me parece un poco pequena para lo que
estamos pensando. Hay algo parecido de 4-5 quilates?"
Maria: [envio item 198 y 267]
Juan: "El 267 es precioso. Es Muzo real? Carla ama ese verde."
Maria: "Si, certificacion ICA. Precio con tu multiplicador: 22M"
Juan: "Me encanta. Podemos vernos el sabado?"
```

**`preferences/hall_inferred`:**

```
Patron detectado 2026-04-12:
Juan ha visto 8 productos en 3 sesiones.
6 de 8 son verde Muzo (75%).
5 de 8 tienen peso > 3ct.
4 de 8 son talla ovalada.
Confidence: 0.82
Evidencia: vistas items [234, 267, 198, 312, 445, 567, 234, 267]
```

**`sales-context/hall_multiplier`:**

```
2026-04-10 14:00 — Subi multiplicador de Juan de 2.0 a 2.5.
Razon: Juan es referido calidad-alta, valora exclusividad.
Roberto (quien lo refirio) compro con 2.3 y cerro. El margen
extra me da espacio para ajustar si objeta. Si objeta fuerte,
bajo a 2.2. No bajar mas que eso.
```

---

## 6. MCP tools

The existing mempalace MCP server is extended with a `tm_*` namespace — no separate server.

### Generic tools (used as-is)

| Tool | Example use |
|------|-------------|
| `mempalace_search(query, wing, room, limit)` | Find conversations mentioning Muzo |
| `mempalace_kg_query(entity, direction="both")` | Everything we know about Juan |
| `mempalace_kg_query(entity, as_of=timestamp)` | What we knew a month ago |
| `mempalace_kg_timeline(entity)` | Chronology of invitation → views → sale |
| `mempalace_add_drawer(...)` | Asesor adds a post-visit note |
| `mempalace_kg_add(...)` / `mempalace_kg_invalidate(...)` | Record or expire facts |

### New read tools

**`tm_guest_profile(guest_id) -> dict`**
Consolidates into one response:

- `hall_profile` drawer (narrative)
- Current triples: multiplier, confirmed preferences, active asesor
- Last 5 interactions (`hall_visit` + `hall_whatsapp`)
- Stats: total views, favorited products, objection rate

**`tm_guest_timeline(guest_id, since=None) -> list`**
Ordered chronology: invitation, views, chats, commercial decisions. One entry per relevant triple + linked drawer.

**`tm_suggest_multiplier(guest_id) -> dict`**
Heuristic based on:

- View rate per product (engagement signal)
- Guest's prior purchases
- Multipliers used by similar guests at close time
- Referral chain (chain of trust)

Returns `{suggested: 2.3, range: [2.0, 2.6], reasoning_drawers: [...]}`.

**`tm_guest_interests(guest_id, min_confidence=0.7) -> list`**
Inferred + confirmed preferences with supporting evidence.

**`tm_asesor_dashboard(asesor_id, window="30d") -> dict`**
Active guests, conversions, average multiplier, most-viewed products across the asesor's portfolio, guests needing follow-up (seen > 7 days ago with no quotation).

### New write tools

**`tm_record_view(guest_id, product_item, shown_price_cop, multiplier_used, duration_sec) -> bool`**
Adds `(guest, viewed, product_item)` triple with properties. Also updates inferred preferences when thresholds cross (e.g. 5+ views of Muzo → emit `prefers Muzo` with confidence 0.7).

**`tm_record_interaction(guest_id, kind, content, asesor_id) -> drawer_id`**
Asesor adds a drawer to `interactions` with the correct `hall` based on `kind`. If `kind in {cotizacion, closing}`, also emits KG triples automatically.

**`tm_set_multiplier(guest_id, value, reason_text, asesor_id) -> bool`**

1. Writes to Sheets first (via TierraMadre API). If Sheets fails → aborts.
2. Creates drawer in `sales-context/hall_multiplier` with `reason_text`.
3. Invalidates prior `(guest, has_multiplier, X)` triple.
4. Adds new `(guest, has_multiplier, value)` triple with `source_closet` pointing to the drawer.

**`tm_confirm_preference(guest_id, preference, evidence_text) -> bool`**
Promotes an inferred preference to confirmed — moves hall from `hall_inferred` to `hall_confirmed`, raises confidence to 1.0.

**`tm_merge_guest(from_id, to_id) -> bool`** — idempotent dedup when the same contact is detected under two guest IDs.

**`tm_forget_guest(guest_id) -> bool`** — deletes entity, triples, drawers related to a guest. Logs the deletion in the WAL for audit.

---

## 7. Memory Extractor (ingest from Sheets)

### Two operating modes

**Mode A — Scheduled pull (cron):** a Python process runs every 15 minutes, reads Sheets, processes deltas via checkpoints, writes to mempalace.

- Pros: simple, requires no TierraMadre changes, fault-tolerant.
- Cons: up to 15 min of lag.

**Mode B — Real-time push (webhook):** TierraMadre calls `/api/memory-extract` after writing key endpoints (`invitations`, `product-views`, `cotizacion-save`).

- Pros: no lag.
- Cons: requires changes to TierraMadre; needs a new endpoint.

**Decision:** start with **Mode A** to validate the design without touching TierraMadre. Migrate to Mode B only for endpoints where lag hurts (live views).

### Structure

```
mempalace/
  extractors/
    tm_extractor/
      __init__.py
      config.py          # Spreadsheet IDs, creds path, checkpoint dir
      sheets_client.py   # Google Sheets (service account)
      checkpoint.py      # Last processed row per sheet
      rules.py           # ← where "memorability" lives
      emitter.py         # Translates events to drawers + triples
      runner.py          # Main loop: pull delta → rules → emit
  cli.py                 # mempalace tm-extract --once | --watch | --backfill
```

### Memorability rules (core of the design)

**Invitations sheet:**

- **New invitation** → create `invitation_*` entity, create/find `guest_*` entity, add triples (`asesor created_invitation`, `invitation has_multiplier`), emit `guests/hall_profile` drawer with verbatim metadata.
- **Invitation activated** (guest entered PIN) → `(invitation, invited, guest)` triple, drawer in `interactions/hall_visit`.
- **Invitation expired unused** → triple `expired_unused`, drawer in `sales-context/hall_objection` (feeds follow-up signal).

**ProductViews sheet:**

- **Individual view** → triple only, no drawer (avoid noise).
- **Threshold crossed** (5+ views of same color/quality) → triple `(guest, prefers, tag)` with confidence 0.75 + drawer in `preferences/hall_inferred`.
- **Long session** (>10 min) or **high engagement** → drawer in `interactions/hall_visit` with verbatim session summary.
- **View of vault-exclusive or special-collection product** → always emit a drawer (high signal).

**Cotizaciones / decisions:**

- **Quotation exported** → drawer in `interactions/hall_cotizacion`, triple `received_quotation`.
- **Purchase recorded** (product status → SOLD) → triple `(guest, bought, product)` + drawer in `sales-context/hall_closing`. If prior inferred preferences match the purchased product, promote confidence to 0.95.

### What does NOT enter mempalace

- Technical session data: device tokens, raw session IDs, IPs.
- Individual views as drawers (only as triples).
- Quotations saved but not exported.
- Untouched catalog products.
- UI preferences: themes, languages.

### Runner

```python
def run_once():
    for sheet_name, handler in RULES.items():
        last_row = checkpoint.get(sheet_name)
        new_rows = sheets.read_since(sheet_name, last_row)
        for row in new_rows:
            events = handler(row)
            for event in events:
                emitter.emit(event)
            checkpoint.advance(sheet_name, row.id)

def run_watch(interval_sec=900):
    while True:
        try:
            run_once()
        except Exception as e:
            diary_write(agent="tm_extractor", entry=str(e), topic="error")
        time.sleep(interval_sec)
```

### Idempotency and errors

- **Triple dedup:** triples with the same `(subject, predicate, object, valid_from)` are ignored.
- **Deterministic drawer IDs:** hash of `{sheet}_{row_id}_{kind}` — retries never duplicate.
- **Rule failure:** isolated; logs via `diary_write(agent="tm_extractor")`, skips the row, continues.
- **Recovery:** if mempalace gets corrupted, delete the checkpoint and re-extract from Sheets (eventually consistent).

### Privacy

- Guest phone/email lives in drawers and entities (required for context).
- Mempalace is **local** (`~/.mempalace`) — never leaves the asesor's machine.
- Per-asesor palace vs. shared palace on an internal server with auth is a **future decision** (out of v1 scope).

---

## 8. Edge cases

### Guest identity

- Canonical `guest_id` derived from `normalize(contact)` (phone/email) + 4-char hash.
- If contact is missing at invitation time → temporary `guest_pending_<shortCode>`.
- When contact is later captured, `tm_merge_guest(from_pending, to_canonical)` moves all triples/drawers and invalidates the pending entity.

### Guest shared between asesores

- One `guest_*` entity, multiple `(asesor_X, invited, guest_Y)` triples at different `valid_from`.
- `tm_guest_profile` shows the full timeline.
- `tm_asesor_dashboard` filters to triples mentioning the consulting asesor.
- Lead ownership is a business decision — mempalace only surfaces history.

### Contradictory preferences

- Preference triples have `valid_from` and can be invalidated.
- If a recent 30-day window contradicts a prior preference with lower confidence, the extractor emits `kg_invalidate` + a new triple.
- `tm_guest_interests` returns only currently valid preferences, ordered by confidence and recency.

### Multiplier: operational vs. memory

- **Sheets is the operational source of truth** (what the frontend actually applies).
- Mempalace stores **history + reasoning**.
- `tm_set_multiplier` writes to Sheets first; if Sheets fails, mempalace is not updated (avoids divergence).
- `tm_guest_profile` includes a warning when the current KG triple disagrees with Sheets.

### Right to be forgotten

- `tm_forget_guest(guest_id)` removes entity, triples, and drawers linked to a guest. The deletion event itself is logged in the WAL for audit purposes, but the original content is removed.

### Concurrency

- ChromaDB + SQLite handle local sequential writes.
- For a future shared palace: per-`guest_id` write locks in the extractor.
- Drawers are append-only (unique IDs) — never overwritten, only added.

### Historic backfill

- `mempalace tm-extract --backfill --since YYYY-MM-DD` processes a historic range.
- Memorability rules apply the same way — no low-value drawers (individual views) are generated in retrospect.
- Run once during system initialization.

---

## 9. Testing strategy

### Unit tests — `tests/test_tm_extractor/`

- `test_rules.py` — each memorability rule under each trigger condition, plus negative cases (below-threshold input must not emit).
- `test_emitter.py` — idempotent drawer IDs, triple dedup, `merge_guest` moves all references.
- `test_checkpoint.py` — recovery from crash, skip already-processed rows.
- `test_guest_identity.py` — phone normalization, pending-to-canonical merge, same-contact-different-invitations dedup.

### Integration tests — `tests/test_tm_integration/`

- Fixture: mock Sheets with ~20 synthetic rows covering all rule paths.
- Fixture: isolated temporary palace (existing pattern in `conftest.py`).
- End-to-end: run `run_once()` with the mock Sheets; assert resulting drawers + triples.

### MCP tool tests — `tests/test_tm_mcp/`

- `tm_guest_profile` consolidates drawers + KG correctly.
- `tm_suggest_multiplier` applies the similar-guests heuristic.
- `tm_asesor_dashboard` flags stale follow-ups.
- `tm_forget_guest` removes everything, WAL records the deletion.

### Manual smoke test

`scripts/tm_smoke.py`:

1. Creates a synthetic guest in mock Sheets.
2. Simulates 10 views, 1 quotation, 1 purchase.
3. Runs the extractor.
4. Calls `tm_guest_profile` and asserts the expected content.

---

## 10. Build sequence

**Phase 1 — Foundation (low risk, no TierraMadre changes)**

1. Add rooms `guests`, `interactions`, `preferences`, `sales-context` to TierraMadre's `mempalace.yaml`.
2. Implement `mempalace/extractors/tm_extractor/` skeleton (config, sheets_client stub, checkpoint).
3. Base unit tests (empty rules).

**Phase 2 — Core rules**

4. Rules for Invitations sheet (create → activate → expire).
5. Rules for ProductViews sheet (triples + preference-inference thresholds).
6. Rule tests with fixtures.

**Phase 3 — MCP read tools**

7. `tm_guest_profile`, `tm_guest_timeline`, `tm_guest_interests`.
8. MCP tests with seeded palace.

**Phase 4 — MCP write tools + decisions**

9. `tm_record_interaction`, `tm_set_multiplier`, `tm_confirm_preference`.
10. `tm_merge_guest`, `tm_forget_guest`.
11. Idempotency and merge tests.

**Phase 5 — Heuristics**

12. `tm_suggest_multiplier`.
13. `tm_asesor_dashboard`.

**Phase 6 — Runner + CLI**

14. `run_once()` and `run_watch()` with error handling.
15. CLI: `mempalace tm-extract --once | --watch | --backfill`.
16. `tm_extractor` diary for audit.

**Phase 7 — Backfill + production validation**

17. Run backfill against historic data in staging.
18. Compare a manual sample vs. system output.
19. Run in parallel with Sheets for 2 weeks before relying on mempalace for decisions.

---

## 11. Out of scope for v1 (YAGNI)

- GUI dashboard (the asesor consumes it via Claude + MCP).
- TierraMadre webhooks (pull-only in v1).
- Shared multi-asesor palace (local-per-asesor in v1).
- Custom embeddings (use the ChromaDB default).
- MCP query caching (measure before optimizing).
- Exports to other formats.

---

## 12. New dependencies — architectural note

The extractor requires `google-api-python-client` (already used by TierraMadre). Mempalace's charter says "ChromaDB + PyYAML only; new dependencies require discussion."

**Decision:** the extractor lives in a **separate repository** (`tierramadre-memory-extractor/`) that depends on `mempalace` as a library. This keeps mempalace's dependency surface clean.

The TierraMadre-specific rooms (`guests`, `interactions`, `preferences`, `sales-context`) are configured in TierraMadre's own `mempalace.yaml` — also outside mempalace core.

**MCP tools packaging — clarification of Section 6:** the `tm_*` MCP tools described in Section 6 do **not** live in mempalace core either. They are registered by the extractor package into mempalace's MCP server via an extension/plugin mechanism (to be detailed in the implementation plan) so Claude sees them alongside the generic `mempalace_*` tools without mempalace core acquiring TierraMadre-specific code or dependencies. Mempalace core only exposes the generic `mempalace_*` tools.

---

## 13. Success criteria

This design succeeds when, in production, the asesor can:

- Ask "prepare a briefing for Juan" and receive a coherent summary merging narrative, preferences, and history.
- Ask "why did I raise Juan's multiplier?" and read their own verbatim reasoning.
- Review "which guests need follow-up this week" without opening Sheets.
- Have another asesor cover for them with zero loss of context.

These capabilities are implementable with the components described above — no additional architectural pieces are required.
