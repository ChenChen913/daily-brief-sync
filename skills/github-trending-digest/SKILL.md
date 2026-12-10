---
name: github-trending-digest
description: "从 GitHub Trending 实时页面提取热门仓库的结构化数据，并归一化为每日简报 #trending-data 契约字段（排名、owner/repo、真实仓库链接、描述、编程语言、总 Star、Fork、周期 Star 增量）。用户要求更新每日简报里的 GitHub 项目、查看今日/本周/本月 GitHub 热门开源项目、校验仓库卡片链接是否直达真实仓库时使用。浏览器操作遵循 browser-use-automation；本 Skill 只固化 GitHub Trending 的抓取与归一化规则，不写 HTML、不改页面。"
---

# GitHub Trending 简报抓取

## 1. 职责边界

- 只做两件事：从实时页面提取仓库数据；把数据归一化成契约字段。
- 不写卡片 HTML、不改页面结构与样式：简报页面由 `#trending-data` 驱动渲染，手写卡片会与渲染层冲突（旧版「写回 HTML 卡片」流程已废弃）。
- 浏览器执行规则遵循 `browser-use-automation`；本 Skill 只固化 GitHub Trending 流程。
- 字段契约以主 Skill 的 `references/data-contract.md` 与页面注释为准。

## 2. 数据源与 URL

官方 Trending 页面没有官方 API，只能解析页面 DOM。

| 分组 | URL |
|---|---|
| 中文 · 日榜 | `https://github.com/trending?since=daily&spoken_language_code=zh` |
| 中文 · 周榜 | `https://github.com/trending?since=weekly&spoken_language_code=zh` |
| 中文 · 月榜 | `https://github.com/trending?since=monthly&spoken_language_code=zh` |
| 英文 · 日/周/月 | 同上，`spoken_language_code=en` |

- `since` 只有 `daily`、`weekly`、`monthly`；**不要请求年榜**，官方不提供，`yearly` 由主 Skill 保持空数组。
- `spoken_language_code` 用两位 ISO 639-1 代码（`zh`、`en`）。参数无效时页面会回退到全语言列表，因此抓取后必须确认过滤真的生效：看页面语言下拉的选中值，或确认条目与全语言榜不同。
- `rank` 是该分组页面内的实际顺序，不是全站名次。
- 条目不足时按实际数量返回，不补齐、不跨周期借用、不用其他来源填充。

## 3. 前置约束

1. 用运行环境提供的浏览器会话打开页面；不要另装、重启或替换浏览器。
2. 公开 Trending 通常无需登录；遇到登录、扫码、CAPTCHA 或身份验证拦截，按浏览器规则发起 `browserControl` 交接，不绕过验证。
3. 仓库链接必须来自页面真实 DOM 的 `href`，禁止凭仓库名拼接、猜测或编造。
4. 纯页面文本会交错仓库、描述、语言与 Star 数，不能当结构化数据；必须解析 DOM。
5. 提取用一次只读、限定到条目选择器的脚本，不要 dump 整页文本再正则切分。

## 4. 标准流程

### 4.1 打开并观察

先观察页面标题、URL、可见仓库顺序与是否有拦截，再做结构化提取。下面以 Browser Use 会话为例，其他后端按 `browser-use-automation` 的入口说明执行同样流程。

```python
import seed_browser_use as bu

bu.navigate("https://github.com/trending?since=daily&spoken_language_code=zh")
bu.wait_for_load(timeout=15)
print(bu.page_info())
```

### 4.2 提取条目字段

默认每榜最多 20 条（页面最多 25 条）；用户指定条数时按指定值，且不超过页面实际条目数。

```javascript
const N = 20;
const rows = Array.from(document.querySelectorAll('article')).slice(0, N).map((a, i) => {
  const link = a.querySelector('h2 a');
  const href = link ? link.getAttribute('href') : '';
  const delta = Array.from(a.querySelectorAll('span, li'))
    .map(s => s.textContent.trim())
    .find(t => /\bstars?\s+(today|this week|this month)\b/i.test(t)) || '';
  const stars = a.querySelector('a[href$="/stargazers"]');
  const forks = a.querySelector('a[href$="/forks"]') || a.querySelector('a[href*="/network"]');
  return {
    rank: i + 1,
    href: href ? new URL(href, location.origin).href : '',
    desc: (a.querySelector('p')?.textContent || '').trim(),
    lang: (a.querySelector('[itemprop="programmingLanguage"]')?.textContent || '').trim(),
    starsTotal: (stars?.textContent || '').trim(),
    forks: (forks?.textContent || '').trim(),
    delta
  };
});
return rows;
```

