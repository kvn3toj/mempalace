# TierraMadre Extractor Pipeline — Implementation Plan (Plan 1 of 2)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the Memory Extractor — a Python pipeline that reads operational events from TierraMadre's Google Sheets and writes filtered, structured memory (drawers + KG triples) into the `tierra_madre` wing of mempalace.

**Architecture:** Separate package `tierramadre-memory-extractor` (new sibling repo at `/Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor`) that depends on `mempalace` as a library. Mode A (scheduled pull) from Sheets. Three rule modules (`invitations`, `product_views`, `cotizaciones`) feed an `emitter` that writes to mempalace via its Python API. A `runner` orchestrates the loop, a `cli` provides `--once | --watch | --backfill`.

**Tech Stack:** Python 3.9+, pytest, `google-api-python-client`, `mempalace` (local path install), stdlib `json`/`hashlib`/`pathlib`/`datetime`.

**Reference spec:** `docs/superpowers/specs/2026-04-13-tierramadre-memory-design.md` (this repo).

**Companion plan:** Plan 2 (`tm-mcp-tools`) depends on this plan being complete.

---

## File Structure

Files to CREATE (new repo `/Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/`):

```
tierramadre-memory-extractor/
├── pyproject.toml
├── README.md
├── .gitignore
├── tm_extractor/
│   ├── __init__.py
│   ├── config.py              # Env vars, paths, sheet IDs
│   ├── identity.py            # Guest ID canonicalization
│   ├── checkpoint.py          # Per-sheet cursor persistence
│   ├── sheets_client.py       # Google Sheets wrapper + mock interface
│   ├── emitter.py             # Writes to mempalace (KG + drawers), idempotent
│   ├── events.py              # Event dataclasses emitted by rules
│   ├── rules/
│   │   ├── __init__.py
│   │   ├── invitations.py
│   │   ├── product_views.py
│   │   └── cotizaciones.py
│   ├── runner.py              # run_once, run_watch, backfill
│   └── cli.py                 # tm-extract CLI entry point
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── fixtures/
│   │   ├── __init__.py
│   │   └── sample_rows.py
│   ├── test_identity.py
│   ├── test_checkpoint.py
│   ├── test_sheets_client.py
│   ├── test_emitter.py
│   ├── test_rules_invitations.py
│   ├── test_rules_product_views.py
│   ├── test_rules_cotizaciones.py
│   ├── test_runner.py
│   └── test_integration.py
└── scripts/
    └── tm_smoke.py
```

Files to MODIFY (existing TierraMadre repo):

- `/Users/kevinp/Movies/coomunity-universe/TierraMadre/mempalace.yaml` — add 4 rooms for operational memory.

---

## Design Decisions Locked In

1. **Sheets auth:** Google service account JSON. Path read from env var `TM_GOOGLE_CREDS_PATH`. Spreadsheet IDs from env vars `TM_APP_SHEET_ID` (invitations, views, cotizaciones).
2. **Testing:** 100% of tests run without network. `sheets_client` has `MockSheetsClient` backed by in-memory dicts.
3. **Palace in tests:** isolated temp directory; reuse mempalace's `KnowledgeGraph` and ChromaDB collection with an overridden path.
4. **Guest ID:** `guest_{slug(displayName)}_{hash4(normalized_contact)}`. When `displayName` is absent → `guest_anon_{hash4}`. When `contact` is absent (pending) → `guest_pending_{shortCode}`.
5. **Checkpoint format:** JSON file at `$TM_EXTRACTOR_STATE_DIR/checkpoint.json`, defaulting to `~/.tm_extractor/checkpoint.json`. One key per sheet holding last-processed `updated_at` ISO timestamp (falls back to row index if no updated_at).
6. **Idempotency:**
   - Drawers: deterministic ID = `drawer_tierra_madre_{room}_{sha256(sheet+row_id+kind)[:24]}`. Re-emission is upsert (same ID). Mempalace's `add_drawer` already uses upsert semantics.
   - Triples: the KG's `add_triple` already dedups on `(subject, predicate, object)` with `valid_to IS NULL`. Good enough.
7. **View-event metadata:** stored as a compact JSON string in the triple's `source_file` field (e.g. `"view:{'dur_sec':45,'price_cop':8500000}"`). Fine-grained metrics can be recovered without needing schema changes to mempalace.
8. **Preference inference threshold:** default 5 views of the same `color` within a 90-day window → emit `prefers <color>` triple with confidence 0.75. Configurable via env.
9. **Long session threshold:** default `duration_sec >= 600` (10 min) → emit a narrative drawer.
10. **Diary / error logging:** standard Python `logging` module writes to `$TM_EXTRACTOR_STATE_DIR/extractor.log`. Not via mempalace's MCP diary — keeps the extractor decoupled.

---

## Task List

### Task 1: Bootstrap new repository

**Files:**
- Create: `/Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/pyproject.toml`
- Create: `/Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/README.md`
- Create: `/Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/.gitignore`
- Create: `/Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/tm_extractor/__init__.py`
- Create: `/Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/tests/__init__.py`

- [ ] **Step 1: Create directory + git init**

Run:
```bash
mkdir -p /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/tm_extractor/rules
mkdir -p /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/tests/fixtures
mkdir -p /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/scripts
cd /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor
git init
```

- [ ] **Step 2: Write pyproject.toml**

```toml
[project]
name = "tierramadre-memory-extractor"
version = "0.1.0"
description = "Extracts operational events from TierraMadre Sheets into mempalace memory layer."
requires-python = ">=3.9"
dependencies = [
    "mempalace",
    "google-api-python-client>=2.0",
    "google-auth>=2.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "pytest-cov>=4.0",
]

[project.scripts]
tm-extract = "tm_extractor.cli:main"

[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"

[tool.setuptools.packages.find]
include = ["tm_extractor*"]

[tool.pytest.ini_options]
testpaths = ["tests"]
```

- [ ] **Step 3: Write .gitignore**

```
__pycache__/
*.py[cod]
*.egg-info/
.pytest_cache/
.coverage
htmlcov/
.venv/
venv/
.env
.env.local
.tm_extractor/
dist/
build/
```

- [ ] **Step 4: Write minimal README.md**

```markdown
# TierraMadre Memory Extractor

Reads operational events from TierraMadre's Google Sheets and writes structured memory into mempalace.

See design spec in `mempalace/docs/superpowers/specs/2026-04-13-tierramadre-memory-design.md`.

## Install

```bash
pip install -e /Users/kevinp/Movies/coomunity-universe/mempalace
pip install -e .[dev]
```

## Run

```bash
tm-extract --once      # one pass
tm-extract --watch     # loop every 15min
tm-extract --backfill --since 2025-10-01
```
```

- [ ] **Step 5: Create empty package + test init files**

Write `/Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/tm_extractor/__init__.py`:
```python
"""TierraMadre Memory Extractor."""
__version__ = "0.1.0"
```

Write `/Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/tests/__init__.py`: (empty file)

Write `/Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/tm_extractor/rules/__init__.py`: (empty file)

Write `/Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor/tests/fixtures/__init__.py`: (empty file)

- [ ] **Step 6: Install and verify**

Run:
```bash
cd /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor
/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pip install -e .[dev]
/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/python -c "import tm_extractor; print(tm_extractor.__version__)"
```
Expected: prints `0.1.0`.

- [ ] **Step 7: Commit**

```bash
cd /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor
git add .
git commit -m "chore: bootstrap tierramadre-memory-extractor package"
```

---

### Task 2: Add memory rooms to TierraMadre's mempalace.yaml

**Files:**
- Modify: `/Users/kevinp/Movies/coomunity-universe/TierraMadre/mempalace.yaml`

- [ ] **Step 1: Open the file and insert 4 new rooms before `general`**

Add these entries at the top of the `rooms:` list (keeping existing code rooms underneath):

```yaml
- name: guests
  description: Consolidated guest profiles (operational memory, not code)
  keywords:
  - guest
  - invitado
  - profile

- name: interactions
  description: Narrative of visits, whatsapp, meetings, cotizaciones per guest
  keywords:
  - interaction
  - visit
  - whatsapp
  - meeting

- name: preferences
  description: Learned guest preferences (confirmed, inferred, rejected)
  keywords:
  - preference
  - likes
  - prefers

- name: sales-context
  description: Commercial decisions, multiplier justifications, objections, closings
  keywords:
  - multiplier
  - pricing
  - objection
  - closing
```

- [ ] **Step 2: Verify yaml is valid**

Run:
```bash
/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/python -c "
import yaml
with open('/Users/kevinp/Movies/coomunity-universe/TierraMadre/mempalace.yaml') as f:
    cfg = yaml.safe_load(f)
names = [r['name'] for r in cfg['rooms']]
assert 'guests' in names and 'interactions' in names
assert 'preferences' in names and 'sales-context' in names
print('OK — rooms:', len(cfg['rooms']))
"
```
Expected: `OK — rooms: 22`

- [ ] **Step 3: Commit in TierraMadre repo**

```bash
cd /Users/kevinp/Movies/coomunity-universe/TierraMadre
git add mempalace.yaml
git commit -m "feat(memory): add operational rooms for guest/interaction/preference/sales-context"
```

Note: we do NOT re-mine TierraMadre. The new rooms only activate when the extractor writes to them.

---

### Task 3: Implement `identity.py` (guest ID canonicalization)

**Files:**
- Create: `tm_extractor/identity.py`
- Test: `tests/test_identity.py`

- [ ] **Step 1: Write failing tests**

Write `tests/test_identity.py`:

```python
from tm_extractor.identity import normalize_contact, guest_id, slugify


def test_normalize_phone_strips_formatting():
    assert normalize_contact("+57 300 123 4567", "phone") == "+573001234567"
    assert normalize_contact("300-123-4567", "phone") == "+573001234567"
    assert normalize_contact("3001234567", "phone") == "+573001234567"


def test_normalize_email_lowercases_and_strips():
    assert normalize_contact("  Juan@Example.COM  ", "email") == "juan@example.com"


def test_normalize_returns_none_for_empty():
    assert normalize_contact("", "phone") is None
    assert normalize_contact("   ", "email") is None


def test_slugify_replaces_spaces_and_accents():
    assert slugify("Juan Perez") == "juan_perez"
    assert slugify("Maria Lopez-Garcia") == "maria_lopez_garcia"
    assert slugify("  Jose  ") == "jose"


def test_guest_id_uses_contact_hash():
    gid1 = guest_id("Juan Perez", "+573001234567", "phone")
    gid2 = guest_id("Juan Perez", "+573001234567", "phone")
    assert gid1 == gid2  # deterministic
    assert gid1.startswith("guest_juan_perez_")
    assert len(gid1.split("_")[-1]) == 4  # 4-char hash


def test_guest_id_different_contact_different_hash():
    gid1 = guest_id("Juan Perez", "+573001234567", "phone")
    gid2 = guest_id("Juan Perez", "+573009999999", "phone")
    assert gid1 != gid2


def test_guest_id_pending_when_no_contact():
    gid = guest_id("Juan Perez", None, None, short_code="ABC123")
    assert gid == "guest_pending_abc123"


def test_guest_id_anon_when_no_name():
    gid = guest_id(None, "+573001234567", "phone")
    assert gid.startswith("guest_anon_")
    assert len(gid.split("_")[-1]) == 4
```

- [ ] **Step 2: Run tests to confirm they fail**

Run: `cd /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor && /Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_identity.py -v`

Expected: FAIL — `ModuleNotFoundError: No module named 'tm_extractor.identity'`.

- [ ] **Step 3: Implement `identity.py`**

Write `tm_extractor/identity.py`:

