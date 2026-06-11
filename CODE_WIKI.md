# Cheat-on-Content 完整代码 Wiki

> **版本**: v1.x（基于 schema 1.4 / 三通道校准模型）
> **定位**: 面向内容创作者的"可校准预测循环系统"——把每一条内容从"凭感觉发"变成"打分 → 盲预测 → 发布 → T+3d复盘 → rubric进化"的闭环实验。
> **运行环境**: Claude Code（推荐）/ Codex（兼容），通过 Skill 机制触发，无需编译。

---

## 1. 项目整体架构

### 1.1 设计哲学

系统的核心是 **"三不可妥协原则"**：

| # | 原则 | 含义 | 工程保障 |
|---|---|---|---|
| 1 | **盲预测（Blind Prediction）** | 预测必须在看到任何真实数据之前写完；预测段写入后不可修改 | `prediction-immutability` hook + `cheat-score-blind` sub-agent（Channel B 隔离） |
| 2 | **升级 = 全量重打** | rubric 公式变更时，所有已有校准样本必须重新打分；新排序与实绩排序需一致才能放行 | `cheat-bump` 5 步强制流程 + 跨模型审核（Channel C） |
| 3 | **rubric 是工作台不是博物馆** | 被推翻/被吸收的观察必须删除；`rubric_notes.md` 只保留当下有效的规则 | `observation-lifecycle.md` + bump 时 cleanup pass |

### 1.2 三通道校准模型

```
Channel A — 主对话（跟用户交互、写复盘、做决策）
  ↑ 用户对话 / 实绩数据 / 情绪态度 — 天然带污染
  ↓ 使用 Channel B 作为对照锚点做决策
  ├─ cheat-init / cheat-seed / cheat-score / cheat-predict
  ├─ cheat-shoot / cheat-publish / cheat-retro
  └─ cheat-bump / cheat-persona / cheat-recommend / cheat-trends / cheat-status

Channel B — 盲打分 sub-agent（cheat-score-blind）
  ↓ 只接收 script_path + rubric_notes_path（白名单仅 2 个文件）
  ↓ 完全隔离：无 state / 无 predictions/ / 无 videos/
  → 输出：严格 JSON（N 维分 + confidence + reason）
  用途：cheat-predict 打分 / cheat-bump 校准池重打 / cheat-score 参考

Channel C — 跨模型审核（mcp__llm-chat__chat → qwen-max）
  ↓ 仅在 bump 时调用一次（终局 sanity check）
  ↓ 输入：旧公式 + 新公式 + 校准池数据 + 排序对照
  → 输出：PASS / REJECT + ≥100 字理由
```

### 1.3 核心数据流

```
[选题阶段]                            [发布阶段]                        [复盘阶段]
cheat-seed / cheat-trends        cheat-score-blind              cheat-retro
       │                               │  (Channel B)                       │
       ▼                               ▼                                    ▼
  candidates.md ──► scripts/<id>.md ──► predictions/<id>.md ──► videos/<id>/report.md
       ▲               (draft)          (immutable 预测)           (T+3d 数据)
       │                                 │                                    │
       └── rubric_notes.md ◄────────────┴────────────────────────────────────┘
                  (评分公式 / 维度定义)             ↓
                                                      │
                           ┌──────────────────────────┴──────────────────┐
                           ▼                                              ▼
                  rubric-memo.md（bump 档案，含实绩）    .cheat-state.json（状态机）
                  (blind channel 禁读)                                   │
                                                                         ▼
                                                                  STATUS.md（看板）
```

### 1.4 目录结构总览

```
cheat-on-content/
├── SKILL.md                              # 总入口 + 路由表 + 三原则
├── README.md / docs/README_CN.md        # 营销/用户文档
├── install.sh / uninstall.sh            # 安装/卸载脚本（symlink 到 ~/.claude/skills/）
├── skills/                               # 15 个子 skill
│   ├── cheat-init/                       # 项目初始化 + onboarding
│   ├── cheat-learn-from/                 # 对标账号导入
│   ├── cheat-seed/                       # 选题讨论 + draft 生成
│   ├── cheat-score/                      # 单稿轻量打分
│   ├── cheat-score-blind/                # Channel B 隔离打分（内部用）
│   ├── cheat-predict/                    # 盲预测 + immutable 日志
│   ├── cheat-shoot/                      # 登记拍摄（buffer+1）
│   ├── cheat-publish/                    # 登记发布（buffer-1）
│   ├── cheat-retro/                      # T+3d 复盘
│   ├── cheat-persona/                    # 受众画像派生
│   ├── cheat-bump/                       # rubric/ 公式升级
│   ├── cheat-recommend/                  # 候选池排序推荐
│   ├── cheat-trends/                     # 热点抓取
│   ├── cheat-status/                     # 状态看板
│   └── cheat-migrate/                    # schema 升级
├── shared-references/                    # 跨子 skill 共享协议
│   ├── blind-prediction-protocol.md      # 原则 #1
│   ├── bump-validation-protocol.md       # 原则 #2
│   ├── observation-lifecycle.md          # 原则 #3
│   ├── prediction-anatomy.md             # 预测文件的 7 个组件
│   ├── candidate-schema.md               # 候选项 schema
│   ├── cadence-protocol.md               # buffer 警戒 + 选题策略
│   ├── state-management.md               # .cheat-state.json 规范
│   ├── data-source-routing.md            # 热点工具路由
│   └── migration-protocol.md             # schema 演进哲学
├── starter-rubrics/                      # 初始评分模板
│   ├── opinion-video.md                  # 观点视频（已校准 25+样本）
│   └── opinion-video-zero.md             # v0 等权占位
├── templates/                            # 用户项目文件骨架
│   ├── rubric_notes.template.md          # 评分规则
│   ├── rubric-memo.template.md           # 升级 Memo 档案
│   ├── prediction.template.md            # 预测日志
│   ├── retro.template.md                 # 复盘
│   ├── workflow.template.md              # 工作流说明
│   ├── status.template.md                # 状态看板
│   ├── candidates.template.md / .json    # 候选池
│   ├── benchmark.template.md             # 对标账号参考
│   ├── audience.template.md              # 受众画像
│   └── script_patterns.template.md       # 写作 pattern
├── hooks/                                # harness 层钩子
│   ├── prediction-immutability.json      # 预测段编辑拦截 hook 定义
│   ├── prediction-immutability.sh        # 拦截脚本（awk 扫描 diff）
│   ├── session-start.json                # 会话启动自动报告
│   ├── session-start.sh                  # 报告渲染脚本
│   ├── meta-logging.json                 # 使用记录
│   └── log-event.sh                      # 使用记录脚本
├── tools/                                # CLI 辅助工具
│   ├── score-curve.py                    # 预测精度收敛曲线
│   └── diff_pct.py + diff_pct_test.sh    # 字符级 Levenshtein 比对
├── adapters/                             # 数据源适配层
│   ├── perf-data/                        # 复盘数据抓回
│   │   ├── douyin-session/               # 抖音（含 paths.py 运行时路径 + crawler.py）
│   │   └── xhs-explore/                  # 小红书
│   ├── script-extraction/                # whisper 转录
│   └── trend-sources/                    # 热点源（aihot.md / trendradar-mcp.md / weibo-hot.md / zhihu-hot.md）
├── migrations/                           # schema 演进单一来源
│   ├── registry.md                       # LATEST_SCHEMA + 版本链表
│   ├── 1.0-to-1.1.md → 1.4-to-1.x.md     # 每步迁移 WHAT/WHY/HOW
└── examples/                             # 示例（examples/script_patterns.example.md）
```

