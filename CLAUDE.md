# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System Demo - Full-stack application with Vue 3 frontend, Python FastAPI backend, and in-memory mock data (no database).

## Critical Tool Usage Rules

### Subagents
- **vue-expert**: **MANDATORY** for any `.vue` file creation or significant modification
- **code-reviewer**: After writing significant code
- **Explore**: For codebase exploration or pattern searches
- **general-purpose**: Complex multi-step tasks

### Skills
- **backend-api-test**: When writing or modifying tests in `tests/backend/`

### MCP Tools
- **ALWAYS use `mcp__github__*`** for all GitHub operations (exception: local branches use `git checkout -b`)
- **ALWAYS use `mcp__playwright__*`** for browser testing against `http://localhost:3000` (frontend) and `http://localhost:8001` (API)

## Stack
- **Frontend**: Vue 3 + Composition API + Vite (port 3000)
- **Backend**: Python FastAPI (port 8001)
- **Data**: JSON files in `server/data/` loaded at startup via `server/mock_data.py` (no persistence)

## Commands

```bash
# Backend
cd server && uv run python main.py

# Frontend
cd client && npm install && npm run dev

# Frontend build
cd client && npm run build

# Backend tests (all)
cd tests && uv run pytest backend/ -v

# Backend tests (single file)
cd tests && uv run pytest backend/test_orders.py -v

# Backend tests (single test)
cd tests && uv run pytest backend/test_orders.py::test_filter_by_warehouse -v

# With coverage
cd tests && uv run pytest backend/ --cov=../server
```

## Architecture

### Data Flow
Vue filter state (composables) → `client/src/api.js` (Axios) → FastAPI query params → In-memory Python filtering → Pydantic validation → Computed properties in Vue

### Filter System
4 global filters live in `client/src/composables/useFilters.js` as module-level refs (shared singleton state): **Time Period** (month `2025-01` or quarter `Q1-2025`), **Warehouse**, **Category**, **Order Status**. All views watch these filters and reload data. The `FilterBar.vue` component handles UI.

### Frontend Structure
- `client/src/views/` — Page components (Dashboard, Inventory, Orders, Demand, Spending, Reports, Backlog)
- `client/src/components/` — Reusable modals and UI (FilterBar, detail modals, ProfileMenu)
- `client/src/composables/` — `useFilters.js` (global filter state), `useAuth.js`, `useI18n.js`
- `client/src/locales/` — i18n translation files
- `client/src/api.js` — All API calls centralized here; add params as `URLSearchParams`
- `client/src/main.js` — Vue app entry + Vue Router config
- `client/src/App.vue` — Root layout + global CSS/design tokens

### Backend Structure
- `server/main.py` — All FastAPI endpoints + Pydantic models in one file
- `server/mock_data.py` — Loads JSON into module-level globals at startup
- `server/data/*.json` — Source of truth; restart server to pick up changes
- `server/generate_data.py` — Script to regenerate mock data files

### Reactivity Pattern
Store raw API responses in `ref()` (`allOrders`, `inventoryItems`). Derive display data in `computed()`. Never put computed results into refs.

## API Endpoints
- `GET /api/inventory` — Filters: `warehouse`, `category`
- `GET /api/orders` — Filters: `warehouse`, `category`, `status`, `month`
- `GET /api/dashboard/summary` — All filters
- `GET /api/demand`, `GET /api/backlog` — No filters
- `GET /api/spending/summary|monthly|categories|transactions`
- `GET /api/reports/quarterly|monthly-trends`

## General Guidelines
- Always document non-obvious logic changes with comments

## Key Constraints
1. `v-for` keys must be unique domain IDs (`sku`, `month`, `id`) — never array index
2. Validate dates before `.getMonth()` calls
3. Update Pydantic models whenever JSON data structure changes
4. Inventory endpoints don't support `month` filter (no time dimension on inventory)
5. Revenue goals: $800K/month (single month), $9.6M YTD (all months selected)
6. Time period filter accepts both `YYYY-MM` (month) and `Q1-2025` (quarter) formats

## Design System
- Colors: Slate/gray palette (`#0f172a`, `#64748b`, `#e2e8f0`)
- Status colors: green/blue/yellow/red
- Charts: Custom SVG only (no chart libraries)
- Layouts: CSS Grid
- No emojis in UI
