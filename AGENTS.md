# 学习助手 - 需求拆解文档

## 产品概述

- **产品类型**: Web 学习工具应用
- **场景类型**: <scene_type>prototype-app</scene_type>
- **目标用户**: 需要通过文件导入生成练习题进行自测的学习者（学生、备考人员、自学者）
- **核心价值**: 将学习资料（txt/pdf/docx/md）快速转化为填空/选择/简答三种题型的练习题，支持练习、错题回顾与本地持久化
- **界面语言**: 中文
- **主题偏好**: 浅色（简洁清爽的学习风格配色）
- **导航模式**: 路径导航
- **导航布局**: Sidebar（左侧学习库导航 + 右侧主内容区，电脑端优化）

---

## 页面结构总览

> **说明**：此表为页面生成的唯一数据源，包含所有页面（一级+二级）

| 页面名称 | 文件名 | 路由 | 页面类型 | 入口来源 |
|---------|-------|------|---------|---------|
| 学习库首页 | `LibraryPage.tsx` | `/` | 一级 | 导航 |
| 练习页 | `PracticePage.tsx` | `/practice/:questionSetId` | 二级 | 学习库首页 → 选择题目集点击"开始练习" |
| 练习结果页 | `PracticeResultPage.tsx` | `/practice/:questionSetId/result` | 二级 | 练习页 → 完成所有题目自动跳转 |
| 错题本 | `WrongBookPage.tsx` | `/wrong-book` | 一级 | 导航 |

---

## 页面布局建议

- **布局模式**: 主从布局（全局 Sidebar + 右侧主内容区）。左侧固定学习库导航（文件列表 + 题目集列表 + 错题本入口），右侧根据路由切换内容。
- **视觉重心**: 主内容区（文件管理 / 出题配置 / 练习答题 / 结果统计），侧边栏为辅助导航。
- **结果承载区**: 
  - 练习页：题目卡片区（填空/选择/简答）+ 进度条 + 提交按钮；初始态为第一道题，无历史答案。
  - 练习结果页：正确率环形图/百分比 + 错题列表（每题含题目、你的答案、正确答案）；初始态为刚完成的练习数据，无历史记录时显示空状态引导。
  - 错题本：错题列表（按题目集分组或时间排序）；初始态为空状态（"暂无错题，去练习吧～"）。

---

## 插件规划

| 插件实例名称 | 基于官方插件 | 业务用途 | 输出模式 | 所属页面 |
|------------|-----------|---------|---------|---------|
| 文档解析器 | `ai-doc-parser` | 解析用户上传的 txt/pdf/docx/md 文件，提取纯文本内容 | unary | 学习库首页 |
| 题目生成器 | `ai-text-generate` | 基于提取的文本内容，生成填空/选择/简答三种题型的结构化题目 | stream | 学习库首页 |

> **链式调用说明**：文件导入 → `ai-doc-parser` 提取文本 → `ai-text-generate` 生成题目。两步串行，第一步 unary 返回全文，第二步 stream 流式输出题目 JSON。

---

## 导航配置

- **导航布局**: Sidebar（左侧固定，电脑端优化）
- **导航项**（仅一级页面）:

| 导航文字 | 路由 | 图标(可选) |
|---------|------|-----------|
| 学习库 | `/` | FolderOpen |
| 错题本 | `/wrong-book` | AlertCircle |

---

## 数据来源声明

| 数据/操作 | 来源类型 | 实现要求 | mock 兜底 |
|---|---|---|---|
| 文件上传与解析 | real-plugin | 调 `ai-doc-parser` 实例，传入用户选择的文件，返回提取的纯文本内容 | 无（插件能力不可 mock） |
| 智能出题（填空/选择/简答） | real-plugin | 调 `ai-text-generate` 实例，传入文件解析后的文本内容 + 题型指令，流式输出结构化题目 JSON | 失败提示（toast "题目生成失败，请重试"） |
| 学习库（文件列表 + 题目集列表） | local-persist | localStorage key=`__study_library`，存储文件元信息和生成的题目集 | 初始空数组 `[]`，首次使用显示导入引导 |
| 错题本 | local-persist | localStorage key=`__study_wrong_book`，存储错题记录（题目内容 + 用户答案 + 正确答案 + 所属题目集） | 初始空数组 `[]`，错题本页显示空状态 |
| 练习进度与答案（单次练习） | demo-mock | 页面内 state（`useState`），练习结束后写入错题本（local-persist），不单独持久化练习进度 | ✅ 本身就是页面内临时状态 |

---

## 功能列表

> **说明**：每个页面/区块的功能点，供页面生成使用

### 学习库首页 (`/`)