---

## 2. 主要模块职责

### 2.1 子 Skill 总表（按生命周期顺序）

| Skill | 触发词 | 输入 | 输出/写入 | 核心职责 |
|---|---|---|---|---|
| **cheat-init** | 初始化 / init / first use | 5-6 轮对话问题 | `.cheat-state.json` + 脚手架目录 + 模板文件 | 创建用户项目、建立初始状态、安装 hooks、触发可选对标导入 |
| **cheat-learn-from** | 找对标 / 学这个账号 / 拆对标视频 | 用户提供对标账号样本 | `benchmark.md` + `samples/<账号>/` | 提取对标账号的 pattern、高分样本分布、作为冷启动 anchor |
| **cheat-seed** | 找选题 / seed / 启动种子 | 用户的经历/话题（或 `--batch N`） | `scripts/<id>.md` draft + `candidates.md` 条目 | 跟用户讨论选题 → 提炼角度 → 写段落版 draft + humanizer 去 AI 味 |
| **cheat-score** | 打分这篇 / score this | `scripts/<id>.md` | 屏幕输出 7 维分（不写文件） | 快速打分（轻量，不写预测日志） |
| **cheat-predict** | 启动预测 / start prediction | `scripts/<id>.md`（最终稿） | `predictions/<id>.md`（immutable）+ 更新 `state.in_progress_session` | 盲打分（Channel B）→ 锚点对比 → bucket + 概率 → 写预测日志 |
| **cheat-shoot** | 拍了 / shot it | `scripts/<id>.md` | 创建 `videos/<id>/` 目录 + `state.shoots[]` | 登记拍摄，buffer+1；检测稿子改动是否触发 v2 预测重判 |
| **cheat-publish** | 已发布 / I shipped it | URL | `state.shoots[]` 移除 + `state.pending_retros[]` 加入 | 登记发布，buffer-1 |
| **cheat-retro** | 复盘 / T+3d 数据来了 | `videos/<id>/` 路径 + 用户粘贴数据或 adapter 抓取 | `videos/<id>/report.md` + 更新 `predictions/<id>.md`（追加复盘段） | 回收真实数据、对比预测、写入 rubric 观察条目、触发同向偏差累计 |
| **cheat-bump** | 升级 rubric / bump rubric / 更新公式 | 完整新公式（显式） | 更新 `rubric_notes.md` + 追加 `rubric-memo.md` + 所有预测文件追加 Re-scored 行 | 5 步流程：写公式 → 全量重打 → 排序一致性 → 跨模型审核 → 落地 + cleanup |
| **cheat-persona** | 构造受众画像 / 更新 persona | `predictions/*.md` 复盘段评论 | `audience.md` | 聚类受众特征，作为 cheat-seed 选题时的"谁在看"镜子 |
| **cheat-recommend** | 推荐选题 / next topic | `candidates.md` + `state.shoots[]` | 屏幕输出排序推荐（1 稳分 + 1 实验性） | 按 buffer 状态 + 类目去重 + 已发布排除做推荐 |
| **cheat-trends** | 抓热点 / fetch trends | 可选 `--sources` | 更新 `candidates.md`（去重后追加） + `.cheat-cache/trends-history.jsonl` | 多 adapter 抓热点 → 归一化到 candidate-schema → 粗打分 → 入池 |
| **cheat-status** | 状态 / status / 看板 | 无 | `STATUS.md` 更新 + 屏幕输出 | buffer 状态、calibration_samples、confidence、待复盘、top 候选 |
| **cheat-migrate** | 迁移 / 升级 state | 无（自动检测） | 升级 `.cheat-state.json` schema | 按 registry.md 的版本链表顺序迁移；bump 版本号 |
| **cheat-score-blind** | （内部用，不可直接触发） | `script_path` + `rubric_notes_path`（白名单仅 2 文件） | 严格 JSON（N 维分 + confidence + reason） | Channel B 隔离打分；被 cheat-predict/cheat-bump/cheat-score 通过 Task 调用 |

### 2.2 Shared References 协议文件

这些是 **所有子 skill 的共同法律**，修改它们会影响全系统行为。