说明：

- `owner` 与 `repo` 从 `href` 解析（`/owner/repo`），不要从 `h2` 文本切分——文本含换行与 ` / ` 分隔符。
- 增量文案可能是 `1,234 stars today`、`5,678 stars this week`、`12,345 stars this month`，数量为 1 时是单数 `1 star today`；正则要同时匹配单复数。
- 总 Star 与 Fork 取 `stargazers`、`forks`（或 `/network`）链接文本；页面改版导致取不到时直接省略字段。
- 「Built by」头像与贡献者列表不取。

### 4.3 归一化为契约字段

| 字段 | 来源 | 规则 |
|---|---|---|
| `rank` | 页面顺序 | 从 1 开始的整数 |
| `owner` / `repo` | `href` 解析 | 非空，与链接一致 |
| `url` | `href` 绝对化 | 必须以 `https://github.com/` 开头 |
| `docLang` | 所在分组 | `zh` 或 `en`，与分组一致 |
| `programmingLanguage` | DOM | 缺失省略 |
| `starsTotal` / `forks` | DOM 链接文本 | 保留页面写法（`12.4k`、`1,234`），缺失省略 |
| `starsDeltaDaily` / `starsDeltaWeekly` / `starsDeltaMonthly` | 增量文案 | 写成 `+` 前缀数字（`+265`、`+1.8k`），去掉 `stars today/this week/this month` 文案；字段名与周期对应 |
| `collectedAt` | 本次抓取时间 | 统一格式，如 `2026-12-10 18:39 CST` |
| `topics` | 用途判断 | 只用 `Agent`、`LLM`、`DevTools`、`Multimodal`、`Other`，未知归 `Other` |
| `summaryZh` | 官方描述 | `overview` 基于官方描述；`problemSolved`、`highlights`、`audience` 无依据时省略 |

禁止写空字符串、`--`、`N/A`、占位数字；拿不到的字段直接省略。

### 4.4 校验提取结果

写回前必须确认：

- 每条 `url` 以 `https://github.com/` 开头且唯一；`owner`、`repo` 非空。
- 顺序与页面当前顺序一致；条数等于页面实际条目数或指定条数。
- 增量字段与周期对应，没有把周榜增量写进日榜字段。
- 语言过滤确实生效，不是全语言榜。
- 没有旧镜像快照的仓库残留。

### 4.5 交接给主 Skill

把归一化后的数组按 `boards[lang][period]` 组织，连同每榜抓取时间交给主 Skill 写回；本 Skill 不写文件、不改 HTML。

## 5. 异常与兜底

| 情况 | 处理方式 |
|---|---|
| 页面条目列表为空 | 刷新或重新同步快照后再提取；不凭空补仓库 |
| 引用失效 | 重新观察页面取新引用；不复用旧文档引用 |
| 登录或验证码拦截 | 发起 `browserControl` 交接，等待用户完成后重新观察 |
| 浏览器不可用 | 保留旧榜单数据并如实报告；不使用聚合镜像站冒充实时榜单（契约没有快照字段，写进去会被当成实时数据） |
| 排名或 Star 数后续变动 | 以本次快照时间为准，交付时说明数据为抓取时刻状态 |
| 语言过滤未生效 | 重新导航并确认参数；仍不生效则报告，不把全语言榜当中文榜 |

## 6. 交付检查清单

- [ ] 每榜条数符合要求或等于页面实际条目数。
- [ ] 每条链接直达真实仓库，来自 DOM `href`。
- [ ] 顺序与排名和页面一致。
- [ ] 描述、语言、总 Star、Fork、周期增量均来自页面 DOM。
- [ ] 增量字段与周期对应，值带 `+` 前缀且无 `stars …` 文案。
- [ ] 无空链接、无拼接地址、无占位值、无过期镜像冒充实时数据。
- [ ] 年榜未被请求，也未被填充。
