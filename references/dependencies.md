# 依赖项目与来源

本 Skill 编排三个子 Skill。下表区分外部开源项目、自建 Skill 与运行环境内置 Skill，并给出同步方式。

## 1. aihot（外部开源项目）

| 项 | 内容 |
|---|---|
| 角色 | AIHOT 资讯数据源：最新资讯、Hot 榜、关键词搜索；匿名只读 GET |
| 上游仓库 | https://github.com/KKKKhazix/khazix-skills （`aihot/` 目录） |
| 作者 / 许可 | Virxact（数字生命卡兹克）/ MIT，`LICENSE` 只覆盖 Skill 文件 |
| 服务站点 | https://aihot.news |
| 接口说明 | https://aihot.news/api/v1/agent （参数以该说明为准） |
| 使用条款 | https://aihot.news/terms |
| 本包版本 | 2.0.0 |
| 同步方式 | 原样副本，不修改；升级时从上游仓库覆盖 `skills/aihot/`，再核对版本号 |

要点：

- 只向 `https://aihot.news/` 发 GET；必须开压缩，否则返回 406。
- 配额：同一 IP 每小时最多 150 次（接口、RSS、文章文本版合计），每分钟超过约 60 次返回 429。本流程每轮只需 2–3 次请求。
- 授权边界：个人非商业、公益非商业、组织内部使用免费；面向外部的商业用途需事先取得 AIHOT 书面授权（agent@virxact.com）。MIT 不覆盖 AIHOT 的服务、数据与第三方原文。
- 本包副本比上游 main 分支（2026-12-10 抓取）多一条 `--compressed` / 406 说明，升级时不要用旧版覆盖。
- `.aihot-actor-id` 是安装时生成的本地匿名统计标识，不属于 Skill 文件，不要随包分发。

## 2. github-trending-digest（自建）

| 项 | 内容 |
|---|---|
| 角色 | 从 GitHub Trending 实时页面提取仓库结构化数据，归一化为契约字段 |
| 来源 | 本项目自建，无上游仓库 |
| 数据源 | https://github.com/trending （官方页面，无官方 API） |
| 依赖 | 浏览器执行遵循 `browser-use-automation` |
| 同步方式 | 与本 Skill 同目录维护；改动后同步更新主流程 4.4 节与 `references/data-contract.md` |

## 3. browser-use-automation（运行环境内置）

| 项 | 内容 |
|---|---|
| 角色 | 浏览器操作、DOM 提取、本地 HTML 渲染校验 |
| 来源 | 运行环境内置 Skill；`skills/browser-use-automation/` 是按本流水线裁剪的副本 |
| 优先级 | 运行环境已内置同名 Skill 时以内置版本为准；本副本只作流水线细则与离线备份 |
| 注意 | 不要把本副本覆盖安装到 `.user_skills`，避免与内置同名 Skill 冲突 |
| 裁剪内容 | 移除与本流水线无关的站点流程（淘宝/天猫、微博、小红书），保留通用执行规则与本地校验 |
| 后端 | 浏览器后端以运行环境提供的工具为准（云电脑 Browser Use 会话、本机内置浏览器等），本副本不绑定具体后端 |

## 4. 不属于依赖的内容

- `assets/每日简报.html`：简报页面本体与模板，属于本 Skill 的资产，不是依赖项。
- `legacy-prompts/`：历史界面改造提示词，运行时不依赖。
- `runtime/cron-task.md`：定时任务安排，属于部署配置，不是 Skill 依赖。
