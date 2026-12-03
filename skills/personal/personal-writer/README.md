# Personal Writer · 个人写作 Skill

当前版本：v0.1

## 定位

面向个人文章写作的中文 Skill，支持专业思考、行业观察、技术趋势、个人随笔、经验分享、方法教程、产品体验和公众号长文。

核心目标：保留作者自己的判断和表达习惯，帮助把想法写得更清楚、更具体、更有说服力。

## 文件结构

- SKILL.md：主工作流程与规则
- references/personal-voice.md：个人风格画像
- references/writing-method.md：选题与构思方法
- references/research-and-facts.md：资料研究与事实核验
- references/article-formats.md：不同文章类型的写作策略
- references/revision-checklist.md：文章修改检查清单
- examples/personal-writing/：用户确认过的个人文章样本

## 当前风格画像的依据

v0.1 主要依据用户提供的《人工智能应用软件项目交付中标准化和定制化的思考》建立。当前能较有把握地判断其专业文章中的逻辑组织、概念解释和表达倾向；个人随笔、叙事类文章和平台写作习惯尚未得到足够样本验证。

## 使用方式

将 personal-writer 文件夹放入支持 Agent Skills 的技能目录，并确保 SKILL.md 可被识别。具体安装位置取决于使用的 AI 产品或 Agent 环境。

使用时可以直接提出：
- 帮我围绕这个主题写一篇文章。
- 根据这些资料整理成一篇行业观察。
- 按我的个人风格改写这篇文章。
- 这篇文章逻辑没问题，但读起来太像 AI，帮我自然地修改。
- 先帮我判断这个选题值不值得写，再确定角度。

## 迭代规则

- 用户明确认可的表达方式，才逐步沉淀为稳定风格。
- 单篇文章的特殊要求不自动变成长期规则。
- 用户确认过的原创文章可以放入 examples/personal-writing/。
- 定期复核 references/personal-voice.md，避免风格画像越来越刻板。
