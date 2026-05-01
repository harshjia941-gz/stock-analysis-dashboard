# Stock Analysis Dashboard

可视化投资组合 Dashboard — 仓位展示、实时行情、分析触发。

## 快速开始

```bash
# 安装依赖
cd backend && pip install -r requirements.txt

# 启动
uvicorn main:app --reload --port 8000

# 打开浏览器
open http://localhost:8000
```

## 数据

- **仓位数据**: `data/positions.json`（从 trade_system.db 导出）
- **已有分析**: `{TICKER}/` 目录（从 stock-analysis repo 迁移）
- **实时行情**: yfinance 自动拉取

## Multi-Agent 开发

本项目使用 OpenCode + opencode-ensemble 进行团队协作开发。详见 [PROJECT_PLAN.md](./PROJECT_PLAN.md)。

## 目录结构

```
├── backend/        # FastAPI 后端
├── frontend/       # HTML + Chart.js 前端
├── data/           # 仓位数据 + 运行时 DB
├── scripts/        # 工具脚本
├── {TICKER}/       # 已有分析记录
├── AGENTS.md       # Agent 项目上下文
├── PROJECT_PLAN.md # 详细开发计划
└── opencode.json   # OpenCode 配置
```
