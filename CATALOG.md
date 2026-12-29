# Global Repository Catalog (AI Agent Entrypoint)

This index maps all public repositories under `zitao4588-create` so any LLM or coding agent (Gemini App, ChatGPT, Codex, Claude, Antigravity) can locate source entrypoints in one hop.

## 1. Production Mini Programs & Web Apps

### `zitao4588-create/fridge-app`
- **URL**: https://github.com/zitao4588-create/fridge-app
- **Domain**: Household fridge inventory, 6-zone storage, expiry reminders, family sharing.
- **Architecture (`main` v2.3+)**: Native WeChat Mini Program (`miniprogramRoot: "./"`) + zero-dependency Node.js >= 22 backend (`backend/server.cjs`, `backend/sqlite-store.cjs`).
- **Key Files**: `README.md`, `package.json`, `app.json`, `backend/server.cjs`, `scripts/verify-release.js`.

### `zitao4588-create/health-bank`
- **URL**: https://github.com/zitao4588-create/health-bank
- **Domain**: Weekly milk-tea quota & reward ticket WeChat Mini Program (`奶茶管理计划`).
- **Architecture**: Native Mini Program + TypeScript + TDesign + Vitest (`tests/`).
- **Key Files**: `README.md`, `package.json`, `miniprogram/`, `.github/workflows/ci.yml`.

### `zitao4588-create/industry-research-production-table`
- **URL**: https://github.com/zitao4588-create/industry-research-production-table
- **Domain**: Industry Research OS — planner, public-web evidence collector, verification, and report studio.
- **Architecture**: pnpm workspace (`packages/industry-research`, `apps/studio`, `scripts/`).
- **Key Files**: `README.md`, `overview.md`, `package.json`, `packages/industry-research/`.

### `zitao4588-create/opportunity-coordinate`
- **URL**: https://github.com/zitao4588-create/opportunity-coordinate
- **Domain**: 机会坐标 — AI monetization & verified remote freelance navigation directory with tiered automated health checks.
- **Architecture**: Vinext / Next.js + Vite + Cloudflare Workers + GitHub Actions tiered patrol.
- **Key Files**: `README.md`, `DESIGN.md`, `DEPLOYMENT_RUNBOOK.md`, `MONITORING_RUNBOOK.md`, `app/`, `lib/`, `scripts/`.

### `zitao4588-create/drive-migration-info`
- **URL** https://github.com/zitao4588-create/drive-migration-info
- **Domain** Public overview and privacy notice for Drive Migration.
- **Key files** `index.html`, `privacy.html`, `style.css`.

## 2. Agent Skills & Workflows

### `zitao4588-create/goal-task-prompt`
- **URL**: https://github.com/zitao4588-create/goal-task-prompt
- **Domain**: Agent skill turning ambiguous tasks into verifiable `/goal` prompts, Loop Cards, and multi-agent plans.
- **Key Files**: `README.md`, `README.zh-CN.md`, `skill/goal-task-prompt/SKILL.md`, `scripts/`, `.github/workflows/validate.yml`.

### `zitao4588-create/geo-lab`
- **URL**: https://github.com/zitao4588-create/geo-lab
- **Domain**: Generative Engine Optimization (GEO) diagnosis workflows, templates, and H5 audit app.
- **Key Files**: `README.md`, `apps/ai-exposure-check-h5/`, `workflows/`, `templates/`.

### `zitao4588-create/wechat-ai-memory`
- **URL**: https://github.com/zitao4588-create/wechat-ai-memory
- **Domain**: Read-only macOS WeChat 4.x personal AI memory base (inline voice transcription via transient Metal `whisper.cpp` with 0 MB idle RAM, Apple Vision OCR, PDF/Office excerpts, transfers & merged forwards) synced to local Obsidian/WebDAV or Google Drive for local Agents, ChatGPT Dot & Gemini.
- **Key Files**: `README.md`, `docs/SOP.md`, `docs/ARCHITECTURE.md`, `src/wechat_ai_memory/`, `prompts/`, `colab/`, `tests/test_self_test.py`.

## 3. Interactive Games & Prototypes

### `zitao4588-create/monday-survival`
- **URL**: https://github.com/zitao4588-create/monday-survival
- **Domain**: 5-round workplace resource-management H5 game.
- **Key Files**: `README.md`, `package.json`, `src/`, `vite.config.ts`.

### `zitao4588-create/wardrobe-ios-app`
- **URL**: https://github.com/zitao4588-create/wardrobe-ios-app
- **Domain**: Expo + React Native + TypeScript iOS wardrobe prototype.
- **Key Files**: `README.md`, `package.json`, `app/`, `src/`.

### `zitao4588-create/astra-code-cinema`
- **URL**: https://github.com/zitao4588-create/astra-code-cinema
- **Domain**: Pure-code 4K 3D & CUDA cinema built with GPT-6.3 Astra (zero generative video AI) for YC × OpenAI "12 Days of Astra" — includes `rocket-nozzle-3d/` (Blender 5.2 Cycles OptiX + 4 CUDA C++ kernels) and `ink-and-sand-cuda/` (single 901-line CUDA C++ 16-bit RGB kernel + decoupled Python subjects).
- **Key Files**: `README.md`, `rocket-nozzle-3d/README.md`, `rocket-nozzle-3d/PROMPTS.md`, `ink-and-sand-cuda/README.md`, `ink-and-sand-cuda/PROMPTS.md`.
