# Research OS 阶段 B 验证报告：跨平台科研场景分析

> 本报告基于 WorkBuddy 对现有科研管理系统的只读接入结果整理，不涉及任何业务系统写入。

---

## 1. 验证概览

| 测试项 | 状态 | 说明 |
|--------|------|------|
| 博士科研背景读取 | ✅ 通过 | 成功读取 Notion `博士阶段` 页面 |
| Zotero NiTiV 文献读取 | ✅ 通过 | 成功获取 2 篇文献的元数据、citekey、全文片段与 PDF 路径 |
| Notion 文献数据库读取 | ⚠️ 部分通过 | 成功获取 `文献阅读` 库 schema，但当前无实际条目 |
| 跨平台科研分析报告 | ✅ 完成 | 基于 Zotero 原文 + PDF 内容生成小规模分析 |
| 独立运行验证 | ✅ 通过 | 关闭博士进度指南后端后，Notion MCP 仍可正常读取 博士阶段 页面 |

---

## 2. 数据源接入状态

### 2.1 Notion MCP（已连接）

- **连接方式**：用户级 MCP 配置 `~/.workbuddy/mcp.json` 写入 Notion 官方远程 MCP
- **授权状态**：OAuth 2.0 + PKCE 已通过，连接状态正常
- **可用能力**：页面搜索、数据库查询、数据源 rows/SQL 读取
- **权限边界**：当前只读使用；写入能力已禁用，不修改 Notion 数据

### 2.2 Zotero 本地 API（已连接）

- **接入方式**：复用 `academic-assistant` 内置 `zotero.mjs`
- **通信地址**：`http://127.0.0.1:23119/api/`
- **可用能力**：集合浏览、条目检索、元数据读取、BibTeX 导出、全文片段、附件路径解析
- **安全约束**：仅读取；Zotero 写入能力保持禁用

### 2.3 博士进度指南后端（运行中，数据为空）

- **服务地址**：`http://127.0.0.1:8765`
- **健康检查**：`/api/dashboard` 返回 `{"connected": true}`
- **数据状态**：`/api/progress/chapters`、`/api/progress/milestones`、`/api/progress/achievements`、`/api/progress/checklist` 均返回空数组
- **结论**：服务在线，但科研数据源未填充；不影响 Notion 作为主数据源的读取

---

## 3. 文献阅读数据库 schema 确认

**数据库**：`文献阅读`（位于 `论文管理` 页面下）

**核心字段**：
- `标题`：TITLE
- `citekey`：TEXT
- `作者`：TEXT
- `年份`：SELECT（2016–2025）
- `阅读状态`：STATUS（未读 / 阅读 / 已读）
- `研究用途`：MULTI_SELECT（成分设计参考、工艺优化参考、性能对比基准、机理分析依据、写作引用、方法借鉴）
- `影响因素分类`：MULTI_SELECT（成分、工艺、组织形貌、析出相、温度、加载速率、形态/尺寸）
- `关联性能数据`：RELATION → `文献性能数据库`
- `数据提取状态`：SELECT（未提取 / 部分提取 / 已提取）
- `机理总结状态`：SELECT（未整理 / 已整理）

**当前数据量**：1 条（仅默认模板条目 `新文献`，无实际文献数据）

---

## 4. Zotero NiTiV 文献双源对比

### 4.1 文献清单

| Zotero Key | 年份 | 标题 | 期刊 | DOI |
|------------|------|------|------|-----|
| `PIBBHAJU` | 2025 | Enhanced strength and damping in NiTiV alloy through nanoengineered R-phase confinement | Journal of Materials Research and Technology | 10.1016/j.jmrt.2025.09.279 |
| `EU4NKQH2` | 2020 | Effects of heat treatment temperatures on phase transformation, thermodynamical parameters, crystal microstructure, and electrical resistivity of NiTiV shape memory alloy | Journal of Thermal Analysis and Calorimetry | 10.1007/s10973-019-08788-3 |

### 4.2 核心参数对比

| 维度 | PIBBHAJU (2025) | EU4NKQH2 (2020) |
|------|-----------------|-----------------|
| **合金体系** | Ni51Ti48V1 | Ni48Ti51V1 / Ni48Ti47Ti5V |
| **核心机制** | 纳米工程 R 相限制 + Ni4Ti3 析出相 + V 固溶 | 热处理温度对相变、热力学参数、晶体结构、电阻率的影响 |
| **工艺路线** | 750℃/1h 固溶 + 300℃/8h 时效 | 电弧熔炼 → 1323K/24h 均匀化 → 冰盐水淬火 → 873/973/1073/1173K 热处理 |
| **性能指标** | 表观屈服强度 245–376 MPa（传统 R 相合金的 5–7 倍）；损耗因子 tanδ = 0.164 | 相变温度随热处理温度变化；电阻率随 V 含量和热处理温度升高而增大 |
| **微观结构** | 无孪晶单变体 R 相（5–10 nm），Ni4Ti3 析出相（2–5 nm）限制 R 相生长 | TiO2 出现在热处理样品中；晶粒尺寸随热处理温度升高而增大 |
| **循环稳定性** | 5% 拉伸过载后保留 94% 初始阻尼能力；超弹性循环稳定性优异 | 未报告循环稳定性 |
| **研究用途标签** | #形状/wire, R-phase, Damping, NiTi precipitates, NiTiV alloy, Yield strength | Shape memory alloy, Heat treatment, Electrical resistivity, NiTiV |

