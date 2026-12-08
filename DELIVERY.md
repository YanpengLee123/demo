# Research OS 第二阶段交付档案

> 项目名称：Research OS 第二阶段 —— WorkBuddy 接入现有科研管理系统  
> 交付日期：2026-12-08  
> 交付状态：已完成并通过验证  
> 维护人：Research OS 第二阶段实施  

---

## 1. 项目概述

### 1.1 背景

博士科研管理系统已通过 Phase 5 验收并归档。Research OS 第二阶段的核心目标是将 WorkBuddy 接入现有科研管理系统，作为 AI 辅助科研入口，同时满足以下约束：

- 复用现有 Notion 与 Zotero 体系
- 不重建数据库
- 不新增科研 Skills
- 不破坏已验收的博士进度指南
- 先只读调查与方案设计，确认后再实施

### 1.2 目标达成情况

| 目标 | 状态 | 说明 |
|------|------|------|
| 接入 Notion MCP | ✅ 已完成 | 通过 WorkBuddy 用户级 MCP 配置接入官方远程 MCP |
| 接入 Zotero 本地 API | ✅ 已完成 | 复用 `academic-assistant` 的 `zotero.mjs` |
| 只读验证 | ✅ 已完成 | 阶段 A 完成全部只读验证 |
| 真实科研场景验证 | ✅ 已完成 | 阶段 B 完成跨平台验证 |
| 系统维护规范 | ✅ 已完成 | 阶段 C 完成规范文档与 Git 管理 |
| 安全边界 | ✅ 已满足 | Zotero 写入禁用；Notion 写入仅本次最小化授权 |
| 独立运行 | ✅ 已验证 | 关闭后端后 Notion MCP 仍可正常运行 |

---

## 2. 交付物清单

### 2.1 文档交付物

| 文件名 | 用途 | 位置 |
|--------|------|------|
| `SYSTEM.md` | 系统架构、接入配置、安全边界、故障恢复 | 项目根目录 |
| `AGENTS.md` | Agent 行为规范、数据源操作规则、安全规范 | 项目根目录 |
| `SKILL-REGISTRY.md` | 激活的 Skills、依赖关系、维护日志 | 项目根目录 |
| `NOTION-SCHEMA.md` | Notion 数据库 schema、字段映射、查询规范 | 项目根目录 |
| `CHANGELOG.md` | 变更日志、版本记录 | 项目根目录 |
| `GIT-PLAN.md` | Git 管理方案、分支策略、提交规范 | 项目根目录 |
| `research-os-phase-b-report.md` | 阶段 B 跨平台科研场景验证报告 | 项目根目录 |
| `notion-import-niti-papers.md` | NiTiV 文献补录字段清单 | 项目根目录 |

### 2.2 代码/配置交付物

| 交付物 | 说明 | 位置 |
|--------|------|------|
| Git 仓库 | 已初始化并推送至远端 | `https://github.com/YanpengLee123/demo.git` |
| MCP 配置 | WorkBuddy 用户级 Notion MCP 配置 | `C:\Users\HP\.workbuddy\mcp.json` |
| 初始提交 | `8f0cb0b` | master 分支 |

### 2.3 数据交付物

| 交付物 | 状态 | 说明 |
|--------|------|------|
| Notion `文献阅读` 库 | ✅ 已补录 2 条 | LiEnhancedstrengthdamping2025、KokEffectsheattreatment2020 |
| Zotero 本地库 | ✅ 已接入 | 2 篇 NiTiV 文献，可通过 `zotero.mjs` 读取 |
| 博士进度指南后端 | ⏸️ 已关闭 | 数据为空，不影响 Notion 主数据源 |

---

## 3. 系统架构

### 3.1 架构总览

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

### 3.2 核心数据源

| 数据源 | 类型 | 接入方式 | 当前状态 | 主备关系 |
|--------|------|----------|----------|----------|
| Notion 工作区 | 云端 | Notion MCP (HTTP) | ✅ 已连接 | 主数据源 |
| Zotero 本地库 | 本地 | zotero.mjs (23119) | ✅ 已连接 | 辅数据源 |
| 博士进度指南 | 本地 | FastAPI (8765) | ⏸️ 在线但数据为空 | 可选缓存 |

