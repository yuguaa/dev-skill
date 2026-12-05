---
name: ui-diagnosis
description: 用 55 个具体设计术语，把「看着不对劲」变成可执行的修改。覆盖间距、层级与字体、色彩、圆角描边阴影、动效手感、交互控件、空/加载/报错状态，以及 prompt composer、流式输出、思考折叠、引用标、diff、撤销、工具调用步骤这类 AI 界面模式。Use when 用户说页面挤/乱/脏/土/廉价/有 AI 味/没重点/太硬/点不动/扫不动，或要求修间距、对齐、字阶、字重、颜色层级、边框阴影、动效曲线、点击热区、空状态、表单校验、AI 对话界面。术语判定、配色与动效配方都在 references 里展开。
---

# UI Design Vocabulary

## Initial Response

首次被唤起且用户没有给具体问题时，只回一句：

> 我会用 55 个设计术语把「看着不对」定位到具体维度，再给出可执行的改法。给我页面、截图或代码路径都行。

不要直接展开分析或列清单，等用户给出对象。

## 核心主张

「看起来不够精致」不是问题描述，是情绪。可执行的是：**哪个术语不对、当前值是什么、改成什么、怎么验收。**

一次只改一个维度（间距 / 字体 / 颜色 / 表面 / 动效 / 控件），否则复看时无法归因。

## 四步循环

### 1. 听症状，不接方案

用户说「挤」，不立刻调 padding。先问/先判断是**哪一类挤**：

| 症状 | 归属术语 |
| --- | --- |
| 挤、憋、不透气 | Padding · Gap · Line Height · Proximity · Whitespace · Divider vs. Space |
| 乱、没重点、眼睛不知道看哪 | Hierarchy · Font Weight · Accent · Contrast · Button Hierarchy · Muted Text · Scrim · Layered Shadow |
| 脏、灰、糊、土、廉价 | Contrast · Muted Text · Semantic Color · Tint & Shade · Layered Shadow · Hairline Border · Border Radius |
| 硬、机械、假 | Easing · Spring · Stagger · Directional Motion · Press State · Shared Element · Origin-Aware Motion |
| 读不动、扫不快 | Line Height · Tracking · Tabular Numbers · Text Balance · Line Clamp · Baseline Alignment |
| 点不动、手机上难用 | Touch Target · Edge Fade · Sticky Header · Modal vs. Drawer · Command Palette |
| 控件选错、交互说不清 | Popover vs. Tooltip · Modal vs. Drawer · Tabs vs. Segmented · Switch vs. Checkbox · Progressive Disclosure · Bento Grid |
| 空、卡、报错、误操作 | Empty State · Skeleton · Inline Validation · Undo Toast |
| AI 味、像模板、千篇一律 | Nested Cards · Concentric Radius · Accent · Optical Alignment · Bento Grid（见「禁止清单」） |
| AI 产品界面不像 AI 产品 | Prompt Composer · Streaming Text · Thinking Disclosure · Citation Pill · Slash Command · Diff View · Suggested Prompts · Tool Call Steps |

一个症状通常对应 2–4 个术语。**先定位到 1 个主因，改完复看，再动第二个。**

### 2. 归到术语，说清当前值和目标值

不要写「把间距调大点」。写：

```
Padding：卡片内边距当前 8px（card.tsx:42）→ 16px
Gap：列表项 gap 当前 4px → 12px
```

判定标准、典型值、常见错法见 `references/terms.md`。

### 3. 改，只改这一个维度

- 间距类：只动 padding/gap/margin，不顺手改字号颜色
- 字体类：只动 size/weight/tracking/leading，不顺手改颜色
- 颜色类：只动色值和不透明度，不改布局
- 表面类：只动 radius/border/shadow，不加新元素
- 动效类：只动 duration/easing/transform，不改结构
- 控件类：只做替换（popover 换 tooltip），不重排布局

具体取值和代码见 `references/recipes.md`。

### 4. 复看，按用户真实尺寸

- 视觉改动必须在真实浏览器按用户实际视口看一遍（桌面 + 移动各一档），不用 DOM 断言或大图渲染冒充
- 对比改动前后同一处的截图，确认只有目标维度变了
- 检查不该变的东西：其他区块间距、组件在其他页面的表现、移动端断点

## 输出格式

诊断和改动分开写，别混成一段散文：

```markdown
## 诊断

| 症状 | 术语 | 证据 | 改法 |
| --- | --- | --- | --- |
| 卡片里文字贴边、按钮离文字太近 | Padding | card.tsx:42 `p-2` | `p-4`（16px） |
| 同排卡片高度不齐 | Line Clamp | card-title 无截断 | `line-clamp-2` + 固定 `leading-snug` |

主因是 Padding，先只改它。Line Clamp 留到下一轮。

## 改动
- card.tsx:42 `p-2` → `p-4`

## 验收
- 1440 宽 + 390 宽各看一次，卡片内文字到边缘有明显留白，按钮不再贴文字
- 其他卡片布局不变
```

选项类决策（用 drawer 还是 modal、用 tab 还是 segmented）先给一句判断依据再动手，不要两边都实现。

## 禁止清单（AI 味默认值）

出现这些就说明在设计上偷懒了，优先修掉：

- 所有卡片统一 24px 圆角 + 大而模糊的阴影 + 1px 灰边，三层一起上
- 正文纯黑 `#000` 配纯白底，靠「对比度高」当高级
- 一屏三个同等粗细的实心按钮，没有主次
- 动效一律 `300ms linear`，进出场同一条曲线
- 卡片套卡片套卡片，每层都加边框加阴影
- 图标 16px 就只给 16px 热区
- 表单错误统一弹在页面顶部或 toast 里
- 加载一律转圈，不用骨架
- 空状态只有「暂无数据」
- 中文标题套西文的那套大负 tracking（中文不需要 `-0.04em`）
- 阴影用单一 `0 4px 16px rgba(0,0,0,.15)`，没有分层
- 所有文案都用同一种字号，靠颜色区分层级

## 按需加载

| 需要什么 | 读哪个 |
| --- | --- |
| 55 个术语的判定标准、典型值、常见错法 | `references/terms.md` |
| 可直接抄的 CSS / Tailwind / 组件配方 | `references/recipes.md` |

两者都不必预读：先按路由表定位术语，只查用到的那几条。

## 边界

- 动效命名、视觉方向判断、极值压测在术语表和配方里展开，不依赖其他设计 skill
- 改完后的交付自检用 `frontend-ui-review`
- 本 skill 不负责文案、信息架构、技术选型
