# 简报数据契约

本文件是编排层速查。权威来源是页面自身：文件顶部「AI AGENT DATA UPDATE GUIDE」注释，以及 `#brief-data`、`#trending-data` 两个节点正上方的「数据契约」注释。页面注释与本文件冲突时以页面注释为准。

## 0. 适用页面

手机版 `assets/每日简报.html` 与电脑版 `assets/每日简报-电脑版.html` **共用本契约**：节点 id、字段、占位值、周期配置、运行时接口完全一致，差别只在布局与样式。

- 写入时两份文件必须放入同一份 JSON，逐字符一致。
- 选用哪一份交付见 SKILL.md 第 2.1 节：窄屏看手机版，宽屏看电脑版。
- 契约变更时两份页面都要跟着改。

## 1. 写入边界

- 只替换两个节点内的 JSON：`<script id="brief-data" type="application/json">`、`<script id="trending-data" type="application/json">`。
- 节点内 JSON 文本不得包含 `</script`；出现时写成 `<\/script`，否则页面会被截断。
- 不改 CSS、HTML 结构、渲染 JS、导航、按钮配置、事件监听与运行时接口。
- 页面启动时读取一次内联 JSON；运行中可用 `window.IntelHub.setBriefData(obj)`、`window.IntelHub.setTrendingData(obj)` 热更新，与内联数据使用同一套校验。
- 需要保留的运行时接口：`setPage`、`setBriefData`、`setTrendingData`、`setModuleData`、`registerPage`、`unregisterPage`、`getPages`、`setPageSize`、`setDebug`、`getState`、`refreshBackToTop`。

## 2. `#brief-data`

### 2.1 顶层字段（全部必填，类型不符即进入异常视图）

| 字段 | 类型 | 说明 |
|---|---|---|
| `enabled` | boolean | 是否由 JSON 驱动渲染；`false` 时三个分区显示「该分类暂未写入今日资讯」 |
| `issue` | string | 期号徽章文案；空串、占位词（占位/待定/TBD/TODO/PLACEHOLDER）或不含数字时隐藏徽章 |
| `title` | string | 简报主标题 |
| `date` | string | 日期与星期，如 `2026.12.10 · 周四` |
| `sources` | string | 底部信源说明 |
| `updatedAt` | string | 底部更新时间说明 |
| `categories` | object | 固定包含 `hot`、`agent`、`model` 三个数组；任一不是数组即异常视图 |

异常视图：普通模式显示通用提示；地址加 `?debug=1` 时追加字段路径。

### 2.2 条目字段（条目级缺字段在渲染层降级，不触发异常视图）

| 字段 | 类型 | 必填 | 缺失或非法时 |
|---|---|---|---|
| `title` | string | 是 | 缺失或为空时整条不渲染 |
| `url` | string | 是 | 必须是 http(s)；非法或空时不渲染跳转锚点，卡片其余内容照常显示 |
| `tag` | string | 否 | 隐藏标签 |
| `metric` | string | 否 | 隐藏右上角指标 |
| `summary` | string | 否 | 隐藏摘要 |
| `source` | string | 否 | 隐藏来源 |
| `publishedAt` | string | 否 | 隐藏时间 |

卡片链接：整卡覆盖锚点，`target="_blank"`、`rel="noopener noreferrer"`，`aria-label` 为「阅读原文：标题（来源）」；卡片内部不嵌套第二个 `<a>`。

### 2.3 分组与 Top5

- `hot`：通用热点、行业动态、产品发布、论文等非 Agent、非模型条目。
- `agent`：Agent、智能体、多 Agent、Skill、MCP、机器人、工作流、编码助手等。
- `model`：模型、嵌入模型、语音模型、图像模型等模型条目。
- Hot Top5 置于 `hot` 数组最前，顺序为热点榜第 1 至第 5；`tag` 写「最热 Top N」，`metric` 写「AIHOT 热点榜」。
- Top5 与旧列表同一事件时去重：先按 URL 精确匹配，再按标题与主体有限模糊匹配；匹配到的旧条目从原分组移除。
- 资讯链接用 AIHOT 返回的条目链接（当前前缀 `https://aihot.news/items/`）；不凭标题拼接、不改写域名。

## 3. `#trending-data`

### 3.1 顶层

| 字段 | 类型 | 说明 |
|---|---|---|
| `meta` | object | 标题、更新时间、周期配置、分组更新时间 |
| `boards` | object | 固定 `zh`、`en` 两组；每组按周期 ID 放数组 |

### 3.2 `meta`

