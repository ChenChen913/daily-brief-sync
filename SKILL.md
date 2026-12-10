---
name: daily-brief-sync
description: "编排 AIHOT 资讯与 GitHub Trending 仓库数据，刷新单文件离线 HTML 每日简报：读取页面内联 JSON 契约、抓取两组数据源、分类排序、写回 #brief-data 与 #trending-data、静态与浏览器校验、备份并交付。用户要求更新每日 AI 简报、刷新 GitHub 开源项目榜单、检查简报页面渲染与链接可用性，或定时任务触发每日简报同步时使用。依赖 aihot、github-trending-digest、browser-use-automation 三个子 Skill。"
---

# 每日简报同步

## 1. 定位与边界

本 Skill 是单文件离线 HTML 每日简报的总装编排层：把 AIHOT 资讯、GitHub Trending 仓库、页面数据契约、分类排序、校验与交付串成固定流程。

- 只改数据，不改页面：日常更新只替换 `#brief-data`、`#trending-data` 两个 `<script type="application/json">` 节点内的 JSON。
- 页面有手机版与电脑版两份，数据必须同步写入，选用规则见 2.1。
- 不重复实现子 Skill 的抓取规则；接口参数、DOM 选择器、浏览器操作以对应子 Skill 为准。
- 数据必须来自实时接口或实时页面；无法确认的字段直接省略，禁止虚构链接、Star、Fork、License、功能承诺或榜单。
- 页面保持离线可用：不新增外部 CDN、字体、脚本、图片或网络请求。
- 不手写卡片 HTML，不改 CSS class、渲染函数、事件监听、按钮与 `window.IntelHub` 接口。

## 2. 目录与依赖

```text
daily-brief-sync/
├── SKILL.md                     # 本文件：总装编排
├── agents/doubao.yaml           # 豆包侧显示名与默认提示词
├── references/
│   ├── data-contract.md         # 两个 JSON 节点的字段契约
│   ├── validation-checklist.md  # 静态校验、浏览器校验、交付记录
│   └── dependencies.md          # 依赖项目来源、版本、许可与同步方式
├── assets/
│   ├── 每日简报.html             # 手机版页面本体：窄屏优先
│   └── 每日简报-电脑版.html       # 电脑版页面本体：宽屏优先，与手机版同契约同脚本
└── skills/
    ├── aihot/                   # 外部开源项目，原样副本
    ├── github-trending-digest/   # 本项目自建
    └── browser-use-automation/  # 运行环境内置 Skill 的流水线裁剪副本
```

| 子 Skill | 角色 | 来源 | 外部开源 |
|---|---|---|---|
| `aihot` | AIHOT 资讯数据源（匿名只读 GET） | KKKKhazix/khazix-skills 的 `aihot/` 目录（MIT，作者 Virxact） | 是 |
| `github-trending-digest` | GitHub Trending 页面 DOM 提取与字段归一化 | 本项目自建，数据源为 github.com/trending | 否 |
| `browser-use-automation` | 浏览器操作、DOM 提取、本地 HTML 渲染校验 | 运行环境内置 Skill；本包为流水线裁剪副本 | 否 |

依赖项目的仓库地址、版本、许可与服务条款边界见 [references/dependencies.md](references/dependencies.md)。

### 2.1 页面版本与选用优先级

`assets/` 下有两份页面，**数据契约、脚本逻辑、`window.IntelHub` 接口完全一致**，只有布局、配色与卡片结构不同：

| 版本 | 文件 | 适用场景 | 优先规则 |
|---|---|---|---|
| 手机版 | `assets/每日简报.html` | 手机、窄屏、聊天内预览、竖屏截图 | 视口宽度 < 1024px 时优先看这一份 |
| 电脑版 | `assets/每日简报-电脑版.html` | 桌面浏览器、宽屏、大屏投屏 | 视口宽度 ≥ 1024px 时优先看这一份 |

选用与维护规则：

