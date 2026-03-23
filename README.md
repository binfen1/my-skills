# My Skills

个人 AI Agent Skills 收集仓库。

## 目录结构

```
my-skills/
├── openclaw/       # OpenClaw skills
├── claude-code/    # Claude Code skills
└── codex/          # Codex skills
```

## 使用方式

### OpenClaw

将 skill 文件夹放入 `openclaw/` 目录下，确保每个 skill 包含 `SKILL.md` 文件。

### Claude Code

将 skill 文件夹放入 `claude-code/` 目录下，参考 Claude Code 官方文档配置。

### Codex

将 skill 文件夹放入 `codex/` 目录下，参考 Codex 官方文档配置。

## Skill 结构示例

```
skill-name/
├── SKILL.md        # Skill 描述和使用说明（必需）
├── scripts/        # 脚本文件（可选）
├── references/     # 参考资料（可选）
└── _meta.json      # 元数据（可选）
```

## License

MIT