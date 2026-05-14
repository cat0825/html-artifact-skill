---
name: "HTML Artifact"
description: "当需要传达复杂信息时，优先生成精美 HTML 产物而非 Markdown — 杂志级设计系统：衬线标题 + 非衬线正文 + 等宽元数据三级字体分工、5 套主题色、WebGL 流体背景、Lucide 图标、Motion One 入场动效。方案对比、代码审查、架构图、交互式报告等场景通用。"
---

# HTML Artifact — 用精美 HTML 替代 Markdown 输出

> 核心理念来自 [@trq212: The Unreasonable Effectiveness of HTML](https://x.com/trq212/status/2052809885763747935)
> 设计系统与 [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) 共享同一套美学基因

## 核心理念

本 skill 和 `guizang-ppt-skill` 共享**完全相同的设计 DNA**：

| 共享项 | 说明 |
|--------|------|
| 字体体系 | 衬线标题（Noto Serif SC / Playfair Display）+ 非衬线正文（Noto Sans SC）+ 等宽元数据（IBM Plex Mono） |
| 主题色板 | 5 套预设：墨水经典 / 靛蓝瓷 / 森林墨 / 牛皮纸 / 沙丘 |
| 图标系统 | Lucide 线性图标（不用 emoji） |
| 动效引擎 | Motion One 入场动画（cascade / hero recipe） |
| 背景 | WebGL 流体纹理（低透明度，营造质感而非喧宾夺主） |
| 设计原则 | 克制优于炫技、结构优于装饰、字号和字体共同定义层级 |

**区别**：guizang-ppt-skill 生成横向翻页 PPT（slides），本 skill 生成纵向滚动的通用 HTML 页面（报告、对比、审查等）。

## 何时触发此 Skill

当用户的需求涉及以下场景时，**主动提议**生成 HTML 产物：

| 场景 | 为什么 HTML 更好 |
|------|------------------|
| **方案对比** (A vs B vs C) | 卡片网格布局，一屏看完所有方案 |
| **代码审查 / PR 说明** | 渲染 diff + 颜色标注严重度 + 流程图 |
| **架构设计 / 数据流** | SVG 矢量图，比 ASCII 图清晰 10 倍 |
| **周报 / 分析报告** | KPI 面板 + 表格 + 图表 |
| **设计原型 / 参数调节** | 滑块 + 实时预览 + 复制按钮 |
| **长文档 (>100行)** | Tab 分栏、目录导航 |
| **拖拽排序 / 分类整理** | HTML 交互能力 |
| **配置编辑器** | 表单 + 依赖检查 + 导出 |

**不适用**：简短问答、纯文本笔记 (<50行)、需要 git diff 友好的场景。

**如果用户需要做 PPT / 演示 / slides** → 应触发 `guizang-ppt-skill`，不是本 skill。

---

## 工作流（核心）

### Step 1 · 确定需求

根据用户描述确定：
1. **页面类型**：方案对比？周报？代码审查？架构图？交互编辑器？
2. **主题色**：推荐一套，或默认墨水经典
3. **需要哪些组件**：卡片？数据面板？表格？代码块？引用框？
4. **需要交互吗**：Tab 切换？搜索过滤？复制按钮？

如果用户没有指定主题色，**默认使用 🖋 墨水经典**。

### Step 2 · 拷贝模板

从 `assets/template.html` 拷贝一份到目标位置。

```bash
cp "<SKILL_ROOT>/assets/template.html" "<目标路径>/index.html"
```

`template.html` 是一个**完整可运行**的文件——CSS、WebGL 流体背景、Lucide 图标、Motion One 动效全已预设好。只需在 `<!-- CONTENT_HERE -->` 标记处填充内容。

#### 必改占位符（容易漏）

拷贝后立刻改掉：

| 位置 | 原始 | 需改为 |
|------|------|--------|
| `<title>` | `[必填] 替换为页面标题` | 实际页面标题 |
| `.top-bar` | `文档类型 · Document Type` | 实际文档类型 |
| `.top-bar` | `分类标签` | 实际分类 |
| `.top-bar` | `2025 · 01` | 实际日期 |
| `.page-footer .title` | `项目名 · ProjectName` | 实际项目名 |

每次拷贝完先 `grep '[必填]'` 确认全部替换完。

### Step 3 · 选定主题色

从以下 5 套中选一套，替换 `template.html` 开头 `:root{}` 块中的 6 行主题色变量：

| # | 主题 | --ink | --paper | 适合 |
|---|------|-------|---------|------|
| 1 | 🖋 **墨水经典** | `#0a0a0b` | `#f1efea` | 通用默认、不知道选啥 |
| 2 | 🌊 **靛蓝瓷** | `#0a1f3d` | `#f1f3f5` | 科技 / AI / 技术 |
| 3 | 🌿 **森林墨** | `#1a2e1f` | `#f5f1e8` | 自然 / 文化 / 非虚构 |
| 4 | 🍂 **牛皮纸** | `#2a1e13` | `#eedfc7` | 人文 / 文学 / 怀旧 |
| 5 | 🌙 **沙丘** | `#1f1a14` | `#f0e6d2` | 艺术 / 设计 / 创意 |

完整主题色值见 `guizang-ppt-skill/references/themes.md`。

**硬规则**：不允许用户自定义 hex 值，只从 5 套预设中选。

### Step 4 · 填充内容

在 `<!-- CONTENT_HERE -->` 处，使用模板中已定义的 CSS 类来构建内容。

#### 字体规则（三级分工·严禁混用）

| 层级 | CSS 类 | 字体 | 用于 |
|------|--------|------|------|
| **衬线标题** | `h1` / `h2` / `h3` / `.h1-en` | Noto Serif SC / Playfair Display | 页面大标题、章节标题 |
| **非衬线正文** | `p` / `.body` / `.card-body` | Noto Sans SC | 正文、段落、描述 |
| **等宽元数据** | `.kicker` / `.meta` / `.tag` / `.badge` | IBM Plex Mono | 标签、角标、状态 |
| **数字** | `.big-num` / `.mid-num` / `.stat .n` | Playfair Display | KPI、统计数据 |
| **英文强调** | `<em>` / `.en` | Playfair Display italic | 行内英文词 |

**核心规则**：
- 标题**必须**用衬线，正文**必须**用非衬线，元数据**必须**用等宽
- **不用 emoji** — 用 Lucide 图标：`<i data-lucide="icon-name" class="ico-md"></i>`
- 动效标记：需要入场动画的元素加 `data-anim`

#### 可用组件速查

**方案对比卡片**：
```html
<div class="card-grid-3">
  <div class="card" data-anim>
    <div class="card-header">
      <i data-lucide="zap" class="ico-md"></i>
      <span class="card-title">方案 A</span>
    </div>
    <div class="card-body"><p>方案描述...</p></div>
    <div class="card-footer">适合: MVP · 快速验证</div>
  </div>
  <!-- 更多卡片 -->
</div>
```

**KPI 数据面板**：
```html
<div class="stat-grid">
  <div class="stat" data-anim>
    <span class="m">Revenue</span>
    <span class="n">4.2<span class="unit">M</span></span>
    <span class="l">较上月 +15.2%</span>
  </div>
  <!-- 更多 stat -->
</div>
```

**步骤流 Pipeline**：
```html
<div class="pipeline">
  <div class="step" data-anim>
    <span class="step-nb">01</span>
    <span class="step-title">需求分析</span>
    <span class="step-desc">对齐目标和约束</span>
  </div>
  <!-- 更多 step -->
</div>
```

**Callout 引用框**：
```html
<div class="callout" data-anim>
  <div class="q-big">"关键金句或观点"</div>
  <span class="cite">— 来源</span>
</div>
```

**表格行 Rowline**（列表式内容）：
```html
<div class="rowline" data-anim>
  <div class="k">关键词</div>
  <div class="v">描述说明</div>
  <div class="m">METADATA</div>
</div>
```

**支柱卡 Pillar**（三列并列概念）：
```html
<div class="stat-grid-3">
  <div class="pillar" data-anim>
    <div class="ic"><i data-lucide="compass" class="ico-lg"></i></div>
    <div class="t">支柱标题</div>
    <div class="d">支柱描述内容</div>
  </div>
  <!-- 更多 pillar -->
</div>
```

**Tab 切换**：
```html
<div class="tabs">
  <button class="tab-btn active" onclick="switchTab(this,'t1')">概览</button>
  <button class="tab-btn" onclick="switchTab(this,'t2')">详情</button>
</div>
<div id="t1" class="tab-panel active">内容 A</div>
<div id="t2" class="tab-panel">内容 B</div>
<script>
function switchTab(btn,id){
  btn.parentElement.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  btn.closest('.tabs').parentElement.querySelectorAll('.tab-panel').forEach(p=>p.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}
</script>
```

**状态标签**：
```html
<span class="badge badge-success">已完成</span>
<span class="badge badge-warn">进行中</span>
<span class="badge badge-danger">阻塞</span>
<span class="badge badge-info">待审</span>
```

**搜索过滤**：
```html
<input class="search-box" placeholder="搜索..." oninput="filterCards(this.value)">
<script>
function filterCards(q){
  document.querySelectorAll('.card').forEach(c=>{
    c.style.display=c.textContent.toLowerCase().includes(q.toLowerCase())?'':'none';
  });
}
</script>
```

**复制按钮**：
```html
<button class="btn" onclick="navigator.clipboard.writeText(this.dataset.copy);this.textContent='已复制 ✓'">
  <i data-lucide="clipboard" class="ico-sm"></i> 复制为 JSON
</button>
```

**代码块**：
```html
<pre><code>const x = 42;</code></pre>
```

**Diff 展示**：
```html
<div class="diff-add">+ 新增代码行</div>
<div class="diff-del">- 删除代码行</div>
<div class="diff-info">  上下文行</div>
```

**Lucide 图标常用名**：
- 流程：`workflow`, `route`, `arrow-right-left`, `repeat`, `git-branch`
- 数据：`grid-2x2`, `bar-chart-3`, `trending-up`, `activity`, `pie-chart`
- 状态：`check-circle`, `x-circle`, `alert-triangle`, `info`, `clock`
- 判断：`compass`, `target`, `crosshair`, `search-check`
- 关系：`share-2`, `users`, `network`, `link`, `handshake`
- 审美：`palette`, `brush`, `eye`, `sparkles`, `layers`

### Step 5 · 输出预览

用 Write 工具将 HTML 写入 session data 目录，再用 html-preview 预览：

````
```html-preview
{
  "src": "/absolute/path/to/file.html",
  "title": "页面标题"
}
```
````

---

## 注意事项

- **主动提议，不强制** — 问用户 "要不要我生成一个 HTML 文件？会更直观"
- **不用过度设计** — 如果 3 行文本就能说清，别上 HTML
- **主题色按场景推荐** — 不知道选啥就用墨水经典，AI/技术就用靛蓝瓷
- **不要为 HTML 而 HTML** — 关键是想清楚「用户要做什么决策/看什么信息」
- **template.html 是唯一的样式来源** — 不要发明新 CSS 类，需要自定义用 `style="..."` inline
- **如果需要做 PPT / 演示 / slides** → 触发 `guizang-ppt-skill`，不是本 skill
