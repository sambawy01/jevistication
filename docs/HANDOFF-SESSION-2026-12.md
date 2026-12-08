# Hand-off: where Loupe stands, 2026-12-08

*Written by the cloud Claude Code session that worked on branch `agent-tier` from October to December
2026, for whoever continues — the owner is moving to a different account. Read this first, then
[`AGENT-PLAN.md`](AGENT-PLAN.md) (the current direction) and the dated entries at the end of the
progress log in [`BUILD.md`](BUILD.md).*

---

## 1. The direction right now

**Loupe is becoming a specialised expert AI agent** — skill sets for professionals, engineers first, then
doctors, lawyers and others (owner, 2026-12-07). **On-device and data sovereignty are no longer
requirements**: cloud models and hosted tools are allowed. The plan is [`AGENT-PLAN.md`](AGENT-PLAN.md).

- **Engineering skill set 1 is logged** (§4.1): 13 open-source tools for 3D modelling without Blender —
  Forma, CadQuery, OpenSCAD, Manifold, Hullyeah, BoneDry, Jolteon, glTF Validator, BlendRelay MCP,
  DSH Blender plugin, FreeCAD MCP, Scenario skills, make-the-film — each checked on GitHub with licence,
  age and the skill it gives. Status of all: *logged*.
- **The owner sends skill sets one domain at a time.** Log each one in `AGENT-PLAN.md` in the format of §3
  (skill · what it does · inputs · output · tools/data · limits · status), check every project/link exists
  before logging it, and add a dated `BUILD.md` entry.
- **Open questions in `AGENT-PLAN.md` §5**, not yet asked: which engineering disciplines first; who the
  user is (the professional or the public); whether the never-list safety rules carry over; which models
  and hosting.

## 2. Standing rules (from `CLAUDE.md` — binding)

1. **Do not build until the owner says "Go".** No product code, tests or build files without it. Allowed:
   reading, answering, plans, and **docs the owner asked for**. After a piece of authorised work, return to
   the freeze.
2. **Ask one question at a time, always with concrete options** (A/B/C…), the recommended one first.

Also from the owner, over the sessions:
- **Plain language.** The owner is not a developer: explain results simply, no jargon, show numbers in tables.
- **Keep `docs/BUILD.md` updated each step; commit and push often** — this container is recycled without
  warning and everything not pushed is lost (it happened twice: raw benchmark files are gone, only the
  numbers recorded in docs survived).
- **Another session works on `main`** — always `git fetch` before pushing; never rewrite anyone's history.
- **Never copy the owner's model files or data to third-party infrastructure without asking** (a Composio
  sandbox download was refused once).
- An `hf_` Hugging Face token was pasted in an early chat: never use it; the owner should revoke it.

## 3. The repository

- **`main`** — the app (iPhone app in `ios/`, Kotlin Multiplatform engine and modules, desktop app). Worked on
  by another session; last seen at `f56e723`.
- **`agent-tier`** — this session's branch, **not merged**, 20 commits ahead of where it left `main` and
  43 behind current `main`. The owner said they would decide about merging after seeing the work. It holds:
  - the **agent tier** code (`agent/` module, 145 tests): gate, never list (`ActionGuard`), wire, prepared
    actions, review registry kinds, transport, tier ladder — see [`AGENT.md`](AGENT.md);
  - **Fast Decisions** wiring (`loupe-kit/.../measure/FastDecisions.kt`, `tools/fetch-fast-decisions.sh`,
    `tools/bench/*`, `backend-onnx/.../FastDecisionsBenchTest.kt`);
  - all the documents below.

### Documents on `agent-tier`

| Document | What it is | Status |
|---|---|---|
| `AGENT-PLAN.md` | the expert-agent plan, domain skill sets | **current** |
| `BUILD.md` | the progress log; newest entries at the end of the progress section | current |
| `MODEL-TESTS-2026.md` | every model test run: d1-2B, Laya, Kai, Bonsai, d1-omni-600M, OXR, OCRia-nano | results, still valid |
| `data/arabic-phishing-v0.jsonl` | 65 synthetic Arabic/Egyptian/Franco messages labelled phishing yes/no | test data |
| `STACK.md` | the phone-only decision stack (Laya + nano + OCR), model shelf, first-scan choice | **superseded** by the new direction; decisions inside may still be useful |
| `OCR-ARABIC-PLAN.md`, `HANDOFF-D1-IPHONE.md` | on-device OCR plan; d1-2B iPhone test | superseded (on-device rule dropped) |
| `HANDOFF-BONSAI-2B.md`, `HANDOFF-MODEL-BENCH.md`, `HANDOFF-FAST-DECISIONS.md` | Mac hand-offs for model tests | done or superseded; kept as method |
| `AGENT.md` | design record of the agent tier code | current for the code that exists |
| `PRODUCT.md` | the original product spec | the on-device promises and §4a are superseded |

## 4. What the model tests found (summary of `MODEL-TESTS-2026.md`)

| Model | Fast Decisions (English, dev) | Arabic phishing set (65) | Verdict |
|---|---:|---:|---|
| Laya (shipped, untuned) | 47.7% | 74%, but overconfident (15 false alarms at 0.80) | weak in English; 10 of its 15 Arabic false alarms were Franco |
| LiquidAI d1-2B | 62.8% | 78%, well calibrated (2 false alarms) | best decider; too big for phones (~2 GB) |
| LiquidAI d1-omni-600M | 79.6% (likely trained on it) | 54% (no Arabic) | English only |
| Kai-0.6B | 58.6% | 63% | no |
| Bonsai 2B (as writer) | — | — | rejected: obeyed a hidden refund instruction, invented facts |
| OCR: OCRia-nano / Tesseract / OXR | — | 77% / 72% / garbage on Arabic | OCRia-nano best on-device reader |

With the on-device rule gone, hosted models (e.g. d1-2B on a server, or a frontier model) are back on the table.

## 5. Owner decisions on record (newest last)

- Flight search via a cloud agent (Hermes): free with a monthly cap, then paid.
- d1-2B ruled out for phones (size and heat); stack: Laya for Arabic and Franco, the nano for English and
  photos without text, a text reader for photos with text. Franco accuracy is not a concern.
- Results stay in iPhone backups; models download once at onboarding; the first scan's timing is the user's choice.
- **2026-12-07: Loupe becomes an expert agent; on-device dropped** — this overrides the phone-stack decisions
  above as constraints.

## 6. How to pick up

1. `git fetch origin && git checkout agent-tier`, read `AGENT-PLAN.md` and the end of `BUILD.md`'s progress log.
2. Wait for the owner's next skill set and log it, or ask the first open question in `AGENT-PLAN.md` §5 —
   one question, with options.
3. Re-running a model test: `tools/fetch-fast-decisions.sh`; Laya's files come from the owner's model host
   (URLs and hashes in `docs/HANDOFF-MODEL-BENCH.md`); Laya predictions via
   `./gradlew :backend-onnx:test --tests '*FastDecisionsBenchTest*'` (override the data directory with
   `-Dloupe.fastdecisions.dir=…` through `JAVA_TOOL_OPTIONS`); score with `tools/bench/score.py`. Commit the
   numbers to `MODEL-TESTS-2026.md` straight away.