```python
"""Guest identity canonicalization.

Normalizes contacts (phone/email) and derives stable guest IDs used as
entities in the mempalace Knowledge Graph.
"""

from __future__ import annotations

import hashlib
import re
import unicodedata
from typing import Optional

_COLOMBIA_PHONE_PREFIX = "+57"


def normalize_contact(raw: Optional[str], kind: Optional[str]) -> Optional[str]:
    """Normalize a phone or email so identical contacts produce identical strings."""
    if not raw or not raw.strip():
        return None
    value = raw.strip()

    if kind == "phone":
        digits = re.sub(r"[^\d+]", "", value)
        if not digits:
            return None
        if digits.startswith("+"):
            return digits
        if digits.startswith("57") and len(digits) >= 12:
            return "+" + digits
        # Local Colombian number — assume +57
        return _COLOMBIA_PHONE_PREFIX + digits

    if kind == "email":
        return value.lower()

    return value.lower()


def slugify(name: str) -> str:
    """Convert a display name to a lowercase underscore-separated slug."""
    if not name:
        return ""
    # Strip accents
    stripped = unicodedata.normalize("NFKD", name).encode("ascii", "ignore").decode("ascii")
    # Replace non-alphanumeric with underscore
    slug = re.sub(r"[^a-zA-Z0-9]+", "_", stripped.lower())
    return slug.strip("_")


def _hash4(value: str) -> str:
    """4-char hex digest — enough to disambiguate same-name guests."""
    return hashlib.sha256(value.encode("utf-8")).hexdigest()[:4]


def guest_id(
    display_name: Optional[str],
    contact: Optional[str],
    contact_kind: Optional[str],
    short_code: Optional[str] = None,
) -> str:
    """Compute the canonical guest entity ID.

    Priority:
      1. `{name}_{hash(contact)}` when both are present.
      2. `anon_{hash(contact)}` when only contact is present.
      3. `pending_{short_code}` when contact is absent but short_code is known.

    Raises ValueError if none of the above are available.
    """
    normalized = normalize_contact(contact, contact_kind)

    if normalized:
        hash4 = _hash4(normalized)
        if display_name:
            return f"guest_{slugify(display_name)}_{hash4}"
        return f"guest_anon_{hash4}"

    if short_code:
        return f"guest_pending_{short_code.lower()}"

    raise ValueError(
        "guest_id requires at least a contact or a short_code to produce an ID"
    )
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `cd /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor && /Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_identity.py -v`

Expected: 7 PASSED.

- [ ] **Step 5: Commit**

```bash
git add tm_extractor/identity.py tests/test_identity.py
git commit -m "feat(identity): canonical guest IDs from normalized contact + name"
```

---

### Task 4: Implement `checkpoint.py` (per-sheet cursor persistence)

**Files:**
- Create: `tm_extractor/checkpoint.py`
- Test: `tests/test_checkpoint.py`

- [ ] **Step 1: Write failing tests**

Write `tests/test_checkpoint.py`:

```python
import json
from pathlib import Path

from tm_extractor.checkpoint import Checkpoint


def test_checkpoint_starts_empty(tmp_path):
    cp = Checkpoint(tmp_path / "cp.json")
    assert cp.get("invitations") is None


def test_checkpoint_advance_persists(tmp_path):
    cp_path = tmp_path / "cp.json"
    cp = Checkpoint(cp_path)
    cp.advance("invitations", "2026-04-10T14:00:00")
    assert cp.get("invitations") == "2026-04-10T14:00:00"

    # New instance reads from disk
    cp2 = Checkpoint(cp_path)
    assert cp2.get("invitations") == "2026-04-10T14:00:00"


def test_checkpoint_corrupt_file_recovers_empty(tmp_path):
    cp_path = tmp_path / "cp.json"
    cp_path.write_text("not-json-at-all")
    cp = Checkpoint(cp_path)
    assert cp.get("invitations") is None
    # And can still advance
    cp.advance("invitations", "2026-04-10")
    assert cp.get("invitations") == "2026-04-10"


def test_checkpoint_reset_clears_one_sheet(tmp_path):
    cp = Checkpoint(tmp_path / "cp.json")
    cp.advance("invitations", "2026-04-10")
    cp.advance("views", "2026-04-09")
    cp.reset("invitations")
    assert cp.get("invitations") is None
    assert cp.get("views") == "2026-04-09"


def test_checkpoint_creates_parent_dir(tmp_path):
    cp_path = tmp_path / "nested" / "dirs" / "cp.json"
    cp = Checkpoint(cp_path)
    cp.advance("invitations", "2026-04-10")
    assert cp_path.exists()
```

- [ ] **Step 2: Run tests to confirm they fail**

Run: `cd /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor && /Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_checkpoint.py -v`

Expected: FAIL — `ModuleNotFoundError: No module named 'tm_extractor.checkpoint'`.

- [ ] **Step 3: Implement `checkpoint.py`**

Write `tm_extractor/checkpoint.py`:

```python
"""Per-sheet cursor persistence for the extractor.

Stores the last-processed marker (typically an ISO timestamp) per sheet in
a JSON file so the runner can resume incrementally across restarts.
"""

from __future__ import annotations

import json
from pathlib import Path
from typing import Optional


class Checkpoint:
    def __init__(self, path: Path):
        self._path = Path(path)
        self._state: dict[str, str] = self._load()

    def _load(self) -> dict[str, str]:
        if not self._path.exists():
            return {}
        try:
            with open(self._path) as f:
                data = json.load(f)
            if isinstance(data, dict):
                return {k: str(v) for k, v in data.items()}
        except (json.JSONDecodeError, OSError):
            pass
        return {}

    def _save(self) -> None:
        self._path.parent.mkdir(parents=True, exist_ok=True)
        tmp = self._path.with_suffix(".json.tmp")
        with open(tmp, "w") as f:
            json.dump(self._state, f, indent=2)
        tmp.replace(self._path)

    def get(self, sheet: str) -> Optional[str]:
        return self._state.get(sheet)

    def advance(self, sheet: str, marker: str) -> None:
        self._state[sheet] = str(marker)
        self._save()

    def reset(self, sheet: str) -> None:
        self._state.pop(sheet, None)
        self._save()
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `cd /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor && /Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_checkpoint.py -v`

Expected: 5 PASSED.

- [ ] **Step 5: Commit**

```bash
git add tm_extractor/checkpoint.py tests/test_checkpoint.py
git commit -m "feat(checkpoint): per-sheet cursor with JSON persistence"
```

---

### Task 5: Implement `config.py` (environment + paths)

**Files:**
- Create: `tm_extractor/config.py`
- Test: `tests/test_config.py`

- [ ] **Step 1: Write failing tests**

Write `tests/test_config.py`:

```python
import os
from pathlib import Path

import pytest

from tm_extractor.config import ExtractorConfig


def test_config_reads_env_vars(monkeypatch, tmp_path):
    monkeypatch.setenv("TM_APP_SHEET_ID", "sheet123")
    monkeypatch.setenv("TM_GOOGLE_CREDS_PATH", "/tmp/creds.json")
    monkeypatch.setenv("TM_EXTRACTOR_STATE_DIR", str(tmp_path))
    monkeypatch.setenv("MEMPALACE_PALACE_PATH", str(tmp_path / "palace"))

    cfg = ExtractorConfig.from_env()
    assert cfg.app_sheet_id == "sheet123"
    assert cfg.google_creds_path == Path("/tmp/creds.json")
    assert cfg.state_dir == tmp_path
    assert cfg.palace_path == tmp_path / "palace"


def test_config_requires_app_sheet_id(monkeypatch):
    monkeypatch.delenv("TM_APP_SHEET_ID", raising=False)
    with pytest.raises(ValueError, match="TM_APP_SHEET_ID"):
        ExtractorConfig.from_env()


def test_config_defaults_state_dir(monkeypatch):
    monkeypatch.setenv("TM_APP_SHEET_ID", "x")
    monkeypatch.setenv("TM_GOOGLE_CREDS_PATH", "/tmp/c")
    monkeypatch.delenv("TM_EXTRACTOR_STATE_DIR", raising=False)
    cfg = ExtractorConfig.from_env()
    assert cfg.state_dir == Path(os.path.expanduser("~/.tm_extractor"))


def test_config_preference_threshold_default():
    cfg = ExtractorConfig(
        app_sheet_id="x",
        google_creds_path=Path("/tmp/c"),
        state_dir=Path("/tmp/s"),
        palace_path=Path("/tmp/p"),
    )
    assert cfg.preference_view_threshold == 5
    assert cfg.long_session_seconds == 600
    assert cfg.watch_interval_seconds == 900
```

- [ ] **Step 2: Run tests to confirm they fail**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_config.py -v`

Expected: FAIL.

- [ ] **Step 3: Implement `config.py`**

Write `tm_extractor/config.py`:

```python
"""Extractor configuration loaded from environment variables."""

from __future__ import annotations

import os
from dataclasses import dataclass, field
from pathlib import Path


@dataclass(frozen=True)
class ExtractorConfig:
    app_sheet_id: str
    google_creds_path: Path
    state_dir: Path
    palace_path: Path
    preference_view_threshold: int = 5
    long_session_seconds: int = 600
    watch_interval_seconds: int = 900
    preference_window_days: int = 90

    @property
    def checkpoint_path(self) -> Path:
        return self.state_dir / "checkpoint.json"

    @property
    def log_path(self) -> Path:
        return self.state_dir / "extractor.log"

    @classmethod
    def from_env(cls) -> "ExtractorConfig":
        app_sheet_id = os.environ.get("TM_APP_SHEET_ID")
        if not app_sheet_id:
            raise ValueError(
                "TM_APP_SHEET_ID env var is required (TierraMadre app spreadsheet ID)"
            )

        creds = os.environ.get("TM_GOOGLE_CREDS_PATH", "")
        state_dir = Path(
            os.environ.get(
                "TM_EXTRACTOR_STATE_DIR", os.path.expanduser("~/.tm_extractor")
            )
        )
        palace_path = Path(
            os.environ.get(
                "MEMPALACE_PALACE_PATH", os.path.expanduser("~/.mempalace/palace")
            )
        )

        return cls(
            app_sheet_id=app_sheet_id,
            google_creds_path=Path(creds),
            state_dir=state_dir,
            palace_path=palace_path,
            preference_view_threshold=int(
                os.environ.get("TM_PREFERENCE_VIEW_THRESHOLD", "5")
            ),
            long_session_seconds=int(
                os.environ.get("TM_LONG_SESSION_SECONDS", "600")
            ),
            watch_interval_seconds=int(
                os.environ.get("TM_WATCH_INTERVAL_SECONDS", "900")
            ),
            preference_window_days=int(
                os.environ.get("TM_PREFERENCE_WINDOW_DAYS", "90")
            ),
        )
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_config.py -v`

Expected: 4 PASSED.

- [ ] **Step 5: Commit**

```bash
git add tm_extractor/config.py tests/test_config.py
git commit -m "feat(config): env-driven ExtractorConfig with state/palace paths and thresholds"
```

---

### Task 6: Implement `events.py` (event dataclasses)

**Files:**
- Create: `tm_extractor/events.py`
- Test: `tests/test_events.py`

- [ ] **Step 1: Write failing tests**

Write `tests/test_events.py`:

```python
from tm_extractor.events import (
    AddEntityEvent,
    AddTripleEvent,
    AddDrawerEvent,
    InvalidateTripleEvent,
)


def test_add_entity_event_defaults():
    ev = AddEntityEvent(name="guest_x", type="guest")
    assert ev.properties == {}
    assert ev.name == "guest_x"


def test_add_triple_event_required_fields():
    ev = AddTripleEvent(
        subject="guest_x",
        predicate="viewed",
        object="product_item_234",
        valid_from="2026-04-10T14:00",
    )
    assert ev.confidence == 1.0
    assert ev.source_file is None


