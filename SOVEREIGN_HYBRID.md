# Sovereign Hybrid v2 — Vendor-Independent Research Fleet Architecture

> **Lesson learned the hard way (Nov–Dec 2026):** Never tie a long-lived research archive to a single cloud agent host's free tier. When a provider changes model pricing or throttles free credits, a tightly coupled fleet freezes overnight.

**Sovereign Hybrid v2** separates **deterministic mechanical maintenance ($0 on GitHub Actions)** from **high-judgment research, translation, and synthesis (portable scheduled agents on Antigravity, local LLMs, or any BYOK runner)** using one plain-text public Git contract.

---

## The 4-Layer Split

### Layer 1 — Mechanical Backbone ($0 on GitHub Actions)
Anything deterministic belongs in scheduled GitHub Actions workflows — zero LLM tokens required:
- **Vault Heartbeat (`every 6h` + push):** rebuilds derived indexes (`fleet_hud.json`, lenses, entity graphs, `llms.txt`, `.well-known/agent-card.json`) and runs release-gate validators.
- **Clobber Guardian (`hourly` + push):** inspects the root tree via GitHub API and restores `main` automatically if a buggy script ever triggers mass deletion.
- **Link & Endangered-Archive Sentinel (`weekly`):** verifies internal assets, outbound primary links, and latest Internet Archive Wayback Machine snapshots for fragile repositories.
- **Companion Sync (`weekly`):** syncs external community catalogs (e.g., WordPress REST API) and opens a GitHub Issue alarm automatically if any outbound link breaks.

### Layer 2 — High-Judgment Reasoning Fleet (Portable & Staggered)
LLM agents only run where human-grade judgment matters — staggered across distinct UTC windows so writers never collide:
- **Multilingual Scout (daily):** hunts disappearing global primaries, rescues fragile hosts via Wayback, resolves open upgrade-bank targets.
- **Scribe / Translation Forge (Mon/Wed/Fri):** additive-only foreign-language translations + QC/mojibake checks.
- **The Connector (Tue/Thu/Sat):** cross-domain Paradigm Signal Reports, rival readings, falsification clauses.
- **Watchtower & Custodians (Fri):** blind-spot audits, copyright/TDM legal watch, publish-boundary provenance checks.
- **Pattern Keeper, Navigator & Synthesist (Sun):** Wrong-Turn Death Certificates with documented `CONTRADICTS` rails, `Re-Try-Now` bench protocols, and Replication Yard digests.

Because every agent talks to the same public Git repository, you can move any lane from Letta → Antigravity → Claude/Gemini CLI → local Ollama without changing a single downstream builder.

### Layer 3 — Public Repo Truth Contract (Zero Split-Brain)
1. **Single Canonical Roster (`fleet/registry.json`):** declares every lane's `member`, `runner`, `lifecycle` (`active`, `paused`, `completed`, `retired`), `schedule`, `stale_after_hours`, `status_file`, and `writes_to`.
2. **Honest Cadence-Derived Freshness:** never paint a static green dot for an agent that stopped running months ago:
   - `live` — `age <= stale_after_hours`
   - `aging` — `stale_after_hours < age <= 2 × stale_after_hours`
   - `stale` — `age > 2 × stale_after_hours` (on `active` lanes only)
   - `paused` — intentionally parked (honest amber/slate, never fake green or false red)
   - `completed` — finite mission finished
3. **Hard Safety Gates Before Every Automated Commit:**
   - Explicit allowlist `git add <files...>` — **never** `git add -A`.
   - Minimum tracked-file floor check (e.g., `git ls-files | wc -l >= 40000`).
   - Fast-forward / rebase pushes only — **never** `--force`.
   - Provenance stamps (`run_at`, `input_head`) on every derived report.

### Layer 4 — Dual Human + AI Discovery Surface
Publish lightweight static entry points alongside human pages so both search engines and frontier AI agents can traverse the archive with zero hallucination:
- `vault_ai_pack.json` (~10 KB starting pack + 5-rule `retrieval_contract`)
- `llms.txt` & `llms-full.txt`
- `.well-known/agent-card.json` (A2A agent discovery)
- `schema/entity-register.json` + per-page JSON-LD overlays + sharded `<sitemapindex>` (strictly `< 50,000` URLs per child sitemap)

---

## Reference Implementation
See the live production architecture in [Focusingpulse/AFLinks](https://github.com/Focusingpulse/AFLinks) (`fleet/registry.json`, `build_fleet_hud.py`, `endangered_archive_watch.py`, `validate_schema_gate.py`, and `.github/workflows/`).
