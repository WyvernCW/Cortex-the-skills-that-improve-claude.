# Cortex Core

> **Intelligence amplification engine for Claude.**  
> Smarter reasoning. Deeper logic. Zero hallucination. 85% token efficiency. No AI slop frontend.

[![Version](https://img.shields.io/badge/version-1.0-blue)](./MANIFEST.json)
[![License](https://img.shields.io/badge/license-MIT-green)](./LICENSE)
[![Claude](https://img.shields.io/badge/Claude.ai-Compatible-orange)](https://claude.ai)

---

## What is This?

**Cortex Core** is a skill that fundamentally upgrades how Claude thinks, reasons, and outputs. It doesn't just make Claude "better" — it installs a **cognitive operating system** with:

- **3-path reasoning** (direct + lateral + meta-structural)
- **Uncertainty quantification** (every claim graded: Certain/Probable/Possible/Unknown)
- **Adversarial self-check** (attack your own output before delivery)
- **Hallucination prevention stack** (5-layer verification)
- **85% token compression** (caveman mode: maximum density, zero filler)
- **No AI slop frontend** (distinctive design, never generic)

Use it for: analysis, problem-solving, coding, design, writing, research, frontend/UI/UX, or any task where quality matters.

---

## Installation

### Claude.ai (Web)
1. Download [`cortex-core.zip`](./cortex-core.zip)
2. Go to **Settings → Customize → Skills → Upload Skill**
3. Select the ZIP file
4. Toggle **ON**

### Claude Desktop App
1. Download [`cortex-core.zip`](./cortex-core.zip)
2. Go to **Settings → Capabilities → Skills → Upload Skill**
3. Select the ZIP file
4. Toggle **ON**

### Claude Code CLI
```bash
unzip cortex-core.zip -d ~/.claude/skills/
```

---

## How It Works

```
User Request
    │
    ▼
┌─────────────────┐
│ Reasoning Layer │ ← 3-hop paths (A: direct, B: lateral, C: meta)
│                 │ ← Uncertainty quantification on every claim
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
Adversarial    Hallucination
Self-Check     Guard (5 layers)
    │              │
    └────┬────────┘
         ▼
┌─────────────────┐
│  Token Engine   │ ← Caveman mode: 85% compression target
│  (Density >5)   │ ← Signal-to-noise >90%
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
Quality Gates   Frontend Intel
(6 gates)      (if UI/UX)
    │              │
    └────┬────────┘
         ▼
┌─────────────────┐
│  Final Output   │ ← Verified, compressed, distinctive
│  (delivered)    │
└─────────────────┘
```

---

## Key Features

### 🧠 Multi-Hop Reasoning
Every response traces 3 paths before synthesis:
- **Path A**: Direct/obvious
- **Path B**: Lateral/counterintuitive
- **Path C**: Meta-structural (question the premises)

### 🎯 Uncertainty Quantification
Every claim labeled:
- **Certain** — verified by direct evidence
- **Probable** — strong inference, single source
- **Possible** — weak inference, speculative
- **Unknown** — no basis, stated explicitly

### 🛡️ Hallucination Prevention
5-layer verification stack:
1. Source grounding
2. Consistency check
3. Plausibility check
4. Recency check
5. Scope check

### ⚡ Token Efficiency (85% Target)
- One idea per sentence
- Active voice only
- Zero filler/hedging
- Caveman mode: lite → full → ultra

### 🎨 No AI Slop Frontend
- **NEVER**: Inter, purple gradients, centered cards, fade-in scroll
- **ALWAYS**: Distinctive fonts, sharp accents, CSS-first motion, asymmetric layouts

---

## File Structure

| File | Size | Purpose |
|------|------|---------|
| [`SKILL.md`](./SKILL.md) | 5.5 KB | Core protocol. Intelligence amplification, reasoning, hallucination prevention, token efficiency, frontend intelligence. |
| [`REASONING_PATTERNS.md`](./REASONING_PATTERNS.md) | 2.5 KB | 10 reasoning templates: first principles, inversion, second-order, probabilistic, systems, lateral, Bayesian, constraint relaxation, reference class, red teaming. |
| [`HALLUCINATION_GUARD.md`](./HALLUCINATION_GUARD.md) | 2.0 KB | Pre-generation checks, mid-generation flags, post-generation audit, correction template, high-risk domains. |
| [`FRONTEND_INTELLIGENCE.md`](./FRONTEND_INTELLIGENCE.md) | 4.3 KB | Typography, color, motion, spatial, component, background, accessibility intelligence. Anti-slop mandate. |
| [`TOKEN_EFFICIENCY.md`](./TOKEN_EFFICIENCY.md) | 1.8 KB | Compression techniques, when NOT to compress, checklist. |
| [`QUALITY_GATES.md`](./QUALITY_GATES.md) | 0.8 KB | 6 output validation gates: accuracy, completeness, precision, utility, novelty, efficiency. |
| [`MANIFEST.json`](./MANIFEST.json) | 1.5 KB | Skill metadata, settings, compatibility. |

**Total:** 7 files, ~18 KB unpacked

---

## Reasoning Patterns

| Pattern | Use When |
|---------|----------|
| **First Principles** | Breaking complex problems down |
| **Inversion** | Avoiding failure modes |
| **Second-Order** | Tracing consequences beyond obvious |
| **Probabilistic** | Estimating timelines, risks |
| **Systems** | Mapping relationships, feedback loops |
| **Lateral** | Breaking assumptions, finding novel solutions |
| **Bayesian** | Updating beliefs with evidence |
| **Constraint Relaxation** | Solving easier version first |
| **Reference Class** | Using base rates from similar situations |
| **Red Teaming** | Stress-testing your own conclusions |

---

## Caveman Mode Examples

| Level | Example |
|-------|---------|
| **lite** | "Your component re-renders because you create a new object reference each render. Wrap it in useMemo." |
| **full** | "New object ref each render. Inline object prop = new ref = re-render. Wrap in useMemo." |
| **ultra** | "Inline obj prop → new ref → re-render. useMemo." |

---

## Quality Gates

Before delivering any response, verify:

1. ✅ **Accuracy** — All claims verified or flagged
2. ✅ **Completeness** — Nothing ignored
3. ✅ **Precision** — Specific language, no vagueness
4. ✅ **Utility** — Domain expert would value this
5. ✅ **Novelty** — Adds non-obvious insight
6. ✅ **Efficiency** — Could not be shorter without loss

**Target:** 6/6 PASS or 5/6 with 1 PARTIAL. Below 4/6 = revise.

---

## Version History

- **v1.0** — Initial release. 3-hop reasoning, uncertainty quantification, hallucination guard, caveman mode, frontend intelligence, quality gates.

---

## License

MIT License — use it, fork it, evolve it.

---

> *Every response should make the user think: "This is significantly smarter than I expected."*