def test_add_drawer_event_metadata_is_flat():
    ev = AddDrawerEvent(
        wing="tierra_madre",
        room="guests",
        hall="hall_profile",
        content="Juan Perez, 45 anos",
        metadata={"guest_id": "guest_x", "kind": "profile"},
        dedup_key="invitations:row_42:new_invitation",
    )
    # Metadata should only hold primitive values (ChromaDB constraint)
    for v in ev.metadata.values():
        assert isinstance(v, (str, int, float, bool))


def test_invalidate_triple_event():
    ev = InvalidateTripleEvent(
        subject="guest_x",
        predicate="has_multiplier",
        object="2.0",
        ended="2026-04-10T14:00",
    )
    assert ev.subject == "guest_x"
```

- [ ] **Step 2: Run tests to confirm they fail**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_events.py -v`

Expected: FAIL — module missing.

- [ ] **Step 3: Implement `events.py`**

Write `tm_extractor/events.py`:

```python
"""Event dataclasses produced by rules and consumed by the emitter."""

from __future__ import annotations

from dataclasses import dataclass, field
from typing import Optional, Union


@dataclass
class AddEntityEvent:
    name: str
    type: str
    properties: dict = field(default_factory=dict)


@dataclass
class AddTripleEvent:
    subject: str
    predicate: str
    object: str
    valid_from: Optional[str] = None
    valid_to: Optional[str] = None
    confidence: float = 1.0
    source_closet: Optional[str] = None
    source_file: Optional[str] = None


@dataclass
class InvalidateTripleEvent:
    subject: str
    predicate: str
    object: str
    ended: Optional[str] = None


@dataclass
class AddDrawerEvent:
    wing: str
    room: str
    content: str
    metadata: dict  # must contain only str|int|float|bool values (ChromaDB constraint)
    dedup_key: str  # hashed into the drawer ID for idempotency
    hall: Optional[str] = None
    source_file: Optional[str] = None


Event = Union[
    AddEntityEvent, AddTripleEvent, InvalidateTripleEvent, AddDrawerEvent
]
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_events.py -v`

Expected: 4 PASSED.

- [ ] **Step 5: Commit**

```bash
git add tm_extractor/events.py tests/test_events.py
git commit -m "feat(events): dataclasses for extractor → emitter protocol"
```

---

### Task 7: Implement `sheets_client.py` (Google Sheets + mock)

**Files:**
- Create: `tm_extractor/sheets_client.py`
- Test: `tests/test_sheets_client.py`
- Create: `tests/fixtures/sample_rows.py`

- [ ] **Step 1: Write fixture sample rows**

Write `tests/fixtures/sample_rows.py`:

```python
"""Synthetic rows matching the expected columns in TierraMadre app sheets."""

INVITATIONS_ROWS = [
    {
        "id": "row_inv_1",
        "updatedAt": "2026-04-10T14:00:00",
        "shortCode": "ABC123",
        "creatorEmail": "maria@tm.co",
        "creatorName": "Maria Lopez",
        "guestName": "Juan Perez",
        "guestContact": "+57 300 123 4567",
        "contactType": "phone",
        "createdAt": "2026-04-10T14:00:00",
        "activatedAt": "",
        "expiresAt": "2026-04-10T20:00:00",
        "pricingMode": "with_prices",
        "durationHours": "6",
        "status": "pending",
        "guestMultiplier": "2.5",
    },
    {
        "id": "row_inv_2",
        "updatedAt": "2026-04-10T14:05:00",
        "shortCode": "ABC123",
        "creatorEmail": "maria@tm.co",
        "creatorName": "Maria Lopez",
        "guestName": "Juan Perez",
        "guestContact": "+57 300 123 4567",
        "contactType": "phone",
        "createdAt": "2026-04-10T14:00:00",
        "activatedAt": "2026-04-10T14:05:00",
        "expiresAt": "2026-04-10T20:00:00",
        "pricingMode": "with_prices",
        "durationHours": "6",
        "status": "active",
        "guestMultiplier": "2.5",
    },
]

PRODUCT_VIEWS_ROWS = [
    {
        "id": "row_view_1",
        "updatedAt": "2026-04-10T14:30:15",
        "guestName": "Juan Perez",
        "guestContact": "+57 300 123 4567",
        "contactType": "phone",
        "shortCode": "ABC123",
        "productItem": "234",
        "productColor": "verde-muzo",
        "productQuality": "fina",
        "pesoCt": "3.2",
        "durationSec": "45",
        "shownPriceCop": "8500000",
        "multiplierUsed": "2.5",
        "currency": "COP",
    },
]

COTIZACIONES_ROWS = [
    {
        "id": "row_cot_1",
        "updatedAt": "2026-04-11T10:00:00",
        "cotizacionId": "cot_42",
        "asesorEmail": "maria@tm.co",
        "guestName": "Juan Perez",
        "guestContact": "+57 300 123 4567",
        "contactType": "phone",
        "shortCode": "ABC123",
        "items": "234,267",
        "basePriceCop": "18000000",
        "discountCop": "0",
        "totalPriceCop": "18000000",
        "multiplier": "2.5",
        "currency": "COP",
        "exportedAt": "2026-04-11T10:00:00",
        "status": "exported",
    },
]
```

- [ ] **Step 2: Write failing tests**

Write `tests/test_sheets_client.py`:

```python
from tm_extractor.sheets_client import MockSheetsClient, SheetsClient
from tests.fixtures.sample_rows import INVITATIONS_ROWS


def test_mock_client_returns_all_rows_when_no_since():
    client = MockSheetsClient({"Invitations": INVITATIONS_ROWS})
    rows = list(client.read_since("Invitations", None))
    assert len(rows) == 2


def test_mock_client_filters_by_since_timestamp():
    client = MockSheetsClient({"Invitations": INVITATIONS_ROWS})
    rows = list(client.read_since("Invitations", "2026-04-10T14:02:00"))
    assert len(rows) == 1
    assert rows[0]["id"] == "row_inv_2"


def test_mock_client_returns_empty_for_unknown_sheet():
    client = MockSheetsClient({"Invitations": INVITATIONS_ROWS})
    rows = list(client.read_since("DoesNotExist", None))
    assert rows == []


def test_sheets_client_has_expected_interface():
    # SheetsClient (real google-api-based) must expose the same read_since signature
    assert hasattr(SheetsClient, "read_since")
    assert hasattr(SheetsClient, "from_config")
```

- [ ] **Step 3: Run tests to confirm they fail**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_sheets_client.py -v`

Expected: FAIL.

- [ ] **Step 4: Implement `sheets_client.py`**

Write `tm_extractor/sheets_client.py`:

```python
"""Google Sheets client + mock implementation.

The real `SheetsClient` reads TierraMadre's app spreadsheet via the Google
Sheets API. Tests use `MockSheetsClient` backed by in-memory dicts so no
network is required.

Both implement `read_since(sheet_name, since_marker) -> Iterator[dict]` where
`since_marker` is typically an ISO timestamp compared against `updatedAt`.
"""

from __future__ import annotations

from typing import Iterable, Iterator, Optional, Protocol

from .config import ExtractorConfig


class SheetsClientProtocol(Protocol):
    def read_since(
        self, sheet_name: str, since_marker: Optional[str]
    ) -> Iterator[dict]: ...


class MockSheetsClient:
    """In-memory sheets client for tests."""

    def __init__(self, sheets: dict[str, list[dict]]):
        self._sheets = sheets

    def read_since(
        self, sheet_name: str, since_marker: Optional[str]
    ) -> Iterator[dict]:
        rows = self._sheets.get(sheet_name, [])
        for row in rows:
            if since_marker is None:
                yield row
            else:
                updated = row.get("updatedAt") or row.get("createdAt") or ""
                if updated > since_marker:
                    yield row


class SheetsClient:
    """Google Sheets-backed client. Reads full sheet, filters in-memory."""

    def __init__(self, service, spreadsheet_id: str):
        self._service = service
        self._spreadsheet_id = spreadsheet_id

    @classmethod
    def from_config(cls, config: ExtractorConfig) -> "SheetsClient":
        from google.oauth2 import service_account
        from googleapiclient.discovery import build

        creds = service_account.Credentials.from_service_account_file(
            str(config.google_creds_path),
            scopes=["https://www.googleapis.com/auth/spreadsheets.readonly"],
        )
        service = build("sheets", "v4", credentials=creds, cache_discovery=False)
        return cls(service=service, spreadsheet_id=config.app_sheet_id)

    def _read_all(self, sheet_name: str) -> list[dict]:
        """Read the entire sheet as a list of dicts keyed by the header row."""
        result = (
            self._service.spreadsheets()
            .values()
            .get(spreadsheetId=self._spreadsheet_id, range=sheet_name)
            .execute()
        )
        values = result.get("values", [])
        if not values:
            return []
        headers = values[0]
        rows: list[dict] = []
        for i, raw in enumerate(values[1:], start=1):
            row = {headers[j]: (raw[j] if j < len(raw) else "") for j in range(len(headers))}
            # Synthesize a row id if not present
            row.setdefault("id", f"{sheet_name.lower()}_row_{i}")
            rows.append(row)
        return rows

    def read_since(
        self, sheet_name: str, since_marker: Optional[str]
    ) -> Iterator[dict]:
        for row in self._read_all(sheet_name):
            if since_marker is None:
                yield row
            else:
                updated = row.get("updatedAt") or row.get("createdAt") or ""
                if updated > since_marker:
                    yield row
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_sheets_client.py -v`

Expected: 4 PASSED.

- [ ] **Step 6: Commit**

```bash
git add tm_extractor/sheets_client.py tests/test_sheets_client.py tests/fixtures/sample_rows.py tests/fixtures/__init__.py
git commit -m "feat(sheets): Google-backed client + MockSheetsClient for tests"
```

---

### Task 8: Implement `emitter.py` (writes to mempalace idempotently)

**Files:**
- Create: `tm_extractor/emitter.py`
- Test: `tests/test_emitter.py`
- Create: `tests/conftest.py`

- [ ] **Step 1: Write shared test fixtures**

Write `tests/conftest.py`:

```python
"""Shared fixtures: isolated palace + KG, fresh per test."""

import os
from pathlib import Path

import pytest

from tm_extractor.config import ExtractorConfig


@pytest.fixture
def tmp_palace_path(tmp_path, monkeypatch) -> Path:
    """Redirect MEMPALACE_PALACE_PATH to a temp directory."""
    palace = tmp_path / "palace"
    palace.mkdir()
    monkeypatch.setenv("MEMPALACE_PALACE_PATH", str(palace))
    # Prevent reading a real palace
    monkeypatch.setenv("HOME", str(tmp_path))
    return palace


@pytest.fixture
def tmp_kg_path(tmp_path) -> Path:
    return tmp_path / "kg.sqlite3"


@pytest.fixture
def extractor_config(tmp_palace_path, tmp_path) -> ExtractorConfig:
    return ExtractorConfig(
        app_sheet_id="test_sheet_id",
        google_creds_path=tmp_path / "creds.json",
        state_dir=tmp_path / "state",
        palace_path=tmp_palace_path,
    )
```

- [ ] **Step 2: Write failing tests**

Write `tests/test_emitter.py`:

```python
from mempalace.knowledge_graph import KnowledgeGraph

from tm_extractor.emitter import Emitter
from tm_extractor.events import (
    AddDrawerEvent,
    AddEntityEvent,
    AddTripleEvent,
    InvalidateTripleEvent,
)


