# Research OS - 变更日志

> Research OS 第二阶段的变更记录

---

## [1.0.0] - 2026-12-07

### 新增
- 创建 WorkBuddy 用户级 MCP 配置 `~/.workbuddy/mcp.json`
- 接入 Notion 官方远程 MCP（OAuth 2.0 + PKCE）
- 复用 `academic-assistant` 的 `zotero.mjs` 接入 Zotero 本地 API

### 验证
- 阶段 A：完成 Notion MCP 连接、Zotero 本地 API 验证、博士进度后端健康检查
- 阶段 B：完成双源文献读取、PDF 可读性验证、跨平台分析报告生成

### 文档
- 创建 `research-os-phase-b-report.md`

---

## [1.1.0] - 2026-12-08

### 新增
- 创建系统规范文件：
  - `SYSTEM.md` - 系统架构、接入配置、安全边界、故障恢复
  - `AGENTS.md` - Agent 行为规范、数据源操作规则、安全规范
  - `SKILL-REGISTRY.md` - Skills 注册表、依赖关系、维护日志
  - `NOTION-SCHEMA.md` - Notion 数据库 schema、字段映射、查询规范

### 变更
- 更新 `research-os-phase-b-report.md`，补充独立运行验证结果

### 验证
- 关闭博士进度指南后端（PID 14908）后，Notion MCP 仍可正常读取 `博士阶段` 页面
- 确认 WorkBuddy 可在无后端支撑的情况下通过 Notion MCP 独立运行

### 修复
- 无

### 安全
- 无凭证暴露事件
- 保持 Notion 写入禁用、Zotero 写入禁用状态

---

## [待定] - 阶段 C 计划

### 计划新增
- Git 管理方案实施
- 系统维护规范文档化
- 可能的 Notion `文献阅读` 库数据补录（需用户确认）

---

*变更日志维护规则：*
- 每个版本记录新增、变更、修复、安全四类
- 重大变更需用户确认后记录
- 保留历史版本的可追溯性

---

*最后更新：2026-12-08*  
*维护人：Research OS 第二阶段实施*
