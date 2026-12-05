# 修复配方（可直接抄）

> 示例里的 hex、渐变、阴影只用于说明结构；落地时按 [design-rules.md](design-rules.md) 和 SKILL.md 的硬规则收敛，组件只用语义 token。

按术语分组。Tailwind 写法按 v3/v4 通用语法，纯 CSS 版本一并给出。数值是默认起点，项目有 token 时替换成 token。

---

## A. 间距与分组

```css
/* 三档留白建立节奏，不要出现 13px / 17px 这种孤立值 */
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  --space-16: 64px;
}

/* 卡片：内边距 + 内部行间距，两者别相等（否则内外分不清） */
.card {
  padding: var(--space-4);          /* 16px */
  display: flex;
  flex-direction: column;
  gap: var(--space-2);              /* 8px */
}

/* 分组：组内:组间 ≈ 1:3，用相邻兄弟选择器而不是给每项加 margin */
.field + .field { margin-top: var(--space-4); }
.field  > .label { margin-bottom: 6px; }   /* 标签贴着自己的控件 */

/* 正文行高，中文别低于 1.5 */
.prose { font-size: 15px; line-height: 1.7; }
h2     { font-size: 24px; line-height: 1.25; }
.meta  { font-size: 12px; line-height: 1.35; }

/* 发丝分隔线：优先用间距，线只做最低限度的断开 */
.divider { height: 1px; background: rgb(0 0 0 / 8%); }
```

```html
<!-- Tailwind 等价 -->
<div class="flex flex-col gap-2 p-4">…</div>
<div class="mt-4 space-y-1.5">…</div>
```

---

## B. 层级与字体

```css
/* 三档字阶 + 三档灰，同屏不超过 3×3 */
:root {
  --text-1: 20px;  --ink-1: #171717;   /* 主体 */
  --text-2: 14px;  --ink-2: #404040;   /* 正文 */
  --text-3: 12px;  --ink-3: #737373;   /* 次要 */
}

/* 会变的数字一律等宽 */
.num, .price, .timer, td.numeric {
  font-variant-numeric: tabular-nums;
  font-feature-settings: "tnum" 1;
}

/* 短标题均衡断行，长正文用 pretty */
h1, h2, h3 { text-wrap: balance; }
p          { text-wrap: pretty; }

/* 行数截断：注意必须配 -webkit-box */
.clamp-2 {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  overflow: hidden;
}

/* 数字 + 单位基线对齐 */
.price { display: flex; align-items: baseline; gap: 2px; }
.price small { font-size: 12px; }

/* 中文字距：不要套西文的负 tracking，需要时用极小正值 */
:lang(zh) h1 { letter-spacing: 0; }
.small-caps { font-size: 11px; text-transform: uppercase; letter-spacing: .08em; }
```

---

## C. 色彩

```css
/* 灰阶三级 + 语义色，语义色只表达状态 */
:root {
  --ink-1: #171717;   /* 18:1 */
  --ink-2: #737373;   /* 4.7:1，刚好过 AA */
  --ink-3: #a3a3a3;   /* 仅装饰与禁用态，不承载信息 */

  --success: #16a34a;
  --warning: #d97706;
  --danger:  #dc2626;
}

/* 状态标签：同色相浅底 + 同色深字，不用满饱和实色 */
.badge {
  background: color-mix(in oklab, var(--success) 10%, white);
  color: color-mix(in oklab, var(--success) 72%, black);
  box-shadow: inset 0 0 0 1px color-mix(in oklab, var(--success) 22%, white);
  padding: 2px 8px;
  border-radius: 999px;
  font-size: 12px;
  line-height: 1.4;
}
.badge--danger {
  background: color-mix(in oklab, var(--danger) 10%, white);
  color: color-mix(in oklab, var(--danger) 72%, black);
  box-shadow: inset 0 0 0 1px color-mix(in oklab, var(--danger) 22%, white);
}

/* 强调色只给主操作；次级按钮不要实心 */
.btn-primary   { background: var(--accent); color: #fff; }
.btn-secondary { background: transparent; box-shadow: inset 0 0 0 1px rgb(0 0 0 / 10%); }
.btn-ghost     { background: transparent; }
```

不支持 `color-mix` 的环境用固定 hex：`#ecfdf3` 底 / `#15803d` 字 / `#bbf7d0` 边。

---

## D. 表面