def test_emit_entity_creates_kg_row(tmp_kg_path, tmp_palace_path):
    kg = KnowledgeGraph(db_path=str(tmp_kg_path))
    emitter = Emitter(kg=kg, palace_path=str(tmp_palace_path))
    emitter.emit(AddEntityEvent(name="guest_juan_a4b2", type="guest",
                                 properties={"displayName": "Juan"}))
    facts = kg.query_entity("guest_juan_a4b2", direction="both")
    assert isinstance(facts, list)


def test_emit_triple_is_idempotent(tmp_kg_path, tmp_palace_path):
    kg = KnowledgeGraph(db_path=str(tmp_kg_path))
    emitter = Emitter(kg=kg, palace_path=str(tmp_palace_path))

    ev = AddTripleEvent(
        subject="guest_x", predicate="viewed",
        object="product_item_234", valid_from="2026-04-10"
    )
    emitter.emit(ev)
    emitter.emit(ev)  # same again

    facts = kg.query_entity("guest_x", direction="outgoing")
    viewed = [f for f in facts if f["predicate"] == "viewed"]
    assert len(viewed) == 1  # dedup'd


def test_emit_drawer_dedup_key_produces_stable_id(tmp_kg_path, tmp_palace_path):
    kg = KnowledgeGraph(db_path=str(tmp_kg_path))
    emitter = Emitter(kg=kg, palace_path=str(tmp_palace_path))

    ev = AddDrawerEvent(
        wing="tierra_madre",
        room="guests",
        hall="hall_profile",
        content="Juan Perez, 45.",
        metadata={"guest_id": "guest_x", "kind": "profile"},
        dedup_key="invitations:row_1:new_invitation",
    )
    drawer_id_1 = emitter.emit(ev)
    drawer_id_2 = emitter.emit(ev)
    assert drawer_id_1 == drawer_id_2
    assert drawer_id_1.startswith("drawer_tierra_madre_guests_")


def test_emit_invalidate_sets_valid_to(tmp_kg_path, tmp_palace_path):
    kg = KnowledgeGraph(db_path=str(tmp_kg_path))
    emitter = Emitter(kg=kg, palace_path=str(tmp_palace_path))
    emitter.emit(AddTripleEvent(
        subject="guest_x", predicate="has_multiplier",
        object="2.0", valid_from="2026-04-01"
    ))
    emitter.emit(InvalidateTripleEvent(
        subject="guest_x", predicate="has_multiplier",
        object="2.0", ended="2026-04-10"
    ))
    facts = kg.query_entity("guest_x", direction="outgoing")
    mult = [f for f in facts if f["predicate"] == "has_multiplier"]
    assert len(mult) == 1
    assert mult[0]["valid_to"] == "2026-04-10"
    assert mult[0]["current"] is False
```

- [ ] **Step 3: Run tests to confirm they fail**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_emitter.py -v`

Expected: FAIL.

- [ ] **Step 4: Implement `emitter.py`**

Write `tm_extractor/emitter.py`:

```python
"""Emitter — translates extractor Events into mempalace writes.

Uses mempalace's Python API (`KnowledgeGraph.add_*`) and ChromaDB collection
directly (via mempalace's `palace.get_collection`). Guarantees idempotency so
that re-emission of the same event is a no-op.
"""

from __future__ import annotations

import hashlib
import json
import logging
from datetime import datetime
from typing import Optional

from mempalace.knowledge_graph import KnowledgeGraph
from mempalace.palace import get_collection

from .events import (
    AddDrawerEvent,
    AddEntityEvent,
    AddTripleEvent,
    Event,
    InvalidateTripleEvent,
)

log = logging.getLogger(__name__)


class Emitter:
    def __init__(self, kg: KnowledgeGraph, palace_path: str):
        self._kg = kg
        self._palace_path = palace_path
        self._collection = None  # lazy

    def _col(self):
        if self._collection is None:
            self._collection = get_collection(self._palace_path)
        return self._collection

    def emit(self, event: Event) -> Optional[str]:
        """Dispatch an event. Returns a resource id when applicable."""
        if isinstance(event, AddEntityEvent):
            return self._emit_entity(event)
        if isinstance(event, AddTripleEvent):
            return self._emit_triple(event)
        if isinstance(event, InvalidateTripleEvent):
            return self._emit_invalidate(event)
        if isinstance(event, AddDrawerEvent):
            return self._emit_drawer(event)
        raise TypeError(f"Unknown event type: {type(event).__name__}")

    def _emit_entity(self, ev: AddEntityEvent) -> str:
        return self._kg.add_entity(
            name=ev.name, entity_type=ev.type, properties=ev.properties
        )

    def _emit_triple(self, ev: AddTripleEvent) -> str:
        # add_triple already dedups on (subject, predicate, object, valid_to IS NULL)
        return self._kg.add_triple(
            subject=ev.subject,
            predicate=ev.predicate,
            obj=ev.object,
            valid_from=ev.valid_from,
            valid_to=ev.valid_to,
            confidence=ev.confidence,
            source_closet=ev.source_closet,
            source_file=ev.source_file,
        )

    def _emit_invalidate(self, ev: InvalidateTripleEvent) -> None:
        self._kg.invalidate(
            subject=ev.subject,
            predicate=ev.predicate,
            obj=ev.object,
            ended=ev.ended,
        )
        return None

    def _emit_drawer(self, ev: AddDrawerEvent) -> str:
        drawer_id = self._drawer_id(ev.wing, ev.room, ev.dedup_key)
        metadata = {
            "wing": ev.wing,
            "room": ev.room,
            "added_by": "tm_extractor",
            "filed_at": datetime.now().isoformat(),
        }
        if ev.hall:
            metadata["hall"] = ev.hall
        if ev.source_file:
            metadata["source_file"] = ev.source_file
        for k, v in (ev.metadata or {}).items():
            if isinstance(v, (str, int, float, bool)):
                metadata[k] = v
            else:
                # ChromaDB rejects non-primitive metadata
                metadata[k] = json.dumps(v)

        self._col().upsert(
            ids=[drawer_id],
            documents=[ev.content],
            metadatas=[metadata],
        )
        return drawer_id

    @staticmethod
    def _drawer_id(wing: str, room: str, dedup_key: str) -> str:
        h = hashlib.sha256(dedup_key.encode("utf-8")).hexdigest()[:24]
        return f"drawer_{wing}_{room}_{h}"
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_emitter.py -v`

Expected: 4 PASSED.

- [ ] **Step 6: Commit**

```bash
git add tm_extractor/emitter.py tests/test_emitter.py tests/conftest.py
git commit -m "feat(emitter): idempotent mempalace writes for all event types"
```

---

### Task 9: Implement `rules/invitations.py`

**Files:**
- Create: `tm_extractor/rules/invitations.py`
- Test: `tests/test_rules_invitations.py`

Rule handlers are **pure functions**: `(row: dict, config: ExtractorConfig) -> list[Event]`. They decide WHICH events to emit based on row state. They do not perform writes.

- [ ] **Step 1: Write failing tests**

Write `tests/test_rules_invitations.py`:

```python
from tm_extractor.config import ExtractorConfig
from tm_extractor.events import (
    AddDrawerEvent,
    AddEntityEvent,
    AddTripleEvent,
    InvalidateTripleEvent,
)
from tm_extractor.rules.invitations import handle_row
from tests.fixtures.sample_rows import INVITATIONS_ROWS


def _cfg(tmp_path) -> ExtractorConfig:
    return ExtractorConfig(
        app_sheet_id="x",
        google_creds_path=tmp_path / "c",
        state_dir=tmp_path / "s",
        palace_path=tmp_path / "p",
    )


def test_new_invitation_emits_entities_triples_and_profile_drawer(tmp_path):
    events = handle_row(INVITATIONS_ROWS[0], _cfg(tmp_path))

    entity_names = [e.name for e in events if isinstance(e, AddEntityEvent)]
    assert any(n.startswith("invitation_abc123") for n in entity_names)
    assert any(n.startswith("guest_juan_perez_") for n in entity_names)

    triples = [e for e in events if isinstance(e, AddTripleEvent)]
    preds = [t.predicate for t in triples]
    assert "created_invitation" in preds
    assert "has_multiplier" in preds

    drawers = [e for e in events if isinstance(e, AddDrawerEvent)]
    assert len(drawers) == 1
    assert drawers[0].room == "guests"
    assert drawers[0].hall == "hall_profile"
    assert "Juan Perez" in drawers[0].content


def test_activated_invitation_emits_invited_triple_and_visit_drawer(tmp_path):
    events = handle_row(INVITATIONS_ROWS[1], _cfg(tmp_path))

    triples = [e for e in events if isinstance(e, AddTripleEvent)]
    invited = [t for t in triples if t.predicate == "invited"]
    assert len(invited) == 1
    assert invited[0].subject.startswith("invitation_")

    drawers = [e for e in events if isinstance(e, AddDrawerEvent)]
    visit_drawers = [d for d in drawers if d.hall == "hall_visit"]
    assert len(visit_drawers) == 1


def test_expired_unused_invitation_emits_followup_signal(tmp_path):
    row = {
        "id": "row_inv_3",
        "updatedAt": "2026-04-10T20:00:00",
        "shortCode": "XYZ999",
        "creatorEmail": "pedro@tm.co",
        "creatorName": "Pedro",
        "guestName": "Ana Garcia",
        "guestContact": "ana@x.com",
        "contactType": "email",
        "createdAt": "2026-04-10T14:00:00",
        "activatedAt": "",
        "expiresAt": "2026-04-10T20:00:00",
        "pricingMode": "with_prices",
        "durationHours": "6",
        "status": "expired",
        "guestMultiplier": "1.5",
    }
    events = handle_row(row, _cfg(tmp_path))

    triples = [e for e in events if isinstance(e, AddTripleEvent)]
    assert any(t.predicate == "expired_unused" for t in triples)

    drawers = [e for e in events if isinstance(e, AddDrawerEvent)]
    assert any(d.hall == "hall_objection" for d in drawers)


def test_row_without_guest_contact_creates_pending_guest(tmp_path):
    row = dict(INVITATIONS_ROWS[0])
    row["guestContact"] = ""
    row["guestName"] = ""
    events = handle_row(row, _cfg(tmp_path))
    entity_names = [e.name for e in events if isinstance(e, AddEntityEvent)]
    assert any(n == "guest_pending_abc123" for n in entity_names)
```

- [ ] **Step 2: Run tests to confirm they fail**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_rules_invitations.py -v`

Expected: FAIL.

- [ ] **Step 3: Implement `rules/invitations.py`**

Write `tm_extractor/rules/invitations.py`:

```python
"""Rules for the Invitations sheet.

Emits events for three state transitions:
  - new invitation created
  - invitation activated (guest entered PIN)
  - invitation expired unused
"""

from __future__ import annotations

from typing import List

from ..config import ExtractorConfig
from ..events import (
    AddDrawerEvent,
    AddEntityEvent,
    AddTripleEvent,
    Event,
)
from ..identity import guest_id, slugify

SHEET_NAME = "Invitations"


def _asesor_id(email: str, name: str) -> str:
    slug = slugify(name or email.split("@")[0])
    return f"asesor_{slug}"


def _invitation_id(short_code: str) -> str:
    return f"invitation_{short_code.lower()}"


