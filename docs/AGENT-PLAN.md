# Loupe as a specialised AI agent — development plan

*Started 2026-12-07 on branch `agent-tier`, at the owner's request. A living plan: skill sets are
logged here as the owner sends them, one domain at a time. No code yet — building waits for "Go".*

## 1. Direction (owner, 2026-12-07)

> "I'm turning Loupe into an AI agent, and I want to make it a super specialized AI agent with an
> exceptional set of skills that can be catering for different domains, experts like engineers,
> doctors, lawyers … Forget about the sovereignty and on-device everything. We're gonna change the
> whole approach."

What this means for the plan:

- **Loupe becomes an expert agent with domain skill sets** — engineering first, then medicine, law and
  other professions.
- **On-device and data sovereignty are no longer requirements.** Cloud models, hosted tools and server
  infrastructure are allowed where they make a skill better.

## 2. What this supersedes

Kept in the repository as history, no longer binding on new work:

| Document | What no longer applies |
|---|---|
| `PRODUCT.md` §4a "Online helper rules" and the on-device promises ("never sends your data to our servers", "we are not in the path") | the on-device-only and fetch-only constraints |
| `STACK.md` | the phone-only model stack, model sizes and memory budgets as hard limits |
| `OCR-ARABIC-PLAN.md`, `HANDOFF-D1-IPHONE.md` | "must run on the device" as the selection rule |

Not superseded unless the owner says otherwise: the never-list's safety rules in `PRODUCT.md` §4 (no
spending, no credentials, human approval for actions) and the agent tier's `ActionGuard`. Whether they
change with the new direction is an open question (section 5).

## 3. How each skill is logged

For every skill, in the owner's words first, then:

| Field | Meaning |
|---|---|
| **Skill** | short name |
| **What it does** | the outcome for the expert using it |
| **Inputs** | what the user gives it (files, drawings, data, questions) |
| **Output** | what comes back (a calculation, a report, a drawing review, code) |
| **Tools / data it needs** | models, calculators, standards, databases, APIs |
| **Limits and checks** | what it must not claim, and how results are verified |
| **Status** | logged · designed · building · done |

## 4. Domains

### 4.1 Engineering

#### Skill set 1 — 3D modelling without opening Blender (sent 2026-12-07)

The owner's source, in its words: *"13 GitHub projects to build 3D with an AI agent without ever opening
Blender … One models it. One cleans the mesh. One rigs it. One renders it. One lets your agent drive."*
Every project below was checked to exist on GitHub on 2026-12-07 (stars, licence and creation date as
GitHub reports them; "no standard tag" means GitHub could not name the licence — read the repo's own file).

**The pipeline these tools form:** describe the part → model it in code → combine shapes → clean the mesh
→ rig and animate → render → validate the file → or drive a desktop CAD/3D app directly.

| # | Skill | What it does for the user | Tool (GitHub) | Licence | Stars · created |
|---:|---|---|---|---|---|
| 1 | Model a part from a description | headless 3D (B-rep) modelling for hard-surface parts and props, not characters; CLI and MCP server, ~1–2 MB | `wrong-nebula/forma` (Rust) | **GPL-3.0** | 11,857 · 2026-12-02 |
| 2 | Parametric CAD in code | a part as a Python script with dimensions as parameters; exports STEP/STL | `CadQuery/cadquery` (Python, on OpenCascade) | no standard tag | 6,227 · 2018 |
| 3 | Solid modelling as a script | constructive solid geometry from a short script | `openscad/openscad` | no standard tag (GPL) | 10,823 · 2010 |
| 4 | Robust booleans | union / difference / intersection of meshes without breaking them | `elalish/manifold` | Apache-2.0 | 2,464 · 2019 |
| 5 | Mesh cleanup | decimation, UV atlas, levels of detail, collision hulls, for scanned or AI-generated meshes | `wrong-nebula/hullyeah` (Rust/WASM) | no standard tag | 34 · 2026-12-03 |
| 6 | Rigging and motion | headless rigging, kinematics and procedural animation | `wrong-nebula/bonedry` (Rust/WASM) | MIT | 55 · 2026-12-04 |
| 7 | Render without a window | zero-dependency headless renderer (optional Apple Metal acceleration) | `wrong-nebula/jolteon` (Rust/WASM) | MIT | 129 · 2026-12-04 |
| 8 | Check the file | validates glTF 3D files before they go to an engine or viewer | `KhronosGroup/glTF-Validator` | Apache-2.0 | 489 · 2016 |
| 9 | Drive Blender by prompt | Blender add-on + MCP server: modelling, scene and Edit Mode changes from prompts | `shefq/blendrelay-mcp` | MIT | 75 · 2026-09 |
| 10 | Drive Blender with rollback | 15 model tools, headless worker, transactions with rollback; built for the DSH agent host, documented in Chinese | `sixtysevenlf/dsh-blender-plugin` | BSD-3-Clause | 2,444 · 2026-09 |
| 11 | Drive FreeCAD | MCP server so an agent operates FreeCAD (engineering CAD) | `neka-nat/freecad-mcp` | MIT | 3,626 · 2023 |
| 12 | Generate media assets | agent skills for images, video, audio and 3D that pick the model and price before spending (Scenario's paid service) | `scenario-labs/skills` | MIT | 4,869 · 2026-08 |
| 13 | Make a short film | a small skill where the agent writes its own renderers and produces a short film with sound | `JamesDimachkie/make-the-film` | Apache-2.0 | 674 · 2026-11 |

**Status of every row: logged.**

**Notes for when this is designed:**
- **Engineering core vs. media.** Rows 1–4, 8 and 11 are the engineer's tools (parts, dimensions, STEP
  files, FreeCAD). Rows 6, 7, 9, 10, 12 and 13 lean to 3D art, games and film; useful for product visuals,
  but not engineering analysis.
- **Maturity.** Rows 1, 5, 6 and 7 come from one author and are days old; treat them as promising, not
  proven. CadQuery, OpenSCAD, Manifold, the glTF Validator and FreeCAD MCP are established.
- **Licences.** Forma (GPL-3.0) and OpenSCAD (GPL) are copyleft: fine to run on Loupe's own servers, but
  shipping them inside a distributed app brings GPL obligations. Rows 2, 3 and 5 need their licence files read.
- **Gaps an engineer will ask about next** (not in this set): strength and stress analysis (FEA),
  tolerances and fits, engineering drawings, unit-safe calculations, and standards (ISO, ASME, Eurocode).

### 4.2 Medicine

*Later.*

### 4.3 Law

*Later.*

### 4.4 Other domains

*Later.*

## 5. Open questions for the owner (asked one at a time)

- Which engineering disciplines come first (civil, mechanical, electrical, software, …)?
- Who is the user: the professional themselves, or the public asking an expert agent?
- Do the never-list safety rules (no spending, no credentials, approval before acting) carry over?
- Which models and hosting: a hosted frontier model, or a mix with specialised models?
