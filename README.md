# 个人 Skill 仓库

这个仓库按个人技能库维护。技能正文放在 `skills/<domain>/<skill>/SKILL.md`，并通过 `.agent/skills` 与 `.claude/skills` 下的扁平软链暴露给不同运行时。

## 技能列表

| 技能 | 路径 | 用途 |
| --- | --- | --- |
| `think` | `skills/engineering/think` | 动手前整理需求、约束、方案、风险和测试计划。 |
| `check` | `skills/engineering/check` | 交付前检查 diff、工作树和验证结果，输出问题与风险。 |
| `hunt` | `skills/engineering/hunt` | 处理 bug：先复现、定位根因，再修复到测试通过。 |
| `read` | `skills/engineering/read` | 读取 URL 或 PDF，默认总结，按需保存或输出全文 Markdown。 |
| `design` | `skills/engineering/design` | 处理 UI 和前端视觉任务，并基于真实页面或截图验证。 |
| `handoff` | `skills/automation/handoff` | 生成脱敏、自包含的会话交接文档。 |
| `grill-with-docs` | `skills/engineering/grill-with-docs` | 结合项目文档和术语逐问压测方案，必要时建议更新文档。 |

## 调用方式

所有技能都只支持显式调用。使用 `/skill-name`、`$skill-name`，或明确要求“使用 skill-name skill”。

示例：

```text
/think 帮我先整理实现方案
$check 检查这次改动是否可以交付
使用 handoff skill 生成交接文档
```

## 添加到本地

可以用 `npx skills add` 从当前仓库添加：

```bash
npx skills add https://github.com/huangkairan/skills
```

## 软链安装

仓库内维护两组软链：

```text
.agent/skills/<skill>  -> ../../skills/<domain>/<skill>
.claude/skills/<skill> -> ../../skills/<domain>/<skill>
```

如果新增技能，需要在两处都创建同名软链。

## 新增技能流程

1. 在合适分类下创建 `skills/<domain>/<skill>/SKILL.md`。
2. `SKILL.md` frontmatter 只保留 `name` 和 `description`。
3. `description` 必须声明仅显式调用，不从普通任务描述自动触发。
4. 正文要做能力保真重写：不要复制上游原文，也不要压缩成摘要；必须保留关键操作机制、判断分支、输出契约、失败处理和验证要求。
5. 在 `.agent/skills` 与 `.claude/skills` 创建软链。
6. 运行 `.githooks/pre-commit` 验证结构、软链和 frontmatter。