- **页面目标**: 管理学习文件与生成的题目集，导入文件并触发智能出题
- **功能点**:
  - **导入文件**: 点击"导入文件"按钮，触发文件选择器（支持 txt/pdf/docx/md），选择后调 `ai-doc-parser` 解析文本，解析完成后在侧边栏显示文件名
  - **文件管理**: 侧边栏展示已导入的文件列表，每个文件支持**重命名**（双击或右键菜单 → 内联编辑 → 回车确认）和**删除**（行内删除按钮 → 确认弹窗 → 删除文件及关联题目集）
  - **智能出题**: 选中一个文件后，右侧主内容区显示出题配置面板，用户勾选需要生成的题型（填空/选择/简答），点击"生成题目"，调 `ai-text-generate` 流式输出题目，生成完成后题目集出现在侧边栏该文件下方
  - **题目集管理**: 侧边栏题目集支持**查看**（点击展开题目预览）、**删除**（行内删除按钮）、**开始练习**（点击题目集旁的"练习"按钮 → 跳转 `/practice/:questionSetId`）
  - **空状态引导**: 无文件时，主内容区显示导入引导（"导入你的第一个学习文件" + 导入按钮）

### 练习页 (`/practice/:questionSetId`)

- **页面目标**: 逐题练习，支持填空/选择/简答三种交互，实时反馈与进度追踪
- **功能点**:
  - **题目展示与切换**: 根据题型渲染不同交互组件（填空：输入框 + 即时校验；选择：4 个选项按钮；简答：多行文本框），顶部显示进度条（当前题号/总题数）
  - **填空即时校验**: 用户输入答案后，实时比对正确答案（忽略大小写与首尾空格），正确显示绿色边框 + ✓，错误显示红色边框 + ✗
  - **选择即时反馈**: 点击选项后，正确选项变绿，错误选项变红并短暂抖动，同时显示正确答案高亮
  - **简答对比**: 用户输入回答后点击"提交"，展开参考答案区域，用户可自行对比，不自动判对错
  - **完成跳转**: 答完所有题目后，自动跳转 `/practice/:questionSetId/result`，携带本次练习的答题记录

### 练习结果页 (`/practice/:questionSetId/result`)

- **页面目标**: 展示本次练习的正确率与错题回顾，支持错题加入错题本
- **功能点**:
  - **正确率展示**: 环形图或大号百分比数字展示正确率（正确题数/总题数），下方附文字总结（如"答对 7/10 题，正确率 70%"）
  - **错题回顾列表**: 列出所有错题（填空/选择答错的 + 简答标记为"需复习"的），每题显示题目内容、用户答案、正确答案
  - **加入错题本**: 错题回顾列表每道错题旁有"加入错题本"按钮，点击后写入 `localStorage`（`__study_wrong_book`），已加入的显示"已加入"状态
  - **返回操作**: 提供"返回学习库"按钮（→ `/`）和"再来一次"按钮（→ `/practice/:questionSetId` 重新练习同一题目集）

### 错题本 (`/wrong-book`)

- **页面目标**: 查看和管理历史错题，支持按题目集筛选与移除
- **功能点**:
  - **错题列表**: 展示所有已加入错题本的题目，按加入时间倒序排列，每条显示题目内容、所属题目集、用户错误答案、正确答案
  - **按题目集筛选**: 顶部提供题目集下拉筛选器，选择后只显示该题目集的错题
  - **移除错题**: 每条错题支持"移除"操作（行内按钮 → 从 `localStorage` 中删除该条记录）
  - **空状态**: 无错题时显示引导文案（"暂无错题，去练习吧～"） + 跳转学习库的按钮

---

## 数据共享配置

| 存储键名 | 数据说明 | 使用页面 |
|---------|---------|---------|
| `__study_library` | 学习库数据，包含文件列表和题目集列表，类型为 `ILibraryData` | 学习库首页 |
| `__study_wrong_book` | 错题本数据，类型为 `IWrongQuestion[]` | 错题本、练习结果页 |

