# ArtMD — Structured Visual Prompt Standard & Compiler

<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB.svg" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/Dependencies-Zero-brightgreen.svg" alt="Zero Dependencies">
  <a href="skills/artmd/SKILL.md"><img src="https://img.shields.io/badge/AI%20Agent%20Skill-Ready-8A2BE2.svg" alt="AI Agent Skill Ready"></a>
  <a href="https://cgcontrol.com/"><img src="https://img.shields.io/badge/Global%20Library-3%2C000%2B%20Prompts-0EA5E9.svg" alt="Global Library"></a>
</p>

<p align="center">
  <strong>Global Library (3,000+ English Prompts):</strong> <a href="https://cgcontrol.com/">cgcontrol.com</a> ·
  <strong>中文词库 (3,400+ 实测库):</strong> <a href="https://cgcontrol.cn/prompts">cgcontrol.cn</a> ·
  <a href="SPEC.md">SPEC.md</a> ·
  <a href="INTEGRATION.md">INTEGRATION.md</a>
</p>

> **ArtMD (Art Markdown)** is an open-source **12-domain, 142-key visual prompt specification**, **deterministic compiler**, and **AI Agent Skill** for commercial photography, e-commerce product swap (`{{product}}`), PBR materials, and studio portraits.
>
> Replace fragile prose prompts and deeply nested JSON schemas with a human-editable Markdown control sheet—then compile cleanly to zero-drift image-generation prompts with automatic subject-scale locking.

---

## Same `.art.md` Spec, Zero Drift (Live Results)

> All three images below were compiled by `artmd.compiler` from the **exact same `.art.md` file**—changing only the compilation mode (`scene_only` vs `smart_swap`) or the `{{product}}` description. Camera pitch, curtains, walnut desk, microphone, sheet music, DAW screen, and lighting remain locked.

| `mode="scene_only"` (strips `[O1]`) | `smart_swap` → Ceramic Vase | `smart_swap` → Wooden Hourglass |
| :---: | :---: | :---: |
| ![Empty Scene](assets/showcase/desk_01_scene_only.jpg) | ![Ceramic Vase](assets/showcase/desk_02_ceramic_vase.jpg) | ![Wooden Hourglass](assets/showcase/desk_03_hourglass.jpg) |

### Micro-Subject Scale Lock (~12% Frame Ratio — Prevents Auto-Zooming to Close-Up)

| `smart_swap` → Vintage Brass Clock | `smart_swap` → Ceramic Diffuser |
| :---: | :---: |
| ![Vintage Brass Clock](assets/showcase/study_01_brass_clock.jpg) | ![Ceramic Diffuser](assets/showcase/study_02_ceramic_diffuser.jpg) |

---

## AI Agent Skill Ready (Claude Code / Cursor / Codex / Antigravity)

ArtMD ships with a drop-in [`skills/artmd/SKILL.md`](skills/artmd/SKILL.md) so your coding or creative AI agent can author, prune, and compile 12-domain visual control sheets out of the box:

```bash
# Install the ArtMD Agent Skill into Claude Code / Cursor / Codex
git clone https://github.com/cjj2915761288-cyber/ArtMD.git && cp -r ArtMD/skills/artmd ~/.claude/skills/artmd
```

*(For Cursor / Antigravity / OpenClaw, copy `ArtMD/skills/artmd` into your workspace or global `skills/` directory.)*

---

## Why Markdown Beats Prose & JSON (Modular 12-Domain Control)

Prose prompts break globally when you edit one sentence; JSON schemas bury designers under nested braces. **ArtMD splits every shot into 12 orthogonal, collapsible Markdown domains** that UIs and humans can inspect, edit, and mix-and-match independently:

| Collapsed Overview: 12 Copyable Visual Domains | Expanded Domain: Atomic Lines + `{{product}}` Chips |
| :---: | :---: |
| ![ArtMD Modular 12-Domain Panel](assets/showcase/artmd_modular_ui.jpg) | ![ArtMD Expanded Domain View](assets/showcase/artmd_modular_expanded.jpg) |

- **Mix-and-Match Across Shots**: Borrow `## 11. Lighting & Color` from Shot A and `## 2. Camera & Optics` from Shot B with one click—no unintended side effects.
- **Deterministic Compilation**: Automatically strips empty/N/A rows and negative-only lines (`avoid` / `hard_rules`), prevents aspect-ratio conflicts, and converts `w% × h%` bounding boxes into natural scale anchors (using $\sqrt{w \times h}$ so ultrawide shots keep true panoramic depth).
- **Dual Output**: Keep structured Markdown (`--format md`) or flatten to clean natural paragraphs (`--format plain`) for any model (GPT-Image, Flux, Seedream, Nano Banana, Qwen-Image, Midjourney).

---

## Single Source of Truth + Pruning-Only Branches