| 协议文件 | 规范的内容 | 被谁引用 |
|---|---|---|
| `blind-prediction-protocol.md` | 什么算"见过数据"（禁止条件）；immutable 的工程边界；文件名约定（`<date>_<id>_<short>`） | cheat-predict, cheat-retro, cheat-init, cheat-status |
| `bump-validation-protocol.md` | 何时可以提议 bump / 禁止何时 bump；强制 5 步流程；排序一致性算法；升级阻尼设计 | cheat-bump, cheat-retro, cheat-init |
| `observation-lifecycle.md` | 观察从"单次记录"到"规律沉淀"到"被删除"的生命周期；cleanup pass 触发时机；rubric_notes.md 禁写实绩 | cheat-bump, cheat-retro, cheat-score-blind（leak guard） |
| `prediction-anatomy.md` | 一份合格预测的 7 个组件 + 复盘段结构；header 必填字段；v1/v2 段语义；Prediction Basis 字段 | cheat-predict, cheat-retro, templates/prediction.template.md |
| `candidate-schema.md` | candidates 的 JSON/Markdown schema；id 哈希算法；tier 语义；去重协议 | cheat-trends, cheat-recommend, cheat-seed, cheat-init |
| `cadence-protocol.md` | buffer 警戒算法（buffer_days × cadence）；选题策略（1 稳分 + 1 实验性）；每日标准工作流 | cheat-status, cheat-shoot, cheat-publish, cheat-recommend, SessionStart hook |
| `state-management.md` | `.cheat-state.json` 完整字段说明；读写协议（原子写 + `state.get(field, default)` 防御式）；confidence 派生表 | 所有子 skill + install.sh |
| `data-source-routing.md` | 热点工具触发矩阵；按 content_form 路由到 aihot / trendradar-mcp；失败降级链；token 成本意识 | cheat-seed, cheat-trends, cheat-init |
| `migration-protocol.md` | 每次 schema 升级必须做的 4 件事（写 migrations/、更新 registry、改 init、bump CHANGELOG）；MINOR vs MAJOR 边界 | cheat-migrate, cheat-init, maintainer checklist |

### 2.3 其他模块

| 目录 | 职责 | 关键文件 |
|---|---|---|
| `hooks/` | harness 层强制约束 | `prediction-immutability.sh`（用 awk 拦截对 predictions/ 预测段的 edit）、`session-start.sh`（每次开新会话顶部自动渲染 buffer/待复盘/top 候选） |
| `tools/` | 独立 CLI 脚本 | `diff_pct.py`（字符级 Levenshtein 比对，cheat-shoot 用于 v2 触发检测）、`score-curve.py`（校准精度收敛曲线诊断） |
| `adapters/perf-data/<platform>/` | 平台复盘数据抓取 | `crawler.py`（Playwright 抓播放/点赞/评论）、`paths.py`（运行时路径 helper：`CHEAT_PROJECT_ROOT` env var，避免凭据落在 skill 源码目录）、`run.sh` |
| `adapters/trend-sources/*.md` | 热点数据源定义 | `aihot.md`（AI 行业热点）、`trendradar-mcp.md`（通用内容热点，走 MCP）、`weibo-hot.md`、`zhihu-hot.md` |
| `starter-rubrics/` | 内容形态先验 rubric | `opinion-video.md`（已校准 25+样本的观点视频 7 维权重）、`opinion-video-zero.md`（v0 等权占位） |
| `templates/` | 用户项目文件骨架 | 所有 cheat-init 复制到用户项目的模板文件；cheat-bump / cheat-retro 也参考 template 的段落结构 |
| `migrations/` | schema 演进单一来源 | `registry.md`（LATEST_SCHEMA 标记 + 版本链表）；每个版本一份 WHAT/WHY/HOW/Manual fallback |

---

## 3. 关键类与函数说明

> 注：本项目是"LLM skill 系统"——核心逻辑写在每个 `SKILL.md` 的自然语言指令中（由 LLM 解释执行），不是传统编程语言。下面以"逻辑函数"视角拆解关键操作。

### 3.1 核心状态管理：`.cheat-state.json`

这是整个系统的**单一来源（Single Source of Truth）**。

**完整字段**：
```json
{
  "schema_version": "1.4",
  "skill_version": "1.0.0",
  "rubric_version": "v0",
  "content_form": "opinion-video",
  "typical_duration_seconds": 240,
  "target_publish_cadence_days": 2,
  "rubric_form_mismatch": false,
  "benchmark_status": "imported",
  "benchmark_name": "某对标账号",
  "benchmark_sample_count": 5,
  "baseline_plays": null,
  "calibration_samples": 3,
  "calibration_samples_at_last_bump": 0,
  "data_collection": "adapter",
  "pool_status": "markdown",
  "data_layer": "markdown",
  "hooks_installed": true,
  "enabled_trend_sources": ["manual-paste", "trendradar-mcp"],
  "enabled_perf_adapters": ["douyin-session"],
  "last_bump_at": null,
  "last_bump_self_audited": false,
  "last_published_at": null,
  "last_published_file": null,
  "last_retro_at": null,
  "last_trends_run_at": null,
  "last_trends_added_count": 0,
  "last_prediction_self_scored": false,
  "last_self_scored_at": null,
  "consecutive_directional_errors": [],
  "pending_retros": ["predictions/2026-05-04_abc123_xx.md"],
  "shoots": [{"video_folder": "videos/2026-05-04_abc123_xx/", ...}],
  "in_progress_session": null,
  "initialized_at": "2026-05-04T20:11:13+08:00"
}
```

**关键读写协议**（`state-management.md` 强制）：

- **原子写**：先写到 `.cheat-state.json.tmp`，再 `os.replace()` 覆盖原文件。避免半写损坏。
- **防御式读**：所有子 skill 必须用 `state.get(field, default)` 读字段，不能直接 `state[field]`（防止老版本 state 缺字段时崩溃）。
- **字段唯一写入者**：如 `calibration_samples` 只有 `cheat-retro` 能 +1，`rubric_version` 只有 `cheat-init` 和 `cheat-bump` 能改。

### 3.2 Confidence 派生表（单一真值）

从 `calibration_samples` → confidence emoji + 标签的映射（所有子 skill 用同一张表）：

