# Research OS - Notion Schema 文档

> Notion 工作区科研相关数据库的 schema、字段说明与关联关系

---

## 1. 数据库清单

| 数据库名称 | 页面位置 | Data Source ID | 用途 |
|------------|----------|----------------|------|
| `文献阅读` | 论文管理 | `collection://a945cee5-fd8f-83e6-8d72-074b63717232` | 文献阅读流程管理、提取进度追踪 |
| `文献性能数据库` | 论文管理 | `collection://ee1dfb86-056d-83ed-9dd3-07caf09e5ed3` | 材料性能数据存储 |
| `文献合集` | 论文管理 | `collection://dcd5cee5-fd8f-83f5-be17-87cfff8d4f1b` | 文献集合分类 |
| `博士论文章节` | 论文管理 | `collection://42f5cee5-fd8f-8179-8b2a-c30bc0c66aa4` | 论文章节结构 |
| `博士里程碑` | 论文管理 | `collection://42f5cee5-fd8f-8153-9ca9-d1e60704e017` | 博士阶段里程碑 |
| `博士成果` | 论文管理 | `collection://42f5cee5-fd8f-81aa-8d1d-ea6c94ef2b41` | 学术成果记录 |
| `博士进度管理系统 - API测试库` | - | `collection://42f5cee5-fd8f-80aa-a821-e8874222a417` | 后端 API 测试 |

---

## 2. 核心数据库详情

### 2.1 文献阅读

**Data Source URL**：`collection://a945cee5-fd8f-83e6-8d72-074b63717232`

**字段定义**：

| 字段名 | 类型 | 可选值/格式 | 说明 |
|--------|------|-------------|------|
| `标题` | TITLE | - | 论文标题，必填 |
| `citekey` | TEXT | - | Zotero 引用键，用于双向关联 |
| `作者` | TEXT | - | 作者列表 |
| `年份` | SELECT | 2016, 2017, 2018, 2019, 2020, 2025 | 发表年份 |
| `刊物` | SELECT | News, Dissertation, 石油大学论文 | 发表刊物类型 |
| `分类` | SELECT | 写作参考, 启发文献 | 文献用途分类 |
| `阅读状态` | STATUS | 未读, 阅读, 已读 | 当前阅读进度 |
| `评级` | SELECT | 兴趣, 泛读, 精读 | 阅读深度评级 |
| `关键词` | TEXT | - | 研究关键词 |
| `摘要` | TEXT | - | 论文摘要 |
| `研究目标` | TEXT | - | 本研究目标 |
| `结论` | TEXT | - | 核心结论 |
| `论文链接` | URL | - | 外部论文链接 |
| `阅读日期` | DATE | YYYY-MM-DD | 阅读完成日期 |
| `数据提取状态` | SELECT | 未提取, 部分提取, 已提取 | 性能数据提取进度 |
| `机理总结状态` | SELECT | 未整理, 已整理 | 机理总结完成状态 |
| `研究用途` | MULTI_SELECT | 成分设计参考, 工艺优化参考, 性能对比基准, 机理分析依据, 写作引用, 方法借鉴 | 研究用途标签 |
| `影响因素分类` | MULTI_SELECT | 成分, 工艺, 组织形貌, 析出相, 温度, 加载速率, 形态/尺寸 | 影响因素维度 |
| `关联性能数据` | RELATION | → 文献性能数据库 | 关联的性能数据条目 |
| `文献合集` | RELATION | → 文献合集 | 所属文献集合 |
| `论文项目` | RELATION | → 论文项目 | 关联的论文项目 |
| `相关概念理论` | RELATION | → 相关概念理论 | 关联的理论概念 |
| `播报助手` | RELATION | → 播报助手 | 内部工具关联 |
| `文献pdf` | FILES | - | PDF 附件 |
| `引用` | TEXT | - | 引用格式文本 |
| `完毕` | BUTTON | - | 流程结束按钮 |
| `阅读` | BUTTON | - | 阅读触发按钮 |

