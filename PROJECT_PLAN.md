# PROJECT_PLAN.md — Stock Analysis Dashboard

> Multi-Agent Team Mode 测试项目
> 创建日期: 2026-05-01
> 框架: OpenCode v1.14.31 + opencode-ensemble v0.13.1

---

## 一、项目目标

### 核心目标
构建一个 Web Dashboard，可视化展示投资组合的仓位、盈亏、分析记录，并支持一键触发 OpenClaw 进行股票深度分析。

### 团队测试目标
验证 OpenCode + opencode-ensemble 的 multi-agent team mode 在真实项目中的效果：
- Lead agent 自动拆分任务的能力
- 多个 build agent 并行开发的协调效率
- 共享任务板 + peer messaging 的实用性
- Worktree 隔离 + 自动 merge 的可靠性

---

## 二、功能需求

### P0 — 必须完成
1. **Portfolio Overview 页面**
   - 总资产、总成本、总盈亏（金额 + 百分比）
   - 按市场分组（US / HK）
   - 仓位分配饼图（Chart.js）

2. **Positions 列表**
   - 所有活跃仓位的卡片/表格
   - 每个仓位显示：股票名、数量、成本、现价、盈亏%、趋势标签
   - 颜色编码：绿色盈利、红色亏损

3. **实时价格刷新**
   - 后端定时用 yfinance 拉价格
   - 前端每 30 秒轮询更新

4. **个股详情页**
   - 点击某个仓位 → 进入详情
   - 显示该股票的已有分析记录（fundamental/technical/macro 列表）
   - 价格走势图（6个月日线）

### P1 — 应该完成
5. **触发分析按钮**
   - 每个股票卡片上有 "分析" 按钮
   - 点击 → 调后端 API → 执行 `openclaw` CLI → 触发 stock-analyzer skill
   - 显示分析状态（进行中 / 完成）

6. **分析结果展示**
   - 读取 `{TICKER}/` 目录下的 markdown 文件
   - 在详情页渲染最近的 fundamental / technical 分析摘要

### P2 — 锦上添花
7. **Watchlist 页面** — 所有股票的关键价位汇总
8. **盈亏趋势图** — 历史净值曲线
9. **信号提醒** — 当价格触及 watchlist 关键价位时高亮

---

## 三、团队编排方案

### Agent 分工

```
George (人类 PM)
  └── Lead Agent (OpenCode)
        ├── Alice (Backend Agent)   — 并行
        │     ├── FastAPI 项目骨架
        │     ├── /api/portfolio endpoint
        │     ├── /api/positions endpoint
        │     ├── /api/positions/{symbol} endpoint
        │     ├── yfinance 价格服务
        │     └── /api/analysis/{symbol}/trigger endpoint
        │
        ├── Bob (Frontend Agent)    — 并行（与 Alice 同时）
        │     ├── HTML 骨架 + CSS
        │     ├── Portfolio overview 页面
        │     ├── Positions 卡片组件
        │     ├── Chart.js 饼图 + 走势图
        │     └── 个股详情页
        │
        └── Carol (Integration Agent) — 等 Alice + Bob 完成
              ├── OpenClaw trigger 脚本
              ├── 分析状态轮询
              ├── Markdown 分析内容渲染
              └── E2E 联调
```

### 任务依赖

```
Alice (backend)  ──────┐
                       ├──→ Carol (integration)
Bob (frontend)   ──────┘
```

Alice 和 Bob **并行无依赖**，Carol 等两者都完成后开始集成。

### 预计 Agent 调用次数
- Lead: 1 次持续协调
- Alice: ~10-15 tool calls（创建文件、写代码、测试）
- Bob: ~10-15 tool calls
- Carol: ~8-12 tool calls

---

## 四、数据设计

### positions.json（已导出）
```json
[{
  "symbol": "NVDA",
  "name": null,
  "quantity": 380,
  "avg_cost": 177.62,
  "current_price": null,
  "trend": "盘整",
  "trend_value": 5.0,
  "pattern": "平台整理，等待突破",
  "notes": null,
  "exchange": "SMART",
  "currency": "USD"
}]
```

