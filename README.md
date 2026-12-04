# Skills

个人 Agent Skills 合集，按 `SKILL.md` 规范组织，可在 Claude Code、DeepSeek Harness 等支持该规范的 agent 中复用。

## Skill 列表

| Skill | 用途 |
| --- | --- |
| [apple-style-product-website](./apple-style-product-website/SKILL.md) | 对齐苹果官网的简约高级感，从产品图片、开场视频、网站框架搭建品牌/产品官网：Hero 视频首屏、滚动驱动逐帧动画、产品揭晓广告标语、按产品外观定调全站配色。 |

## 使用方式

- **Claude Code**：把技能目录复制到 `~/.claude/skills/`，或项目内 `.claude/skills/`
- **DeepSeek Harness**：放入会话可加载的 skills 目录，用 `skill` 工具按名字加载
- **其他 agent**：直接把 `SKILL.md` 和配套的 `references/` 一起提供给模型

## 目录约定

```
skills/
└── <skill-name>/
    ├── SKILL.md          # YAML frontmatter：name / description
    └── references/       # 可选：参考案例、模板、长文资料
```