| calibration_samples | confidence | 含义 |
|---|---|---|
| 0 | 🔴 极低 | 占星级别，纯纪律训练 |
| 1-2 | 🟠 低 | 中枢 ±50%，方向感优于绝对数字 |
| 3-5 | 🟡 偏低 | 中枢 ±40%，可作为参考之一 |
| 6-10 | 🟢 中 | 中枢 ±25%，可参与决策 |
| 11-20 | 🟢 较高 | 中枢 ±15%，rubric 形态稳定 |
| 21+ | 🔵 高 | 中枢 ±10%，进入数据驱动 bump 阶段 |

### 3.3 Blind Scoring（Channel B）调用契约

**调用者**：cheat-predict（Phase 2）、cheat-bump（Phase 2，强制）、cheat-score

**调用方式**：通过 Claude Code 的 Task 工具 spawn sub-agent

**Task prompt 必须精简为以下模板（严禁额外信息）**：

```
Spawn cheat-score-blind sub-agent.

Input:
  script_path: scripts/<YYYY-MM-DD>_<id>_<short>.md
  rubric_notes_path: rubric_notes.md
  [optional] sidecar_path: .cheat-cache/<subdir>/<id>.json

Task: 按 rubric_notes 当前公式给上面 script 打分。返回严格 JSON。
不要读 state file / predictions/ / videos/ 任何其他文件。
不要询问用户 —— 你没有用户。
```

**输出 JSON schema**（严格格式，不可添加额外字段）：

```json
{
  "subagent_version": "v1",
  "rubric_version": "v2",
  "script_path": "...",
  "script_hash": "<sha256:12>",
  "scored_at": "2026-05-04T15:00:00+08:00",
  "dimensions": {
    "ER": { "score": 4, "confidence": "high", "reason": "XX" },
    "SR": { "score": 3, "confidence": "medium", "reason": "XX" },
    "...": "..."
  },
  "input_status": {
    "rubric_notes_read": true,
    "script_read": true,
    "any_other_file_read": false
  },
  "self_check": {
    "saw_play_numbers": false,
    "saw_comments": false,
    "saw_retro_segment": false,
    "any_contamination_signal": false
  },
  "refusal": null
}
```

**blind sub-agent 的硬拒绝白名单**：只允许读 `scripts/<id>.md` + `rubric_notes.md`。任何尝试读 `.cheat-state.json` / `predictions/*.md` / `videos/*/report.md` / `rubric-memo.md` / `audience.md` → `refusal` 标错误码。

**主 Claude 调用前自检**：`grep -Ei '播放|阅读|点赞|评论数|实际|retro|复盘|实绩|w$|万$'`——命中 → 改 prompt 重发。

### 3.4 Prediction 文件的 7 组件结构（Anatomy）

写在 `prediction-anatomy.md`。一份完整的预测日志：

| # | 组件 | 说明 |
|---|---|---|
| 1 | Header | `Article ID` / `Rubric Version` / `Calibration Samples` / `Confidence` / `Scored By` / **`BlindScored By`** / **`BlindScore Disagreement`**（JSON，每维度 delta 必录，delta=0 也记） / `Prediction Basis`（pre_shoot vs post_shoot_pre_publish） / `User Override` |
| 2 | 输入快照 | 分数 + 用户改写要点 vs Claude 草稿（如有） |
| 3 | 预测主体 ⭐ | **immutable 段**；bucket + 概率分布 + 中枢 + 一句话 reason |
| 4 | 推理因素 | 每个驱动判断的因素 + 方向 + confidence |
| 5 | 锚点对比 | 2-4 个 composite 接近的历史样本；不够时也要写"N/A 段 + 解释"，不允许省略 |
| 6 | 反事实场景 | 每个可能 bucket 写一段"如果落在这里，意味着什么"——复盘时直接对照 |
| 7 | 关键校准假设 | 本次预测作为实验的明确赌注（如"本篇 vs [对照] = 1.5x"） |
| ∞ | 复盘段（仅追加） | T+3d 数据 + 验证/推翻分析 + 新观察建议 |

**v1 / v2 段约定**：cheat-shoot 检测拍摄稿与 `scripts/<id>.md` 的 diff ≥30% 时触发 v2。v1 段永远不变（hook 物理强制），v2 段追加在 `## 复盘` 之前。cheat-retro 读最后一段预测做偏差计算。

### 3.5 Buffer 警戒算法（Cadence Protocol）

核心公式：
```
buffer_days = len(state.shoots) × state.target_publish_cadence_days
```

| buffer_days | 颜色 | 行动 |
|---|---|---|
| < 1 | 🔴 红 | 今天必须拍；只推稳分 top1，不推实验性 |
| 1-2 | 🟠 橙 | 应该拍 1-2 条 |
| 3-5 | 🟢 绿 | 节奏稳定，可拍可休 |
| > 5 | 🔵 蓝 | 积压 → 暂停推荐，先发存货 + 复盘 |

**选题策略**（cheat-recommend 输出 2 条时）：
- 第 1 条：排序 top1-3 + 类目不重复 + 非 risky
- 第 2 条：能验证某个"待验证假设"的实验性选题
- buffer=🔴 时第 2 条**不推荐**（只推稳分）

### 3.6 Bump 5 步流程（强制）

详见 `bump-validation-protocol.md`。cheat-bump 的硬流程：

```
Step 1: 写出新公式完整方程（系数/维度/归一化常数都写清楚）
   ↓
Step 2: 校准池全量重打（强制 cheat-score-blind sub-agent，不接受 self-scored fallback）
   ↓
Step 3: Spearman rank correlation + pairwise no-regression check
         排序一致性 < THRESHOLD(0.8) → 拒绝
   ↓
Step 4: 跨模型独立审核（mcp__llm-chat__chat → qwen-max）
         本地 PASS + 外部 PASS → 进入 Step 5
   ↓
Step 5: 落地 + cleanup pass：
   ├─ 更新 rubric_notes.md（只放通用语言，不含视频名/实绩）
   ├─ 追加 rubric-memo.md（含真实数据 + 证据，blind channel 禁读）
   ├─ 删除被吸收/被推翻的观察条目
   └─ 每个校准样本预测文件底部追加一行 "Re-scored under vX.Y on <date>: composite=X.Y→Y.Y (blind: true)"
```

### 3.7 Cheat-shoot v2 触发检测（diff 算法）

