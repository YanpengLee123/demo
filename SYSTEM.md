# Research OS - 系统规范

> Research OS 第二阶段：WorkBuddy 接入现有科研管理系统

---

## 1. 系统架构总览

```
┌─────────────────────────────────────────────────────────────┐
│                      WorkBuddy（AI 助手层）                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │ Notion MCP   │  │ Zotero CLI   │  │ 博士进度后端  │       │
│  │ (远程 HTTP)  │  │ (本地 API)   │  │ (FastAPI)    │       │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘       │
│         │                 │                 │                │
│         ▼                 ▼                 ▼                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Research OS 集成层                       │   │
│  │  • 只读查询优先  • 写入需显式授权  • 凭证隔离          │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
         │                 │                 │
         ▼                 ▼                 ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│   Notion 工作区  │ │  Zotero 本地库   │ │ 博士进度指南    │
│  • 文献阅读库    │ │  • 文献管理     │ │  • 章节/里程碑  │
│  • 文献性能库    │ │  • PDF 存储     │ │  • 成果记录     │
│  • 论文管理页面  │ │  • 标签/集合    │ │  • 检查清单     │
│  • 人生旅程页面  │ │                │ │                │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

---

## 2. 核心数据源

| 数据源 | 类型 | 接入方式 | 当前状态 | 主备关系 |
|--------|------|----------|----------|----------|
| Notion 工作区 | 云端 | Notion MCP (HTTP) | ✅ 已连接 | 主数据源 |
| Zotero 本地库 | 本地 | zotero.mjs (23119) | ✅ 已连接 | 辅数据源 |
| 博士进度指南 | 本地 | FastAPI (8765) | ⚠️ 在线但数据为空 | 可选缓存 |

---

## 3. 接入配置

### 3.1 WorkBuddy MCP 配置

**文件路径**：`C:\Users\HP\.workbuddy\mcp.json`

**内容**：
```json
{
  "mcpServers": {
    "notion": {
      "type": "http",
      "url": "https://mcp.notion.com/mcp"
    }
  }
}
```

**说明**：
- 不包含任何访问凭证
- OAuth 授权通过 WorkBuddy 连接器管理
- 如需要求重连，使用 WorkBuddy 连接器页面的重新授权功能

### 3.2 Zotero 本地 API

**通信地址**：`http://127.0.0.1:23119/api/`

**前置条件**：
- Zotero 桌面端已启动
- Settings → Advanced → 已勾选 "Allow other applications on this computer to communicate with Zotero"

**工具路径**：`C:\Users\HP\.workbuddy\skills\academic-assistant\scripts\zotero.mjs`

### 3.3 博士进度指南后端

**服务地址**：`http://127.0.0.1:8765`

**健康检查**：`GET /api/dashboard`

**数据接口**：
- `GET /api/progress/chapters` - 论文章节
- `GET /api/progress/milestones` - 里程碑
- `GET /api/progress/achievements` - 成果
- `GET /api/progress/checklist` - 检查清单

---

## 4. 安全边界

| 检查项 | 规则 | 当前状态 |
|--------|------|----------|
| Notion 写入 | 阶段 B 及之前禁用；阶段 C 根据用户明确授权开放 | 🔒 禁用 |
| Zotero 写入 | 完全禁用；`ZOTERO_ENABLE_WRITE=1` 未设置 | 🔒 禁用 |
| 凭证管理 | `mcp.json` 不存储 token；敏感配置仅存在于用户 `.env` | ✅ 合规 |
| 数据目录 | 仅读取 `C:\Users\HP\Documents\ChatGPT\notion-科研` 及 Zotero 存储目录 | ✅ 只读 |
| SQLite 直读 | 禁止直接读取 Zotero SQLite | ✅ 合规 |
| 外部发送 | 邮件/消息等外部动作需用户显式确认 | ✅ 合规 |

---

## 5. 故障恢复

| 故障场景 | 恢复策略 |
|----------|----------|
| Notion MCP 连接失败 | 检查 WorkBuddy 连接器状态；如凭证过期，使用 reconnect_plugin 重连 |
| Zotero 本地 API 拒绝连接 | 确认 Zotero 已启动且本地 API 已启用 |
| 博士进度后端无响应 | 检查进程是否运行；如数据为空，以 Notion 为主数据源 |
| 数据不一致 | 以 Notion 为准；Zotero 为文献原文备份 |

---

## 6. 版本记录

- v1.0 (2026-12-07)：初始接入，完成阶段 A/B 验证
- v1.1 (2026-12-08)：补充独立运行验证，关闭后端后 Notion MCP 正常
