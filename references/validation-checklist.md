# 简报更新校验清单

按顺序执行；静态校验不通过时先修 JSON，再进入浏览器校验。

## 1. 写回前静态检查

### JSON 与节点

- [ ] `#brief-data`、`#trending-data` 均可被 `JSON.parse` 解析。
- [ ] 两个节点内的 JSON 文本不含 `</script`。
- [ ] 只替换了两个节点的内容；HTML 结构、CSS、渲染 JS、事件监听与 `window.IntelHub` 接口未改动。
- [ ] 未新增外部脚本、样式、字体、图片、图标或 CDN 请求。

### brief-data

- [ ] 顶层 7 个字段齐全且类型正确：`enabled` 为 boolean，其余 6 个为 string，`categories` 为 object。
- [ ] `categories.hot`、`categories.agent`、`categories.model` 均为数组。
- [ ] `issue` 为空串或含数字的真实期号，没有写「占位/待定/TBD/TODO/PLACEHOLDER」。
- [ ] 每条资讯有非空 `title` 与合法 http(s) `url`。
- [ ] 资讯 URL 唯一，没有同一事件两张卡。
- [ ] 资讯链接为 AIHOT 返回的条目链接（当前前缀 `https://aihot.news/items/`），未拼接、未改写域名。
- [ ] `summary` 忠于返回内容；`tag`、`metric`、`source`、`publishedAt` 缺失时已省略字段，未写占位词或空字符串。
- [ ] Hot Top5 位于 `hot` 最前且顺序正确；匹配到的旧条目已从原分组移除。

### trending-data

- [ ] `meta`、`boards` 为 object；`boards.zh`、`boards.en` 存在，各周期桶为数组。
- [ ] `meta.periods` 与 `boards` 各语言下的周期键对应；配置了但未采集的周期为空数组或缺省。
- [ ] `yearly` 为空数组或缺失；没有日、周、月数据被标成年榜。
- [ ] 每条仓库有非空 `rank`、`owner`、`repo`、`url`、`docLang`、`topics`、`summaryZh`。
- [ ] 仓库 URL 以 `https://github.com/` 开头且来自页面 DOM `href`；榜单内唯一，顺序与页面一致。
- [ ] `docLang` 仅为 `zh` 或 `en` 且与所在分组一致；`topics` 只含 `Agent`、`LLM`、`DevTools`、`Multimodal`、`Other`。
- [ ] 周期增量字段与周期对应，未跨周期复制；值带 `+` 前缀且不含 `stars today/this week/this month` 文案。
- [ ] 拿不到的总 Star、Fork、License、协议字段已省略；无空字符串、`--`、`N/A`、占位数字。
- [ ] `summaryZh` 的 `overview`、`problemSolved`、`highlights`、`audience` 均有官方描述依据。
- [ ] `meta.updatedAt`、`meta.boardUpdatedAt` 与条目 `collectedAt` 已更新为本次抓取时间。

## 2. 浏览器渲染检查

用 `file://` 打开最终 HTML，地址加 `?debug=1`。

### AI 简报 Tab

- [ ] 无控制台错误，无「格式异常」或空模块提示。
- [ ] 卡片数量与 JSON 条目数一致。
- [ ] Top5 标题、标签、指标、摘要、来源、时间显示正常。
- [ ] 三个分组展示正常；标签与文案不重叠、不截断。

### GitHub Tab

- [ ] 中文/英文切换正常。
- [ ] 日榜、周榜、月榜切换正常；各周期顺序与本次抓取一致。
- [ ] 年榜显示「未采集」且按钮禁用，点击不切换状态。
- [ ] 话题筛选可过滤；未知话题不渲染为未定义标签。
- [ ] 卡片标题、语言、周期增量、简介、亮点显示正常；无内容时不出现空展开面板。
- [ ] 卡片锚点指向真实仓库，整卡可点击，卡片内无嵌套链接。

### 响应式与容量

- [ ] 移动端窄屏无横向溢出，长标题与长摘要可换行。
- [ ] 桌面宽屏网格正常，卡片不拉伸变形。
- [ ] 条目较多时滚动、筛选与周期切换仍流畅，无重复渲染。
- [ ] 回顶按钮状态正常，不遮挡卡片点击。

## 3. 批判性影响核查

- [ ] 新增字段、分类或周期复用现有配置，没有复制整套渲染逻辑。
- [ ] 本次改动未影响共享状态、导航选中态、筛选器、按钮顺序、CSS 网格或响应式断点。
- [ ] 仓库简介、亮点与问题解决描述有官方描述支撑，无依据内容已删除。
- [ ] 某数据源失败时对应板块保留旧数据或显示空榜，未用其他来源冒充实时结果。
- [ ] 旧生成 HTML 只在浏览器校验通过后清理；备份与上传附件未被删除。

## 4. 交付记录

- [ ] 简报总条数、Top5 条数、三个分组条数。
- [ ] GitHub 中文/英文各周期条数；不可用或空榜周期及原因。
- [ ] 本次抓取时间与备份文件位置。
- [ ] 未获取到的字段、失败信源或受限榜单；不隐瞒缺项。
- [ ] 未做窄屏验证时已注明。