| 字段 | 类型 | 说明 |
|---|---|---|
| `meta.title` | string | 分区标题 |
| `meta.updatedAt` | string | 全局兜底更新时间 |
| `meta.rangeLabel` | object | 统计窗口文案，键为周期 ID |
| `meta.periods` | array<object> | 周期定义；按钮与周期校验的唯一配置来源；缺省时回退 `daily` + `weekly` |
| `meta.boardUpdatedAt` | object | 可选；`[lang][period]`，值可直接写字符串，也可写 `{ "updatedAt": "…" }` |
| `boardMeta` | object | 可选；与 `meta.boardUpdatedAt` 等价，结构相同 |

周期对象字段：`id`（稳定字符串，字母/数字/下划线/连字符）、`label`（按钮文案）、`short`（徽章与空榜标题）、`rangeLabel`（统计窗口）、`deltaLabel`（增量文案）、`order`（按钮顺序，缺失时按书写顺序）。重复 `id` 只保留首个，非法 `id` 忽略。

周期校验范围：只校验 `meta.periods` 中启用的周期；配置了但数组缺失按空榜处理，不判结构错误；`daily`、`weekly` 缺失仍视为结构错误。

### 3.3 `boards`

- `boards.zh`：中文文档或中文生态项目；`boards.en`：英文文档项目。
- 周期桶：`daily`、`weekly`、`monthly` 由官方 Trending 提供；`yearly` 官方不提供，保持空数组或缺省，页面显示「未采集」并禁用按钮。
- 未采集周期不得用其他周期数据填充。

### 3.4 仓库条目

必填（缺项或类型不符进入异常视图）：

| 字段 | 类型 | 说明 |
|---|---|---|
| `rank` | number | 该分组页面内的名次，从 1 开始 |
| `owner` | string | 仓库所属用户或组织 |
| `repo` | string | 仓库名称 |
| `url` | string | 仓库链接，http(s)；非法时不渲染跳转锚点 |
| `docLang` | `"zh"` \| `"en"` | 主要文档语言，与所在分组一致 |
| `topics` | array | 枚举 `Agent`、`LLM`、`DevTools`、`Multimodal`、`Other`；未知值归入 `Other` |
| `summaryZh` | object | `overview`、`problemSolved`、`highlights`（string 数组）、`audience`；缺项时对应区块隐藏 |

可选：

| 字段 | 说明 |
|---|---|
| `programmingLanguage` | 编程语言 |
| `starsTotal` | 总 Star，渲染为 `★ …` |
| `forks` | Fork 数，渲染为 `Fork …` |
| `license` | 许可证 |
| `starsDeltaDaily` / `starsDeltaWeekly` / `starsDeltaMonthly` / `starsDeltaYearly` | 周期增量；渲染时按当前周期 ID 推导字段名（`daily` → `starsDeltaDaily`），取不到再回退通用 `starsDelta` |
| `starsDelta` | 通用兜底增量 |
| `collectedAt` | 本条抓取时间 |
| `descriptionZh` | `summaryZh.overview` 缺项时的兜底简介 |

展开区：只有 `highlights` 非空或 `audience` 有值时才渲染展开按钮与面板。

### 3.5 增量写法

- 值写成 `+` 前缀的页面数字，保留页面原有数字写法（千分位或 `k` 缩写，如 `+265`、`+1.8k`）。
- 去掉 `stars today`、`stars this week`、`stars this month` 文案；页面会按 `deltaLabel` 自己加周期标签。
- 周期字段必须与数据所属周期对应，不跨周期复制。

### 3.6 时间回退顺序

分组时间（`meta.boardUpdatedAt` / `boardMeta`）→ 条目 `collectedAt` → `meta.updatedAt` → 页面显示「暂缺」。

## 4. 占位值与空值

- 页面把以下值视为缺失：`--`、`+--`、`-`、`n/a`、`na`、`null`、`undefined`、`none`、`暂无`、`未知`、`待采集`，以及空字符串与纯空白。
- 拿不到的字段直接省略，不要写空字符串或占位词；总 Star、Fork、License、协议、性能指标同理。
- 禁止虚构数值、拼接 URL，或用其他周期、其他来源的数据冒充。

## 5. 扩展约束

- 新增周期：只在 `meta.periods` 追加配置，并为 `boards.zh[新周期]`、`boards.en[新周期]` 提供数组；不手写按钮、不复制切换逻辑。
- 新增资讯分组或语言分组前，先确认页面已有渲染分支、标签配色与筛选逻辑；缺少分支属于架构变更，不能只写游离 JSON。
- 桌面端布局修改必须同时验证移动端窄屏。