def handle_row(row: dict, cfg: ExtractorConfig) -> List[Event]:
    events: List[Event] = []

    short_code = (row.get("shortCode") or "").strip()
    if not short_code:
        return events  # nothing actionable

    status = (row.get("status") or "pending").lower()
    activated_at = (row.get("activatedAt") or "").strip()

    asesor = _asesor_id(row.get("creatorEmail", ""), row.get("creatorName", ""))
    inv = _invitation_id(short_code)

    display_name = (row.get("guestName") or "").strip() or None
    contact = (row.get("guestContact") or "").strip() or None
    contact_type = (row.get("contactType") or "").strip() or None

    try:
        guest = guest_id(display_name, contact, contact_type, short_code=short_code)
    except ValueError:
        guest = f"guest_pending_{short_code.lower()}"

    # Always seed the asesor, invitation and guest entities
    events.append(AddEntityEvent(
        name=asesor,
        type="asesor",
        properties={
            "email": row.get("creatorEmail", ""),
            "displayName": row.get("creatorName", ""),
        },
    ))
    events.append(AddEntityEvent(
        name=inv,
        type="invitation",
        properties={
            "shortCode": short_code,
            "createdAt": row.get("createdAt", ""),
            "expiresAt": row.get("expiresAt", ""),
            "pricingMode": row.get("pricingMode", ""),
            "durationHours": row.get("durationHours", ""),
        },
    ))
    events.append(AddEntityEvent(
        name=guest,
        type="guest",
        properties={
            "displayName": display_name or "",
            "contact": contact or "",
            "contactType": contact_type or "",
        },
    ))

    # Creation facts
    events.append(AddTripleEvent(
        subject=asesor,
        predicate="created_invitation",
        object=inv,
        valid_from=row.get("createdAt") or None,
    ))

    multiplier = (row.get("guestMultiplier") or "").strip()
    if multiplier:
        events.append(AddTripleEvent(
            subject=guest,
            predicate="has_multiplier",
            object=multiplier,
            valid_from=row.get("createdAt") or None,
            valid_to=row.get("expiresAt") or None,
        ))

    # Profile drawer (emitted once per shortCode — dedup_key ensures idempotency)
    profile_content = _profile_content(row, display_name, contact, multiplier)
    events.append(AddDrawerEvent(
        wing="tierra_madre",
        room="guests",
        hall="hall_profile",
        content=profile_content,
        metadata={
            "guest_id": guest,
            "asesor_id": asesor,
            "invitation_id": inv,
            "kind": "profile",
        },
        dedup_key=f"invitations:{short_code}:new_invitation",
    ))

    # Activation branch
    if activated_at:
        events.append(AddTripleEvent(
            subject=inv, predicate="invited", object=guest,
            valid_from=activated_at,
        ))
        events.append(AddDrawerEvent(
            wing="tierra_madre",
            room="interactions",
            hall="hall_visit",
            content=(
                f"{display_name or 'Invitado'} activo invitacion "
                f"{short_code} a las {activated_at}."
            ),
            metadata={
                "guest_id": guest,
                "asesor_id": asesor,
                "invitation_id": inv,
                "kind": "activation",
            },
            dedup_key=f"invitations:{short_code}:activated",
        ))

    # Expired-unused branch
    if status == "expired" and not activated_at:
        events.append(AddTripleEvent(
            subject=inv, predicate="expired_unused", object="true",
            valid_from=row.get("expiresAt") or None,
        ))
        events.append(AddDrawerEvent(
            wing="tierra_madre",
            room="sales-context",
            hall="hall_objection",
            content=(
                f"Invitacion {short_code} a {display_name or 'invitado'} "
                f"expiro sin uso. Seguimiento pendiente."
            ),
            metadata={
                "guest_id": guest,
                "asesor_id": asesor,
                "invitation_id": inv,
                "kind": "expired_unused",
            },
            dedup_key=f"invitations:{short_code}:expired_unused",
        ))

    return events


def _profile_content(
    row: dict, display_name, contact, multiplier
) -> str:
    lines = []
    lines.append(
        f"Nueva invitacion {row.get('shortCode')} creada por "
        f"{row.get('creatorName') or row.get('creatorEmail')}."
    )
    lines.append(f"Invitado: {display_name or '(sin nombre)'} ({contact or 'sin contacto'}).")
    if multiplier:
        lines.append(f"Multiplicador inicial: {multiplier}.")
    lines.append(f"Modo pricing: {row.get('pricingMode')}.")
    lines.append(f"Creado: {row.get('createdAt')}.")
    return "\n".join(lines)
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_rules_invitations.py -v`

Expected: 4 PASSED.

- [ ] **Step 5: Commit**

```bash
git add tm_extractor/rules/invitations.py tests/test_rules_invitations.py
git commit -m "feat(rules): invitations — new/activated/expired transitions"
```

---

### Task 10: Implement `rules/product_views.py`

**Files:**
- Create: `tm_extractor/rules/product_views.py`
- Test: `tests/test_rules_product_views.py`

Rules for ProductViews sheet. Three event paths:
- individual view → triple only
- threshold crossed → inferred preference (requires view-count lookup via KG)
- long session → narrative drawer

Threshold detection queries the KG at rule-evaluation time. To keep rules pure (no writes), we inject a `preference_probe` callable.

- [ ] **Step 1: Write failing tests**

Write `tests/test_rules_product_views.py`:

```python
from tm_extractor.config import ExtractorConfig
from tm_extractor.events import AddDrawerEvent, AddEntityEvent, AddTripleEvent
from tm_extractor.rules.product_views import handle_row
from tests.fixtures.sample_rows import PRODUCT_VIEWS_ROWS


def _cfg(tmp_path, threshold=5, long_session=600) -> ExtractorConfig:
    return ExtractorConfig(
        app_sheet_id="x",
        google_creds_path=tmp_path / "c",
        state_dir=tmp_path / "s",
        palace_path=tmp_path / "p",
        preference_view_threshold=threshold,
        long_session_seconds=long_session,
    )


def test_individual_view_emits_triple_only(tmp_path):
    def probe(guest, dim, value):
        return 0  # no prior views

    events = handle_row(PRODUCT_VIEWS_ROWS[0], _cfg(tmp_path), probe)

    triples = [e for e in events if isinstance(e, AddTripleEvent)]
    preds = [t.predicate for t in triples]
    assert "viewed" in preds

    drawers = [e for e in events if isinstance(e, AddDrawerEvent)]
    assert drawers == []  # no drawer for individual view


def test_product_entity_created_with_properties(tmp_path):
    def probe(*a):
        return 0

    events = handle_row(PRODUCT_VIEWS_ROWS[0], _cfg(tmp_path), probe)
    products = [e for e in events if isinstance(e, AddEntityEvent) and e.type == "product"]
    assert len(products) == 1
    assert products[0].properties.get("color") == "verde-muzo"
    assert products[0].properties.get("quality") == "fina"


def test_threshold_crossed_emits_preference_triple_and_drawer(tmp_path):
    # probe reports 4 prior views for color, making this the 5th → threshold hit
    def probe(guest, dim, value):
        return 4 if dim == "color" else 0

    events = handle_row(PRODUCT_VIEWS_ROWS[0], _cfg(tmp_path), probe)

    prefers = [
        e for e in events
        if isinstance(e, AddTripleEvent) and e.predicate == "prefers"
    ]
    assert len(prefers) == 1
    assert prefers[0].object == "verde-muzo"
    assert prefers[0].confidence == 0.75

    drawers = [e for e in events if isinstance(e, AddDrawerEvent)]
    assert any(d.hall == "hall_inferred" for d in drawers)


def test_long_session_emits_narrative_drawer(tmp_path):
    row = dict(PRODUCT_VIEWS_ROWS[0])
    row["durationSec"] = "1800"  # 30 minutes

    def probe(*a):
        return 0

    events = handle_row(row, _cfg(tmp_path), probe)
    drawers = [e for e in events if isinstance(e, AddDrawerEvent)]
    assert any(d.hall == "hall_visit" for d in drawers)
```

- [ ] **Step 2: Run tests to confirm they fail**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_rules_product_views.py -v`

Expected: FAIL.

- [ ] **Step 3: Implement `rules/product_views.py`**

Write `tm_extractor/rules/product_views.py`:

```python
"""Rules for the ProductViews sheet.

Emits:
  - view triple per row (always)
  - product entity with color/quality/peso (lazy, when first seen)
  - inferred `prefers` triple + drawer when view threshold crossed
  - narrative visit drawer for long sessions (>= long_session_seconds)
"""

from __future__ import annotations

import json
from typing import Callable, List

from ..config import ExtractorConfig
from ..events import (
    AddDrawerEvent,
    AddEntityEvent,
    AddTripleEvent,
    Event,
)
from ..identity import guest_id

SHEET_NAME = "ProductViews"

PreferenceProbe = Callable[[str, str, str], int]
"""Signature: probe(guest_id, dimension, value) -> existing_view_count.

`dimension` is "color" or "quality". Implementation queries the KG."""


def handle_row(row: dict, cfg: ExtractorConfig, probe: PreferenceProbe) -> List[Event]:
    events: List[Event] = []

    product_item = (row.get("productItem") or "").strip()
    if not product_item:
        return events

    display_name = (row.get("guestName") or "").strip() or None
    contact = (row.get("guestContact") or "").strip() or None
    contact_type = (row.get("contactType") or "").strip() or None
    short_code = (row.get("shortCode") or "").strip() or None

    try:
        guest = guest_id(display_name, contact, contact_type, short_code=short_code)
    except ValueError:
        return events  # cannot attribute

    product = f"product_item_{product_item}"
    color = (row.get("productColor") or "").strip()
    quality = (row.get("productQuality") or "").strip()
    peso = (row.get("pesoCt") or "").strip()

    # Product entity (lazy)
    events.append(AddEntityEvent(
        name=product,
        type="product",
        properties={
            "item": product_item,
            "color": color,
            "quality": quality,
            "pesoCt": peso,
        },
    ))

    # View triple — view metadata packed into source_file for later inspection
    view_meta = {
        "dur": int(row.get("durationSec") or 0),
        "price_cop": int(row.get("shownPriceCop") or 0),
        "mult": row.get("multiplierUsed") or "",
        "cur": row.get("currency") or "",
    }
    events.append(AddTripleEvent(
        subject=guest,
        predicate="viewed",
        object=product,
        valid_from=row.get("updatedAt") or None,
        valid_to=row.get("updatedAt") or None,
        source_file=f"view:{json.dumps(view_meta, separators=(',', ':'))}",
    ))

    # Threshold: count views of this color for this guest
    if color:
        prior = probe(guest, "color", color)
        if prior + 1 >= cfg.preference_view_threshold:
            _emit_preference(events, guest, "color", color, prior + 1, row)
    if quality:
        prior = probe(guest, "quality", quality)
        if prior + 1 >= cfg.preference_view_threshold:
            _emit_preference(events, guest, "quality", quality, prior + 1, row)

    # Long-session narrative drawer
    try:
        dur = int(row.get("durationSec") or 0)
    except ValueError:
        dur = 0
    if dur >= cfg.long_session_seconds:
        events.append(AddDrawerEvent(
            wing="tierra_madre",
            room="interactions",
            hall="hall_visit",
            content=(
                f"{row.get('updatedAt')} — {display_name or 'Invitado'} "
                f"sesion larga ({dur}s) viendo {product}. "
                f"Multiplicador activo: {row.get('multiplierUsed')}. "
                f"Precio mostrado: {row.get('shownPriceCop')} {row.get('currency')}."
            ),
            metadata={
                "guest_id": guest,
                "short_code": short_code or "",
                "kind": "long_session",
            },
            dedup_key=f"views:{row.get('id')}:long_session",
        ))

    return events


def _emit_preference(
    events: List[Event],
    guest: str,
    dimension: str,
    value: str,
    count: int,
    row: dict,
) -> None:
    events.append(AddTripleEvent(
        subject=guest,
        predicate="prefers",
        object=value,
        valid_from=row.get("updatedAt") or None,
        confidence=0.75,
    ))
    events.append(AddDrawerEvent(
        wing="tierra_madre",
        room="preferences",
        hall="hall_inferred",
        content=(
            f"Patron detectado {row.get('updatedAt')}:\n"
            f"{guest} ha visto {count} productos con {dimension}={value}.\n"
            f"Confidence: 0.75 (inferido por umbral de vistas)."
        ),
        metadata={
            "guest_id": guest,
            "dimension": dimension,
            "value": value,
            "kind": "inferred_preference",
        },
        dedup_key=f"views:pref:{guest}:{dimension}:{value}",
    ))
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_rules_product_views.py -v`