```css
/* 同心圆角：内层永远用公式算，别写死 */
.panel { --r: 20px; --pad: 10px; border-radius: var(--r); padding: var(--pad); }
.panel .thumb { border-radius: calc(var(--r) - var(--pad)); }   /* 10px */

/* 层叠阴影：近距离锐利、远距离柔和，透明度都压到 5% 以内 */
:root {
  --shadow-1: 0 1px 2px rgb(0 0 0 / 5%), 0 1px 1px -1px rgb(0 0 0 / 5%);
  --shadow-2: 0 1px 2px rgb(0 0 0 / 5%), 0 4px 8px -2px rgb(0 0 0 / 5%), 0 8px 16px -4px rgb(0 0 0 / 4%);
  --shadow-3: 0 2px 4px rgb(0 0 0 / 4%), 0 8px 16px -4px rgb(0 0 0 / 6%), 0 24px 40px -12px rgb(0 0 0 / 8%);
  --hairline: inset 0 0 0 0.5px rgb(0 0 0 / 10%);
}
.float { box-shadow: var(--shadow-2), var(--hairline); }

/* 蒙层 */
.scrim { position: fixed; inset: 0; background: rgb(0 0 0 / 40%); }
@supports (backdrop-filter: blur(8px)) {
  .scrim { background: rgb(0 0 0 / 28%); backdrop-filter: blur(8px); }
}

/* 边缘渐隐：暗示还能滚 */
.edge-fade {
  mask-image: linear-gradient(to right, #000 82%, transparent);
  -webkit-mask-image: linear-gradient(to right, #000 82%, transparent);
}

/* 吸顶头部：不透明 + 细线，滚动后才加阴影 */
.sticky-head {
  position: sticky; top: 0; z-index: 10;
  background: var(--bg);
  box-shadow: inset 0 -0.5px 0 rgb(0 0 0 / 10%);
}
.sticky-head[data-scrolled="true"] {
  box-shadow: inset 0 -0.5px 0 rgb(0 0 0 / 10%), 0 4px 12px -6px rgb(0 0 0 / 12%);
}
```

```css
/* 视觉对齐：不规则形状手动挪 1–3px（数据驱动，别用 !important 硬猜） */
.play-icon { transform: translateX(1.5px); }   /* 三角形重心偏左 */
```

---

## E. 动效

```css
:root {
  --ease-out: cubic-bezier(.32, .72, 0, 1);   /* 进场、位移、展开 */
  --ease-in:  cubic-bezier(.4, 0, 1, 1);      /* 退出 */
  --ease-io:  cubic-bezier(.4, 0, .2, 1);     /* 原位切换 */
  --dur-1: 120ms;  --dur-2: 200ms;  --dur-3: 280ms;
}

/* 限定属性，不要 transition: all */
.btn { transition: background-color var(--dur-1) var(--ease-out),
                   transform var(--dur-1) var(--ease-out); }
.btn:active { transform: scale(.97); }

/* 浮层从触发点长出 */
.popover {
  transform-origin: var(--origin, top right);
  animation: pop var(--dur-3) var(--ease-out) both;
}
@keyframes pop {
  from { opacity: 0; transform: scale(.92) translateY(-4px); }
  to   { opacity: 1; transform: none; }
}

/* 列表错峰：50ms/项，超过 8 项不再错峰 */
.list > * { animation: rise var(--dur-2) var(--ease-out) both; }
.list > *:nth-child(1) { animation-delay: 0ms; }
.list > *:nth-child(2) { animation-delay: 50ms; }
.list > *:nth-child(3) { animation-delay: 100ms; }

/* 无障碍：动效必须能关掉 */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: .01ms !important;
    scroll-behavior: auto !important;
  }
}
```

```tsx
// 弹簧与方向性切换（Framer Motion）
<motion.div
  layout
  transition={{ type: "spring", stiffness: 400, damping: 30 }}
/>

// 共享元素：同名 layoutId，两端尺寸差大时给足时间
<motion.img layoutId={`cover-${id}`} transition={{ duration: .52, ease: [.32,.72,0,1] }} />

// 方向性：前进 right → 0，返回 0 → right；父级反向轻微位移
const variants = { enter: { x: 24, opacity: 0 }, center: { x: 0, opacity: 1 }, exit: { x: 24, opacity: 0 } };
```

```tsx
// View Transition API 做同页状态切换，记得降级
if (document.startViewTransition && !matchMedia("(prefers-reduced-motion: reduce)").matches) {
  document.startViewTransition(update);
} else update();
```

---

## F. 控件与状态

```html
<!-- 点击热区：视觉 16px，热区 44×44 -->
<button class="grid size-11 place-items-center rounded-lg" aria-label="更多">
  <svg class="size-4" aria-hidden="true">…</svg>
</button>

<!-- 空状态：图标 + 一句说明 + 一个动作 -->
<div class="flex flex-col items-center gap-3 py-12 text-center">
  <svg class="size-5 text-[#a3a3a3]" aria-hidden="true">…</svg>
  <p class="text-sm text-[#737373]">这个项目还没有报告。</p>
  <button class="text-sm font-medium">新建报告</button>
</div>
```

