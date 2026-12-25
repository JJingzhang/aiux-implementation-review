# AIUX 共享设计走查规则库

## 1. 权威来源

两项走查 Skill 均以以下两个在线来源为共享规范，执行时按任务场景读取适用的最新内容及 Figma 组件定义，记录来源和读取日期。若用户另有明确批准的项目规范、设计版本或例外，记录其适用范围。来源存在冲突时提交待确认问题。

- [基础组件库 v2.1](https://www.figma.com/design/7nv7dPQzjdi5WAxs6XGsMF/)（file key `7nv7dPQzjdi5WAxs6XGsMF`）：主组件、变体实际组合、属性、颜色和变量、样式、尺寸、组件构成。使用实际节点 ID、组件 key、变量 ID 和当前 mode 定位，禁止仅按名称或截图猜测组件来源。
- [体验白皮书及设计规范](https://aiux.org.cn/guidelines)：场景选择、信息结构、交互方式、组件用法、尺寸标注、体验原则与例外。优先读取当前章节正文和必要配图；未能访问的章节标为未验证。

## 2. 全场景索引

根据目标页面、流程和功能建立场景清单。组合页面可以匹配多个场景，按需加载相关组件规范及全局样式。以下检查维度用于确定范围，具体判定以链接中的实际规范和项目设计依据为准。

| 场景 | 来源 | 重点检查维度 |
|---|---|---|
| 登录 | [登录](https://aiux.org.cn/guidelines/login) | 登录入口、输入、校验、反馈、登录后流转 |
| 导航框架 | [导航框架](https://aiux.org.cn/guidelines/navigation) | 导航层级、当前定位、跳转、折叠 |
| 列表页 | [列表页](https://aiux.org.cn/guidelines/list) | 查询筛选、排序、列表结构、分页、批量操作、空状态 |
| 表单页 | [表单页](https://aiux.org.cn/guidelines/form) | 容器、标题、字段组织、输入校验、操作区、结果反馈 |
| 详情页 | [详情页](https://aiux.org.cn/guidelines/detail) | 内容层级、关联信息、操作区、返回路径 |
| 用户引导 | [用户引导](https://aiux.org.cn/guidelines/onboarding) | 首次使用、操作提示、引导触发及退出 |
| UX 文案 | [UX文案](https://aiux.org.cn/guidelines/ux-writing) | 术语、按钮名称、占位、辅助及错误提示 |
| 对话流 | [白皮书目录](https://aiux.org.cn/guidelines) | 消息输入输出、模型及工具状态、停止/重试、上下文、错误恢复、结果引用 |
| 工作流 | [白皮书目录](https://aiux.org.cn/guidelines) | 节点、连线、配置、校验、运行、结果及异常恢复 |
| 代码流 | [白皮书目录](https://aiux.org.cn/guidelines) | 编辑、输入、执行、反馈、错误、结果 |

在初次核对时，对话流、工作流、代码流在白皮书目录中标为待更新。每次执行时重新确认发布状态；专项规则尚未发布时依据实际 UE/UI 稿、已发布的组件和通用规范检查，专项体验建议标明需要确认的设计依据。

## 3. 全组件规范索引

| 类别 | 章节 |
|---|---|
| 全局样式 | [色彩](https://aiux.org.cn/guidelines/color)、[字体](https://aiux.org.cn/guidelines/font)、[阴影](https://aiux.org.cn/guidelines/shadow) |
| 通用 | [按钮](https://aiux.org.cn/guidelines/button)、[图标](https://aiux.org.cn/guidelines/icon)、[链接](https://aiux.org.cn/guidelines/link)、[排版](https://aiux.org.cn/guidelines/typography) |
| 布局 | [分割线](https://aiux.org.cn/guidelines/divider)、[栅格](https://aiux.org.cn/guidelines/grid)、[布局](https://aiux.org.cn/guidelines/layout)、[间距](https://aiux.org.cn/guidelines/space) |
| 数据展示 | [头像](https://aiux.org.cn/guidelines/avatar)、[徽标](https://aiux.org.cn/guidelines/badge)、[卡片](https://aiux.org.cn/guidelines/card)、[折叠面板](https://aiux.org.cn/guidelines/collapse)、[描述列表](https://aiux.org.cn/guidelines/descriptions)、[空状态](https://aiux.org.cn/guidelines/empty)、[列表](https://aiux.org.cn/guidelines/list-component)、[气泡卡片](https://aiux.org.cn/guidelines/popover)、[表格](https://aiux.org.cn/guidelines/table)、[标签页](https://aiux.org.cn/guidelines/tabs)、[全局提示](https://aiux.org.cn/guidelines/message)、[标签](https://aiux.org.cn/guidelines/tag)、[时间轴](https://aiux.org.cn/guidelines/timeline)、[文字气泡](https://aiux.org.cn/guidelines/tooltip)、[树](https://aiux.org.cn/guidelines/tree)、[数据图表](https://aiux.org.cn/guidelines/chart)、[图片](https://aiux.org.cn/guidelines/image) |
| 数据输入 | [自动补全](https://aiux.org.cn/guidelines/auto-complete)、[级联选择](https://aiux.org.cn/guidelines/cascader)、[复选框](https://aiux.org.cn/guidelines/checkbox)、[颜色选择器](https://aiux.org.cn/guidelines/color-picker)、[日期选择器](https://aiux.org.cn/guidelines/date-picker)、[表单](https://aiux.org.cn/guidelines/form-component)、[输入框](https://aiux.org.cn/guidelines/input)、[标签输入框](https://aiux.org.cn/guidelines/input-tag)、[数字输入框](https://aiux.org.cn/guidelines/input-number)、[单选框](https://aiux.org.cn/guidelines/radio)、[评分](https://aiux.org.cn/guidelines/rate)、[选择器](https://aiux.org.cn/guidelines/select)、[滑动输入条](https://aiux.org.cn/guidelines/slider)、[开关](https://aiux.org.cn/guidelines/switch)、[时间选择器](https://aiux.org.cn/guidelines/time-picker)、[数据穿梭框](https://aiux.org.cn/guidelines/transfer)、[树选择](https://aiux.org.cn/guidelines/tree-select)、[上传](https://aiux.org.cn/guidelines/upload) |
| 反馈 | [警告提示](https://aiux.org.cn/guidelines/alert)、[抽屉](https://aiux.org.cn/guidelines/drawer)、[对话框](https://aiux.org.cn/guidelines/modal)、[通知提醒框](https://aiux.org.cn/guidelines/notification)、[气泡确认框](https://aiux.org.cn/guidelines/popconfirm)、[进度条](https://aiux.org.cn/guidelines/progress)、[结果页](https://aiux.org.cn/guidelines/result) |
| 导航 | [导航菜单](https://aiux.org.cn/guidelines/menu)、[面包屑](https://aiux.org.cn/guidelines/breadcrumb)、[页头](https://aiux.org.cn/guidelines/page-header)、[下拉菜单](https://aiux.org.cn/guidelines/dropdown)、[分页](https://aiux.org.cn/guidelines/pagination)、[步骤条](https://aiux.org.cn/guidelines/steps) |
| 其他 | [锚点](https://aiux.org.cn/guidelines/anchor)、[返回顶部](https://aiux.org.cn/guidelines/back-top) |

目录用于发现规则。遇到新增组件、组合组件、未列出的项目专用组件时，继续从 Figma 组件索引和网站目录定位其权威定义。无明确规则时记录规范缺口或体验建议，避免凭通用经验认定违规。

## 4. 规则字段及判定原则

每项实际加载的规则记录：场景/组件、检查属性或行为、期望值/条件、适用状态、例外、判定方式、来源链接（必要时记录 Figma node ID/variable ID）、版本或读取日期。执行时将结果标为通过、客观差异、体验建议、待确认或执行受阻。允许明确的组件属性、内容、宽度自适应和项目例外。像素差异必须以真实属性值为证据；截图用于定位及说明。

建议按原走查约定使用 P0（必须修复）和 P1（可后续改进）；体验建议和待确认项不得伪装成已证实缺陷。比较时使用正确主题、组件变体、状态和上下文。

## 5. 已验证的样例与注意事项

以下为首次读取样例，用来验证规则可提取性，执行时仍读取目标的实际定义和当前规范。

| 对象 | 可核对事实 | 来源 |
|---|---|---|
| Button | 组件集 `10657:99018`；类型包含主要、次要、线框、无框、次要无框；尺寸包含大/默认/小，读取的标准长方形样例高度为 36/32/28px。实际变体组合由组件定义决定。 | [Figma Button](https://www.figma.com/design/7nv7dPQzjdi5WAxs6XGsMF/?node-id=10657-99018) |
| Input | 组件集 `117269:199903`；尺寸中/迷你，状态默认/悬停/激活/禁用/报错；标准样例高度中32px、迷你24px。 | [Figma Input](https://www.figma.com/design/7nv7dPQzjdi5WAxs6XGsMF/?node-id=117269-199903) |
| Form | form-item 集 `150336:196798` 包含多种输入组件，支持说明、报错、辅助文本。 | [Figma form-item](https://www.figma.com/design/7nv7dPQzjdi5WAxs6XGsMF/?node-id=150336-196798) |
| 场景规范 | 表单中大型容器内边距24px、小型气泡16px，存在紧凑容器等适用条件。操作区位置受容器类型约束。 | [表单页](https://aiux.org.cn/guidelines/form) |
| 字体 | 页面标题的设计字号/行高20/32px，模块标题16/24px，正文14/22px。研发行高采用文档所述倍数，设计稿行高取近似整数，比较时确认适用的设计与实现值。 | [字体](https://aiux.org.cn/guidelines/font) |
| 间距 | 初次读取正文列有80px，十档规格列表却未单列80px；需要结合当前 Figma 与项目规范确认。 | [间距](https://aiux.org.cn/guidelines/space) |
| 加载态 | 按钮规范描述加载态，但首次读取 Button 变体的状态选项未单列加载态；进一步确认组件的加载实现。 | [按钮](https://aiux.org.cn/guidelines/button) |

初次核对已读取目录、部分组件属性和选定规范正文。其余章节索引可在任务执行时按需读取。不得将索引中的候选检查维度直接视为正式规范条文。