1. 先判断用户要在什么设备上看：手机或窄屏给手机版，电脑或宽屏给电脑版；不确定时默认给电脑版，并同时说明手机版路径。
2. 两份文件必须写入**同一份 JSON**（`#brief-data` 与 `#trending-data` 完全相同），不允许只更新其中一份。
3. 只改数据时，两份都只替换 JSON；改页面结构、样式、渲染函数或事件时，两份都要改，并各自重新校验。
4. 电脑版不是手机版的放大版：它是独立的桌面布局（顶部应用栏、宽容器、三列卡片网格），配色与手机版相近但不同，不要把手机版样式直接搬过去。
5. 交付时按设备给出对应文件；两份都更新时，把两个路径都写清楚。

读取顺序与优先级：

1. 执行前按顺序重读 `aihot` → `github-trending-digest` → `browser-use-automation` 的 `SKILL.md`。
2. 运行环境已安装同名 Skill 时以已安装版本为准；未安装时读取本文件夹 `skills/<name>/SKILL.md`。
3. `browser-use-automation` 与运行环境内置 Skill 同名：内置版本优先，本副本只作流水线细则与离线备份，不要把它覆盖安装到 `.user_skills`。
4. 冲突时：抓取与浏览器执行细节以子 Skill 为准；页面契约、校验与交付以本文件为准。

## 3. 输入与输出

输入：

- 项目目录中最新的 `每日简报.html` 与 `每日简报-电脑版.html`；两份都要处理，缺哪份就从 `assets/` 复制同名文件补上。
- 项目目录没有时，把本 Skill 的 `assets/每日简报.html` 与 `assets/每日简报-电脑版.html` 复制到项目目录作为起点；其中的页面结构、样式与渲染逻辑是唯一模板，现有数据会被本次更新覆盖。
- 用户指定的资讯条数、仓库条数、语言或周期；未指定时沿用页面现有配置与当前默认数量。

不要把 `每日简报界面*.html`、`*.backup-*.html`、`每日简报-Skill打包.zip`、`legacy-prompts/`、上传附件或临时脚本当成模板，它们是历史版本、备份或素材。`每日简报-电脑版.html` 是正式模板，不是备份，不要跳过。

输出：

- 就地更新的 `每日简报.html` 与 `每日简报-电脑版.html`，两份的 JSON 内容必须一致。
- 备份 `.brief-backups/YYYYMMDD-HHMMSS-每日简报.html` 与 `.brief-backups/YYYYMMDD-HHMMSS-每日简报-电脑版.html`，并向 `.brief-backups/CHANGELOG.md` 追加时间、变更范围、数据条数与异常项。
- 交付时按设备展示对应版本，不展示备份与中间文件。

## 4. 标准流程

### 4.1 预检与备份

1. 定位最新的 `每日简报.html` 与 `每日简报-电脑版.html`（项目目录没有时从 `assets/` 复制同名文件）；确认不是上传附件、历史备份或临时脚本。
2. 读页面顶部「AI AGENT DATA UPDATE GUIDE」与两个 JSON 节点上方的「数据契约」注释；页面注释与 [references/data-contract.md](references/data-contract.md) 冲突时以页面注释为准。
3. 覆盖写回前把两份上一版分别复制到 `.brief-backups/YYYYMMDD-HHMMSS-每日简报.html` 与 `.brief-backups/YYYYMMDD-HHMMSS-每日简报-电脑版.html`，并追加 CHANGELOG。
4. 确认清理边界：只删除项目目录中已被新版替代的旧生成 HTML；不删备份、附件、脚本、压缩包与非 HTML 源文件。

### 4.2 读取数据契约

核心约束（完整字段见 [references/data-contract.md](references/data-contract.md)）：

- `#brief-data` 顶层 7 个字段必填且类型固定；`categories` 固定 `hot`、`agent`、`model` 三个数组。
- `#trending-data` 顶层为 `meta` 与 `boards`；`boards` 固定 `zh`、`en` 两组，每组按周期 ID 放数组。
- `meta.periods` 是周期按钮与周期校验的唯一配置来源；不手写按钮、不复制切换逻辑。
- 条目必填字段缺失会进入异常视图或整条不渲染；可选字段缺失直接省略，不写空字符串或占位词。

### 4.3 抓取并组装 AIHOT 资讯