**问题场景**：创作者写完草稿 → 拍摄时即兴改稿。`cheat-shoot` 需要检测稿子改动量，决定是否触发 v2 预测重判。

**算法**（`tools/diff_pct.py`）：
1. normalize：去除 markdown header / 分隔线 / 列表标记 / 装饰标点 / 折叠空白
2. 计算 **字符级 Levenshtein 距离** / max(len_a, len_b)
3. 阈值 `V2_TRIGGER_THRESHOLD = 0.30`（≥30% 改动 → 触发 v2）

**测试脚本**：`bash tools/diff_pct_test.sh`（3 fixture × 2 backend = 6 case，全过：markdown 长句 vs 转录短断行算内容同；完全不同主题算差异大；加 20% outro 算中等差异）

**历史**：最初用 line-level unified diff（行级 diff），但口语化场景（草稿是长段落，拍摄稿是 whisper 转录的短句）会把同样内容 inflate 到 198%，误触发 v2。改字符级 Levenshtein 解决。

### 3.8 Hook: Prediction Immutability

**文件**：`hooks/prediction-immutability.json` + `.sh`

**原理**：Claude Code 的 PreToolUse hook 在每次 Edit/Write 工具调用前触发脚本。脚本 `awk` 扫描 diff：
- 如果文件路径匹配 `predictions/*.md`
- 且 diff 触碰 `## 预测`（含 `## 预测 vN` / `## 预测 v1` / legacy `## 预测`）到下一个二级标题之间的行
- → exit 1 阻塞操作

**只允许**：
- 追加 `## 预测 v2` 段在 `## 复盘` 之前
- 追加 `## 复盘` 段内容
- 追加文件底部的 `Re-scored under vN` 行

**注意**：v0.1.0 时期写的裸 `## 预测` 文件仍被识别。hook 脚本同时兼容旧格式。

### 3.9 数据来源路由（Trend Sources）

写在 `shared-references/data-source-routing.md`。cheat-seed / cheat-trends 的热点源选择规则：

| content_form | 主调 adapter | 备调 |
|---|---|---|
| opinion-video / long-essay / short-text / podcast / other | trendradar-mcp（通用内容热点） | aihot（仅话题涉 AI） |
| tutorial-builder | aihot（AI 行业） | trendradar-mcp |
| mixed | 两个都调 | — |

**失败降级链**：主调失败 → 备调 → 都失败 → manual-paste（用户粘 URL/标题）。

**热点工具是前置素材库不是主菜单**：用户在内省（Mode A/B）时不调；只有完全没想法（Mode C）或显式要 `--batch` 时才调。

### 3.10 Observation Lifecycle（观察生命周期）

单条观察在 rubric_notes.md 中的流转：

```
[单次复盘写入] → "## 观察记录"
      ↓ 同 pattern ≥2 样本
[跨视频观察]  → "## 重大跨视频观察"
      ↓ ≥3 样本 + bump 吸收
[被吸收为维度] → 删除（不再需要保留）
      ↓ 或
[被新数据推翻] → 删除
      ↓ 或
[未解决]  → 迁移到新版本 "## 待验证假设" 保留
```

**cleanup pass 触发时机**：bump 落地时 + rubric_notes.md 行数超过警戒值（500 行，N<5；700 行，N<20；800 行，N≥20）。

**rubric_notes.md 的污染防护**：cheat-bump Phase 5 写完后 grep `'\d+\s*[wWmMkK万]|播放|实绩|实际'`——命中 → abort + 回滚。因为 rubric_notes.md 是 Channel B 的白名单文件，含真实数字会让 blind 打分被污染。

---

## 4. 依赖关系图

### 4.1 Skill 之间的前置依赖链

```
cheat-init （必须先跑，建立 .cheat-state.json + 目录）
    │
    ├─→ cheat-learn-from （可选，冷启动强烈建议）
    │       │
    │       ▼
    │   benchmark.md + samples/  → 被 cheat-seed / cheat-predict / cheat-status 读取
    │
    ├─→ cheat-trends （任何时候可跑，补充 candidates.md）
    │       │
    │       ▼
    │   candidates.md  → 被 cheat-recommend / cheat-seed（作为 brainstorm 素材）读取
    │
    ├─→ cheat-seed （选题 + draft）
    │       │
    │       ▼
    │   scripts/<id>.md
    │       │
    │       ├─→ cheat-score （轻量打分，不改状态）
    │       └─→ cheat-predict （盲预测，写 predictions/<id>.md + state.in_progress_session）
    │                 │
    │                 ▼
    │             predictions/<id>.md  → 不可变，hook 保护
    │                                       ↓ 被 cheat-shoot / cheat-retro 读取
    │
    ├─→ cheat-shoot （登记拍摄，buffer+1）
    │       │
    │       ▼
    │   videos/<id>/ 目录 + state.shoots[]
    │       │
    │       └─→ cheat-publish （登记发布，buffer-1 + pending_retros+1）
    │                 │
    │                 ▼
    │             state.pending_retros[]
    │                 │
    │                 ▼
    │             cheat-retro （T+3d 数据回收 + 写 report.md + 更新 predictions/<id>.md 的复盘段）
    │                 │
    │                 ├─→ 校准样本数+1（calibration_samples++）
    │                 ├─→ consecutive_directional_errors[] 累计
    │                 └─→ rubric_notes.md 追加观察条目
    │                       │
    │                       └─→ [连续 3 次同向偏差] → 提议 cheat-bump
    │                                │
    │                                ▼
    │                            cheat-bump （5 步流程）
    │                                │
    │                                ├─→ rubric_notes.md 更新（公式 + 维度）
    │                                ├─→ rubric-memo.md 追加（升级 Memo + 证据，blind 禁读）
    │                                └─→ 所有校准样本 prediction 文件追加 Re-scored 行
    │
    ├─→ cheat-persona （audience.md → 被 cheat-seed 读取作为选题镜子）
    │
    ├─→ cheat-recommend （从 candidates.md + state.shoots 推荐）
    │
    ├─→ cheat-status （从 state + predictions/ + videos/ 聚合展示）
    │
    └─→ cheat-migrate （schema 版本低时运行）
```