```tsx
// 行内校验：错误跟着字段，onBlur 或提交后触发
<label className="block">
  <span className="mb-1.5 block text-xs text-[#737373]">确认密码</span>
  <input
    aria-invalid={!!err}
    aria-describedby={err ? "confirm-err" : undefined}
    className={err ? "border-[#dc2626]" : ""}
    onBlur={validate}
  />
  {err && <p id="confirm-err" className="mt-1 text-xs text-[#dc2626]">{err}</p>}
</label>
```

```tsx
// tabs 换页面 / segmented 换同一数据的视角
{/* 页面级 */}
<div role="tablist">{tabs.map(t => <button role="tab" aria-selected={t.id === cur} />)}</div>

{/* 同一数据的时间范围 */}
<div role="group" className="inline-flex rounded-lg p-0.5" style={{ background: "#f5f5f5" }}>
  {["7D","30D","90D"].map(r => (
    <button key={r} aria-pressed={range === r} className="rounded-md px-2.5 py-1 text-xs">{r}</button>
  ))}
</div>
```

```tsx
// 骨架与真实内容同尺寸，避免加载后跳版
<div className="flex items-center gap-3 p-4">
  <div className="size-8 animate-pulse rounded-full bg-[#f2f2f2]" />
  <div className="flex-1 space-y-1.5">
    <div className="h-3 w-1/3 animate-pulse rounded bg-[#f2f2f2]" />
    <div className="h-3 w-2/3 animate-pulse rounded bg-[#f2f2f2]" />
  </div>
</div>
```

---

## G. AI 界面

```tsx
// Prompt Composer：自动增高 + Enter 发送 / Shift+Enter 换行
<textarea
  rows={1}
  className="max-h-[168px] w-full resize-none overflow-y-auto"
  onKeyDown={(e) => {
    if (e.key === "Enter" && !e.shiftKey && !e.nativeEvent.isComposing) {
      e.preventDefault();
      send();
    }
  }}
/>
```

```css
/* 现代浏览器可直接用 field-sizing，旧环境用滚动高度同步 */
.composer { field-sizing: content; max-height: 168px; }
```

```tsx
// 流式文字：尾部光标 + 可停止
<p className="whitespace-pre-wrap text-[15px] leading-7">
  {text}
  {streaming && <span className="ml-0.5 inline-block h-4 w-[2px] animate-pulse bg-[#171717] align-[-2px]" />}
</p>
{streaming && <button onClick={stop}>停止生成</button>}
```

```tsx
// 思考折叠：默认收起成一行
<details className="my-2 text-xs text-[#737373]">
  <summary className="cursor-pointer">思考了 {seconds} 秒</summary>
  <pre className="mt-2 whitespace-pre-wrap text-[#737373]">{reasoning}</pre>
</details>
```

```tsx
// 引用标：行内上标数字
<span className="align-super text-[10px] text-[#737373]" role="doc-noteref">1</span>
```

```tsx
// diff：单行内标记增删
<div className="text-sm leading-7">
  <del className="bg-[#dc2626]/10 text-[#dc2626] line-through decoration-[#dc2626]/50">旧的措辞</del>
  <ins className="bg-[#16a34a]/10 text-[#15803d] no-underline">新的措辞</ins>
</div>
```

```tsx
// 撤销提示：先做，再给 5–8 秒后悔期
toast.custom((t) => (
  <div className="flex items-center gap-4 rounded-xl bg-[#171717] px-4 py-2.5 text-sm text-white">
    <span>已归档</span>
    <button onClick={() => { undo(); toast.dismiss(t); }}>撤销</button>
  </div>
), { duration: 6000 });
```

```tsx
// 工具调用步骤：一行一步 + 状态
<ul className="space-y-1.5 text-sm">
  {steps.map((s) => (
    <li key={s.id} className="flex items-center gap-2 text-[#404040]">
      <span className="size-1.5 rounded-full" style={{ background: s.status === "failed" ? "#dc2626" : s.status === "running" ? "#d97706" : "#16a34a" }} />
      {s.label}
    </li>
  ))}
</ul>
```

```tsx
// 推荐提问：点了填入输入框，不直接发送
<div className="flex flex-wrap gap-2">
  {suggestions.map((s) => (
    <button key={s} onClick={() => setDraft(s)} className="rounded-full px-3 py-1.5 text-xs" style={{ boxShadow: "inset 0 0 0 1px rgb(0 0 0 / 8%)" }}>
      {s}
    </button>
  ))}
</div>
```
