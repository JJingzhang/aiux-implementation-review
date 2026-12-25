# AIUX · 研发实现走查
### 技能介绍
面向研发交付后的设计验收和回归测试，先梳理需求流程、走查范围和重点，确认后实际操作网页，对照 UE/UI 设计稿和 AIUX 设计规范，检查视觉还原、交互状态、功能反馈和文案。支持扩展检查设计稿未覆盖的关联功能，按 P0 必须修复、P1 可选优化对问题分级，生成带对照截图的 Excel 问题表。审核确认后，可由 AI 直接录入飞书表格并校验结果。

### 如何安装
在Agent中复制以下指令安装:

```text
帮我安装这个研发实现走查 Skill：https://github.com/JJingzhang/aiux-implementation-review
```

### 开始使用
安装后在新对话中输入 `$aiux-implementation-review` 并提供走查材料:
```text
请用 $aiux-implementation-review 帮我走查这次研发实现。
需求名称：[需求名称]
UE / UI 设计稿：[Figma 链接，至少一份]
研发页面：[测试环境或线上页面链接]
走查模式（选填）：[需求走查 / 扩展走查]
```
### 技能详情
- [走查流程](./aiux-implementation-review/SKILL.md)
- [设计规则](./aiux-implementation-review/references/aiux-shared-design-rules.md)

<br>
Produced by @Jing at 2026 Christmas🎄