### 4.2 共享协议文件的依赖

```
blind-prediction-protocol.md ─→ cheat-predict, cheat-retro, cheat-init, cheat-status
bump-validation-protocol.md  ─→ cheat-bump, cheat-retro
observation-lifecycle.md     ─→ cheat-bump, cheat-retro, cheat-score-blind（leak guard）
prediction-anatomy.md        ─→ cheat-predict, cheat-retro, templates/prediction.template.md
candidate-schema.md          ─→ cheat-trends, cheat-recommend, cheat-seed, cheat-init
cadence-protocol.md          ─→ cheat-status, cheat-shoot, cheat-publish, cheat-recommend, SessionStart hook
state-management.md          ─→ 所有子 skill
data-source-routing.md       ─→ cheat-seed, cheat-trends
migration-protocol.md        ─→ cheat-migrate, cheat-init, maintainer checklist
```

### 4.3 文件读取/写入权限矩阵

| 读取者 | 允许读的文件 | 禁止读 |
|---|---|---|
| cheat-score-blind (Channel B) | `scripts/<id>.md`, `rubric_notes.md` | **`.cheat-state.json`, `predictions/*.md`, `videos/*/report.md`, `rubric-memo.md`, `audience.md`** |
| cheat-predict (主 Claude) | 全部 + 用户对话 | （跟用户确认后才能看发布后数据） |
| cheat-bump | 全部；但 Channel B 重打时只传 script + rubric_notes | （bump 时 sub-agent 仍走白名单） |
| cheat-seed | `rubric_notes.md`, `script_patterns.md`, `candidates.md`, `benchmark.md`, `audience.md`（作为镜子，不进粗打分） | 不读取 predictions/ 复盘段（除非作为 anchor） |
| cheat-retro | `predictions/<id>.md`（只读，不可改预测段） | 不可编辑 `## 预测 vN` 段 |

---

## 5. 项目运行方式

### 5.1 安装

```bash
git clone https://github.com/XBuilderLAB/cheat-on-content.git
cd cheat-on-content
bash install.sh          # 默认 Claude Code，symlink 模式
```

安装做的事：
1. 检查源文件完整性（每个子 skill 的 `SKILL.md` 必须存在）
2. 在 `~/.claude/skills/`（或 `~/.codex/skills/`）下为每个子 skill 创建 symlink 指向 `cheat-on-content/skills/<name>/`
3. 同时把根目录 `SKILL.md` 软链接为 `cheat-on-content/` skill（总路由入口）
4. 检测冲突：已有同名 skill → 提示覆盖

**安装参数**：
- `--codex`：装到 Codex 的技能目录
- `--all`：两边都装
- `--copy`：复制模式而不是 symlink（冻结版本，git pull 不会自动更新）
- `--reinstall-hooks <project-dir>`：只重写某个用户项目的 hook 脚本

### 5.2 首次使用（用户视角）

1. 新建一个目录放你的内容项目：
   ```bash
   mkdir ~/my-channel && cd ~/my-channel
   ```

2. 在 Claude Code 中打开这个目录，对 AI 说：
   ```
   初始化 cheat-on-content
   ```

3. 回答 5-6 个 onboarding 问题（内容形态、典型时长、发布频率、数据回收方式、装不装 hook）。

4. **强烈建议**跑 `cheat-learn-from` 导入对标账号——否则前 5 篇预测精度在占星级别。

5. 完成后目录结构：
   ```
   my-channel/
   ├── .cheat-state.json         # 状态机（Single Source of Truth）
   ├── .cheat-cache/             # 使用记录 + 去重缓存
   ├── .claude/settings.json     # hook 配置（安装了 prediction-immutability + session-start）
   ├── rubric_notes.md           # 当前评分公式 + 维度定义（v0 等权占位）
   ├── rubric-memo.md            # 每次 bump 的证据档案（blind channel 禁读）
   ├── script_patterns.md        # 你积累的写作 pattern
   ├── audience.md               # 受众画像（空骨架）
   ├── WORKFLOW.md               # 工作流说明
   ├── STATUS.md                 # 状态看板（cheat-status 维护）
   ├── candidates.md             # 选题池
   ├── scripts/                  # 草稿目录
   ├── predictions/              # immutable 预测日志
   ├── videos/                   # 已拍内容目录（拍摄时才建）
   └── samples/                  # 对标样本（cheat-learn-from 导入时建）
   ```

### 5.3 日常使用（标准闭环）

```
第 1 步：选题 / 写稿
  说 "找选题"（cheat-seed）
  → 跟 AI 讨论你的经历 / 话题
  → 得到 scripts/<id>.md（段落版 draft）
  → 你自己改写 draft 成你的声音

第 2 步：打分（可选轻量检查）
  说 "打分这篇 scripts/<id>.md"（cheat-score）
  → 快速看 7 维分，不写预测日志

第 3 步：正式预测 ⭐
  说 "启动预测 scripts/<id>.md"（cheat-predict）
  → AI 先走 blind check：这条稿子你发布过吗？看过数据吗？
  → Channel B sub-agent 读 script + rubric_notes 打分
  → 主 Claude 做锚点对比 + bucket + 概率 + 反事实
  → 写 predictions/<id>.md（hook 会保护这个文件的预测段不可编辑）

第 4 步：拍了
  说 "拍了 scripts/<id>.md"（cheat-shoot）
  → 建 videos/<id>/ 目录，buffer+1

第 5 步：发布了
  说 "已发布 https://..."（cheat-publish）
  → buffer-1，登记到待复盘清单

第 6 步：T+3 天复盘
  说 "复盘 videos/<id>/"（cheat-retro）
  → 粘数据或 adapter 自动抓
  → 对比预测 vs 实际，写复盘段
  → rubric_notes.md 追加新观察
  → calibration_samples +1

第 7 步（循环）：升级 rubric
  连续 3 次同向偏差 / 校准样本 5+ / 观察成熟
  → 说 "升级 rubric"（cheat-bump）
  → 5 步流程 + 跨模型审核 + cleanup
  → 新 rubric 生效，后续预测按新公式打分
```