---

## 4. 接入配置

### 4.1 WorkBuddy MCP 配置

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

### 4.2 Zotero 本地 API

**通信地址**：`http://127.0.0.1:23119/api/`

**前置条件**：
- Zotero 桌面端已启动
- Settings → Advanced → 已勾选 "Allow other applications on this computer to communicate with Zotero"

**工具路径**：`C:\Users\HP\.workbuddy\skills\academic-assistant\scripts\zotero.mjs`

### 4.3 博士进度指南后端

**服务地址**：`http://127.0.1:8765`

**健康检查**：`GET /api/dashboard`

**数据接口**：
- `GET /api/progress/chapters` - 论文章节
- `GET /api/progress/milestones` - 里程碑
- `GET /api/progress/achievements` - 成果
- `GET /api/progress/checklist` - 检查清单

---

## 5. 安全边界与合规

### 5.1 写入权限

| 数据源 | 写入状态 | 说明 |
|--------|----------|------|
| Notion | 🔒 默认禁用 | 本次仅最小化授权补录 2 条文献 |
| Zotero | 🔒 完全禁用 | `ZOTERO_ENABLE_WRITE=1` 未设置 |
| 博士进度后端 | 🔒 禁用 | 未提供写入接口调用 |

### 5.2 凭证管理

- `mcp.json` 不存储任何 token
- 敏感配置仅存在于用户 `.env`
- 本次无凭证暴露事件

### 5.3 数据访问

- 仅读取 `C:\Users\HP\Documents\ChatGPT\notion-科研` 及 Zotero 存储目录
- 禁止直读 Zotero SQLite
- 禁止访问用户个人目录下的敏感文件

---

## 6. 验证结果

### 6.1 阶段 A：接入与只读验证

| 验证项 | 结果 |
|--------|------|
| Notion MCP 连接 | ✅ 通过 |
| Notion 页面搜索 | ✅ 通过 |
| Notion 数据库 schema 读取 | ✅ 通过 |
| Notion 数据源 rows 查询 | ✅ 通过 |
| Zotero 本地 API 连接 | ✅ 通过 |
| Zotero 集合浏览 | ✅ 通过 |
| Zotero 文献检索 | ✅ 通过 |
| Zotero 元数据读取 | ✅ 通过 |
| Zotero BibTeX 导出 | ✅ 通过 |
| Zotero 全文片段读取 | ✅ 通过 |
| Zotero PDF 附件路径解析 | ✅ 通过 |
| 博士进度后端健康检查 | ✅ 通过 |

### 6.2 阶段 B：真实科研场景验证

| 验证项 | 结果 |
|--------|------|
| 博士科研背景读取 | ✅ 通过 |
| Zotero NiTiV 文献读取 | ✅ 通过 |
| Notion 文献数据库读取 | ✅ 通过 |
| PDF 可读性验证 | ✅ 通过 |
| 跨平台科研分析报告 | ✅ 完成 |
| 独立运行验证（关闭后端） | ✅ 通过 |

### 6.3 阶段 C：系统规范与 Git 管理

| 验证项 | 结果 |
|--------|------|
| 规范文档生成 | ✅ 完成 |
| Git 仓库初始化 | ✅ 完成 |
| 初始提交 | ✅ 完成 |
| 远端推送 | ✅ 完成 |

---

## 7. 已知问题与限制

### 7.1 已知问题

| 问题 | 状态 | 说明 |
|------|------|------|
| 博士进度后端数据为空 | ⏸️ 待处理 | `/api/progress/*` 返回空数组，需配置真实数据源 |
| Notion `文献阅读` 库初始为空 | ✅ 已解决 | 已补录 2 篇 NiTiV 文献 |
| 2021–2024 年 NiTiV 文献缺口 | 📋 待补充 | 可通过 Zotero 检索扩展 |

### 7.2 技术限制

- WorkBuddy 当前会话中 Notion 写入工具存在参数兼容性问题，需使用 `allow_async: true` 规避
- Zotero 本地 API 依赖桌面端运行，需确保 Zotero 已启动且本地 API 已启用
- PDF 全文提取依赖 OCR 引擎（PaddleOCR/Tesseract），未安装时扫描页无法识别

