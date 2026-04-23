# Pre-Feature Thinking Skill（开发前思考）

在动手写代码之前，引导开发者澄清需求、撰写 spec、建立测试思维、做架构判断。

## 问题

拿到需求就开始写代码，边做边想，结果做一半发现方向错了，或者做完才发现漏了关键场景。

## 方案

每次开发前花 20-30 分钟完成四步：

1. **需求澄清** — 确保你真的理解了要做什么，边界在哪
2. **Spec 撰写** — 定义输入、输出、验收条件（What + Why，不写 How）
3. **测试思维** — 提前想清楚"这个功能可能在哪里出问题"
4. **架构判断** — 确认技术方向合理，定义执行中的 checkpoint

## 安装

### Windsurf

```bash
mkdir -p .windsurf/workflows
cp pre-feature-thinking.md .windsurf/workflows/
```

使用 `/pre-feature-thinking` 触发。

### Claude Code / Codex

```bash
mkdir -p ~/.claude/skills/pre-feature-thinking
cp pre-feature-thinking.md ~/.claude/skills/pre-feature-thinking/SKILL.md
# Codex 软链接
ln -s ~/.claude/skills/pre-feature-thinking ~/.codex/skills/pre-feature-thinking
```

## 配套 Skill

- **[post-feature-review](https://github.com/Zion74/post-feature-review)** — 开发完成后的费曼学习法复盘

开发前用 `pre-feature-thinking`，开发后用 `post-feature-review`，形成完整闭环。

## License

MIT
