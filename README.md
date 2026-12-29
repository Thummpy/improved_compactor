# improved_compactor

A deterministic checkpoint and ledger-compaction extension for the Pi agent harness.

## Overview

Default LLM session compaction relies on sliding token thresholds and recursive re-summarization. In long-running, multi-phase sessions, this leads to two failure modes:
1. **Context Drift & Information Decay**: Recursively summarizing an existing summary turns granular historical facts and decisions into lossy approximations.
2. **Arbitrary Cut Boundaries**: Automatic token-based splitting frequently cuts sessions mid-exchange or mid-phase, severing immediate conversational continuity.

`improved_compactor` introduces **anchor-based cut boundaries**, an **append-only cumulative ledger**, and **reference-context filtering**.

---

## Core Capabilities

### 1. Anchor-Point Boundary Cutting
Explicitly select the exact turn or prompt where compaction occurs:
- Scans backwards through the active session transcript to match a turn ID, line number, or search query.
- Compresses everything prior to the boundary point.
- Retains the entire trailing window intact with 100% fidelity.

### 2. Append-Only Cumulative Ledger
Preserves long-running historical fidelity without iterative degradation:
- Summarizes **only the uncompacted delta** between the previous checkpoint and the selected anchor point.
- Appends new delta entries to the cumulative ledger rather than re-summarizing earlier logs.
- Earlier historical records remain untouched and permanent across hundreds of turns.

### 3. Static Reference Masking
Prevents summary bloat from pre-loaded documents:
- Distinguishes between static reference files read at the start of a session and state generated during execution.
- Omits static reference content from the summarization payload.
- Retains dynamically generated or mutated state records.

### 4. Automatic Context Re-Anchoring
Restores designated active context immediately after compaction:
- Automatically re-attaches specified active files, schemas, or state manifests into the newly compacted session.
- Ensures the model maintains uninterrupted access to active reference assets without manual re-prompting.

---

## Installation

Install as a Pi extension:

```bash
pi install git+https://github.com/Thummpy/improved_compactor.git
```

Or clone into your local or global Pi extensions directory:

```bash
git clone https://github.com/Thummpy/improved_compactor.git ~/.pi/agent/extensions/improved_compactor
```

---

## Usage

### Slash Command

Compact the session up to a specific boundary point:

```text
/compact-at "<search term or turn ID>"
```

#### Examples

- Cut at a specific phase header:
  ```text
  /compact-at "Phase 2: Execution"
  ```
- Cut at a specific turn identifier:
  ```text
  /compact-at "turn-01j8m2k..."
  ```

---

## Configuration

Configure behavior in `.pi/config.yaml` or project settings:

```yaml
compactor:
  # Enable the append-only ledger mode (defaults to true)
  appendOnlyLedger: true

  # Paths to files excluded from delta summarization
  staticReferencePatterns:
    - "references/**"
    - "specs/baseline-*.md"

  # Files to re-anchor into the active context immediately post-compaction
  reanchorPatterns:
    - "state/current-manifest.json"

  # Default search behavior when matching anchors (first | last)
  matchMode: "last"
```

---

## Architecture

The extension integrates with the native Pi session lifecycle via:
- `session_before_compact`: Intercepts compaction triggers, computes custom boundary slices, and sets `firstKeptEntryId`.
- `session_compact`: Appends the structured delta to the cumulative ledger and handles state re-anchoring.
- `registerCommand`: Exposes the `/compact-at` user control surface.

---

## License

MIT