### dashboard.db（新建）
```sql
-- 价格缓存
CREATE TABLE price_cache (
  symbol TEXT PRIMARY KEY,
  price REAL,
  change_pct REAL,
  updated_at TIMESTAMP
);

-- 分析任务状态
CREATE TABLE analysis_tasks (
  id INTEGER PRIMARY KEY,
  symbol TEXT,
  status TEXT CHECK(status IN ('pending','running','completed','failed')),
  triggered_at TIMESTAMP,
  completed_at TIMESTAMP,
  result_path TEXT
);
```

---

## 五、文件结构（详细）

```
backend/
├── main.py              # FastAPI app + static files mount
├── models.py            # Position, Portfolio, AnalysisTask Pydantic models
├── services.py          # PriceService (yfinance), AnalysisService (OpenClaw trigger)
├── database.py          # SQLite connection + init tables
└── requirements.txt     # fastapi, uvicorn, yfinance

frontend/
├── index.html           # Dashboard 主页（overview + positions grid）
├── detail.html          # 个股详情页
├── app.js               # API calls, Chart.js 初始化, DOM 操作
└── style.css            # 深色主题（终端感）或浅色商务风

scripts/
├── sync_positions.py    # 从 trade_system.db → data/positions.json
├── fetch_prices.py      # yfinance 批量拉价格 → data/dashboard.db
└── trigger_analysis.sh  # openclaw CLI wrapper

data/
├── positions.json       # 静态仓位快照
└── dashboard.db         # 运行时数据库（gitignore）
```

---

## 六、技术细节

### yfinance 港股处理
- 2513 → `2513.HK`
- 返回价格是 HKD，需要在 UI 标注币种
- 港股交易时间：9:30-16:00 HKT = 前一天 18:30 - 次日 01:00 PDT

### OpenClaw 分析触发
```bash
# trigger_analysis.sh 的核心逻辑
openclaw prompt "分析一下 $SYMBOL 的最新情况，用 stock-analyzer skill 存档"
```

### 静态文件服务
FastAPI 同时 serve 前端：
```python
app.mount("/", StaticFiles(directory="frontend", html=True))
```

---

## 七、验收标准

### 功能验收
- [ ] 打开 `http://localhost:8000` 看到 Dashboard
- [ ] Portfolio overview 正确显示总资产和盈亏
- [ ] 所有 22 个活跃仓位正确展示
- [ ] 实时价格通过 yfinance 获取并定时刷新
- [ ] 点击个股进入详情页，能看到已有分析记录
- [ ] "触发分析" 按钮能调 OpenClaw（至少打印命令）

### Team Mode 验收
- [ ] Lead 成功拆分为 3 个 teammate
- [ ] Alice 和 Bob 在独立 worktree 并行工作
- [ ] 任务板正确跟踪状态
- [ ] Carol 在 Alice + Bob 完成后自动启动
- [ ] 最终 merge 无冲突
- [ ] Dashboard 在 localhost:4747 可见

---

## 八、风险与缓解

| 风险 | 概率 | 缓解 |
|------|------|------|
| ensemble 插件在 `opencode run` CLI 模式下不触发 | 中 | 测试后确认，不行就切 TUI 模式 |
| DeepSeek 模型不理解 team tools | 中 | 换 Claude/GPT 测试 |
| yfinance 港股数据延迟 | 低 | 标注"延迟数据" |
| 多 agent 同时改同一个文件冲突 | 低 | ensemble 的 worktree 隔离应该能解决 |

---

## 九、执行步骤

### Step 1: 环境验证（5 min）
- [ ] `opencode run` 能读 AGENTS.md
- [ ] ensemble 插件加载成功
- [ ] `team_create` tool 可用

### Step 2: 启动 Team（10 min）
- [ ] 给 Lead 下发完整任务描述
- [ ] 确认 Lead 自动拆分了 Alice/Bob/Carol
- [ ] Dashboard 可见

### Step 3: 并行开发（20-30 min）
- [ ] 监控 Alice (backend) 进度
- [ ] 监控 Bob (frontend) 进度
- [ ] 检查 worktree 隔离

### Step 4: 集成 + 验收（15 min）
- [ ] Carol 完成 E2E 联调
- [ ] Merge 到主分支
- [ ] 手动验收所有功能

### Step 5: 复盘（10 min）
- [ ] team mode 效果评估
- [ ] 记录问题和改进点