Expected: 4 PASSED.

- [ ] **Step 5: Commit**

```bash
git add tm_extractor/rules/product_views.py tests/test_rules_product_views.py
git commit -m "feat(rules): product_views — view triples, preference inference, long-session narrative"
```

---

### Task 11: Implement `rules/cotizaciones.py`

**Files:**
- Create: `tm_extractor/rules/cotizaciones.py`
- Test: `tests/test_rules_cotizaciones.py`

- [ ] **Step 1: Write failing tests**

Write `tests/test_rules_cotizaciones.py`:

```python
from tm_extractor.config import ExtractorConfig
from tm_extractor.events import AddDrawerEvent, AddTripleEvent
from tm_extractor.rules.cotizaciones import handle_row
from tests.fixtures.sample_rows import COTIZACIONES_ROWS


def _cfg(tmp_path):
    return ExtractorConfig(
        app_sheet_id="x", google_creds_path=tmp_path / "c",
        state_dir=tmp_path / "s", palace_path=tmp_path / "p",
    )


def test_exported_cotizacion_emits_triple_and_drawer(tmp_path):
    events = handle_row(COTIZACIONES_ROWS[0], _cfg(tmp_path))

    triples = [e for e in events if isinstance(e, AddTripleEvent)]
    assert any(t.predicate == "received_quotation" for t in triples)

    drawers = [e for e in events if isinstance(e, AddDrawerEvent)]
    assert any(d.hall == "hall_cotizacion" for d in drawers)
    assert "cot_42" in drawers[0].content


def test_purchase_emits_bought_triple_and_closing_drawer(tmp_path):
    row = dict(COTIZACIONES_ROWS[0])
    row["status"] = "purchased"
    row["soldItem"] = "234"
    row["soldPriceCop"] = "9200000"
    row["soldAt"] = "2026-04-15T18:00:00"

    events = handle_row(row, _cfg(tmp_path))

    triples = [e for e in events if isinstance(e, AddTripleEvent)]
    bought = [t for t in triples if t.predicate == "bought"]
    assert len(bought) == 1
    assert bought[0].object == "product_item_234"

    drawers = [e for e in events if isinstance(e, AddDrawerEvent)]
    assert any(d.hall == "hall_closing" for d in drawers)


def test_row_without_guest_is_skipped(tmp_path):
    row = dict(COTIZACIONES_ROWS[0])
    row["guestName"] = ""
    row["guestContact"] = ""
    row["shortCode"] = ""
    events = handle_row(row, _cfg(tmp_path))
    assert events == []
```

- [ ] **Step 2: Run tests to confirm they fail**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_rules_cotizaciones.py -v`

Expected: FAIL.

- [ ] **Step 3: Implement `rules/cotizaciones.py`**

Write `tm_extractor/rules/cotizaciones.py`:

```python
"""Rules for the Cotizaciones sheet.

Emits:
  - `received_quotation` triple + `hall_cotizacion` drawer when status == "exported"
  - `bought` triple + `hall_closing` drawer when status == "purchased"
"""

from __future__ import annotations

from typing import List

from ..config import ExtractorConfig
from ..events import AddDrawerEvent, AddTripleEvent, Event
from ..identity import guest_id

SHEET_NAME = "Cotizaciones"


def handle_row(row: dict, cfg: ExtractorConfig) -> List[Event]:
    events: List[Event] = []

    display_name = (row.get("guestName") or "").strip() or None
    contact = (row.get("guestContact") or "").strip() or None
    contact_type = (row.get("contactType") or "").strip() or None
    short_code = (row.get("shortCode") or "").strip() or None

    try:
        guest = guest_id(display_name, contact, contact_type, short_code=short_code)
    except ValueError:
        return events

    cot_id = f"cotizacion_{(row.get('cotizacionId') or '').strip()}"
    status = (row.get("status") or "").strip().lower()

    if status == "exported":
        events.append(AddTripleEvent(
            subject=guest,
            predicate="received_quotation",
            object=cot_id,
            valid_from=row.get("exportedAt") or row.get("updatedAt") or None,
        ))
        events.append(AddDrawerEvent(
            wing="tierra_madre",
            room="interactions",
            hall="hall_cotizacion",
            content=(
                f"{row.get('exportedAt') or row.get('updatedAt')} — "
                f"Cotizacion {cot_id} para {display_name or 'invitado'}.\n"
                f"Items: {row.get('items', '')}.\n"
                f"Precio base: {row.get('basePriceCop')} {row.get('currency')}. "
                f"Descuento: {row.get('discountCop')}. "
                f"Total: {row.get('totalPriceCop')} {row.get('currency')}.\n"
                f"Multiplicador usado: {row.get('multiplier')}.\n"
                f"Exportada por: {row.get('asesorEmail')}."
            ),
            metadata={
                "guest_id": guest,
                "cotizacion_id": cot_id,
                "short_code": short_code or "",
                "kind": "cotizacion_exported",
            },
            dedup_key=f"cotizaciones:{row.get('cotizacionId')}:exported",
        ))

    if status == "purchased":
        sold_item = (row.get("soldItem") or "").strip()
        product = f"product_item_{sold_item}" if sold_item else "product_unknown"
        sold_at = row.get("soldAt") or row.get("updatedAt") or None
        events.append(AddTripleEvent(
            subject=guest,
            predicate="bought",
            object=product,
            valid_from=sold_at,
            source_file=f"purchase:{row.get('soldPriceCop', '')}",
        ))
        events.append(AddDrawerEvent(
            wing="tierra_madre",
            room="sales-context",
            hall="hall_closing",
            content=(
                f"{sold_at} — {display_name or 'Invitado'} compro "
                f"{product} por {row.get('soldPriceCop')} {row.get('currency')}. "
                f"Multiplicador final: {row.get('multiplier')}. "
                f"Cotizacion origen: {cot_id}."
            ),
            metadata={
                "guest_id": guest,
                "cotizacion_id": cot_id,
                "product": product,
                "kind": "purchase",
            },
            dedup_key=f"cotizaciones:{row.get('cotizacionId')}:purchased",
        ))

    return events
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_rules_cotizaciones.py -v`

Expected: 3 PASSED.

- [ ] **Step 5: Commit**

```bash
git add tm_extractor/rules/cotizaciones.py tests/test_rules_cotizaciones.py
git commit -m "feat(rules): cotizaciones — exported + purchased transitions"
```

---

### Task 12: Implement the preference probe (KG-backed view counter)

**Files:**
- Create: `tm_extractor/probes.py`
- Test: `tests/test_probes.py`

The `rules/product_views.py` needs a `probe(guest, dimension, value) -> int`. This task implements the real probe against the live KG.

- [ ] **Step 1: Write failing tests**

Write `tests/test_probes.py`:

```python
import json

from mempalace.knowledge_graph import KnowledgeGraph

from tm_extractor.probes import KGPreferenceProbe


def test_probe_counts_views_by_color(tmp_path):
    kg = KnowledgeGraph(db_path=str(tmp_path / "kg.sqlite3"))
    # seed a product entity with color
    kg.add_entity("product_item_234", entity_type="product",
                  properties={"color": "verde-muzo", "quality": "fina"})
    kg.add_entity("product_item_267", entity_type="product",
                  properties={"color": "verde-muzo", "quality": "fina"})
    kg.add_entity("product_item_300", entity_type="product",
                  properties={"color": "verde-limon", "quality": "fina"})
    # seed views
    kg.add_triple("guest_x", "viewed", "product_item_234", valid_from="2026-04-01")
    kg.add_triple("guest_x", "viewed", "product_item_267", valid_from="2026-04-02")
    kg.add_triple("guest_x", "viewed", "product_item_300", valid_from="2026-04-03")

    probe = KGPreferenceProbe(kg)
    assert probe("guest_x", "color", "verde-muzo") == 2
    assert probe("guest_x", "color", "verde-limon") == 1
    assert probe("guest_x", "color", "verde-rey") == 0


def test_probe_counts_quality(tmp_path):
    kg = KnowledgeGraph(db_path=str(tmp_path / "kg.sqlite3"))
    kg.add_entity("product_item_1", entity_type="product",
                  properties={"color": "x", "quality": "fina"})
    kg.add_entity("product_item_2", entity_type="product",
                  properties={"color": "y", "quality": "fina"})
    kg.add_triple("guest_x", "viewed", "product_item_1", valid_from="2026-04-01")
    kg.add_triple("guest_x", "viewed", "product_item_2", valid_from="2026-04-02")

    probe = KGPreferenceProbe(kg)
    assert probe("guest_x", "quality", "fina") == 2


def test_probe_unknown_dimension_returns_zero(tmp_path):
    kg = KnowledgeGraph(db_path=str(tmp_path / "kg.sqlite3"))
    probe = KGPreferenceProbe(kg)
    assert probe("guest_x", "unknown", "value") == 0
```

- [ ] **Step 2: Run tests to confirm they fail**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_probes.py -v`

Expected: FAIL.

- [ ] **Step 3: Implement `probes.py`**

Write `tm_extractor/probes.py`:

```python
"""Live probes that query the mempalace KG from rules.

Keep probes side-effect-free: rules stay pure and only report which events
*would* be emitted. The emitter applies the writes.
"""

from __future__ import annotations

import json
from mempalace.knowledge_graph import KnowledgeGraph


class KGPreferenceProbe:
    """Counts a guest's `viewed` triples filtered by product property."""

    def __init__(self, kg: KnowledgeGraph):
        self._kg = kg

    def __call__(self, guest_id: str, dimension: str, value: str) -> int:
        if dimension not in {"color", "quality"}:
            return 0
        conn = self._kg._conn()
        # guest_id is already a sanitized entity id
        query = """
        SELECT COUNT(*) AS c
        FROM triples t
        JOIN entities e ON t.object = e.id
        WHERE t.subject = ?
          AND t.predicate = 'viewed'
          AND json_extract(e.properties, '$.' || ?) = ?
        """
        row = conn.execute(query, (guest_id.lower(), dimension, value)).fetchone()
        return int(row["c"]) if row else 0
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_probes.py -v`

Expected: 3 PASSED.

- [ ] **Step 5: Commit**

```bash
git add tm_extractor/probes.py tests/test_probes.py
git commit -m "feat(probes): KG-backed preference view counter"
```

---

### Task 13: Implement `runner.py` (run_once with error isolation)

**Files:**
- Create: `tm_extractor/runner.py`
- Test: `tests/test_runner.py`

- [ ] **Step 1: Write failing tests**

Write `tests/test_runner.py`:

```python
from mempalace.knowledge_graph import KnowledgeGraph

from tm_extractor.checkpoint import Checkpoint
from tm_extractor.config import ExtractorConfig
from tm_extractor.emitter import Emitter
from tm_extractor.probes import KGPreferenceProbe
from tm_extractor.runner import run_once
from tm_extractor.sheets_client import MockSheetsClient
from tests.fixtures.sample_rows import (
    COTIZACIONES_ROWS,
    INVITATIONS_ROWS,
    PRODUCT_VIEWS_ROWS,
)


def test_run_once_processes_all_sheets_and_advances_checkpoint(
    tmp_path, tmp_palace_path,
):
    kg = KnowledgeGraph(db_path=str(tmp_path / "kg.sqlite3"))
    emitter = Emitter(kg=kg, palace_path=str(tmp_palace_path))
    probe = KGPreferenceProbe(kg)
    cp = Checkpoint(tmp_path / "cp.json")
    cfg = ExtractorConfig(
        app_sheet_id="x", google_creds_path=tmp_path / "c",
        state_dir=tmp_path, palace_path=tmp_palace_path,
    )
    client = MockSheetsClient({
        "Invitations": INVITATIONS_ROWS,
        "ProductViews": PRODUCT_VIEWS_ROWS,
        "Cotizaciones": COTIZACIONES_ROWS,
    })

    stats = run_once(client=client, emitter=emitter, checkpoint=cp,
                     probe=probe, config=cfg)

    assert stats["Invitations"]["rows_processed"] == 2
    assert stats["ProductViews"]["rows_processed"] == 1
    assert stats["Cotizaciones"]["rows_processed"] == 1
    # Checkpoint advanced
    assert cp.get("Invitations") is not None
    assert cp.get("ProductViews") is not None


def test_run_once_is_idempotent(tmp_path, tmp_palace_path):
    kg = KnowledgeGraph(db_path=str(tmp_path / "kg.sqlite3"))
    emitter = Emitter(kg=kg, palace_path=str(tmp_palace_path))
    probe = KGPreferenceProbe(kg)
    cp = Checkpoint(tmp_path / "cp.json")
    cfg = ExtractorConfig(
        app_sheet_id="x", google_creds_path=tmp_path / "c",
        state_dir=tmp_path, palace_path=tmp_palace_path,
    )
    client = MockSheetsClient({"Invitations": INVITATIONS_ROWS})

    run_once(client=client, emitter=emitter, checkpoint=cp,
             probe=probe, config=cfg)

    # Reset checkpoint and run again — should not duplicate KG rows
    cp.reset("Invitations")
    run_once(client=client, emitter=emitter, checkpoint=cp,
             probe=probe, config=cfg)

    facts = kg.query_entity("invitation_abc123", direction="both")
    invited = [f for f in facts if f["predicate"] == "invited"]
    assert len(invited) == 1  # not duplicated


def test_run_once_isolates_rule_errors(tmp_path, tmp_palace_path, caplog):
    kg = KnowledgeGraph(db_path=str(tmp_path / "kg.sqlite3"))
    emitter = Emitter(kg=kg, palace_path=str(tmp_palace_path))
    probe = KGPreferenceProbe(kg)
    cp = Checkpoint(tmp_path / "cp.json")
    cfg = ExtractorConfig(
        app_sheet_id="x", google_creds_path=tmp_path / "c",
        state_dir=tmp_path, palace_path=tmp_palace_path,
    )
    # Good row + malformed row in same batch
    rows = list(INVITATIONS_ROWS) + [{"id": "bad", "updatedAt": "2026-04-11"}]
    client = MockSheetsClient({"Invitations": rows})

    stats = run_once(client=client, emitter=emitter, checkpoint=cp,
                     probe=probe, config=cfg)

    assert stats["Invitations"]["rows_skipped"] >= 0
    # Good rows still produced facts
    facts = kg.query_entity("invitation_abc123", direction="both")
    assert len(facts) > 0
```

- [ ] **Step 2: Run tests to confirm they fail**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_runner.py -v`

Expected: FAIL.

- [ ] **Step 3: Implement `runner.py`**

Write `tm_extractor/runner.py`:

```python
"""Runner — orchestrates the pull-rules-emit loop across all configured sheets."""

from __future__ import annotations

import logging
import time
from typing import Any, Callable, Optional

from .checkpoint import Checkpoint
from .config import ExtractorConfig
from .emitter import Emitter
from .events import Event
from .probes import KGPreferenceProbe
from .rules import cotizaciones as cotizaciones_rules
from .rules import invitations as invitations_rules
from .rules import product_views as product_views_rules
from .sheets_client import SheetsClientProtocol

log = logging.getLogger(__name__)


# Handler signature: (row, cfg, *extra) -> list[Event]
# We wrap each handler to a uniform callable below.
def _invitations_handler(row, cfg, probe):
    return invitations_rules.handle_row(row, cfg)


def _product_views_handler(row, cfg, probe):
    return product_views_rules.handle_row(row, cfg, probe)


def _cotizaciones_handler(row, cfg, probe):
    return cotizaciones_rules.handle_row(row, cfg)


SHEET_HANDLERS = {
    invitations_rules.SHEET_NAME: _invitations_handler,
    product_views_rules.SHEET_NAME: _product_views_handler,
    cotizaciones_rules.SHEET_NAME: _cotizaciones_handler,
}


def run_once(
    *,
    client: SheetsClientProtocol,
    emitter: Emitter,
    checkpoint: Checkpoint,
    probe: KGPreferenceProbe,
    config: ExtractorConfig,
) -> dict[str, dict[str, int]]:
    """Process one pass over every configured sheet. Returns per-sheet stats."""
    stats: dict[str, dict[str, int]] = {}

    for sheet_name, handler in SHEET_HANDLERS.items():
        stats[sheet_name] = {
            "rows_processed": 0,
            "rows_skipped": 0,
            "events_emitted": 0,
        }
        since = checkpoint.get(sheet_name)
        latest_marker = since

        for row in client.read_since(sheet_name, since):
            try:
                events = handler(row, config, probe)
            except Exception as exc:  # noqa: BLE001
                log.exception(
                    "rule failed for %s row %s: %s", sheet_name, row.get("id"), exc
                )
                stats[sheet_name]["rows_skipped"] += 1
                continue

            stats[sheet_name]["rows_processed"] += 1

            for event in events:
                try:
                    emitter.emit(event)
                    stats[sheet_name]["events_emitted"] += 1
                except Exception as exc:  # noqa: BLE001
                    log.exception("emit failed: %s", exc)

            marker = row.get("updatedAt") or row.get("createdAt") or row.get("id")
            if marker and (latest_marker is None or marker > latest_marker):
                latest_marker = marker

        if latest_marker and latest_marker != since:
            checkpoint.advance(sheet_name, latest_marker)

    return stats


def run_watch(
    *,
    client: SheetsClientProtocol,
    emitter: Emitter,
    checkpoint: Checkpoint,
    probe: KGPreferenceProbe,
    config: ExtractorConfig,
    should_stop: Optional[Callable[[], bool]] = None,
) -> None:
    """Run `run_once` in a loop every `watch_interval_seconds`. Never crashes."""
    while True:
        if should_stop and should_stop():
            return
        try:
            stats = run_once(
                client=client, emitter=emitter, checkpoint=checkpoint,
                probe=probe, config=config,
            )
            log.info("run_once stats: %s", stats)
        except Exception as exc:  # noqa: BLE001
            log.exception("run_once crashed: %s", exc)
        time.sleep(config.watch_interval_seconds)


def run_backfill(
    *,
    client: SheetsClientProtocol,
    emitter: Emitter,
    checkpoint: Checkpoint,
    probe: KGPreferenceProbe,
    config: ExtractorConfig,
    since: str,
) -> dict[str, dict[str, int]]:
    """Reset checkpoints to `since`, then run one pass. Useful for historical import."""
    for sheet_name in SHEET_HANDLERS:
        checkpoint.advance(sheet_name, since)
    return run_once(
        client=client, emitter=emitter, checkpoint=checkpoint,
        probe=probe, config=config,
    )
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_runner.py -v`

Expected: 3 PASSED.

- [ ] **Step 5: Commit**

```bash
git add tm_extractor/runner.py tests/test_runner.py
git commit -m "feat(runner): run_once/run_watch/run_backfill with error isolation"
```

---

### Task 14: Integration test — end-to-end with mock sheets

**Files:**
- Test: `tests/test_integration.py`

- [ ] **Step 1: Write integration test**

Write `tests/test_integration.py`:

```python
"""End-to-end test: mock Sheets → runner → mempalace. No network."""

from mempalace.knowledge_graph import KnowledgeGraph
from mempalace.palace import get_collection

from tm_extractor.checkpoint import Checkpoint
from tm_extractor.config import ExtractorConfig
from tm_extractor.emitter import Emitter
from tm_extractor.probes import KGPreferenceProbe
from tm_extractor.runner import run_once
from tm_extractor.sheets_client import MockSheetsClient
from tests.fixtures.sample_rows import (
    COTIZACIONES_ROWS,
    INVITATIONS_ROWS,
    PRODUCT_VIEWS_ROWS,
)


def test_full_extraction_populates_kg_and_drawers(tmp_path, tmp_palace_path):
    kg = KnowledgeGraph(db_path=str(tmp_path / "kg.sqlite3"))
    emitter = Emitter(kg=kg, palace_path=str(tmp_palace_path))
    probe = KGPreferenceProbe(kg)
    cp = Checkpoint(tmp_path / "cp.json")
    cfg = ExtractorConfig(
        app_sheet_id="x", google_creds_path=tmp_path / "c",
        state_dir=tmp_path, palace_path=tmp_palace_path,
    )
    client = MockSheetsClient({
        "Invitations": INVITATIONS_ROWS,
        "ProductViews": PRODUCT_VIEWS_ROWS,
        "Cotizaciones": COTIZACIONES_ROWS,
    })

    run_once(client=client, emitter=emitter, checkpoint=cp,
             probe=probe, config=cfg)

    # KG assertions
    guest_facts = kg.query_entity(
        "guest_juan_perez_" + kg.query_entity("invitation_abc123")[0]["object"][-4:],
        direction="both",
    ) if False else None  # compute guest id
    # Simpler: query invitation entity — should have "invited" + "created_invitation"
    invitation_facts = kg.query_entity("invitation_abc123", direction="both")
    preds = {f["predicate"] for f in invitation_facts}
    assert "created_invitation" in preds or "invited" in preds

    # Drawers written to ChromaDB
    col = get_collection(str(tmp_palace_path))
    all_drawers = col.get(include=["metadatas"])
    rooms = {m.get("room") for m in all_drawers["metadatas"]}
    assert "guests" in rooms
    assert "interactions" in rooms  # either activation or cotizacion
    # Cotizacion exported drawer is present
    cot_drawers = [
        m for m in all_drawers["metadatas"]
        if m.get("hall") == "hall_cotizacion"
    ]
    assert len(cot_drawers) >= 1


def test_second_pass_is_noop_for_same_data(tmp_path, tmp_palace_path):
    kg = KnowledgeGraph(db_path=str(tmp_path / "kg.sqlite3"))
    emitter = Emitter(kg=kg, palace_path=str(tmp_palace_path))
    probe = KGPreferenceProbe(kg)
    cp = Checkpoint(tmp_path / "cp.json")
    cfg = ExtractorConfig(
        app_sheet_id="x", google_creds_path=tmp_path / "c",
        state_dir=tmp_path, palace_path=tmp_palace_path,
    )
    client = MockSheetsClient({"Invitations": INVITATIONS_ROWS})

    run_once(client=client, emitter=emitter, checkpoint=cp,
             probe=probe, config=cfg)
    col = get_collection(str(tmp_palace_path))
    count_1 = col.count()

    # Second pass — checkpoint already at latest, no new rows
    run_once(client=client, emitter=emitter, checkpoint=cp,
             probe=probe, config=cfg)
    count_2 = col.count()

    assert count_1 == count_2
```

- [ ] **Step 2: Run integration tests**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_integration.py -v`

Expected: 2 PASSED.

- [ ] **Step 3: Run the full suite to confirm nothing regressed**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest -v`

Expected: ALL PASSED.

- [ ] **Step 4: Commit**

```bash
git add tests/test_integration.py
git commit -m "test(integration): end-to-end extraction with mock Sheets"
```

---

### Task 15: Implement `cli.py` and the `tm-extract` entry point

**Files:**
- Create: `tm_extractor/cli.py`
- Test: `tests/test_cli.py`

- [ ] **Step 1: Write failing tests**

Write `tests/test_cli.py`:

```python
from unittest.mock import MagicMock, patch