### 5.4 卸载

```bash
cd cheat-on-content
bash uninstall.sh              # 仅移除 ~/.claude/skills/ 下的 symlink
                              # 你的内容项目（my-channel/）完全不动
```

加 `--codex` 卸载 Codex 端，加 `--all` 两边都清。

### 5.5 版本升级

```bash
cd cheat-on-content
git pull
# symlink 模式：立即生效，无需重装
# copy 模式：需要 bash install.sh --copy 重新复制
```

如果 CHANGELOG 标了 BREAKING（如 schema 升级），在你的内容项目里说：
```
迁移
```
让 `cheat-migrate` 升级 `.cheat-state.json` 的版本。

---

## 6. 关键设计决策与 Trade-offs

### 6.1 为什么用"自然语言 SKILL.md"而不是传统代码

**本质**：这个系统的"逻辑"不是 if-else 而是 LLM 解释执行的详细指令。

**优势**：
- 创作者本身就能读/改 rubric 的权重定义——不需要编程能力
- 所有规则透明可审计（你可以直接打开 `bump-validation-protocol.md` 看"为什么这次 bump 被拒"）
- 新内容形态（podcast / 公众号）只需加 `starter-rubrics/<form>.md` 和一个 adapter——不需改核心逻辑

**代价**：
- "执行可靠性"依赖 LLM 对指令的遵循度。解决办法：把不可妥协的三条原则下沉到 **hook 层**（prediction immutability 是 bash 脚本强制的，不是靠 LLM 自觉）
- "确定性算法"（如 diff_pct、buffer 计算）单独抽成 `tools/` 下的 Python 脚本——让需要确定性的部分真正确定

### 6.2 三通道模型的不可替代性

| 通道 | 为什么需要 | 去掉会怎样 |
|---|---|---|
| A 主对话 | 用户交互不可少 | 没系统 |
| B blind sub-agent | 主 Claude 天然接触过用户对话、预测历史、发布数据——打分时带"事后诸葛亮"污染 | rank correlation 看起来很高但可能是过拟合；bump 后新公式可能不准 |
| C 跨模型审核 | 同一模型（Claude）做判断 + 做验证 = 同一训练先验 → 可能在同一处盲区 | 极端情况会"全体一致通过一个错结论" |

**已知局限**：Channel B 仍是 Claude 模型（RLHF priors 共享）——不完全独立。这是当前架构的诚实标注（见 cheat-score-blind SKILL.md 的 Known limitations 段）。

### 6.3 rubric_notes.md vs rubric-memo.md 拆分（v1.4 关键修复）

**问题**：v1.3 及之前，bump 的证据数据（含真实视频播放量、评论摘要）写进 `rubric_notes.md`。但 `rubric_notes.md` 是 Channel B（cheat-score-blind）的白名单文件 → sub-agent 通过白名单读到了不该读的真实数据 → 盲打分变成"看过实绩的事后合理化"。实测 5 条已发视频里 2 条出现 contamination signal。

**修复**：
- `rubric_notes.md`（白名单文件）：**只放通用语言内容**——公式、维度定义、bucket 边界、不含真实视频名或播放数
- `rubric-memo.md`（**新增**，在白名单外）：bump Memo 全文写这里——含真实样本名、实绩数据、派生证据；cheat-score-blind 硬拒绝读
- **grep 自检**：cheat-bump Phase 5 写完 rubric_notes.md 后跑 `grep -E '\d+\s*[wWmMkK万]|播放|实绩|实际'`，命中 → abort + 回滚

**对老用户**：需要跑 `/cheat-migrate`（拆分现有 rubric_notes.md 为两文件），否则 blind 打分持续标 warning。

### 6.4 cold-start 问题：为什么不藏着"不准"

**决策**：前 5 篇预测的 confidence header 标 **🔴 极低 / 🟠 低**，同时公式正常给数字——用户清楚地知道"这些数字仅供纪律训练"。

**替代方案**（被否决）：
- ❌ 前 5 篇不给数字（只给定性结论）→ 没有校准数据输入，系统永远卡在冷启动
- ❌ 用预置的"热门内容画像"直接给权重 → 相当于把别人的 rubric 套你的账号，前 10 篇的预测偏差会更大
- ❌ 让用户"等有数据了再用" → 工具没法用起来

**结果**：诚实标注置信度 + 强烈建议导对标账号（5-10 条样本立刻有 anchor）。

### 6.5 为什么 draft 必须是段落版不是字幕版（cheat-seed 双重防御）

**问题**：LLM 看到"视频脚本"四个字，训练先验会输出提词器短行（每句一行）。但 cheat-seed 的 draft 是给用户**改写**的散文稿——用户需要在里面加自己的语气和经历。字幕式排版让改写困难。

**双重防御**：
1. **生成时压先验**：Phase 4 模板里写 ❌/✅ 对照——生成时模型眼睛在具体示例上，先验被锚点压住
2. **落盘后确定性兜底**：Phase 4.5a 算 `avg_chars_per_line`，`< 15 且行数 ≥ 8` → 判定为字幕格式 → 自动重排为 3-6 段段落版。不靠模型自觉，靠 awk 判定

### 6.6 Observation Lifecycle 的"强制删除"设计

直觉上"保留历史记录才是科学方法"——但本系统的科学方法反而是：**rubric_notes.md 只保留当前有效规则**。

**原因**：
1. rubric_notes.md 是**工作台**不是档案——创作者每次打开它，应该 60 秒内理解"现在怎么打分"，不该阅读几 KB 的历史演化
2. **真正的档案在 git history**——版本控制负责历史，markdown 文件负责现在
3. 被 bump 吸收的观察（如"ER 权重应该更高"被正式吸收为 `ER × 2.0`）：保留它就是同一概念出现两次——读文件的人会困惑"这条观察还需要我记住吗？"

**代价**：你得定期看 rubric-memo.md 才知道"当初为什么升 v2"——这是故意的分工。

---

## 7. 常见故障排查

