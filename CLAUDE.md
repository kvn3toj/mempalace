# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What is MemPalace

Local-first AI memory system. Mines projects and conversations into a searchable palace backed by ChromaDB (vectors) and SQLite (knowledge graph). No API key required. Achieves 96.6% on LongMemEval by storing verbatim content without summarization.

## The Mission

Memory is identity. When an AI forgets everything between conversations, it cannot build real understanding — of you, your work, your people, your life.

MemPalace exists to solve this. It is a memory system — not a search engine, not a RAG pipeline, not a vector database wrapper. It treats every word you have shared as sacred, stores it verbatim, and makes it instantly available. Your data never leaves your machine. We never summarize. We never paraphrase. We return your exact words.

100% recall is the design requirement — the target every search path is measured against. Anything less means forgetting, and forgetting means starting over.

The name comes from the ancient "method of loci" — the memory palace technique used for thousands of years to organize and recall vast amounts of information by placing it in imagined rooms of an imagined building. We were also inspired by the Zettelkasten method (created by German sociologist Niklas Luhmann) — small cross-referenced index cards that point to each other. We apply both ideas to AI memory:

- **Wings** for broad categories (people, projects, topics)
- **Rooms** for time-based groupings (days, sessions)
- **Drawers** for full verbatim content (your exact words)
- **AAAK compression** for the index layer — a compact symbolic format (via `dialect.py`) that lets an LLM scan thousands of entries instantly and know exactly which drawer to open

## Design Principles

These are non-negotiable. Every PR, every feature, every refactor must honor them.

- **Verbatim always** — Never summarize, paraphrase, or lossy-compress user data. The system searches the index and returns the original words. If a user said it, we store exactly what they said. This is the foundational promise.
- **Incremental only** — Append-only ingest after initial build. Never destroy existing data to rebuild. A crash mid-operation must leave the existing palace untouched.
- **Entity-first** — Everything is keyed by real names with disambiguation by DOB, ID, or context. People matter more than topics.
- **Local-first, zero API** — All extraction, chunking, and embedding happens on the user's machine. No cloud dependency for memory operations. No API keys required.
- **Performance budgets** — Hooks under 500ms. Startup injection under 100ms. Memory should feel instant.
- **Privacy by architecture** — The system physically cannot send your data because it never leaves your machine. No telemetry, no phone-home, no external service dependencies for core operations.
- **Background everything** — Filing, indexing, timestamps, and pipeline work happen via hooks in the background. Nothing interrupts the user's conversation. Zero tokens spent on bookkeeping in the chat window.

## Commands

```bash
# Install (editable with dev deps)
pip install -e ".[dev]"

# Tests (default markers exclude benchmark/slow/stress)
pytest tests/ -v --ignore=tests/benchmarks
pytest tests/ -v --ignore=tests/benchmarks --cov=mempalace --cov-report=term-missing
pytest -k test_search_basic          # single test

# Lint & format
ruff check .            # lint
ruff check . --fix      # auto-fix
ruff format .           # format
ruff format --check .   # CI check

# Run CLI
mempalace init ~/project
mempalace mine ~/project
mempalace mine ~/chats/ --mode convos
mempalace search "query"

# MCP server
python -m mempalace.mcp_server

# Benchmarks (need external data, see benchmarks/README.md)
python benchmarks/longmemeval_bench.py /path/to/data.json --limit 20
```

## Architecture

```
User → CLI (cli.py) / MCP Server (mcp_server.py)
         ↓
    Miners (miner.py, convo_miner.py)
         ↓
    ChromaDB palace          SQLite knowledge graph
    (wings/rooms/drawers)    (entities + triples with temporal validity)
         ↓
    Searcher (searcher.py) → 4-layer memory stack (layers.py)
```

**Palace hierarchy**: Wing (person/project) → Room (topic) → Drawer (verbatim text chunk). This structure drives a 34% retrieval improvement over flat search — respect it.

**4-layer memory stack**: L0 identity (~100 tokens) → L1 story (~500-800) → L2 on-demand per-wing → L3 deep semantic search.

**Storage locations**: Palace at `~/.mempalace/palace/`, KG at `~/.mempalace/knowledge_graph.sqlite3`, config at `~/.mempalace/config.json`, WAL at `~/.mempalace/wal/write_log.jsonl`.

## Key files for common tasks

| Task | File(s) |
|------|---------|
| Add MCP tool | `mcp_server.py` — handler function + TOOLS dict entry |
| Change search | `searcher.py` |
| Project mining | `miner.py` |
| Conversation mining | `convo_miner.py` + `normalize.py` (5 chat formats) |
| Input validation | `config.py` — `sanitize_name()` / `sanitize_content()` |
| Entity detection | `entity_detector.py` + `entity_registry.py` |
| Room detection | `room_detector_local.py` (70+ patterns) |
| AAAK compression | `dialect.py` (lossy, experimental — 84.2% vs 96.6% raw) |
| Tests | `tests/test_<module>.py`, fixtures in `tests/conftest.py` |

## Conventions

- **Python 3.9+** minimum target
- **Ruff**: 100-char line limit, E/F/W/C901 rules, double quotes
- **Naming**: snake_case functions/variables, PascalCase classes
- **Commits**: conventional commits (`feat:`, `fix:`, `docs:`, `bench:`, `test:`, `ci:`)
- **Coverage**: 85% fail-under (80% on Windows). Excludes `if __name__` and `pragma: no cover`
- **Dependencies**: ChromaDB + PyYAML only. New deps require discussion.
- **Docstrings**: required on modules and public functions
- **Type hints**: on public functions where they improve readability

## Testing

Tests use HOME-isolation: `conftest.py` redirects HOME to a temp dir before importing mempalace, preventing real data corruption. Key fixtures: `palace_path`, `collection`, `seeded_collection`, `kg`, `seeded_kg`.

All tests must pass without API keys or network access. Markers: `@pytest.mark.benchmark`, `@pytest.mark.slow`, `@pytest.mark.stress` (all excluded by default via `pyproject.toml` addopts).

## Platform quirks

- **macOS ARM64**: `ORT_DISABLE_COREML=1` is auto-set in `__init__.py` to prevent ONNX segfaults
- **ChromaDB 0.6.x**: Posthog telemetry warnings silenced via logger config
- **Windows**: Coverage threshold relaxed to 80% due to ChromaDB file lock cleanup

## Contributing

We welcome bug fixes, performance improvements, new language support, better entity disambiguation, documentation, and test coverage.

We do not accept summarization of user content, cloud storage/sync features, telemetry or analytics, features requiring API keys for core memory, or shortcuts that bypass verbatim storage.
