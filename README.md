# X-Wiki

把 iPhone 语音备忘录持续转化为可追溯的 Markdown 知识库，转写在本机完成 · Turn iPhone Voice Memos into a traceable Markdown wiki, transcribed locally

[![Docs](https://img.shields.io/badge/docs-1998x--stack.github.io-blue)](https://1998x-stack.github.io/X-Wiki/)
[![Licence](https://img.shields.io/badge/licence-未声明-lightgrey)](#许可)

![X-Wiki](sites/assets/images/x-wiki-og.png)

> 一句话：iPhone 语音备忘录 → 本地转写 → 带证据链的 wiki；音频与转写缓存**永不离开本机**，公开仓库只含编译结果。

[在线 Demo（无需注册）](https://1998x-stack.github.io/X-Wiki/demo/) · [知识入口 index.md](index.md) · [产品文档](docs/product/README.md) · [PH/HN 用户研究](docs/product/research/PH-HN-2026.md) · [六阶段工程路线图](docs/product/stages/README.md)

## 快速开始

要求：Apple Silicon Mac、Python 3.10+（`pyproject.toml` 声明 `requires-python = ">=3.10"`）、`ffmpeg`、Git，以及已经配置好 `iagent/standard` 的 `pi`。

```bash
python3.12 -m venv .venv
.venv/bin/pip install -r scripts/requirements-dev.txt
.venv/bin/pip install -r sites/requirements-site.txt
cp .env.example .env          # 可选；默认已经是中文转写
.venv/bin/python scripts/doctor.py
.venv/bin/python scripts/process_voice_memos.py
.venv/bin/python scripts/install_launch_agent.py
```

配置、权限和移植说明见 [scripts/docs/configuration.md](scripts/docs/configuration.md)；自动运行、睡眠行为与故障恢复见 [scripts/docs/automation.md](scripts/docs/automation.md)。

## 为什么存在

语音备忘录的价值在"随手记"，但随手记的东西通常检索不到、也不敢公开。X-Wiki 把这条链路拆开：

- **转写在本机**：使用 Apple Silicon 上的本地 `mlx-whisper`，**不调用 OpenAI API**。
- **原始证据不可变**：转写写入 immutable raw Markdown；重复转写生成 revision 而**不覆盖旧证据**。
- **公开面最小化**：公开仓库与 GitHub Pages **只包含编译后的 `wiki/`**；音频、转写缓存、`raw/voice/` 和状态数据库留在本机。

## 它做什么

```text
iPhone Voice Memos -> iCloud -> Mac Voice Memos library
  -> MLX Whisper (local) -> immutable raw Markdown
  -> pi + iagent/standard + x-wiki-compiler skill
  -> compiled wiki -> GitHub Pages
```

- **转写 → 编译 → 发布**三段式，每段可单独跳过（`--skip-compile --skip-push`）。
- **隐私门可切换**：默认 `XWIKI_PIPELINE_MODE=legacy`；可切到 `review_first`，让内容先成为待审候选而不是直接发布。
- **可复核的部署**：Pages 部署后回读公开 `release-manifest.json`，比对完整文件清单、commit SHA 与摘要，一致后才产出部署回执。
- **导航不会漏页**：站点导航由 `scripts/mkdocs_nav.py` 从每个已发布页面生成，新编译的页面不会静默落在导航之外。
- **中断可恢复**：写回前先建 fsynced 事务日志（`.state/compile-transactions/`），下次扫描时恢复；冲突的手工改动不会被静默覆盖。

## 常用命令

```bash
# 只转写，不编译、不推送
.venv/bin/python scripts/process_voice_memos.py --skip-compile --skip-push

# 强制按当前模型重新转写；raw 会生成 revision，不覆盖旧证据
.venv/bin/python scripts/process_voice_memos.py --reprocess

# 移除后台任务
.venv/bin/python scripts/install_launch_agent.py --remove

# 质量检查与站点构建
.venv/bin/ruff check .
.venv/bin/pytest
.venv/bin/python scripts/evaluate_wiki.py
python scripts/wiki_lint.py --strict
.venv/bin/python scripts/prepare_site.py --strict
.venv/bin/mkdocs build --strict
```

## 目录结构

| 路径 | 是什么 |
|---|---|
| `scripts/` | 转写、编译、发布与校验脚本（含 `doctor.py`、`wiki_lint.py`、`mkdocs_nav.py`） |
| `wiki/` | 编译后的公开知识库 —— **Pages 的内容来源** |
| `raw/` | 原始证据（本机，不入公开面） |
| `sites/` | 站点构建与静态资源（hero 图位于 `sites/assets/images/`） |
| `docs/` | 产品、架构与路线图文档 |
| `src/`、`tests/` | `xwiki` Python 包与测试 |

## 设计与路线图

> 以下各节是**设计与实验记录**（原 README 内容，逐字保留）。它们记录的是设计意图与实现阶段，**不是已发布功能的宣称**——每节都标明了成熟度。

### Verified website deployment

After GitHub Pages deployment, the workflow reads back the public `release-manifest.json` over HTTPS and compares its full file manifest, commit SHA, and digest with the source commit. Only after a matching read-back is a deployment receipt uploaded as a workflow artifact. See `docs/architecture/deployment-verification.md`.

Site navigation is generated from every published `wiki/` page by `scripts/mkdocs_nav.py`; newly compiled pages therefore cannot silently remain outside navigation.

### Durable compilation recovery

Writeback now creates a fsynced transaction journal in `.state/compile-transactions/` before changing any live Wiki files. Interrupted attempts are recovered on the next scan, and divergent manual edits are never silently overwritten. See `docs/architecture/durable-compile.md`.

### UX-001 — The First 90 Seconds

Try the [no-signup browser demo](https://1998x-stack.github.io/X-Wiki/demo/): old idea → new note → connection → suggested revision → source evidence → approval/rejection (with undo/reset). This static story uses fictional source excerpts, runs no AI, asks for no microphone or account permissions, and makes no analytics requests. Approval affects only in-memory demo UI.

Review the [UX-001 acceptance contract](docs/product/PRD.md) and the [browser E2E suite](tests/e2e/ux-001.spec.cjs) before using this demo as a Product Hunt acquisition entry point.

### Product research & launch design (2026-11)

The [product documentation hub](docs/product/README.md) includes an evidence-linked review of Product Hunt reviews and Hacker News discussions, the proposed [PRD v2](docs/product/PRD-v2.md), the [Knowledge Review Workbench specification](docs/product/specs/Knowledge-Review-Workbench.md), and the [Product Hunt launch playbook](docs/product/launch/Product-Hunt-Playbook.md). These are design proposals, not shipped features. Today's `/demo/` uses fictional in-memory data; a production evidence-review workspace requires new implementation and independent real-user validation.

### File-level product engineering roadmap

The [six-stage implementation design](docs/product/stages/README.md) decomposes ARCH-00, UX-002/003/004/005 and REL-006 into 27 proposed reviewable PRs, including new and modified file paths, migration contracts, failure injection, privacy gates and independent acceptance tests. These are *design documents*, not claims that the production features have shipped.

### ARCH-00B — Private product storage (experimental)

The new `xwiki-knowledge` Python package contains a **separate**, private SQLite product store. It does not replace the existing `.state/ingest.sqlite` or the existing Voice Memos CLI. Run `pip install -e .` and inspect without writing new state:

```bash
python -m xwiki.infrastructure.sqlite.cli --import-legacy --dry-run
python -m xwiki.infrastructure.sqlite.cli --import-legacy
```

The import reads the legacy `recordings` database without altering it, keeps all rows and versions in the new private DB, and flags incompatible historical hashes. Converted Source records remain **queued**, not verified or published. No model inference, approval or Git publishing is performed. See the [ARCH-00B migration and recovery guide](docs/architecture/adr-00b-product-sqlite.md).

### ARCH-00C — Review-first privacy gate (experimental)

The existing CLI remains in `XWIKI_PIPELINE_MODE=legacy` by default for backward compatibility. In this legacy mode, the Wiki can still be changed and pushed automatically when `XWIKI_GIT_PUSH=true`. It is **not** private by default. To opt into the new, private candidate-first flow:

```bash
XWIKI_PIPELINE_MODE=review_first XWIKI_ALLOW_MODEL_EGRESS=false python scripts/process_voice_memos.py
```

With model egress disabled, the original source is still retained; `pi` is not invoked and the compile remains pending. When you explicitly allow your configured `pi` model provider, only a candidate is written to ignored `.state/review-candidates/` (the staging mechanism is **not** a network or OS sandbox). No public Wiki file or Git remote is changed by private approval.

For the full local candidate preview / separate approvals, see [Private/Public Boundary](docs/architecture/adr-00c-private-public-boundary.md). This phase implements an operator-confirmed, file-level bridge, **not** the future evidence-grounded user approval and identity system in UX-003.

### UX-002A — Reliable local import (initial implementation)

Install the Python package with `pip install -e .`. Without accounts, Git, Whisper or an LLM, import a user-chosen TXT/MD/M4A/MP3/WAV file:

```bash
xwiki-import import /path/to/a-real-note.md
xwiki-import verify <source_id_printed_by_import>
xwiki-import export <source_id_printed_by_import> /path/to/new-export.md
```

Commands write exact original bytes to `.state/source-store/sha256/` before recording `status=stored` in `.state/product.sqlite`. Repeated identical content is idempotent, independent of its original filename. A CLI response never includes the private original filesystem path or source text. Imported audio is **stored, not yet transcribed**; review and knowledge rewriting are out of scope. The existing Voice Memos CLI is not modified here. This remains an initial CLI, not yet a macOS application with drag-and-drop onboarding.

See [UX-002A verification and recovery](docs/product/stages/UX-002A-Implementation.md).

### UX-002B — Durable local audio transcription (experimental)

Once a real audio source is stored with `xwiki-import`, it can be queued for **local** MLX Whisper processing without publishing the audio or its text. Provide an already-installed local MLX model folder:

```bash
xwiki-import import /path/to/memo.wav
xwiki-jobs enqueue <source_id> --model-dir /path/to/local-model
xwiki-jobs run-once --model-dir /path/to/local-model
xwiki-jobs status <job_id>
xwiki-jobs export-transcript <job_id> /path/to/new-transcript.txt
```

Jobs persist in `.state/product.sqlite`; complete revision text is private in `.state/transcript-store/`. The native model is **not** downloaded by the job command; MLX Whisper needs an Apple Silicon Mac and a separate installation. There is no automated long-running scheduler, GUI or public upload. A synthetic macOS CI test does not replace a real-device inference check. [Implementation, safety limits and recovery guide](docs/product/stages/UX-002B-Implementation.md).

## 延伸阅读

- [PH/HN 用户研究](docs/product/research/PH-HN-2026.md) · [Product Hunt 发布手册](docs/product/launch/Product-Hunt-Playbook.md)
- [知识入口 index.md](index.md) · [公开页面](https://1998x-stack.github.io/X-Wiki/)
- [产品文档 hub](docs/product/README.md) · [PRD v2](docs/product/PRD-v2.md)
- [六阶段工程路线图](docs/product/stages/README.md)
- [配置](scripts/docs/configuration.md) · [自动化](scripts/docs/automation.md)
- [部署校验](docs/architecture/deployment-verification.md) · [持久化编译](docs/architecture/durable-compile.md)
- [私有/公开边界](docs/architecture/adr-00c-private-public-boundary.md) · [ARCH-00B 存储](docs/architecture/adr-00b-product-sqlite.md)

## 许可

本仓库**未包含 LICENSE 文件，也未声明许可证**。在明确选择许可证之前，默认保留全部权利；如需复用请联系仓库所有者。
