# Paleae · Philosophy (Wiki Edition)

**TL;DR Promises**
- Single file, zero deps, predictable behavior.
- Local-first; no telemetry or network access.
- Deterministic output (modulo timestamps) with clear, actionable errors.
- Respect user intent: explicit include/exclude + `.paleaeignore` with `!` overrides.
- Minimal surface area, maximal trust.

_This page complements the repository’s `PHILOSOPHY.md` with operational guardrails, contributor rules, and a decision checklist. Use this in the GitHub Wiki (e.g., as `Philosophy.md`)._

---

## 1) What this adds beyond `PHILOSOPHY.md`

**From principles to practice.** The main doc states the values; this wiki page makes them enforceable in daily work:

- **Design Litmus Test**
  1) Does the feature keep Paleae single‑file and zero‑dependency?
  2) Is there a simpler path (flags, profiles, or `.paleaeignore`)?
  3) Can we explain it in one sentence to a cautious engineer?
  4) Will output remain deterministic and verifiable (e.g., SHA‑256)?
  5) Is it local‑first by construction?
  6) Does it reduce surprise more than it increases capability?

- **Breaking‑Change Policy**
  - We prefer *never*. If unavoidable:
    - Bump version only when behavior is strictly safer & clearly documented.
    - Provide exact migration notes and examples.
    - Maintain old flags for a deprecation window when feasible.

- **Security & Privacy Posture**
  - No network calls, no phoning home, no auto‑updates.
  - Text‑only ingestion; common binary signatures and NUL bytes cause skip.
  - Size caps prevent accidental giant payloads; users can reason about output scale.
  - Every file entry includes a **SHA‑256** and token estimate for reproducible pipelines.

- **Determinism Contract**
  - Given identical inputs and flags, you should get identical JSON/JSONL (timestamps aside).
  - Hashes serve as change detectors; profiles and `.paleaeignore` define the slice of reality Paleae sees.

---

## 2) Decision Checklist (use before merging a feature)

- [ ] Preserves single‑file, zero‑dependency shape.
- [ ] Local‑first by design; cannot exfiltrate data.
- [ ] Keeps output deterministic and hash‑verifiable.
- [ ] Clear failure modes with friendly error messages.
- [ ] Smaller than the mental model it replaces (net simplicity win).
- [ ] Adds value for both “2‑minute skim” users and power users.
- [ ] Documented in **README/Wiki** with one crisp example.

---

## 3) Inclusion, Exclusion, and Trust

**Profiles** (`minimal`, `ai_optimized`) provide sensible defaults; **CLI regex** allows precision; **`.paleaeignore`** keeps convenience.

**Negation saves the day:** want to ignore almost everything under `data/` but keep one schema?

```gitignore
# .paleaeignore
data/**
!data/schemas/**
```

Negations (`!`) override broader excludes—an intentional design to make user intent explicit and auditable (added in v1.2.0).

---

## 4) Engineering Rationale (mapping values → code)

- **Text‑only with fast heuristics.** Binary/NUL detection + UTF‑8 check guards against garbage ingestion.  
- **Deterministic traversal** and **SHA‑256 per file** underpin reproducibility logs.  
- **Token estimate** uses a conservative 4‑char heuristic for quick budgeting (no heavy tokenizers).  
- **Profiles + regex + `.paleaeignore`** strike a balance: approachable by default, precise when needed.  

---

## 5) Contributor Etiquette

- **Prefer deletes to adds.** If two small flags replace one big one, ship the two small ones only if they reduce surprise.
- **Explain like I’m careful.** Every PR must include:
  - A one‑sentence user story (“This lets me …”).
  - Failure/edge cases and an example error message.
  - Before/after JSON snippets (redacted if needed).
- **No optional telemetry ever.** “Optional” becomes “accidental” fast.

---

## 6) Responsible Use

- **License & Integrity.** MIT license is permissive; the JSON you produce may include third‑party code—respect licenses when sharing snapshots.
- **Secrets Hygiene.** `.paleaeignore` is your friend; don’t snapshot secrets. If you do by mistake, hashes make it obvious—regenerate after fixing ignore rules.
- **Scope Awareness.** Paleae is a **snapshot** tool, not a backup, analyzer, or deployer.

---

## 7) FAQ for Skeptics

**Why one file?**  
Auditability. You can read it end‑to‑end in minutes, reason about failure modes, and trust what runs on your machine.

**Why JSON/JSONL instead of a custom format?**  
Ubiquity beats cleverness. Everything reads JSON; JSONL streams for large repos.

**Why regex on the CLI if `.paleaeignore` uses globs?**  
Power without confusion: familiar globs for ignore files, precise regex for advanced selection.

**How do I trust the output?**  
Deterministic traversal + SHA‑256 per file + visible filters = reproducible pipelines.

---

## 8) Naming & Metaphor

**Paleae** = the chaff/husks—the protective layer you separate from grain.  
Paleae helps you winnow your repo: keep the signal, drop the noise, feed AI cleanly.

---

## 9) Version Note

- **1.2.0** — `.paleaeignore` **negation** (`!pattern`) overrides excludes, making selective allow straightforward and explicit.

---

## 10) Stewardship

We optimize for **sustainable minimalism**:
- Backward compatibility where it matters.
- Clear migration notes when it doesn’t.
- Reliability over novelty—always.

If Paleae fades into the background of your workflow, we did it right.