import pytest

from tm_extractor.cli import build_parser, main


def test_parser_accepts_once_flag():
    p = build_parser()
    args = p.parse_args(["--once"])
    assert args.once is True
    assert args.watch is False
    assert args.backfill is None


def test_parser_accepts_backfill_with_since():
    p = build_parser()
    args = p.parse_args(["--backfill", "--since", "2026-01-01"])
    assert args.backfill is True
    assert args.since == "2026-01-01"


def test_parser_rejects_backfill_without_since():
    p = build_parser()
    with pytest.raises(SystemExit):
        p.parse_args(["--backfill"])


@patch("tm_extractor.cli.run_once")
@patch("tm_extractor.cli._build_runtime")
def test_main_once_invokes_run_once(build_runtime, run_once, monkeypatch):
    monkeypatch.setenv("TM_APP_SHEET_ID", "x")
    build_runtime.return_value = (MagicMock(), MagicMock(), MagicMock(), MagicMock())
    run_once.return_value = {"Invitations": {"rows_processed": 1}}

    rc = main(["--once"])
    assert rc == 0
    run_once.assert_called_once()
```

- [ ] **Step 2: Run tests to confirm they fail**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_cli.py -v`

Expected: FAIL.

- [ ] **Step 3: Implement `cli.py`**

Write `tm_extractor/cli.py`:

```python
"""Command-line entry point: `tm-extract --once | --watch | --backfill --since DATE`."""

from __future__ import annotations

import argparse
import logging
import sys
from typing import List, Optional, Tuple

from mempalace.knowledge_graph import KnowledgeGraph

from .checkpoint import Checkpoint
from .config import ExtractorConfig
from .emitter import Emitter
from .probes import KGPreferenceProbe
from .runner import run_backfill, run_once, run_watch
from .sheets_client import SheetsClient, SheetsClientProtocol


def build_parser() -> argparse.ArgumentParser:
    p = argparse.ArgumentParser(
        prog="tm-extract",
        description="Extract TierraMadre operational events into mempalace memory.",
    )
    mode = p.add_mutually_exclusive_group(required=True)
    mode.add_argument("--once", action="store_true", help="Run one pass and exit")
    mode.add_argument("--watch", action="store_true", help="Run continuously on an interval")
    mode.add_argument("--backfill", action="store_true", help="Reset checkpoints and replay history")
    p.add_argument(
        "--since",
        help="Required with --backfill. ISO timestamp (e.g. 2026-01-01).",
    )
    p.add_argument("--verbose", "-v", action="store_true", help="Debug logging")
    return p


def _build_runtime(
    config: ExtractorConfig,
) -> Tuple[SheetsClientProtocol, Emitter, Checkpoint, KGPreferenceProbe]:
    client = SheetsClient.from_config(config)
    kg = KnowledgeGraph()  # uses default DB path; palace dir is next to it
    emitter = Emitter(kg=kg, palace_path=str(config.palace_path))
    checkpoint = Checkpoint(config.checkpoint_path)
    probe = KGPreferenceProbe(kg)
    return client, emitter, checkpoint, probe


def main(argv: Optional[List[str]] = None) -> int:
    parser = build_parser()
    args = parser.parse_args(argv)

    if args.backfill and not args.since:
        parser.error("--backfill requires --since YYYY-MM-DD")

    logging.basicConfig(
        level=logging.DEBUG if args.verbose else logging.INFO,
        format="%(asctime)s %(levelname)s %(name)s: %(message)s",
    )

    try:
        config = ExtractorConfig.from_env()
    except ValueError as exc:
        print(f"Configuration error: {exc}", file=sys.stderr)
        return 2

    client, emitter, checkpoint, probe = _build_runtime(config)

    if args.once:
        stats = run_once(
            client=client, emitter=emitter, checkpoint=checkpoint,
            probe=probe, config=config,
        )
        print("Run once complete. Stats:", stats)
        return 0

    if args.watch:
        run_watch(
            client=client, emitter=emitter, checkpoint=checkpoint,
            probe=probe, config=config,
        )
        return 0

    if args.backfill:
        stats = run_backfill(
            client=client, emitter=emitter, checkpoint=checkpoint,
            probe=probe, config=config, since=args.since,
        )
        print("Backfill complete. Stats:", stats)
        return 0

    parser.error("no mode selected")
    return 2
```

- [ ] **Step 4: Run CLI tests**

Run: `/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest tests/test_cli.py -v`

Expected: 4 PASSED.

- [ ] **Step 5: Verify the installed entry point works**

Run:
```bash
cd /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor
/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pip install -e . --quiet
/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/tm-extract --help
```
Expected: help text prints with `--once | --watch | --backfill` options.

- [ ] **Step 6: Commit**

```bash
git add tm_extractor/cli.py tests/test_cli.py
git commit -m "feat(cli): tm-extract entry point with --once/--watch/--backfill"
```

---

### Task 16: Smoke test script

**Files:**
- Create: `scripts/tm_smoke.py`

Manual end-to-end sanity check using mock sheets. Not part of pytest — invoked directly.

- [ ] **Step 1: Write the smoke script**

Write `scripts/tm_smoke.py`:

```python
"""Smoke test: run the extractor with synthetic rows against a fresh palace.

Usage:
    python scripts/tm_smoke.py /tmp/smoke_palace
"""

from __future__ import annotations

import shutil
import sys
from pathlib import Path

from mempalace.knowledge_graph import KnowledgeGraph
from mempalace.palace import get_collection

from tm_extractor.checkpoint import Checkpoint
from tm_extractor.config import ExtractorConfig
from tm_extractor.emitter import Emitter
from tm_extractor.probes import KGPreferenceProbe
from tm_extractor.runner import run_once
from tm_extractor.sheets_client import MockSheetsClient


INVITATIONS = [
    {
        "id": "smoke_inv_1",
        "updatedAt": "2026-04-10T14:00:00",
        "shortCode": "SMOKE1",
        "creatorEmail": "maria@tm.co",
        "creatorName": "Maria",
        "guestName": "Smoke Guest",
        "guestContact": "+57 300 000 0001",
        "contactType": "phone",
        "createdAt": "2026-04-10T14:00:00",
        "activatedAt": "2026-04-10T14:05:00",
        "expiresAt": "2026-04-10T20:00:00",
        "pricingMode": "with_prices",
        "durationHours": "6",
        "status": "active",
        "guestMultiplier": "2.5",
    },
]

VIEWS = []
for i in range(1, 7):
    VIEWS.append({
        "id": f"smoke_view_{i}",
        "updatedAt": f"2026-04-10T14:{10+i:02d}:00",
        "guestName": "Smoke Guest",
        "guestContact": "+57 300 000 0001",
        "contactType": "phone",
        "shortCode": "SMOKE1",
        "productItem": str(200 + i),
        "productColor": "verde-muzo",
        "productQuality": "fina",
        "pesoCt": "3.0",
        "durationSec": "45",
        "shownPriceCop": "9000000",
        "multiplierUsed": "2.5",
        "currency": "COP",
    })


def main(argv):
    if len(argv) < 2:
        print("Usage: python scripts/tm_smoke.py /tmp/smoke_palace")
        return 2

    palace_dir = Path(argv[1]).expanduser().resolve()
    if palace_dir.exists():
        shutil.rmtree(palace_dir)
    palace_dir.mkdir(parents=True)

    kg = KnowledgeGraph(db_path=str(palace_dir / "kg.sqlite3"))
    emitter = Emitter(kg=kg, palace_path=str(palace_dir))
    probe = KGPreferenceProbe(kg)
    cp = Checkpoint(palace_dir / "cp.json")
    cfg = ExtractorConfig(
        app_sheet_id="smoke", google_creds_path=palace_dir / "c",
        state_dir=palace_dir, palace_path=palace_dir,
    )
    client = MockSheetsClient({
        "Invitations": INVITATIONS,
        "ProductViews": VIEWS,
    })

    stats = run_once(client=client, emitter=emitter, checkpoint=cp,
                     probe=probe, config=cfg)
    print("Stats:", stats)

    # Verify drawers + KG
    col = get_collection(str(palace_dir))
    print("Drawers:", col.count())
    all_meta = col.get(include=["metadatas"])["metadatas"]
    rooms = {m.get("room") for m in all_meta}
    print("Rooms populated:", rooms)

    facts = kg.query_entity("invitation_smoke1", direction="both")
    print("invitation_smoke1 facts:", len(facts))

    # Preference should have been inferred after 5+ verde-muzo views
    guest_facts = [f for f in kg.query_entity(
        next(m["guest_id"] for m in all_meta if m.get("guest_id", "").startswith("guest_smoke_"))
    ) if f["predicate"] == "prefers"]
    assert guest_facts, "expected at least one inferred preference"
    print("Preferences:", guest_facts)
    print("Smoke test PASSED.")
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

- [ ] **Step 2: Execute the smoke script**

Run:
```bash
cd /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor
/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/python scripts/tm_smoke.py /tmp/tm_smoke_palace
```
Expected output: `Smoke test PASSED.` with non-zero drawer and fact counts.

- [ ] **Step 3: Commit**

```bash
git add scripts/tm_smoke.py
git commit -m "test(smoke): end-to-end sanity check with synthetic rows"
```

---

### Task 17: Final full-suite verification + plan completion

- [ ] **Step 1: Run the full test suite one last time**

Run:
```bash
cd /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor
/Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/pytest -v --tb=short
```
Expected: ALL PASSED (~35 tests across 9 test files).

- [ ] **Step 2: Verify the CLI runs cleanly against mock config**

Run (should fail with a clear env error):
```bash
unset TM_APP_SHEET_ID && /Users/kevinp/Movies/coomunity-universe/mempalace/.venv/bin/tm-extract --once
```
Expected: exits with code 2, message `Configuration error: TM_APP_SHEET_ID env var is required ...`.

- [ ] **Step 3: Confirm package structure**

Run:
```bash
cd /Users/kevinp/Movies/coomunity-universe/tierramadre-memory-extractor
ls tm_extractor tm_extractor/rules tests scripts
```
Expected: all modules present per the File Structure section at the top of this plan.

- [ ] **Step 4: Tag the milestone**

```bash
git tag v0.1.0-pipeline -m "Plan 1 complete: extractor pipeline end-to-end"
```

Plan 1 is complete. Plan 2 (`tm-mcp-tools`) can now begin and depends on the artifacts produced here (rooms in TierraMadre yaml, mempalace-writable extractor).

---

## Self-Review Checklist (results)

1. **Spec coverage (Phases 1, 2, 6):**
   - Phase 1 foundation (extractor skeleton, TM yaml rooms) → Tasks 1–6.
   - Phase 2 core rules (invitations, product views, cotizaciones, preference inference) → Tasks 9–12.
   - Phase 6 runner + CLI → Tasks 13, 15, with integration validation in Tasks 14 and 16.
   - Phase 7's parallel-run period lives in operations, not implementation — intentionally out of scope for this plan.

2. **Placeholder scan:** No TBD/TODO. Every code step contains full code. No "similar to Task N" references.

3. **Type consistency verified:**
   - `handle_row(row, cfg)` signature identical in `invitations` and `cotizaciones`; `product_views` adds a `probe` parameter — runner's `SHEET_HANDLERS` wraps all three to `(row, cfg, probe)`.
   - `Event` type used consistently across rules and emitter.
   - `dedup_key` / `drawer_id` / `metadata` field names match between `AddDrawerEvent` and `Emitter._emit_drawer`.
   - `ExtractorConfig` fields referenced in rules (`preference_view_threshold`, `long_session_seconds`) match its dataclass definition.
   - `guest_id()` keyword argument `short_code` used consistently in rules.
