# Research OS - Skill 注册表

> 当前项目激活的 Skills、用途、版本与维护状态

---

## 1. 核心 Skills

| Skill 名称 | 来源 | 用途 | 版本/路径 | 状态 |
|------------|------|------|-----------|------|
| `workbuddy-pdf` | 内置 | PDF 读取、文本提取、结构识别、表格提取 | WorkBuddy 5.12.3 | ✅ 活跃 |
| `academic-assistant` | 内置 | 学术检索、Zotero CLI、文献管理 | `~/.workbuddy/skills/academic-assistant` | ✅ 活跃 |
| `notion` (MCP) | 官方远程 | Notion 页面搜索、数据库查询、数据源读取 | `https://mcp.notion.com/mcp` | ✅ 已连接 |
| `workbuddy-local-office-edit` | 内置 | 本地 Office/WPS 文件实时编辑 | WorkBuddy 内置 | ⏸️ 按需启用 |
| `workbuddy-sheetagent` | 内置 | 表格读取、查询、分析、公式、图表 | WorkBuddy 内置 | ⏸️ 按需启用 |
| `workbuddy-pptx` | 内置 | PPT 生成、读取、编辑 | WorkBuddy 内置 | ⏸️ 按需启用 |
| `workbuddy-docx` | 内置 | Word 文档生成、排版 | WorkBuddy 内置 | ⏸️ 按需启用 |
| `tencent-xmind` | 内置 | 思维导图创建与编辑 | WorkBuddy 内置 | ⏸️ 按需启用 |
| `cloud-service` | 内置 | 云后端、数据库、文件存储、用户认证 | WorkBuddy 内置 | ⏸️ 按需启用 |

---

## 2. 学术 Skills（只读盘点，本阶段未接入）

| Skill 名称 | 来源 | 用途 | 状态 |
|------------|------|------|------|
| `materials-lit-review` | 内置 | 金属材料结构化文献综述 | ⚠️ 部分可用（脚本未随包安装） |
| `academic-research-flow` | 内置 | 学术研究全流程（飞书交付） | 📦 参考 |
| `wcb-academic-research` | 内置 | 10 阶段研究到论文流水线 | 📦 参考 |
| `data-analysis-viz` | 内置 | 数据概览、统计、可视化 | 📦 参考 |
| `scientific-figure-studio` | 内置 | 科研图制作与语义配色 | 📦 参考 |

**说明**：本阶段不新增科研 Skills，上述 Skills 仅作为能力盘点留存。

---

## 3. Skill 使用规则

### 3.1 激活原则
- 任务匹配：优先选择与任务最匹配的 Skill
- 避免重复：相似能力不重复激活
- 按需加载：不预加载未使用的 Skill

### 3.2 禁用规则
- 本阶段禁止激活任何带有写入能力的科研 Skill
- `materials-lit-review` 的脚本因未安装，不得视为可用
- 任何需要 Zotero 写入的 Skill 必须保持禁用

### 3.3 扩展机制
- 如需新 Skill，通过 `search_and_install_skills` 搜索
- 安装后需评估是否符合安全边界
- 新 Skill 需登记入本注册表

---

## 4. 依赖关系

```
academic-assistant
    └── zotero.mjs → Zotero 本地 API (127.0.0.1:23119)
        └── 依赖 Zotero 桌面端运行 + 本地 API 启用

workbuddy-pdf
    └── PDF 读取引擎（WorkBuddy 托管）
        └── 支持 OCR（需本地安装 PaddleOCR/Tesseract）

notion (MCP)
    └── Notion 官方远程 MCP
        └── 依赖 OAuth 2.0 授权（WorkBuddy 连接器管理）
```

---

## 5. 维护日志

| 日期 | 操作 | 变更说明 |
|------|------|----------|
| 2026-12-07 | 初始注册 | 登记核心 Skills，盘点学术 Skills |
| 2026-12-08 | 状态更新 | 确认 `notion` MCP 已连接，`academic-assistant` 可用 |

---

*最后更新：2026-12-08*  
*维护人：Research OS 第二阶段实施*