| 现象 | 原因 | 解决 |
|---|---|---|
| cheat-predict 提示"blind check 不通过" | 用户在对话里提到过该稿子的播放/点赞数据 | 改用 `_redo.md` 路径记 reconstructed retrospective；下次预测前先清空对话上下文再启动 |
| prediction 文件不小心手动改了预测段 | hook 理论上应该拦住；如果 hook 未装成功或手动绕过 → 下次 cheat-retro 检测到不一致 | 在复盘段追加 `"Integrity warning: 预测段被外部修改"` 标记；不计入校准池 bump |
| cheat-bump 报 "rubric_notes.md 含违禁 pattern" | Phase 5 grep 命中了视频名或真实数字 → 这是安全机制不是 bug | 检查错误输出提示的具体行，把含实绩的内容挪到 rubric-memo.md |
| cheat-status 一直 nag "上次预测没走 blind sub-agent" | 用户显式 `--skip-blind` 或 Phase 2.5 选 b（信主 Claude） | 下次正常调用 cheat-predict（走 sub-agent）时会自动清 `last_prediction_self_scored=false` |
| hook 未安装导致预测段能被手动编辑 | Claude Code 的 settings.json 未包含 hooks/pre-tool-use 配置 | 重新在项目目录跑 `bash <cheat-on-content>/install.sh --reinstall-hooks .` |
| .cheat-state.json 版本号过低 | git pull 拉了新版 skill 但没跑迁移 | 对 AI 说"迁移 cheat-on-content" 触发 cheat-migrate |
| cheat-shoot 莫名触发 v2 预测 | 用户对草稿做了重大口语化改写（内容没变但格式从段落转短行）→ line-level diff 被误判（仅 v1.3 及之前） | 更新到最新版（改用字符级 Levenshtein + normalize）|
| candidates.md 越来越长 / 重复 | 没跑 cleanup / 去重逻辑漏了 | 手动跑 `cheat-status` 查看冗余项；或手动清理 tier3 + rejected |

---

## 8. 扩展指南

### 8.1 新增内容形态（如 Podcast、小红书长文）

1. 写 `starter-rubrics/<form>.md`（定义维度 + 默认权重 + 起始 v0 等权版）
2. 可能需要一个新的 `adapters/perf-data/<platform>/`（抓该平台的真实数据）
3. 更新 `shared-references/data-source-routing.md` 的 content_form → adapter 路由表
4. 更新 `skills/cheat-init/SKILL.md` 的 Q1 选项映射（新增 content_form enum 值）
5. 跑几次验证 → 校准样本 ≥20 → 贡献回社区（可选）

### 8.2 新增热点源

1. 写 `adapters/trend-sources/<name>.md`——参考 aihot.md / trendradar-mcp.md 的格式约定：输出按 candidate-schema.md 归一化
2. 在 `data-source-routing.md` 加路由条目
3. 在 `cheat-init` Phase 3 的 `enabled_trend_sources` 里加新源名（或让用户手动选）
4. 在 `skills/cheat-trends/SKILL.md` 增加对新源的调用逻辑

### 8.3 修改协议（shared-references）

**警告**：修改任何 `shared-references/*.md` 会影响所有引用它的子 skill。特别危险的是 `blind-prediction-protocol.md`（原则 #1 的工程定义）和 `bump-validation-protocol.md`（原则 #2 的硬流程）。

**修改流程**：
1. 先改 protocol 文件
2. grep 所有引用它的 skill → 逐个检查是否需要同步调整
3. 加 migration 文件（如果改动影响 state schema 或旧的 predictions/ 目录结构）
4. 写 CHANGELOG
5. 考虑：这个改动属于 MINOR（加字段，老用户不跑 migrate 也能继续用）还是 MAJOR（删字段/改语义，必须 migrate）

### 8.4 新增子 skill

1. 建 `skills/<name>/SKILL.md`（参考其他 skill 的结构：Overview / Constants / Inputs / Workflow / Key Rules / Refusals / Integration）
2. 改 `SKILL.md`（根路由）的路由表加触发词
3. 改 `install.sh` / `uninstall.sh` 的 SUB_SKILLS 数组（如果需要被全局安装）
4. 改 `CHANGELOG.md` 标记新增

---

## 9. 术语表

| 术语 | 定义 |
|---|---|
| **rubric** | 评分公式 = N 个维度（各 0-5 分）× 各维度权重 ÷ 归一化常数 = composite 分 |
| **composite** | 综合分，范围 ~0-10，用来排序稿子的预期表现 |
| **bucket** | 表现分档（底部/基础盘/命中/爆款/现象级），从 baseline_plays × {0.3/1/3/10/30} 派生 |
| **blind prediction** | 没看过真实数据时写的预测；区别于 reconstructed retrospective（看过数据后写的回顾） |
| **immutable** | `predictions/*.md` 的 `## 预测 vN` 段写后不可改，由 hook 强制 |
| **calibration_samples** | `.cheat-state.json` 中已完成复盘的样本数——系统"见过多少真实数据" |
| **confidence** | 由 calibration_samples 派生的精度标签（🔴🟠🟡🟢🔵），不是主观判断 |
| **buffer_days** | 已拍未发的视频数 × 发布 cadence（天数），用来判断断更风险 |
| **cadence** | 目标发布频率（日更/隔日/周更/灵活），由 cheat-init 的 Q1.6 设置 |
| **cleanup pass** | rubric_notes.md 的定期瘦身——删被吸收/被推翻的观察 |
| **anchor / 锚点** | 历史已发样本，在预测时拿来做"这篇 vs 历史"的对比 |
| **v2 prediction** | 拍后改稿 ≥30% 时追加的第二段预测；v1 保留不改动 |
| **Channel A/B/C** | 三通道校准模型：A=主对话、B=盲打分 sub-agent、C=跨模型审核 |
| **Prediction Basis** | header 字段，值为 pre_shoot（标准盲预测）或 post_shoot_pre_publish（v2，拍后改稿但发布前仍盲） |
| **Reconstructed retrospective** | 看过真实数据后写的回顾分析——不计入校准池，不算预测 |
