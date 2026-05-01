# AGENTS.md - Stock Analysis Dashboard

## 项目概述

一个股票投资组合 Dashboard Web App，用于展示仓位数据、实时行情、分析记录，并支持通过 OpenClaw 触发股票分析。

**这是一个 multi-agent team mode 测试项目**，使用 OpenCode + opencode-ensemble 进行团队协作开发。

## 项目结构

```
stock-analysis-dashboard/
├── backend/                # FastAPI 后端
│   ├── main.py             # FastAPI 入口
│   ├── models.py           # 数据模型（Pydantic）
│   ├── services.py         # 业务逻辑（yfinance, 分析触发）
│   └── requirements.txt    # Python 依赖
├── frontend/               # 前端（纯 HTML + JS）
│   ├── index.html          # Dashboard 主页
│   ├── detail.html         # 个股详情页
│   ├── app.js              # 主 JS 逻辑
│   └── style.css           # 样式
├── data/                   # 数据层
│   ├── positions.json      # 仓位数据（来自 trade_system.db）
│   └── dashboard.db        # Dashboard 本地 SQLite（缓存价格、分析状态）
├── scripts/                # 工具脚本
│   ├── sync_positions.py   # 从 trade_system.db 同步仓位
│   ├── fetch_prices.py     # 用 yfinance 拉实时价格
│   └── trigger_analysis.sh # OpenClaw 分析触发脚本
├── {TICKER}/               # 已有分析数据（从 stock-analysis repo 迁移）
│   ├── fundamental/        # 基本面分析
│   ├── technical/          # 技术面分析（缠论）
│   ├── macro/              # 宏观调研
│   ├── data/               # CSV 行情数据
│   ├── decisions.md        # 操作记录
│   ├── watchlist.md        # 关键价位跟踪
│   └── sources/            # 信息源追踪
├── AGENTS.md               # 本文件
├── PROJECT_PLAN.md         # 详细项目计划
├── opencode.json           # OpenCode + ensemble 配置
└── README.md               # 项目说明
```

## 技术栈

| 层 | 技术 | 理由 |
|---|------|------|
| 后端 | Python 3.13 + FastAPI + uvicorn | 轻量、快速 |
| 数据库 | SQLite | 单文件，无需部署 |
| 实时行情 | yfinance | 免费、无需 API key |
| 前端 | HTML + Chart.js + vanilla JS | 零构建工具 |
| 分析触发 | OpenClaw CLI | 已有基础设施 |
| Agent 框架 | OpenCode + opencode-ensemble | team mode 测试目标 |

## 数据源

### 仓位数据
- **来源**: `trade_system.db` positions 表
- **字段**: symbol, quantity, avg_cost, current_price, trend, pattern, notes, exchange, currency
- **当前仓位**: 23 个（含已清仓 9992）
- **市场**: US (SMART) + HK (SEHK)

### 分析数据
- **来源**: 本 repo `{TICKER}/` 目录
- **覆盖**: NVDA, AMD, GOOGL, INTC, BABA, TSLA, PDD, NIO, GOLD, OKLO, 02513
- **类型**: fundamental, technical (缠论), macro

### 实时行情
- **来源**: yfinance
- **刷新频率**: 每 5 分钟
- **覆盖**: 所有持仓美股 + 港股

## API 设计

### Portfolio
- `GET /api/portfolio` — 组合总览（总资产、总盈亏、按市场分组）
- `GET /api/portfolio/performance` — 历史表现

### Positions
- `GET /api/positions` — 所有活跃仓位列表
- `GET /api/positions/{symbol}` — 单个仓位详情 + 最新分析

### Analysis
- `GET /api/analysis/{symbol}` — 获取该股票的分析记录列表
- `POST /api/analysis/{symbol}/trigger` — 触发 OpenClaw 分析
- `GET /api/analysis/{symbol}/status` — 分析任务状态

### Market Data
- `GET /api/prices` — 所有持仓最新价格
- `GET /api/prices/{symbol}/history?period=6mo` — 历史价格

## 开发命令

```bash
# 后端
cd backend && pip install -r requirements.txt && uvicorn main:app --reload --port 8000

# 前端
# 直接浏览器打开 frontend/index.html，或通过 FastAPI static files

# 同步仓位数据
python scripts/sync_positions.py

# 拉取实时价格
python scripts/fetch_prices.py

# 触发分析（需要 OpenClaw 运行）
bash scripts/trigger_analysis.sh NVDA
```

## 已有分析数据

| 股票 | 基本面 | 技术面(缠论) | 宏观 | CSV数据 | Decisions | Watchlist |
|------|--------|-------------|------|---------|-----------|-----------|
| NVDA | ✅ | ✅ | ✅ | - | ✅ | ✅ |
| AMD | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| GOOGL | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| INTC | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| BABA | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| TSLA | ✅ | ✅ | ✅ | - | ✅ | ✅ |
| PDD | ✅ | ✅ | ✅ | - | ✅ | ✅ |
| NIO | ✅ | ✅ | - | - | ✅ | ✅ |
| GOLD | ✅ | ✅ | - | - | ✅ | ✅ |
| OKLO | ✅ | ✅ | ✅ | - | ✅ | ✅ |
| 02513 | ✅ | ✅ | ✅ | - | ✅ | ✅ |

## 注意事项

- 数据从 stock-analysis repo 原样迁移，保持文件结构不变
- Dashboard 后端读取 `data/positions.json` 和 `data/dashboard.db`，不直接访问 trade_system.db
- 港股代码在 yfinance 里需要加 `.HK` 后缀（如 2513 → 2513.HK）
- OpenClaw 分析触发需要本地 OpenClaw 环境运行
