# Research OS - Git 管理方案

> 科研管理系统的版本控制策略

---

## 1. 当前状态

- 项目目录：`C:\Users\HP\WorkBuddy\2026-12-07-18-50-33`
- 当前未初始化 Git 仓库
- 文件系统直接管理，无版本历史

---

## 2. 推荐方案

### 2.1 仓库结构

```
research-os/
├── .git/
├── .gitignore
├── README.md
├── SYSTEM.md
├── AGENTS.md
├── SKILL-REGISTRY.md
├── NOTION-SCHEMA.md
├── CHANGELOG.md
├── research-os-phase-b-report.md
├── docs/
│   └── (补充文档、截图、说明)
├── scripts/
│   └── (辅助脚本，如验证脚本)
└── data/
    └── (本地缓存，不纳入版本控制)
```

### 2.2 分支策略

| 分支 | 用途 | 保护级别 |
|------|------|----------|
| `main` | 稳定版本，已验收的配置 | 高保护 |
| `develop` | 开发中的功能 | 中保护 |
| `feature/*` | 新功能开发 | 低保护 |
| `hotfix/*` | 紧急修复 | 中保护 |

### 2.3 提交规范

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type**：
- `feat`：新功能
- `fix`：修复
- `docs`：文档
- `refactor`：重构
- `test`：测试
- `chore`：构建/工具

**Scope**：
- `notion`：Notion 集成
- `zotero`：Zotero 集成
- `backend`：博士进度后端
- `docs`：文档
- `config`：配置

---

## 3. 实施步骤

### 第一步：初始化仓库

```bash
cd C:/Users/HP/WorkBuddy/2026-12-07-18-50-33
git init
git add SYSTEM.md AGENTS.md SKILL-REGISTRY.md NOTION-SCHEMA.md CHANGELOG.md research-os-phase-b-report.md
git commit -m "chore(init): initialize Research OS with Phase B deliverables"
```

### 第二步：配置 .gitignore

```
# 敏感文件
*.env
*.token
*.secret

# 大文件
data/*
!data/.gitkeep

# 系统文件
Thumbs.db
.DS_Store

# 临时文件
*.tmp
*.log
```

### 第三步：关联远程仓库（可选）

```bash
git remote add origin <repository-url>
git push -u origin main
```

### 第四步：设置分支保护（如使用 GitHub/GitLab）

- `main` 分支：要求 PR 审查
- 禁止强制推送
- 要求状态检查通过

---

## 4. 工作流建议

### 4.1 日常开发

```bash
git checkout -b feature/notion-schema-update
# 进行修改
git add .
git commit -m "feat(notion): update schema for 文献阅读 database"
git push origin feature/notion-schema-update
# 创建 PR，审查后合并到 develop/main
```

### 4.2 紧急修复

```bash
git checkout -b hotfix/fix-zotero-connection
# 修复问题
git commit -m "fix(zotero): handle local API timeout gracefully"
git push origin hotfix/fix-zotero-connection
# 快速合并到 main
```

---

## 5. 与现有系统的关系

### 5.1 Notion 作为主数据源

- Notion 数据本身由 Notion 服务版本控制
- Git 仓库仅存储 schema 文档和映射规则
- 数据变更通过 Notion UI 或 MCP 进行

### 5.2 Zotero 本地库

- Zotero 有内置版本历史
- Git 不存储 Zotero SQLite 或 PDF
- 仅存储导出配置和脚本

### 5.3 博士进度指南

- 后端代码独立管理（如有独立仓库）
- 本 Git 仅记录接口规范和配置

---

## 6. 安全考虑

- `.gitignore` 必须包含所有凭证文件
- 禁止提交 `mcp.json` 中的凭证（当前已遵守）
- 禁止提交 `.env` 文件
- 定期审计 Git 历史中的敏感信息

---

## 7. 待决策项

1. **是否初始化 Git 仓库？** - 需用户确认
2. **使用本地仓库还是远程托管？** - 建议远程（GitHub/GitLab）以便备份
3. **是否纳入博士进度指南后端代码？** - 取决于代码是否独立管理
4. **团队协作模式？** - 单人开发 vs 多人协作

---

*方案版本：v1.0*  
*创建时间：2026-12-08*  
*维护人：Research OS 第二阶段实施*