```ts
interface ILibraryData {
  files: ILibraryFile[];
}

interface ILibraryFile {
  id: string;
  name: string;
  type: 'txt' | 'pdf' | 'docx' | 'md';
  importedAt: string; // ISO 日期字符串
  questionSets: IQuestionSet[];
}

interface IQuestionSet {
  id: string;
  fileId: string;
  name: string; // 题目集名称，如"第1章练习题"
  types: ('fill-blank' | 'choice' | 'short-answer')[]; // 包含的题型
  questions: IQuestion[];
  createdAt: string;
}

interface IQuestion {
  id: string;
  type: 'fill-blank' | 'choice' | 'short-answer';
  stem: string; // 题干
  // 填空题
  blankAnswer?: string; // 正确答案（填空）
  // 选择题
  options?: string[]; // 4个选项
  correctOptionIndex?: number; // 正确选项索引 (0-3)
  // 简答题
  referenceAnswer?: string; // 参考答案
}

interface IWrongQuestion {
  id: string;
  questionSetId: string;
  questionSetName: string;
  question: IQuestion;
  userAnswer: string; // 用户提交的答案
  addedAt: string; // 加入错题本的时间
}

-------

<scene_type>prototype-app</scene_type>

# UI 设计指南

## 1. 设计推导依据

- **参考意图**: Free Direction —— 无参考材料，从产品语义与使用场景自主建立视觉方向
- **核心情绪 / 应用类型**: 安静、专注、低认知负荷的个人学习空间，长时间使用的桌面工具
- **独特记忆点**: 纸张与墨色的阅读质感——学习库像一本摊开的笔记本，答题区像试卷上的留白填空，整体氛围克制到只保留学习内容本身

## 2. Art Direction

- **方向名**: 纸墨学习室
- **Design Style**: Editorial 经典排版 + Warm Natural 自然暖调 —— 学习工具需要长时间阅读的舒适感，排版优先于装饰，暖调纸张底色降低屏幕疲劳
- **DNA 参数**: 圆角 subtle（`rounded-md`）/ 阴影 subtle（`shadow-sm`，仅卡片微浮）/ 间距 spacious（`gap-6 p-6`，给内容呼吸感）/ 字体方向 衬线标题 + 无衬线正文 / 装饰手法 细线分隔、留白节奏、微妙的纸张纹理暗示
- **应用类型**: Tool —— 侧边栏导航 + 主内容区，任务流驱动，信息密度中等偏低

## 3. Color System

**色彩关系**: 暖纸白基底 + 墨色文字 + 低饱和鼠尾草绿作为主交互色，整体像一本旧书或笔记本的内页

**配色设计理由**: 
- bg 采用暖调纸白而非纯白，减少长时间阅读的屏幕眩光感
- primary 选用低饱和鼠尾草绿，温和不刺眼，适合学习场景的"正确""通过""完成"语义，避免高饱和蓝/绿的考试压力感
- text 保持深墨色高对比，确保长时间阅读的清晰度
- accent 用极浅的暖灰绿，在 hover、选中态时提供微妙的反馈，不打断阅读流

**主色推导**: 学习场景需要安静、可信、不疲劳的色彩。鼠尾草绿（sage green）天然带有"笔记""草本""温和确认"的语义，比蓝色更温暖，比纯绿更克制，适合知识类产品的品牌锚点

**使用比例**: 60% 暖纸中性色 / 30% 浅灰绿辅助 / 10% 鼠尾草绿 primary

| 角色 | CSS 变量 | Tailwind Class | HSL 值 | 设计说明 |
|---|---|---|---|---|
| bg | `--background` | `bg-background` | hsl(40 20% 97%) | 暖纸白，模拟纸张底色 |
| card | `--card` | `bg-card` | hsl(40 15% 99%) | 卡片和答题区，比 bg 稍亮 |
| text | `--foreground` | `text-foreground` | hsl(30 10% 15%) | 深墨色标题和正文 |
| textMuted | `--muted-foreground` | `text-muted-foreground` | hsl(30 8% 45%) | 占位符、说明文字、文件元信息 |
| primary | `--primary` | `bg-primary` / `text-primary` | hsl(85 15% 42%) | 鼠尾草绿，主按钮、正确状态、激活态 |
| primaryForeground | `--primary-foreground` | `text-primary-foreground` | hsl(40 20% 97%) | primary 上的文字，使用暖纸白 |
| accent | `--accent` | `bg-accent` | hsl(80 12% 93%) | 极浅灰绿，hover/focus 浅底、选中态 |
| accentForeground | `--accent-foreground` | `text-accent-foreground` | hsl(85 10% 35%) | accent 上的文字和图标 |
| border | `--border` | `border-border` | hsl(35 10% 85%) | 细线分隔，模拟纸页边缘 |

**语义色提示**:
- **正确/通过**: bg `hsl(85 20% 92%)` / border `hsl(85 18% 65%)` / text `hsl(85 20% 30%)` — 与 primary 同色系，饱和度对齐
- **错误/提醒**: bg `hsl(10 30% 95%)` / border `hsl(10 25% 70%)` / text `hsl(10 30% 35%)` — 暖红调，饱和度压低以匹配整体克制的色温
- **警告**: bg `hsl(40 35% 93%)` / border `hsl(40 30% 68%)` / text `hsl(40 30% 30%)` — 暖琥珀，不刺眼

## 4. 字体与节奏

- **font-display**: Noto Serif SC — 标题使用衬线体，呼应"书本""笔记"的阅读质感，中文衬线在标题字号下有优雅的墨感
- **font-body**: Noto Sans SC — 正文、界面文字、题目内容使用无衬线体，保证小字号清晰度和长时间阅读的舒适性
- **字号**: H1 text-3xl；H2 text-xl；body text-base；题目内容 text-base 或 text-lg；muted text-sm
- **圆角**: subtle（`rounded-md`）—— 卡片和按钮微圆，保持纸张的方正感，不圆润到玩具化

## 5. 全局布局契约

- **Reference Layout Use**: 按需求结构推导——左侧学习库导航 + 右侧内容区，经典双栏工具布局
- **Page / Section Order**: 学习库列表 → 文件导入 → 出题选择（填空/选择/简答）→ 练习答题 → 结果回顾 → 错题本
- **Standard Content Zone**: 右侧内容区 `max-w-3xl` + `mx-auto`，适合阅读长度的题目文本和答题区域
- **Shell / Frame Alignment**: 侧边栏固定宽度 260px，右侧内容区独立滚动，两者不共享网格
- **Padding & Rhythm**: 侧边栏 `p-4`；内容区 `px-8 py-6`；卡片内 `p-5`；题目间距 `gap-5`
- **Full-bleed Zones**: 无全宽区域，所有内容保持在内容区内
- **Local Narrowing**: 答题卡片、结果面板在内容区内自然居中，不额外收窄
- **Overflow Strategy**: 长文本题目使用 `overflow-y-auto` 在卡片内滚动；文件列表超出侧边栏宽度时省略号截断
- **Flexibility Boundary**: 允许移动端侧边栏折叠为抽屉；全局 max-w、圆角、主色、阴影语言保持一致

## 6. 视觉与动效

- **装饰**: 细线分隔、微妙纸张纹理（可选 CSS 噪点背景）、题目序号使用衬线体小标
- **阴影/边界**: 轻 —— 卡片使用 `shadow-sm` 微浮于纸面，侧边栏与内容区用 1px 细线分隔
- **动效**: 克制 —— 题型切换使用淡入（opacity transition 200ms），答案校验使用底色平滑过渡，正确/错误反馈用柔和的背景色变化而非弹跳或抖动

## 7. 组件原则

- 按钮、表单、菜单、卡片必须有 Default / Hover / Active / Focus / Disabled 状态
- Primary 按钮（生成题目、提交答案）使用鼠尾草绿实底；Secondary（取消、返回）使用 `border` + 透明底；Ghost 操作用 accent 承接 hover
- 填空题输入框使用下划线样式（border-b），模拟试卷填空的视觉习惯
- 选择题选项使用卡片式，选中态切换 accent 底色 + primary 左边框
- 进度条使用 primary 填充 + accent 底色，高度 4px，圆角 `rounded-full`
- 加载状态使用 accent 底色的 Skeleton，空状态用 textMuted 的插画图标 + 引导文字

## 8. Image Direction

- **Image Role**: 无强制图片需求，优先通过排版、色彩和局部图形建立视觉记忆点
- **Image Art Direction**: 若需空状态插画，使用极简线条风格的文具或书籍元素，单色或双色（textMuted + accent），避免复杂插画分散注意力
- **Image Prompt Keywords**: 无
- **Image Avoidance**: 避免通用教育类图标（毕业帽、灯泡、放大镜）、3D 卡通人物、过度装饰的学习场景插画

## 9. Anti-patterns

- **Split personality**: 学习库和答题区使用不同的卡片样式或间距；全站共享暖纸白底 + 细线分隔 + subtle 圆角
- **Phantom tokens**: 编造不存在的 CSS 变量；只使用已定义的 9 个基础色角色
- **Default SaaS drift**: 回退到蓝色主按钮、紫色渐变、白色冷调背景；保持纸墨暖调的独特气质
- **Invisible interaction**: 填空题输入框的 focus 态、选择题的 hover 和选中态、按钮的 focus-visible 都要有明确的视觉变化
- **Mono-hue tyranny**: 鼠尾草绿同时用于主按钮、图标、链接、进度条和正确状态；primary 只给 CTA 和正确确认，其余用 accent 和中性色
- **Status color drift**: 错误红色过于鲜艳刺眼；语义色饱和度需与 primary 对齐，保持在低饱和暖调范围内
- **Over-decorated empty states**: 空学习库不要用复杂插画或大段文字；用一行 textMuted 引导 + 一个导入按钮即可