**SQLite 表名**：
```sql
CREATE TABLE IF NOT EXISTS "collection://a945cee5-fd8f-83e6-8d72-074b63717232" (
    url TEXT UNIQUE,
    createdTime TEXT,
    "date:阅读日期:start" TEXT,
    "date:阅读日期:end" TEXT,
    "date:阅读日期:is_datetime" INTEGER,
    "影响因素分类" TEXT,
    "引用" TEXT,
    "摘要" TEXT,
    "评级" TEXT,
    "年份" TEXT,
    "关键词" TEXT,
    "文献合集" TEXT,
    "论文项目" TEXT,
    "文献pdf" TEXT,
    "相关概念理论" TEXT,
    "作者" TEXT,
    "研究用途" TEXT,
    "论文链接" TEXT,
    "研究目标" TEXT,
    "数据提取状态" TEXT,
    "机理总结状态" TEXT,
    "阅读状态" TEXT,
    "关联性能数据" TEXT,
    "播报助手" TEXT,
    "刊物" TEXT,
    "citekey" TEXT,
    "结论" TEXT,
    "分类" TEXT,
    "标题" TEXT
)
```

**注意事项**：
- `完毕`、`阅读` 为 button 类型，不在 SQL 中查询
- `文献合集`、`论文项目`、`相关概念理论`、`关联性能数据`、`播报助手` 为 relation 类型，存储为 JSON 数组的页面 URL
- `date:阅读日期:start` 是日期属性的查询列名，不是 `阅读日期`

---

### 2.2 文献性能数据库

**Data Source URL**：`collection://ee1dfb86-056d-83ed-9dd3-07caf09e5ed3`

**用途**：存储从文献中提取的材料性能数据

**关联**：通过 `文献阅读.关联性能数据` 关联

**状态**：待进一步 fetch 确认完整 schema

---

### 2.3 博士阶段页面（人生旅程）

**页面 ID**：`4255cee5-fd8f-80ee-af33-db49321551c0`

**所属 Data Source**：`collection://9775cee5-fd8f-83a8-a38c-875430acaadb`（人生旅程）

**关键属性**：
- `名称`：博士阶段
- `日期`：2025-09-01 开始
- `节奏`：🤩 探索期
- `核心主题`：开始新的人生阶段，想要完成一件事情
- `一句感悟`：开始一个阶段，磨炼和打磨自己，探索自己内心，可以说更能专注地做一件事情

---

## 3. Zotero ↔ Notion 字段映射

| Zotero 字段 | Notion 字段 | 映射说明 |
|-------------|-------------|----------|
| `title` | `标题` | 直接映射 |
| `creators` | `作者` | 分号分隔的创作者列表 |
| `date` | `年份` | 提取年份后映射到 SELECT |
| `publicationTitle` | `刊物` | 映射到 SELECT 或 TEXT |
| `abstract` | `摘要` | 直接映射 |
| `tags` | `关键词` + `研究用途` + `影响因素分类` | 按标签前缀分类映射 |
| `citationKey` | `citekey` | 直接映射，作为双向关联键 |
| `url` / `DOI` | `论文链接` | URL 类型 |
| `attachments` | `文献pdf` | 需手动上传或同步 |

**citekey 规范**：
- 使用 Zotero 原生 `citationKey` 字段
- Better BibTeX 格式：`LiEnhancedstrengthdamping2025`
- 作为 Notion `citekey` 字段的唯一标识

---

## 4. 查询规范

### 4.1 单数据源查询
- 使用 `notion-query-data-sources` 的 `rows` 模式
- 最大返回 100 行
- 保持 mentions、links、formatting

### 4.2 多数据源查询
- 使用 `notion-query-multiple-data-sources`
- 需要 Business/Enterprise 计划
- 使用 SQLite SQL 语法

### 4.3 字段名规范
- 使用 schema 中显示的中文字段名
- 日期属性使用扩展列名：`date:阅读日期:start`
- 不要使用属性 ID 或英文字段名

---

## 5. 变更记录

| 日期 | 变更 | 影响范围 |
|------|------|----------|
| 2026-12-07 | 初始 schema 采集 | 文献阅读、文献性能数据库 |
| 2026-12-08 | 补充人生旅程 schema | 博士阶段页面 |

---

*最后更新：2026-12-08*  
*维护人：Research OS 第二阶段实施*
