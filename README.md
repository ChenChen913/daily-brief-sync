# daily-brief-sync

> 每日 AI 科技简报自动同步 Skill：拉取 AIHOT 资讯 + GitHub Trending，写入单文件离线 HTML。

一个可以直接装进 Agent 的 Skill 包。它不生成网页，而是**更新**一个已经做好的单文件离线网页：只替换页面里的两段内联 JSON，页面结构、样式、渲染逻辑和交互全部保持不变。

## 它做什么

- 从 [AIHOT](https://aihot.news) 拉取当日 AI 资讯与热点榜，按 `hot` / `agent` / `model` 分组，热点 Top5 置顶。
- 从 GitHub Trending 抓取中文 / 英文两个语言分组，覆盖日榜、周榜、月榜。
- 归一化成页面数据契约，写回 `#brief-data` 与 `#trending-data`（手机版与电脑版写入同一份 JSON）。
- 静态校验 JSON 结构与链接，再用浏览器打开本地页面检查渲染、溢出、禁用态和锚点。
- 备份上一版、记录变更、交付最新 HTML。

## 页面长什么样

`assets/` 下有两份成品页面，双击即可离线打开，**数据与脚本完全相同，只有布局不同**：

| 版本 | 文件 | 什么时候看 |
|---|---|---|
| 手机版 | `assets/每日简报.html` | 手机、窄屏、聊天内预览（视口 < 1024px 优先） |
| 电脑版 | `assets/每日简报-电脑版.html` | 桌面浏览器、宽屏、大屏（视口 ≥ 1024px 优先） |

两份页面都提供：

- 顶部导航：**每日 AI 简报** / **GitHub Trending** 两个 Tab。
- 简报页：三个分组卡片，整卡可点击跳 AIHOT 原文；热点 Top5 带「最热 Top N」标签。
- GitHub 页：中文 / 英文切换、日 / 周 / 月 / 年周期按钮、话题筛选、卡片展开看亮点；年榜官方不提供，按钮自动禁用显示「未采集」。
- 所有数据内联在页面里，无 CDN、无外部字体、无构建步骤，断网可用。

电脑版额外提供：顶部应用栏（品牌 + Tab + 侧标）、今日概览统计条、宽屏三列卡片网格（窄于 1280px 自动降为两列）、榜单控制栏与更宽松的卡片留白；配色与手机版同属蓝色系，但色值与层次重新设计过。

## 目录结构

```text
daily-brief-sync/
├── SKILL.md                      # 主 Skill：总装编排（流程、边界、异常处理）
├── agents/
│   └── doubao.yaml               # 豆包侧显示名与默认提示词
├── assets/
│   ├── 每日简报.html              # 手机版页面本体，也是更新模板
│   └── 每日简报-电脑版.html        # 电脑版页面本体，同契约同脚本
├── references/
│   ├── data-contract.md          # 两个 JSON 节点的完整字段契约
│   ├── validation-checklist.md   # 静态校验 / 浏览器校验 / 交付记录
│   └── dependencies.md           # 依赖项目来源、版本、许可与同步方式
└── skills/
    ├── aihot/                    # AIHOT 资讯数据源（外部开源，原样副本）
    ├── github-trending-digest/   # GitHub Trending DOM 抓取与归一化
    └── browser-use-automation/   # 浏览器执行规则（流水线裁剪副本）
```

## 依赖

| Skill | 角色 | 来源 |
|---|---|---|
| `aihot` | AIHOT 资讯数据源，匿名只读 GET，无需 API Key | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) 的 `aihot/`，MIT，作者 Virxact |
| `github-trending-digest` | GitHub Trending 页面 DOM 提取与字段归一化 | 本项目自建 |
| `browser-use-automation` | 浏览器操作、DOM 提取、本地 HTML 渲染校验 | 运行环境内置 Skill，本包为裁剪副本 |

AIHOT 的接口说明在 <https://aihot.news/api/v1/agent>，参数以该说明为准。注意它的授权边界：个人非商业、公益非商业、组织内部使用免费；对外商业用途需事先取得 AIHOT 书面授权，详见 <https://aihot.news/terms>。上游 `LICENSE` 只覆盖 Skill 文件，不覆盖 AIHOT 的服务、数据与第三方原文。

## 安装

把整个 `daily-brief-sync/` 目录放进 Agent 的用户 Skill 目录即可：

```text
<workspace>/.user_skills/daily-brief-sync/
```

`skills/` 下的三个子 Skill 也可以单独安装到同一级目录，让它们能被独立触发：

```text
<workspace>/.user_skills/{aihot,github-trending-digest,browser-use-automation}/
```

如果运行环境已经内置同名的 `browser-use-automation`，**优先用内置版本**，不要用本包副本覆盖，避免同名 Skill 冲突。

## 使用

对 Agent 说：

```text
使用 $daily-brief-sync 更新每日简报，填充最新 AI 资讯和 GitHub 热门仓库
```

或者只更新其中一个板块：

```text
只刷新 GitHub 榜单，中文 15 条、英文 15 条，日榜和周榜都要
```

执行时会自动走完：备份 → 读契约 → 抓 AIHOT → 抓 GitHub → 写回 JSON → 静态校验 → 浏览器校验 → 交付。

## 数据契约要点

完整字段见 [`references/data-contract.md`](references/data-contract.md)，这里只列最容易踩的几条：

- `#brief-data` 顶层 7 个字段必填且类型固定，`categories` 只能是 `hot`、`agent`、`model` 三个数组。
- `#trending-data` 的 `meta.periods` 是周期按钮和校验的唯一配置来源；新增周期只改这里，不手写按钮。
- 条目必填字段缺失会触发异常视图或整条不渲染；可选字段拿不到就**直接省略**，不写 `--`、`N/A`、空字符串。
- 仓库链接必须来自页面 DOM 的 `href`，禁止凭仓库名拼接。
- 年榜官方不提供，`yearly` 保持空数组，不能用日 / 周 / 月数据填充。

## 定时任务

可以配合调度器每天跑一次，例如北京时间 09:00：

```text
0 9 * * *
```

调度器可能排队抖动，实际触发时间以回执为准；错过的轮次不会自动补跑。

## 已知边界

- GitHub Trending 没有官方 API，只能解析页面 DOM；页面改版会直接影响抓取，需要更新选择器。
- 遇到登录、扫码或验证码时流程会停下来等人接管，不会后台绕过。
- 抓不到的总 Star、Fork、License、协议字段直接省略，不用占位值凑数。
- AIHOT 同一 IP 每小时有访问上限，正常一轮只需 2–3 次请求，不会触顶。

## 许可与致谢

- 本仓库自建部分：MIT。
- `skills/aihot/`：来自 [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)，MIT，作者 [Virxact](https://aihot.news)，保留其原始 `LICENSE`，未做任何修改。
- GitHub Trending 数据版权归各仓库作者与 GitHub 所有。

---

如果这个 Skill 帮你省了每天早上刷资讯的时间，点个 ⭐ 就够了。
