# M_Skills

个人与工作场景的 AI Skills 集合仓库。这里集中维护可复用的 Skill，按主要使用场景分类，方便长期扩展、查找和独立迭代。

## 目录导航

| 分类 | 适用范围 | 目录 |
|---|---|---|
| **Personal · 个人** | 个人写作、学习、生活管理、个人兴趣与个人项目 | [skills/personal/](skills/personal/) |
| **Work · 工作** | 职业工作、业务分析、项目交付、软件工程、团队协作与专业生产力 | [skills/work/](skills/work/) |

## 当前 Skills

### Personal · 个人

| Skill | 用途 | 入口 |
|---|---|---|
| Personal Writer | 中文个人文章写作、改写与润色，逐步沉淀个人表达风格 | [SKILL.md](skills/personal/personal-writer/SKILL.md) |

### Work · 工作

| Skill | 用途 | 入口 |
|---|---|---|
| Product Planning | 产品机会判断、竞品研究、产品定位、产品形态选择、MVP 与路线图规划 | [SKILL.md](skills/work/product-planning/SKILL.md) |
| Requirements Analysis | 业务流程、功能与非功能需求、业务规则、数据权限、验收标准和需求追踪 | [SKILL.md](skills/work/requirements-analysis/SKILL.md) |

## 仓库结构

```text
M_Skills/
├── README.md
├── CONTRIBUTING.md
├── skills/
│   ├── personal/
│   │   ├── README.md
│   │   └── personal-writer/
│   │       ├── SKILL.md
│   │       ├── README.md
│   │       ├── VERSION
│   │       ├── references/
│   │       └── examples/
│   └── work/
│       ├── README.md
│       ├── product-planning/
│       │   ├── SKILL.md
│       │   ├── README.md
│       │   ├── VERSION
│       │   ├── references/
│       │   └── examples/
│       └── requirements-analysis/
│           ├── SKILL.md
│           ├── README.md
│           ├── VERSION
│           ├── references/
│           └── examples/
└── templates/
    └── SKILL_TEMPLATE.md
```

## 组织约定

- 一个 Skill 一个独立目录，目录名使用简短、稳定的 kebab-case 英文名。
- 每个 Skill 至少有自己的 `SKILL.md`；较复杂的 Skill 可增加 `references/`、`examples/`、`assets/` 等子目录。
- 分类依据是**主要使用场景**，而不是开发者身份。跨场景 Skill 放在主要场景下，并在说明中写清适用范围。
- Skill 的专属说明、参考资料和示例放在自己的目录里，避免不同 Skill 互相依赖或混放。
- 新增 Skill 时同步更新本页的目录索引。

新增 Skill 可参考 [贡献与组织规范](CONTRIBUTING.md) 和 [Skill 模板](templates/SKILL_TEMPLATE.md)。
