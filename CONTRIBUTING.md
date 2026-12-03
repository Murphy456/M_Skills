# 新增与维护 Skill 的规范

本仓库会持续收录个人和工作场景的 Skills。新增时遵循“分类清楚、单个 Skill 自包含、入口统一”的原则。

## 1. 放到正确的分类

- **Personal**：主要用于个人写作、学习、生活管理、个人兴趣或个人项目。
- **Work**：主要用于职业工作、业务分析、项目交付、软件工程、团队协作或专业生产力。
- 跨场景 Skill 按主要使用场景归类，并在 Skill 描述中说明其他适用场景。不要为了一个 Skill 在两个分类下复制两份。

## 2. 一个 Skill 一个目录

使用简短、稳定的 kebab-case 英文目录名，例如：

- skills/personal/personal-writer/
- skills/work/requirements-analyst/

每个 Skill 至少包含：

- SKILL.md：触发场景、角色职责、工作流程、约束和交付要求。
- README.md：用途、安装方式、目录结构和版本说明。

按实际需要增加：

- references/：较长的参考知识、规范和流程。
- examples/：经过确认的示例与样例输入输出。
- assets/：模板、图片、脚本等配套资源。
- VERSION：独立版本号。

不要为了目录看起来完整而创建空文件或无用层级。

## 3. 编写 SKILL.md

- 使用 YAML frontmatter，至少提供 name 和 description。
- description 要说明 Skill 做什么、适用于哪些任务，以及用户在什么情况下会需要它。
- 正文写清工作流程、判断标准、边界和输出要求。
- 把经常变化的资料与主流程分开，放进 references/。
- 避免把所有可能的知识都塞进 SKILL.md；按需引用参考文件。
- 不要编造用户经历、数据、来源或执行结果。

## 4. 更新仓库索引

新增、删除或重命名 Skill 时：
1. 更新根目录 README.md 的 Skill 清单和目录结构。
2. 更新对应分类的 README.md。
3. 检查内部相对链接是否仍然有效。
4. 在 Skill 自己的 README.md 中更新用途和版本信息。

## 5. 版本与变更

每个独立 Skill 可以按自己的节奏迭代。建议使用语义化版本：
- PATCH：措辞修正、错误修复，不改变主要行为。
- MINOR：增加能力或流程，保持原有用法兼容。
- MAJOR：触发方式、核心流程或输出契约发生不兼容变化。

提交信息尽量说明实际变更，例如：
- feat(personal-writer): add long-form article workflow
- fix(requirements-analyst): clarify evidence handling
- docs: update skill catalog

## 6. 内容与隐私

- 不要提交账号密码、API Key、访问令牌、个人身份号码或其他秘密。
- 用户的原始文章、工作资料和案例只有在适合公开且获得授权时才放入仓库。
- examples/ 中的个人作品必须经过用户确认；AI 生成的草稿不能冒充用户原作。
- 对未验证的内容明确标记，不要把假设写成事实。