Every use-case branch is strictly pruned from the same **12-domain, 142-key master dictionary**—never inventing ad-hoc keys or scrambling domain order:

| Branch (`branch`) | Use Case | Keys | Pruning Rule | JSON Schema |
| :--- | :--- | :---: | :--- | :--- |
| **`all`** | Full Master Dictionary | **142** | All 12 canonical visual domains | [all.json](schema/branches/all.json) |
| **`product`** | E-commerce Product + Human | **123** | Drops `material` & character-sheet keys | [product.json](schema/branches/product.json) |
| **`product_no_person`** | E-commerce Product Only | **81** | Drops `material`, person & interaction keys | [product_no_person.json](schema/branches/product_no_person.json) |
| **`material`** | Macro PBR Material Card | **57** | Keeps `material [M1]` + carrier `[O1]` + optics/light | [material.json](schema/branches/material.json) |
| **`character`** | Commercial Portrait / Model Sheet | **74** | Keeps pose/identity/outfit/hair + studio light | [character.json](schema/branches/character.json) |

Full specification & vocabulary: [SPEC.md](SPEC.md) · [docs/PROMPT_DICTIONARY.md](docs/PROMPT_DICTIONARY.md) · [schema/prompt_dictionary.v1.json](schema/prompt_dictionary.v1.json)

---

## Quick Start (Zero Dependencies · Python 3.10+)

### 1. CLI

```bash
pip install -e .

# Inspect dictionary stats & per-branch key counts
python -m artmd stats

# Export JSON / Markdown / compact LLM system vocabulary
python -m artmd export --branch product_no_person --format json
python -m artmd export --branch product --format vocab

# Compile an .art.md control sheet for product swap or empty scene
python -m artmd compile examples/product_scene.art.md \
  --mode neutral_subject \
  --product "A minimalist unbranded matte white ceramic diffuser" \
  --aspect 3:2 \
  --format md

# Strip [O1] core subject to generate a clean empty background scene
python -m artmd compile examples/product_scene.art.md --mode scene_only --format plain
```

### 2. Python SDK

```python
from artmd import (
    export_dictionary_json,
    render_master_md,
    compile_md_for_image_gen,
)

# 1) Load a pruned branch schema
schema = export_dictionary_json("product_no_person")
print(schema["domain_count"], schema["field_count"])  # 7 81

# 2) Render an ArtMD control sheet (empty / N/A values auto-pruned)
doc = render_master_md(
    "E-commerce Product Control Sheet",
    "",
    {
        "canvas": {"aspect": "无边框满幅横幅画面，3:2 标准摄影比例"},
        "objects": {
            "subject_placement": "{{product}} 位于画面中景偏左，包围盒约占画宽22%、画高26%",
            "setting": "清晨自然光家居木质餐桌",
        },
        "lighting": {"key_light": "左侧窗户射入的柔和清晨日光"},
    },
    branch="product_no_person",
    o1_placeholder="{{product}}",
)

# 3) Compile into a clean, model-ready prompt
prompt = compile_md_for_image_gen(
    doc,
    mode="neutral_subject",
    product_desc_zh="一款极简无品牌的哑光白陶瓷扩香石",
    aspect_label="3:2",
    prompt_format="plain",
)
print(prompt)
```

---

## Repository Structure

```text
ArtMD/
├── README.md                        # English overview & showcase
├── README.zh-CN.md                  # Chinese documentation
├── SPEC.md                          # Formal ArtMD v1.0 specification
├── INTEGRATION.md                   # External software & frontend UI integration guide
├── LICENSE                          # MIT License
├── pyproject.toml                   # Zero-dependency Python package config
├── artmd/
│   ├── dictionary.py                # 12-domain, 142-key master dictionary & branch pruner
│   ├── compiler.py                  # ArtMD renderer & deterministic prompt compiler
│   └── cli.py                       # CLI (stats / export / compile / plain)
├── assets/showcase/                 # Modular UI & zero-drift generation comparisons
├── docs/PROMPT_DICTIONARY.md        # Auto-generated 142-key reference dictionary
├── schema/                          # Machine-readable JSON schemas (master + 5 branches)
├── examples/                        # 4 brand-free .art.md templates
├── skills/artmd/SKILL.md            # Drop-in AI Agent Skill
└── tests/test_artmd.py              # Unit tests
```

---

## Live Prompt Libraries & Resources

- **Global Library (3,000+ English ArtMD Prompts)**: [https://cgcontrol.com/](https://cgcontrol.com/)
- **Chinese Library (Art词库 · 3,400+ Prompts)**: [https://cgcontrol.cn/prompts](https://cgcontrol.cn/prompts)
- **External Software Integration Guide**: [INTEGRATION.md](INTEGRATION.md)

## License

Released under the [MIT License](LICENSE). Contributions, new vertical branches, and multilingual vocabulary mappings are welcome!
