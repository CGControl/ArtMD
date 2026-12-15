# ArtMD — 结构化视觉提示词词典与生图编译协议 (v1.0)

<p align="center">
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB.svg" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/Dependencies-Zero-brightgreen.svg" alt="Zero Dependencies">
  <a href="skills/artmd/SKILL.md"><img src="https://img.shields.io/badge/AI%20Agent%20Skill-Ready-8A2BE2.svg" alt="AI Agent Skill Ready"></a>
  <a href="https://cgcontrol.cn/prompts"><img src="https://img.shields.io/badge/Art%E8%AF%8D%E5%BA%93-3%2C400%2B%20%E5%AE%9E%E6%B5%8B%E5%BA%93-0EA5E9.svg" alt="Art词库"></a>
</p>

<p align="center">
  <strong>Global Library (English):</strong> <a href="https://cgcontrol.com/">cgcontrol.com</a> ·
  <strong>中文词库（Art词库）:</strong> <a href="https://cgcontrol.cn/prompts">cgcontrol.cn/prompts</a> ·
  <a href="SPEC.md">协议规范 SPEC.md</a> ·
  <a href="INTEGRATION.md">外部接入指南</a>
</p>

> **ArtMD (Art Markdown)** 是一套面向商业摄影、电商换品、PBR 材质复用、数字人像与 AI Agent 的**结构化视觉提示词词典（12 大视觉域 · 142 原子词条）与确定性生图编译协议**。

---

## 同规格 `.art.md` 零漂移实测对比（Showcase）

> 以下三张展示图**全部由同一份 `.art.md` 操控单经 `artmd.compiler` 纯代码编译后直接生成**——只切换编译模式（`scene_only` / `smart_swap`）或替换 `{{product}}`，构图、机位、白纱帘、胡桃木桌、麦克风、乐谱卷、DAW 屏幕与光影色温纹丝不动。

| `mode="scene_only"`（自动摘除 `[O1]`） | `smart_swap` → 陶木桌面花器 | `smart_swap` → 木拱桌面沙漏 |
| :---: | :---: | :---: |
| ![纯空场景](assets/showcase/desk_01_scene_only.jpg) | ![陶木桌面花器](assets/showcase/desk_02_ceramic_vase.jpg) | ![木拱桌面沙漏](assets/showcase/desk_03_hourglass.jpg) |

### 复古暖光书桌：微缩小主体占比锁（约 12%，严防模型擅自放大成特写）

| `smart_swap` → 复古黄铜桌面时钟 | `smart_swap` → 复古陶瓷桌面扩香器 |
| :---: | :---: |
| ![复古黄铜桌面时钟](assets/showcase/study_01_brass_clock.jpg) | ![复古陶瓷桌面扩香器](assets/showcase/study_02_ceramic_diffuser.jpg) |

---

## 内置 AI Agent Skill（Claude Code / Cursor / Codex / Antigravity 即插即用）

仓库已内置标准 [`skills/artmd/SKILL.md`](skills/artmd/SKILL.md)，一行命令即可让你的 AI Agent 严格按 ArtMD 12 域词典编写、裁剪与编译生图提示词：

```bash
git clone https://github.com/cjj2915761288-cyber/ArtMD.git && cp -r ArtMD/skills/artmd ~/.claude/skills/artmd
```

---

## 为什么 ArtMD 的 Markdown 结构最强？（模块化分域操控）

传统提示词是一整段密密麻麻的文字墙，JSON Schema 又是层层花括号；而 **ArtMD 按固定 1→12 视觉域拆分**，天生适合渲染为**可折叠、可单域独立复制、可跨图自由拼装的模块化操控面板**：

| 折叠总览：12 大独立可复制视觉域 | 展开单域：一行一原子参数 + `{{product}}` 占位锚点 |
| :---: | :---: |
| ![ArtMD 模块化 12 视觉域操控面板](assets/showcase/artmd_modular_ui.jpg) | ![ArtMD 展开单域与占位锚点](assets/showcase/artmd_modular_expanded.jpg) |

- **单域独立复用**：只想要图 A 的 **`11. 布光、自发光与色彩影调锁`** + 图 B 的 **`2. 镜头与光学锁`**？点击对应域右侧「复制」自由拼装，像搭积木一样组合视觉参数；
- **局部修改零漂移**：想改动作只展开 **`5. 人物全身与手部动作锁`**，想调色只展开 **`12. 媒介质感、滤镜与红线约束锁`**，绝不误伤其他维度；
- **双格式一键切换**：编辑审阅用结构化 `MD`（`复制 MD`），兼容纯文本输入框时一键编译为无符号自然段（`复制普通`）。

---

## 分支剪枝矩阵（Branch Matrix）

全协议只维护一份 142 键母表，所有业务分支**只做减法剪枝**，绝不自造字段名或打乱顺序：

| 分支 (`branch`) | 适用场景 | 保留词条数 | 剪枝规则 | JSON Schema |
| :--- | :--- | :---: | :--- | :--- |
| **`all`** | 全量母表（协议真源） | **142** | 完整 12 大视觉域 | [all.json](schema/branches/all.json) |
| **`product`** | 电商与产品（有人物交互） | **123** | 剪除 `material` 域及人物卡专用键 | [product.json](schema/branches/product.json) |
| **`product_no_person`** | 电商与产品（无人物纯景） | **81** | 剪除 `material` 及全部人物/人机交互键 | [product_no_person.json](schema/branches/product_no_person.json) |
| **`material`** | 微距 PBR 材质复用 | **57** | 保留 `material [M1]` + 载体 `[O1]` + 镜头光影 | [material.json](schema/branches/material.json) |
| **`character`** | 商业人像 / 数字人档案 | **74** | 保留人物姿态/身份/服装/发型 + 棚拍光影 | [character.json](schema/branches/character.json) |

完整词典规范请参阅：[SPEC.md](SPEC.md) · [docs/PROMPT_DICTIONARY.md](docs/PROMPT_DICTIONARY.md)

---

## 快速开始（零第三方依赖 · Python 3.10+）

```bash
pip install -e .

# 查看词典统计与各分支词条数
python -m artmd stats

# 导出指定分支的 JSON / Markdown / LLM 紧凑词表
python -m artmd export --branch product_no_person --format json
python -m artmd export --branch product --format vocab

# 编译 .art.md 操控单为生图提示词（换品 / 纯空场景）
python -m artmd compile examples/product_scene.art.md \
  --mode neutral_subject \
  --product "一款极简无品牌的哑光白陶瓷香薰机" \
  --aspect 3:2 \
  --format md

python -m artmd compile examples/product_scene.art.md --mode scene_only --format plain
```

更多 Python SDK 与前端 UI 接入规范请阅读 [INTEGRATION.md](INTEGRATION.md)。

---

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。
