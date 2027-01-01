<p align="center">
  <img src=".github/assets/mascot.png" alt="Goat Beyond the Obvious Mascot" width="210" />
</p>

<h1 align="center">Goat Beyond the Obvious</h1>

<p align="center">
  <strong>Go beyond the obvious.</strong><br />
  <em>That's exactly what the Goat does.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-early%20bootstrap-0b5f66?style=flat-square&amp;labelColor=071e26" alt="Early bootstrap status" />
  <img src="https://img.shields.io/badge/python-3.11%2B-0b5f66?style=flat-square&amp;labelColor=071e26" alt="Python 3.11+" />
  <img src="https://img.shields.io/badge/dependencies-0%20stdlib%20only-129692?style=flat-square&amp;labelColor=071e26" alt="Zero runtime dependencies" />
  <img src="https://img.shields.io/badge/domain-scientific%20research-0b5f66?style=flat-square&amp;labelColor=071e26" alt="Scientific research domain" />
  <a href="https://github.com/dieps13/show-me-the-goat"><img src="https://img.shields.io/badge/sister%20project-Show%20Me%20The%20Goat-129692?style=flat-square&amp;labelColor=071e26" alt="Sister project: Show Me The Goat" /></a>
</p>

<p align="center">
  <strong>Scientific research context governance &middot; Literature &amp; hypothesis trails &middot; Deterministic evidence checks</strong><br />
  <sub>Forking tested Python 3.11+ stdlib core from Show Me The Goat v0.9.0 &middot; No package install planned</sub>
</p>

<p align="center">
  <a href="#goat-beyond-the-obvious">The Story</a> &middot;
  <a href="#why-a-separate-harness">Why a Separate Harness</a> &middot;
  <a href="#core-principles">Core Principles</a> &middot;
  <a href="#planned-layout">Planned Layout</a> &middot;
  <a href="#the-goat-ecosystem">The Goat Ecosystem</a> &middot;
  <a href="#roadmap">Roadmap</a>
</p>

---

## Goat Beyond the Obvious

[Show Me The Goat](https://github.com/dieps13/show-me-the-goat) is the mountain goat that leads you across the rough terrain of software engineering - testing ledges, marking dead ends, and leaving hoofprints that prove the path holds.

With **Goat Beyond the Obvious**, the same goat keeps climbing, now carrying a magnifying glass. In scientific research, crossing the surface is never enough. The convenient intuition, the first smooth plot, or a plausible citation volunteered by an AI agent is never the finish line - **"the obvious" is only the starting point**.

Instead of rushing to ship, the goat stops, asks *why* things behave the way they do, inspects the cracks beneath the rock, checks every claim against real evidence, and records whether each hypothesis is confirmed, disproved, or still inconclusive.

## Why a Separate Harness

Software delivery and scientific inquiry do not share the same structure, lifecycle, or definition of done. Forcing both into one template makes both worse:

| Dimension | Software Engineering (`Show Me The Goat`) | Scientific Research (`Goat Beyond the Obvious`) |
| :--- | :--- | :--- |
| **Core framing** | Abstract (Essence, Problem, Solution, Cost, Trade-off, Non-Goals) -> Technical (Atomic + Systemic) | Phenomenon & Gap -> RQs, Hypotheses & Kill Criteria -> Theory, Protocol & Threats to Validity |
| **Primary tracks** | `build`, `debug` | `survey`, `lab`, `deliver`, `debug` |
| **Evidence artifacts** | Specs, ADRs, unit/E2E tests, git-backed receipts | Bibliography, distilled paper notes, protocols, codebooks, reproducible experiments |
| **Outcome states** | `pass` / `fail` | `confirmed` / `disproved` / `inconclusive` (with verifiable citations) |

Keeping research in its own harness lets both projects stay focused, small, and honest to their domain.

## Core Principles

- **Framing inside the graph, not lost in loose docs:** Problem statements, research questions, hypotheses, kill criteria, methodology, and threats to validity stay tracked and linkable under `goat/map/`. Reserve `docs/` for external exports (manuscripts, reviewer packets, printed codebooks).
- **Evidence-backed claims & clean literature trails:** Canonical `literature/sources.bib`, gitignored original PDFs under `literature/archive/`, and flat distilled notes in `literature/findings/` sit inside an acyclic Markdown DAG where drafts and open threads remain quarantined.
- **Derived outcomes, never lying checkboxes:** Append-only `survey`, `lab`, `deliver`, and `debug` tracks derive state from files and git commits. `Plan-SHA` hashing flips active runs to `STALE` whenever the underlying protocol shifts.
- **Zero-dependency deterministic verification:** Python `>= 3.11` stdlib-only checks validate bibliography/citekey parity, archive naming, notebook hygiene, and hardcoded local paths under 2-Gate human oversight.

## Planned Layout

Planned workspace layout after porting the tested zero-dependency core from `Show Me The Goat v0.9.0`:

```text
AGENTS.md                   # Session-start router for AI agents
goat/
  config.toml               # Capabilities, protected files, and check commands
  LAWS.md                   # Hard rules, budgets, and safety floor
  TRAIL.md                  # 2-Gate research workflow and closing steps
  LEGEND.md                 # Shared glossary and exit codes (leaf)
  craft/                    # On-demand academic & engineering playbooks
  map/
    briefs/                 # Framing, RQs, hypotheses, kill criteria, and synthesis
    adrs/                   # Append-only methodological & architectural decisions
    rfcs/                   # Non-normative ideas (threads, open, promoted, rejected)
  tracks/
    survey/                 # Literature reviews and scouting logs
    lab/                    # Experiment plans and run outcomes
    deliver/                # Packaging, paper, and artifact release runs
    debug/                  # Fault and reproducibility investigations
  gear/                     # Repo-specific Python verification checks
  camp/                     # Ephemeral gitignored runtime storage
literature/
  sources.bib               # Canonical BibTeX bibliography
  archive/                  # Gitignored original papers and reports
  findings/                 # Distilled leaf notes (flat by citekey)
src/                        # Reusable analysis and core library modules
experiments/                # One-way runners importing src/
notebooks/                  # Clean exploration and figure notebooks
data/                       # Immutable raw/ and reproducible processed/ (gitignored)
```

## The Goat Ecosystem

| Project | Role | Status |
| :--- | :--- | :--- |
| [Show Me The Goat](https://github.com/dieps13/show-me-the-goat) | Product & software engineering context governance harness | Active (`v0.9.0` in review) |
| **Goat Beyond the Obvious** *(this repo)* | Scientific research, literature, and experimental evidence harness | Early bootstrap |
| **Let The Goat Lead** | Autonomous runtime agent harness | In development |

## Roadmap

- [ ] Freeze and tag `Show Me The Goat v0.9.0` as the shared infrastructure baseline.
- [ ] Port the zero-dependency verification core, research templates (`briefs`, `literature`, `survey`, `lab`, `deliver`), academic craft playbooks, and research checks into this repository under dedicated plugin, skill, and CLI identifiers.
- [ ] Add research-native upgrades: structured Proposal/Framing templates, Claim-to-Evidence traceability checks, and migration compatibility for existing research repositories.