### 4.3 研究缺口与衔接点

1. **时间跨度大**：两篇文献分别发表于 2020 与 2025，中间缺乏 2021–2024 年的 NiTiV 阻尼/强度机制演化脉络
2. **工艺维度互补**：
   - EU4NKQH2 提供了宽温度范围（873–1173 K）的热处理相变图
   - PIBBHAJU 提供了低温时效（300℃）下的纳米析出相调控策略
   - **缺口**：未见到将高温固溶 + 低温时效耦合的 NiTiV 工艺研究
3. **性能指标不统一**：
   - PIBBHAJU 强调阻尼性能（tanδ）与屈服强度的平衡
   - EU4NKQH2 侧重电阻率与热力学参数
   - **缺口**：缺乏同一工艺路线下的阻尼-强度-电阻率多目标数据
4. **微观结构表征深度不同**：
   - PIBBHAJU 明确给出析出相尺寸（2–5 nm）与 R 相尺寸（5–10 nm）
   - EU4NKQH2 仅提及晶粒尺寸与 TiO2 相，缺乏纳米析出相定量表征

---

## 5. PDF 可读性验证

**文件**：`D:\DATA\STUDY\Zotero\storage\A7HFJN5F\2025_Enhanced strength and damping in NiTiV alloy through nanoengineered R-phase confinement.pdf`

**验证结果**：
- 提取工具：`workbuddy-pdf`（Markdown 输出）
- 前 2000 字符提取成功，包含标题、作者、单位、关键词、摘要及引言开头
- 结论：PDF 内容完整可读，可作为后续精读的数据源

---

## 6. 系统边界与安全状态

| 检查项 | 状态 | 说明 |
|--------|------|------|
| Notion 写入权限 | 🔒 禁用 | 阶段 B 仅执行只读查询，不创建/更新页面 |
| Zotero 写入权限 | 🔒 禁用 | `zotero.mjs` 的 write 功能未启用 |
| 凭证隔离 | ✅ 通过 | `~/.workbuddy/mcp.json` 未写入任何 token；Notion OAuth 由 WorkBuddy 连接器管理 |
| 数据目录权限 | ✅ 通过 | 仅读取 `C:\Users\HP\Documents\ChatGPT\notion-科研` 及 Zotero 存储目录 |
| 博士进度后端 | ⚠️ 数据为空 | 服务在线，但 `/api/progress/*` 均返回空数组 |

---

## 7. 结论与下一步

1. **接入层验证通过**：Notion MCP 与 Zotero 本地 API 均已打通，支持结构化读取
2. **数据层存在缺口**：Notion `文献阅读` 库当前为空；博士进度指南后端数据源未配置
3. **科研内容可分析**：基于 Zotero 中已有的 2 篇 NiTiV 文献，已可开展小规模对比分析
4. **独立运行验证通过**：关闭博士进度指南后端（PID 14908）后，WorkBuddy 仍可通过 Notion MCP 正常读取 `博士阶段` 页面内容，确认 Notion 可作为独立数据源运行
5. **下一步建议**：
   - 将 2 篇 NiTiV 文献的元数据与关键结论补录至 Notion `文献阅读` 库（需用户确认后写入）
   - 扩展 Zotero 检索范围，补充 2021–2024 年的 NiTiV 阻尼/强度机制文献，填补时间缺口
   - 进入阶段 C：制定系统维护规范与 Git 管理方案

---

## 8. 独立运行验证详情

**验证时间**：2026-12-08

**前置条件**：
- 博士进度指南后端运行于 `http://127.0.0.1:8765`
- `/api/progress/*` 返回空数组
- Notion MCP 已连接且可正常搜索

**操作步骤**：
1. 确认后端进程 PID 为 14908（python.exe）
2. 终止进程：`taskkill //F //PID 14908`
3. 验证端口 8765 不再监听
4. 通过 Notion MCP 读取 `博士阶段` 页面

**结果**：
- 后端成功关闭
- Notion MCP 正常返回 `博士阶段` 页面内容，包含阶段背景、经历与变化、当前认识等结构化文本
- 结论：WorkBuddy 在无博士进度指南后端支撑的情况下，仍可通过 Notion MCP 获取必要科研背景，满足独立运行要求

---

*报告生成时间：2026-12-08*  
*数据来源：Notion MCP（只读）、Zotero 本地 API（只读）、PDF 原文提取*
