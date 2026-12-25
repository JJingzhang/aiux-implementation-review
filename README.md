# AIUX · 研发实现走查

面向研发交付后的设计验收和回归测试，先梳理需求流程、走查范围和重点，确认后实际操作网页，对照 UE/UI 设计稿和 AIUX 设计规范，检查视觉还原、交互状态、功能反馈和文案。支持扩展检查设计稿未覆盖的关联功能，按 P0 必须修复、P1 可选优化对问题分级，生成带对照截图的 Excel 问题表。审核确认后，可由 AI 直接录入飞书表格并校验结果。

在有仓库读取权限的 Codex 会话中，复制以下指令安装。

```text
使用 $skill-installer 安装 https://github.com/JJingzhang/aiux-implementation-review/tree/main/aiux-implementation-review
```

安装后在新对话中输入 `$aiux-implementation-review` 并提供走查材料。

- [走查流程](./aiux-implementation-review/SKILL.md)
- [设计规则](./aiux-implementation-review/references/aiux-shared-design-rules.md)

每个仓库包含独立的规则文件。更新规则时，直接编辑本仓库的 `references/aiux-shared-design-rules.md`。