---

## 8. 使用指南

### 8.1 日常使用

1. **启动 WorkBuddy**
   - 确保 WorkBuddy 已连接 Notion MCP
   - 确保 Zotero 桌面端已启动（如需要读取文献）

2. **读取 Notion 数据**
   - 使用 `mcp__notion__notion-search` 搜索页面
   - 使用 `mcp__notion__notion-fetch` 读取页面/数据库
   - 使用 `mcp__notion__notion-query-data-sources` 查询数据源

3. **读取 Zotero 数据**
   - 使用 `zotero.mjs search <query>` 检索文献
   - 使用 `zotero.mjs get <ref>` 读取元数据
   - 使用 `zotero.mjs read <ref>` 读取全文片段
   - 使用 `zotero.mjs export <ref>` 导出 BibTeX

4. **写入 Notion 数据**
   - 使用 `mcp__notion__notion-create-pages` 创建页面，需设置 `allow_async: true`
   - 使用 `mcp__notion__notion-update-page` 更新页面
   - 所有写入操作需用户明确授权

### 8.2 维护指南

1. **Git 仓库维护**
   ```bash
   cd C:/Users/HP/WorkBuddy/2026-12-07-18-50-33
   git add .
   git commit -m "chore: update Research OS"
   git push origin master
   ```

2. **规范文档更新**
   - 变更需记录于 `CHANGELOG.md`
   - 重大规则调整需用户确认后生效

3. **连接器管理**
   - 通过 WorkBuddy 左下角 `+` 菜单管理连接器
   - Notion 连接器异常时使用 `reconnect_plugin` 重连

---

## 9. 后续建议

### 9.1 短期（1-2 周）

1. 配置博士进度指南后端真实数据源，使 `/api/progress/*` 返回实际数据
2. 扩展 Zotero 检索，补充 2021–2024 年 NiTiV 阻尼/强度机制文献
3. 完善 `文献阅读` 库更多文献条目

### 9.2 中期（1-2 月）

1. 建立定期文献检索与分析流程
2. 探索 WorkBuddy 与 Zotero 的双向同步机制（只读同步）
3. 评估是否需要接入更多数据源

### 9.3 长期（3-6 月）

1. 建立 Research OS 的自动化工作流
2. 探索 AI 辅助文献综述与写作的可能性
3. 建立科研知识库，沉淀阅读笔记与机理总结

---

## 10. 联系与支持

- 项目仓库：`https://github.com/YanpengLee123/demo.git`
- 交付文档：项目根目录下所有 `.md` 文件
- 问题反馈：通过 WorkBuddy 连接器管理页面或 Git 仓库 Issue

---

## 11. 附录

### 11.1 关键 ID 与链接

| 资源 | ID/链接 |
|------|---------|
| Notion `文献阅读` 库 | `collection://a945cee5-fd8f-83e6-8d72-074b63717232` |
| Notion 条目 1 | `4305cee5-fd8f-8124-b362-f5db185db01b` |
| Notion 条目 2 | `4305cee5-fd8f-818c-b78b-c1373069ca19` |
| Zotero 条目 1 | `PIBBHAJU` |
| Zotero 条目 2 | `EU4NKQH2` |
| Git 仓库 | `https://github.com/YanpengLee123/demo.git` |
| 初始提交 | `8f0cb0b` |

### 11.2 参考文献

1. Li S, Li Q, Guo J, et al. Enhanced strength and damping in NiTiV alloy through nanoengineered R-phase confinement. *Journal of Materials Research and Technology*. 2025. DOI: 10.1016/j.jmrt.2025.09.279
2. Kök M, Al-Jaf AOA, Çirak ZD, et al. Effects of heat treatment temperatures on phase transformation, thermodynamical parameters, crystal microstructure, and electrical resistivity of NiTiV shape memory alloy. *Journal of Thermal Analysis and Calorimetry*. 2020. DOI: 10.1007/s10973-019-08788-3

---

*交付档案版本：v1.0*  
*生成时间：2026-12-08*  
*维护人：Research OS 第二阶段实施*