1. 按 `aihot` Skill 请求 `https://aihot.news/api/v1/agent/latest?limit=30`（`limit` 范围 1–30，参数以 `https://aihot.news/api/v1/agent` 的说明为准）。
2. 再请求 `https://aihot.news/api/v1/agent/hot`，取前 5 名作为置顶 Top5。
3. 从返回的中文 Markdown 解析标题、条目链接、来源、发布时间与摘要；不要把接口地址、参数、User-Agent 写进简报。
4. 归入现有分组：
   - `hot`：通用热点、行业动态、产品发布、论文等非 Agent、非模型条目。
   - `agent`：Agent、智能体、多 Agent、Skill、MCP、机器人、工作流、编码助手等。
   - `model`：模型、嵌入模型、语音模型、图像模型等模型条目。
5. Top5 先按 URL 精确匹配现有条目，再按标题与主体有限模糊匹配；匹配到的旧条目从原分组移除，避免同一事件两张卡。
6. Top5 排在 `hot` 最前，`tag` 写「最热 Top N」，`metric` 写「AIHOT 热点榜」；其余条目保持原分组与相对顺序。
7. 链接用 AIHOT 返回的条目链接（当前为 `https://aihot.news/items/…`），不凭标题拼接、不改写域名；摘要只基于返回内容。

### 4.4 抓取并组装 GitHub Trending

1. 按 `github-trending-digest` Skill，用浏览器打开实时页面，按 `spoken_language_code=zh|en` × `since=daily|weekly|monthly` 抓取。
2. 官方 Trending 没有年榜：不要请求 `since=yearly`；`boards.*.yearly` 保持空数组，页面自动显示「未采集」并禁用按钮；禁止把日、周、月数据复制成年榜。
3. `rank` 用该分组页面内的实际顺序；页面条目不足时按实际数量写入，不补齐、不跨周期借用。
4. 链接必须来自 DOM `href`；总 Star 与 Fork 可从页面 stargazers、forks 链接提取（页面支持 `starsTotal`、`forks`），License 与协议拿不到就省略。
5. 周期增量写入对应字段（`starsDeltaDaily`、`starsDeltaWeekly`、`starsDeltaMonthly`），值写成 `+` 前缀的页面数字，去掉 `stars today / this week / this month` 文案。
6. `topics` 只用 `Agent`、`LLM`、`DevTools`、`Multimodal`、`Other`，未知用途归 `Other`；`docLang` 与所在分组一致。
7. `summaryZh` 基于官方描述生成；已有中文简介的仓库可沿用旧 `summaryZh`；不编造 README 未载明的显存、协议、功能承诺或性能指标。

### 4.5 写回 HTML

1. 只替换两个 `<script type="application/json">` 节点内的 JSON；写回前用 `JSON.parse` 校验。
2. **手机版与电脑版写入同一份 JSON**：先在一份里完成替换与校验，再把这两段 JSON 原样搬到另一份，保证两份内容逐字符一致。
3. JSON 文本中不得出现 `</script`（大小写不敏感）；出现时写成 `<\/script`，否则页面会被截断。
4. 保持原文件的缩进与字段顺序风格（2 空格），不要整文件重排或重写 HTML。
5. 不改动导航、Tab、周期按钮、话题筛选、CSS class、卡片结构、事件监听与 `window.IntelHub` 接口；两份页面的这些部分各自独立，不要互相覆盖。
6. 同步更新时间：`date`、`sources`、`updatedAt`，以及 `meta.updatedAt`、`meta.boardUpdatedAt[lang][period]`、条目 `collectedAt`；时间以本次抓取时刻为准。
7. 写回前复核：URL 去重、分组键完整、周期数组与 `meta.periods` 对应、空周期没有被误填。

### 4.6 静态校验

按 [references/validation-checklist.md](references/validation-checklist.md) 第 1 节逐项执行，两份文件都要过一遍；任一项不通过先修 JSON，再继续。

### 4.7 浏览器校验

