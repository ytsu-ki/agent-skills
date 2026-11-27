# agent-skills

个人沉淀的可复用 Agent Skills 合集，遵循开放 Agent Skills 规范并兼容 Antigravity Plugin 清单。

## 收录技能

### `/review` — 接管式全库深度审查与产品化打磨

- **位置**：[`skills/review/SKILL.md`](./skills/review/SKILL.md)
- **触发方式**：仅通过 `/review` 主动触发（已配置 `disable-model-invocation: true` 与 `agents/openai.yaml`，不会在日常对话中误触发）。
- **核心能力**：
  - **支持分块组合调用**：`/review`（全库）、`/review <路径>`、`/review state`（隐含状态机与单一事实来源）、`/review ui`（前端与交互打磨）、`/review bug`（缺陷打分修复）、`/review diff`（仅当前 git 变更），可自由组合（如 `/review src/checkout state`）。
  - **零破坏与 Git 安全垫**：先跑基线再动手；隔离已有脏改动、禁止破坏性 git 命令、遇到无 Git 目录先提醒确认；删除既有内容前必须先问用户。
  - **量化克制（频率 `F` × 严重度 `S`）**：`S ≥ 8` 或 `F × S ≥ 36` 红线优先修；`15–35` 正常修；`< 15` 且 `S < 8` 归档不修，不为假设的未来做过度设计。
  - **复用与开源比选**：优先复用项目已有代码与原生能力；非平凡通用模块先检索对比成熟开源方案，拒绝失修包与不兼容 License。
  - **双层清爽汇报**：详细文件行号、打分、验证与归档沉淀进 Artifact（`review-report.md`，零污染项目仓库）；聊天正文仅输出短句备忘与待拍板项。
  - **清零视角复核**：完工后以“如果今天从零重来还会保留什么”做减法自审。

## 安装方式

### Antigravity（一键安装）

```bash
agy plugin install https://github.com/ytsu-ki/agent-skills
```

### 跨工具生态（Claude Code / Codex / Cursor 等）

```bash
npx skills add ytsu-ki/agent-skills
```

### 手动安装

将对应目录复制到你的全局或项目 Skills 目录即可：

```bash
# Antigravity 全局
cp -R skills/review ~/.gemini/config/skills/review

# 单项目（提交到仓库可与团队共享）
cp -R skills/review <your-repo>/.agents/skills/review
```

## License

[MIT](./LICENSE)