1. 按 `browser-use-automation` Skill 打开本地最终 HTML（`file://` 绝对路径），不绕过渲染直接交付文件文本。
2. 校验时在地址后加 `?debug=1`：结构错误会额外显示字段路径（如 `boards.en.daily[0].rank`）。
3. 校验哪一份：用户明确说了设备就只校验对应版本；两份都更新时，手机版与电脑版各至少打开一次，重点看电脑版宽屏与手机版窄屏。
4. AI 简报 Tab：卡片数量、Top5 顺序、分组标签、来源与时间正常显示。
5. GitHub Tab：中文/英文切换、日/周/月周期切换、话题筛选、空年榜禁用态、卡片锚点可点击。
6. 桌面与移动窄屏：无横向溢出、卡片不变形、长标题与长摘要正常换行；当前会话不支持视口模拟时，至少在桌面视口检查溢出，并在交付说明中注明未做窄屏验证。
7. 读控制台：无脚本错误、无「格式异常」或空模块提示；发现问题先修 JSON 或契约适配，不通过删功能掩盖。

### 4.8 交付与清理

1. 浏览器校验通过后交付对应版本的 HTML；两份都更新时两个路径都要给出。
2. 交付说明列出：简报条数与三组分布、Top5 条数、GitHub 各语言各周期条数、未采集或不可用周期、抓取时间、备份位置、缺项与失败信源。
3. 校验通过后才清理已被新版替代的旧生成 HTML；备份、附件与素材保留。

## 5. 批判性检查

写回前与交付前逐条自问：

- **来源是否支撑结论？** 分类、简介、亮点、问题解决是否能在标题、摘要或官方描述中找到依据；无依据就删掉该表述。
- **是否影响其他组件？** 新增字段、分组、周期或标签是否影响导航、共享状态、筛选器、按钮顺序、CSS class、响应式网格或运行时校验；改动前先追踪关联代码。
- **配置是否可扩展？** 新 Tab、周期、语言分组应由现有配置驱动；需要复制整套渲染逻辑时先停下并说明架构影响。
- **数据量是否可承载？** 条目增多时检查卡片密度、长文本换行、网格布局与滚动性能；不为凑数量破坏移动端可读性。
- **失败是否被掩盖？** 某数据源失败时对应板块保留旧数据或显示空榜，不用其他来源、历史数据或占位内容冒充实时结果。
- **链接是否真实可达？** 链接必须来自接口返回或页面 DOM，不凭仓库名、品牌名或标题拼接。

## 6. 异常处理

| 情况 | 处理方式 |
|---|---|
| AIHOT 超时或 5xx | 按 `aihot` Skill 重试一次；仍失败则保留旧资讯并说明 AIHOT 暂不可用 |
| AIHOT 返回 429 | 按 `Retry-After` 等待；同一 IP 每小时上限 150 次、每分钟约 60 次 |
| AIHOT 返回 406 | 请求未开压缩；用 `--compressed` 重试，或改用联网读取工具 |
| Hot Top5 匹配不到旧条目 | 新增条目并写中性摘要，不强行归入旧事件 |
| GitHub 页面条目为空 | 刷新或重新同步快照后再提取；不凭空补仓库 |
| GitHub 登录、扫码或验证码 | 按浏览器 Skill 发起 `browserControl` 交接；不绕过验证、不用镜像站冒充实时榜单 |
| 浏览器不可用 | 保留旧榜单数据并如实报告；不使用聚合镜像冒充实时榜单 |
| 官方不提供某周期 | 该周期数组留空，页面显示「未采集」并禁用按钮；交付时说明原因 |
| JSON 校验失败 | 修字段类型、层级或链接后重新解析；不把异常 JSON 写进最终 HTML |

## 7. 扩展规则

- 新增资讯分组：先确认页面已有标签配色与渲染分支；没有则记为架构变更，不直接改 UI。
- 新增 GitHub 周期：只在 `meta.periods` 追加配置，并为 `boards.zh[新周期]`、`boards.en[新周期]` 提供数组；缺省按空榜处理。
- 新增语言分组：先核对 `boards` 契约、切换按钮与渲染逻辑；未支持的分组不写游离 JSON。
- 手机版与电脑版是两份独立页面：改布局、配色或卡片结构时两份都要改，并各自跑一遍校验；只改数据时两份写入同一份 JSON。
- 桌面端布局调整不得破坏移动端；响应式检查同时覆盖窄屏与宽屏。
