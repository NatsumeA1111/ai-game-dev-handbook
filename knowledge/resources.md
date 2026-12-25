# 查阅资源与技能库分级

新条目按候选、文档核对、试用通过分级；不适用则标淘汰。热度不等于价值。优先看 Cocos 与 Codex、画风与素材、手感、音效、测试、构建。工作日约 9:00（北京时间 / Asia/Shanghai）前后 30 分钟检查公开来源；每轮最多记 3 条，无实质新内容不写、不更新记录。不保证全网覆盖，也不会自动安装技能。

新条目用 [资源记录模板](resource-record-template.md) 填写。文档核对不得写成试用通过。

## 基础查阅资源

下列为基础查阅资源，不是 skill。评估均为文档核对，核实日为 2026-11-11（Asia/Shanghai）。未在项目试用，故不标推荐已验证。引擎版本与 Codex 兼容性：文档类不适用或未知，按你的 Creator 版本选择对应手册或仓库分支。授权以各站点条款为准。

| 资源 | 类型 | 评估 | 采用结论 |
| --- | --- | --- | --- |
| [Codex 定制说明](https://learn.chatgpt.com/docs/customization/overview) | 基础资源，非 skill | 文档核对 | 查阅 AGENTS 与 skill 分工；未试用 |
| [Cocos 模块范例仓库](https://github.com/cocos/cocos-test-projects) | 基础资源，非 skill | 文档核对 | 按 Creator 版本选分支；默认分支是 v3.8.7，另有 v3.8.x 与 v4.0.0 |
| [Cocos 小游戏发布索引（3.8）](https://docs.cocos.com/creator/3.8/manual/zh/editor/publish/publish-mini-game.html) | 基础资源，非 skill | 文档核对 | 按实际目标平台进入对应说明，不要默认是微信；4.0 亦有对应手册 |
| [TapTap 引擎适配](https://developer.taptap.cn/minigameapidoc/dev/engine/Cocos-Laya-Egret/) | 基础资源，非 skill | 文档核对 | 仅当目标是 TapTap 小游戏；插件页写 3.8.x 及以上、版本 1.2.2；转换源是微信小游戏构建，运行时不是微信；4.0 单独验证情况未知 |

### 来源链接

- Codex 定制说明（learn.chatgpt.com）：<https://learn.chatgpt.com/docs/customization/overview>
- Cocos 模块范例仓库（github.com/cocos）：<https://github.com/cocos/cocos-test-projects>
- Cocos 3.8 小游戏发布索引（docs.cocos.com）：<https://docs.cocos.com/creator/3.8/manual/zh/editor/publish/publish-mini-game.html>
- TapTap 小游戏引擎适配（developer.taptap.cn）：<https://developer.taptap.cn/minigameapidoc/dev/engine/Cocos-Laya-Egret/>
- 官方预览文档（[品质与发布控制](../docs/development-sop.md#品质与发布控制) 中引用）：<https://docs.cocos.com/creator/3.8/manual/zh/editor/preview/>

## 2026-11-12 新增

本轮 1 条。不是基础查阅资源，不进入上一节的表。评估为文档核对。未在项目试用。以下依赖与权限只记录文档所述，本仓库不安装、不执行。

### Funplay MCP for Cocos v0.7.2

- 资源：Funplay MCP for Cocos v0.7.2（仓库 FunplayAI/funplay-cocos-mcp）
- 类型：Cocos Creator 编辑器扩展 / MCP 工具（含内置 project skills），不是基础查阅文档
- 评估：文档核对
- 采用结论：值得作为 Codex + Cocos 编辑器联调的候选接入点记录。它在 Creator 编辑器内嵌 HTTP MCP 服务，说明支持 Codex，可用 `execute_javascript`（scene / editor 上下文）检查场景、截图、资源与脚本诊断，服务于画风核对与开发测试闭环。v0.7.2 明确修复了 Codex 一键配置对 `$CODEX_HOME` 和空 `[mcp_servers]` 父表的处理，并把 Configure + Skills / Project Skills 覆盖到全部 11 个一键客户端（含 Codex）。内置 skill 为 `funplay-cocos-mcp-workflow` 与 `funplay-cocos-ui-composition`（文档写为 v4 模板）。未在本用户项目试用。
- 发布/更新日：GitHub Release 与 Cocos 商店页均为 2026-11-10。同一 7 天窗口内还有 2026-11-09 的 v0.7.1；本条以 v0.7.2 为准，不另开一条。v0.7.1（2026-11-09）修复 `refresh_assets` 路径引起的缺资产/meta 错误，以及遗留坐标鼠标输入的释放清理；并正确 README 内置 skill 版本为 v4。
- 来源链接：见下方本条来源链接
- 核实日（Asia/Shanghai）：2026-11-12
- 引擎版本与平台：Cocos 商店页写 Creator 版本要求 v3.8.8；仓库 README 徽章写 3.8+，预览自动化说明针对 3.8.x。4.0 兼容性在已核来源中未说明，待确认。目标平台待确认。README 明确该扩展是 Editor-only，不应作为游戏运行时依赖打进构建包。商店页的 Android / iOS / HTML5 标签不记为该扩展的运行平台。
- 是否已在项目试用：否
- 授权：仓库为 MIT License；Cocos 商店页标价为免费。以各站点条款为准。
- 依赖与权限（仅文档所述）：
  1. 需在 Cocos Creator 中安装扩展（商店或 GitHub Release zip，并校验 `SHA256SUMS.txt`）。
  2. 编辑器内嵌 HTTP MCP；README 示例为 `http://127.0.0.1:8765/` ，新项目使用项目派生端口，占用则回退。
  3. 一键配置会写入 `$CODEX_HOME/config.toml`（默认 `~/.codex/config.toml`），示例为 `[mcp_servers.funplay_cocos]`，`url = "http://127.0.0.1:8765/"`。
  4. Configure + Skills 可能安装上述内置 skill；旧 Codex 内置可迁移到 `.agents/skills`，不删除原文件。
  5. 全局安装会写入 `~/.CocosCreator/builtin-extensions/<Creator version>/funplay-cocos-mcp`。
  6. `execute_javascript` 安全检查默认开启，但不是完整沙箱，可被 `safety_checks: false` 关闭；扩展内没有额外审批开关，MCP 工具会直接执行。文件工具限制在当前项目根目录。

### 本条来源链接

- Funplay MCP for Cocos v0.7.2（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp>
- v0.7.2 Release（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp/releases/tag/v0.7.2>
- CHANGELOG（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp/blob/main/CHANGELOG.md>
- README（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp/blob/main/README.md>
- Cocos 商店页（store.cocos.com）：<https://store.cocos.com/app/detail/8913>

## 相关文档

- [开发 SOP](../docs/development-sop.md)
- [可复用实践详解](../docs/reusable-practices.md)
- [最佳实践缺口自查](../docs/best-practices-checklist.md)
- [新资源记录模板](resource-record-template.md)
- [知识维护约束](../AGENTS.md)

## 2026-11-13 新增

本轮 1 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用，未安装。以下只记录已打开的文档，本仓库不克隆、不编译、不执行该 CLI。

### Cocos CLI（官方）0.2.0-beta.1

- 资源：Cocos CLI（官方）0.2.0-beta.1（仓库 cocos/cocos-cli）
- 类型：官方命令行工具，不是基础查阅文档
- 评估：文档核对
- 采用结论：已打开的文档列出命令行 `cocos build`（平台示例为 web-desktop、web-mobile、android、ios 等）、全局选项 `--no-interactive`，以及 `cocos start-mcp-server`。这些用法不经过编辑器界面，可供 Codex 不开编辑器直接构建并检查项目。对应 [开发 SOP](../docs/development-sop.md#品质与发布控制) 中尽早在真实目标平台构建，以及短任务模板里把构建日志作为证据。`docs/zh/commands.md` 的 `cocos build` 另有 `--log-dest` 指定日志文件路径。未试用，未安装。
- 发布/更新日：GitHub Release 发布于 2026-11-12（页面时间为 2026-11-12T13:04:57Z）。版本号为 0.2.0-beta.1，仍是 beta。
- 来源链接：见下方本条来源链接。链接均指向 tag `0.2.0-beta.1`，本轮打开返回正常。
- 核实日（Asia/Shanghai）：2026-11-13
- 引擎版本与平台：`docs/zh/commands.md` 点名的构建平台是 web-desktop、web-mobile、android、ios 等，未点名微信、TapTap 等小游戏目标。`README-zh.md`、`docs/zh/quick-start.md`、`docs/zh/commands.md` 未说明能否用于现有 Creator 3.x 项目。README 引擎徽章指向 `https://github.com/cocos/cocos4`，原生环境链接指向 Creator 3.8 英文手册；这两处不记成对现有 3.x 项目的兼容结论。目标平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：仓库为 MIT License。以各站点条款为准。
- 注意：
  1. 仍是 beta。
  2. 安装说明是从源码克隆后编译：`README-zh.md` 要求 Node.js 22.17.0；`docs/zh/quick-start.md` 写 Node.js 22.17.0 或更高版本。tag 内 `.nvmrc` 为 22.17.0。
  3. 上述三份中文文档未说明能否用于现有 Creator 3.x 项目。
  4. 上述文档未列出微信、TapTap 等小游戏目标。
  5. MCP 端口记载不一致：`docs/zh/commands.md` 写 `cocos start-mcp-server` 默认端口 3000；`README-zh.md` 与 `docs/zh/quick-start.md` 的示例为 `--port 9527`。`9527` 也是 `commands.md` 里 `cocos simulator` 预览端口的默认值，与 MCP 默认端口不是同一处说明。

### 本条来源链接

- Cocos CLI（github.com/cocos）：<https://github.com/cocos/cocos-cli>
- 0.2.0-beta.1 Release（github.com/cocos）：<https://github.com/cocos/cocos-cli/releases/tag/0.2.0-beta.1>
- README-zh.md（tag 0.2.0-beta.1）：<https://github.com/cocos/cocos-cli/blob/0.2.0-beta.1/README-zh.md>
- docs/zh/quick-start.md（tag 0.2.0-beta.1）：<https://github.com/cocos/cocos-cli/blob/0.2.0-beta.1/docs/zh/quick-start.md>
- docs/zh/commands.md（tag 0.2.0-beta.1）：<https://github.com/cocos/cocos-cli/blob/0.2.0-beta.1/docs/zh/commands.md>

## 2026-11-16 新增

本轮 1 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用，未安装。以下只记录已打开的文档，本仓库不安装、不登录、不执行该 CLI。

### TapTap CLI（官方）v2026.11.13

- 资源：TapTap CLI（官方）v2026.11.13（npm 包 `@taptap/cli`）
- 类型：TapTap 官方命令行工具 / 随版本提供的 AI Agent Skills，不是基础查阅文档，也不是 Cocos 引擎工具
- 评估：文档核对
- 采用结论：值得作为 Codex + TapTap 发布与测试流程的候选接入点记录。适用阶段是测试、构建后的包体管理与发布（资料 / 包体 / 提审 / 测试计划），不替代 Cocos 工程内构建。官方文档说明这是连接本地环境与 TapTap 开发者中心的 CLI，可直接运行命令，也可配合 AI 助手（README 点名适配 Codex）。它用于创建游戏草稿、维护资料、上架资质、提审发布、包体管理与自测、测试计划和素材库等开发者中心操作，并提供 `taptap-cli app analyze-status`、提审预检与 `--dry-run`。与知识库已强调的区分直接相关：官方更新日志 2026-11-11 写明「可用包体类型中没有小游戏，不代表小游戏功能未开通」，并要求用小游戏包体列表核对开通结果；官方更新日志 2026-11-12 新增 `package-management diagnose-package-type`，用于区分尚未保存包体类型、已保存类型与游戏形态冲突、无需上传包体等情况，诊断只读取不自动修改声明。这些能力服务于开发测试发布流程。未在本用户项目试用。本轮 7 天窗口内的同一工具多个版本合并为一条，以 npm 上最新的 v2026.11.13 为准，不另开 v2026.11.10 / v2026.11.11 / v2026.11.12。
- 发布/更新日：这个 CLI 本身不是本窗口首次发布（npm 记载包创建于 2026-08-28）。本条记的是最近 7 天内的实质更新。npm 页面记录 v2026.11.13 发布于 2026-11-13T08:57:51.886Z。官方文档更新日志在 2026-11-16 核对时详细记到 2026-11-12（`v2026.11.12`）。同版本包内 CHANGELOG 对 v2026.11.13 只写了 “Improve reliability and usability.”，不补写官方站点日志里没有的功能点。7 天窗口内的实质变更按来源分开记：
  1. 官方站点更新日志 2026-11-11：更准确地区分小游戏开通状态与包体类型；图片素材交接保留平均色；发布流程维护（不改命令用法）。
  2. 官方站点更新日志 2026-11-12：新增 `package-management diagnose-package-type`；设置新图片时需同时提供图片地址和完整素材信息（文件大小、格式、宽度、高度及平均色），不能只填地址或自行猜测平均色；命令名称更简洁，旧别名仍可用。
  3. 包内 CHANGELOG v2026.11.12：与诊断命令、H5 上传前检查已保存包体类型、命令缩名一致。站点日志里的图片完整素材信息要求不记入这条包内 CHANGELOG。
  4. 包内 CHANGELOG v2026.11.11 主要是文档与测试修订。官方站点 2026-11-11 的小游戏开通说明不记成包内 CHANGELOG 的内容。
- 来源链接：见下方本条来源链接。各条写明 2026-11-16 的核对结果。
- 核实日（Asia/Shanghai）：2026-11-16
- 引擎版本与平台：这是 TapTap 开发者中心 CLI，不是 Cocos 构建工具，引擎版本不适用。目标平台仍待确认。各小游戏平台、TapTap 应用分发、TapTap 小游戏不是同一件事。官方文档将 APK、Windows、H5、Tap 小游戏等当作不同包体/能力路径。包内 README.zh.md 的功能表将包体管理写为「上传和管理 APK、Windows、H5 包」；该表不改写成已列出 Tap 小游戏上传。官方站点更新日志 2026-11-11 讨论了小游戏开通状态与包体类型的区分。当前目标不记成 TapTap 小游戏或 TapTap 应用分发。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：npm 包页与 README 均标 MIT License。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不登录、不执行）：
  1. npm 分发版要求 Node.js v16+。官方安装命令为 `npm i -g @taptap/cli --registry=https://registry.npmjs.org/`，需全局包写入权限。
  2. 需已注册并完成必要认证的 TapTap 开发者账号。`taptap-cli auth login` 会在本机保存凭证；授权后 AI 助手可以开发者身份执行写操作。官方安全说明要求先在测试游戏或非生产资料上验证，正式操作前核对 developerId / appId 等。本记录不写入登录凭证。
  3. AI Skills 随 CLI 一起提供并与当前 CLI 版本严格对应。查看清单用 `taptap-cli skills list`，更新并同步用 `taptap-cli update`。README.zh.md 还写了可在项目根目录运行 `npx skills add taptap/cli -a universal`。
  4. 写操作（创建游戏、上传包体、提交审核等）支持 `--dry-run` 预览，正式执行常需 `--yes` 与幂等键。
  5. 包内 README 列出的 Skills 包括：`taptap-cli`、`taptap-suite`、`taptap-identity`、`taptap-publish-game`、`taptap-app-edit`、`taptap-community-management`、`taptap-qualification`、`taptap-asset-library`、`taptap-materials`、`taptap-package-management`、`taptap-dashboard-stats`、`taptap-player-feedback`、`taptap-test-plan`、`taptap-whats-new`、`taptap-official-message-push`、`taptap-game-sign`。这份清单是文档所列，未在本机安装。

### 本条来源链接

- 官方文档（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/>（2026-11-16 打开为 HTTP 200）
- 官方更新日志（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/changelog/>（2026-11-16 打开为 HTTP 200）
- 官方 Skill 参考（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/skill-reference/>（2026-11-16 打开为 HTTP 200）
- 官方命令参考（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/command-reference/>（2026-11-16 打开为 HTTP 200）
- npm 包页（www.npmjs.com）：<https://www.npmjs.com/package/@taptap/cli>。本轮已读到包页内容：最新版本 2026.11.13，License MIT，Updated 2026-11-13T08:57:52.122Z。直接 curl 曾返回 403，不记成页面不存在。
- 包内 CHANGELOG（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.11.13/CHANGELOG.md>（2026-11-16 打开为 HTTP 200）
- 包内 README.zh.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.11.13/README.zh.md>（2026-11-16 打开为 HTTP 200）
- 不作为来源：README 与 npm 元数据提到 `https://github.com/taptap/cli`，2026-11-16 打开为 HTTP 404，公共不可访问。

## 2026-11-16 可复用实践来源

同日上一节记录的是 TapTap CLI。本节只补方法来源，不新增工具，也不改写上一节。

正文见 [可复用实践详解](../docs/reusable-practices.md)。评估为文档核对，核实日 2026-11-16（Asia/Shanghai），未在项目试用。这些链接不进入基础查阅资源表。本仓库不安装、不执行这些来源里的软件。

### 本条来源链接

- Project Horseshoe 2008 报告第 4 节（www.projecthorseshoe.com）：<https://www.projecthorseshoe.com/reports/ph08/ph08r4.htm>
- Rami Ismail，Prototypes & Vertical Slice（ltpf.ramiismail.com，2022-09-26）：<https://ltpf.ramiismail.com/prototypes-and-vertical-slice/>
- Gabler 等，How to Prototype a Game in Under 7 Days（www.gamedeveloper.com，2005-10-26）：<https://www.gamedeveloper.com/game-platforms/how-to-prototype-a-game-in-under-7-days>
- Florencio，What you should take out of Pre-Production（www.gamedeveloper.com，2022）：<https://www.gamedeveloper.com/game-platforms/what-you-should-take-out-of-pre-production>
- Mike Ambinder，Valve's Approach to Playtesting，GDC 2009 PDF（cdn.fastly.steamstatic.com）：<https://cdn.fastly.steamstatic.com/apps/valve/2009/GDC2009_ValvesApproachToPlaytesting.pdf>
- The Level Design Book，Playtesting（book.leveldesignbook.com）：<https://book.leveldesignbook.com/process/blockout/playtesting>
- Steve Swink，Principles of Virtual Sensation（www.gamedeveloper.com，2006-11-14）：<https://www.gamedeveloper.com/design/principles-of-virtual-sensation>
- Creative Commons FAQ（creativecommons.org）：<https://creativecommons.org/faq/>
- 微信小游戏运行机制（developers.weixin.qq.com）：<https://developers.weixin.qq.com/minigame/dev/guide/runtime/operating-mechanism>
- 微信小游戏运行性能概述（developers.weixin.qq.com）：<https://developers.weixin.qq.com/minigame/dev/guide/performance/perf-action-runtime-overview.html>
- 微信小游戏性能评测标准（developers.weixin.qq.com）：<https://developers.weixin.qq.com/minigame/dev/guide/performance/perf-mesure>
- 微信小游戏代码包（developers.weixin.qq.com）：<https://developers.weixin.qq.com/minigame/dev/guide/base-ability/code-package.html>
- wx.onHide（developers.weixin.qq.com）：<https://developers.weixin.qq.com/minigame/dev/api/base/app/life-cycle/wx.onHide.html>
- Cocos Creator 3.8 项目预览调试（docs.cocos.com）：<https://docs.cocos.com/creator/3.8/manual/zh/editor/preview/>
- Cocos Creator 3.8 性能剖析器（docs.cocos.com）：<https://docs.cocos.com/creator/3.8/manual/zh/advanced-topics/profiler.html>
- Cocos Creator 3.8 多分辨率适配（docs.cocos.com）：<https://docs.cocos.com/creator/3.8/manual/zh/ui-system/components/engine/multi-resolution.html>
- Cocos Creator 3.8 SafeArea（docs.cocos.com）：<https://docs.cocos.com/creator/3.8/manual/zh/ui-system/components/editor/safearea.html>
- Android Core app quality guidelines（developer.android.com，页面写明 Last updated 2026-11-13 UTC）：<https://developer.android.com/docs/quality-guidelines/core-app-quality>
- Simon Tatham，How to Report Bugs Effectively（www.chiark.greenend.org.uk）：<https://www.chiark.greenend.org.uk/~sgtatham/bugs.html>
- Codex 定制说明（已在基础查阅资源中，不另开条目）：<https://learn.chatgpt.com/docs/customization/overview>

## 2026-11-17 新增

本轮 1 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未购买、未安装、未在项目试用。以下只记录已打开的商店页与作者论坛说明，本仓库不购买、不下载、不安装、不执行该插件。

### Cocos MCP AI Master v1.0.0

- 资源：Cocos MCP AI Master v1.0.0（Cocos Store 商品 10014，作者 GameAIMaster）
- 类型：Cocos Creator 编辑器扩展 / MCP 工具（付费商店插件），不是基础查阅文档，也不是官方 Cocos/Codex 产品
- 评估：文档核对
- 采用结论：值得作为 Codex + Cocos 编辑器联调的候选接入点记录。商店与作者说明这是 Creator 3.8.8 编辑器扩展，把编辑器操作封装为 MCP，供 AI 编程 Agent 调用；接入说明点名 Codex CLI（名单出自商店与作者说明）。文档所述能力用于经编辑器操作修改场景、界面、动画、资源与脚本（不直接改项目私有格式文件），核对节点结构、组件属性、界面布局、运行画面与构建结果并报差异，以及构建、预览和玩家视角截图，服务于开发中的画风与布局核对、构建试玩闭环。未在本用户项目试用。与已记录的 Funplay MCP for Cocos v0.7.2 不是同一产品，本条不改写该条目。本产品是 Cocos Store 付费闭源商店插件，商店与作者均写明仅支持 Creator 3.8.8，启用需激活码，且未发现公开源代码仓库。本库的 Creator 版本仍待确认。
- 发布/更新日：商店页可见「最近更新时间 2026-11-16」，版本 v1.0.0，Creator 版本要求 v3.8.8。商店页面数据 `3x_version_data.update_time` = 1794818163，即 2026-11-16T08:36:03Z，也就是 2026-11-16 16:36:03（Asia/Shanghai）。作者论坛帖由 GameAIMaster 发表于 2026-11-16，更新声明写 1.0.0 为「首个正式版本」。作者同日回复写明当天提交商店并已审核通过，并给出商店链接。这是本 7 天窗口内的首次公开发布，不是对已有条目的版本更新。
- 来源链接：见下方本条来源链接。商店页与作者论坛帖在 2026-11-17 打开均为 HTTP 200。未发现公开源代码仓库。
- 核实日（Asia/Shanghai）：2026-11-17
- 引擎版本与平台：商店 dependency 与 Creator 版本要求为 3.8.8。作者说明其他 3.x 需升级到 3.8.8 并能正常打开后才可接入；本条只转录该文档要求。文档写操作系统为 Windows x64、macOS（Intel 与 Apple 芯片）。商店「支持平台」显示 Android | IOS | HTML5；本条只记该商店标签。作者文档提到「按平台构建发布」，未点名微信或 TapTap。本库 Creator 版本与目标平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：专有许可（著作权归作者，购买获得自用授权）。商店商品说明「许可声明」写明：插件包、源码与文档的著作权归作者所有；购买获得的是在购买者自己的项目中使用本插件的授权。未经作者书面许可，不得复制、转售、再分发插件包或源码，也不得将本插件代码或其衍生代码用于其他产品。商店个人标价 ¥288.00（`price_person` = 288.00）。2026-11-17 核对日所见限时折扣为 ¥188（`discount_price_zh` = 188），开始于 2026-11-16 00:00:00（Asia/Shanghai，时间戳 1794758400），结束于 2026-12-16 00:00:00（Asia/Shanghai，时间戳 1797350400）。折扣可能过期，只记核对日所见。商店文案写付费虚拟商品一经购买成功概不退款。以各站点条款为准。未购买。
- 依赖与权限（仅文档所述，本仓库不购买、不下载、不安装、不执行）：
  1. 需先安装 Cocos Creator 3.8.8；插件无法独立运行。本库 Creator 版本仍待确认。
  2. 需在 Cocos Store 购买并下载 zip；从「已购资源」下载，保持压缩包导入，先不要解压；经「扩展」→「扩展管理器」导入。项目级扩展，每个项目各装一次。
  3. Cocos Store 下单付费后需向作者客服索取激活码，在 MCP Server 面板激活后才能启用。本记录不写具体联系方式。
  4. 默认接入端点为 `http://127.0.0.1:3600/mcp`。端口被占用时自动调整，以面板提示为准。面板提供「自动配置」。作者给出的配置示例：

     ```json
     {
       "mcpServers": {
         "cocos-mcp": {
           "url": "http://127.0.0.1:3600/mcp"
         }
       }
     }
     ```

  5. 使用编辑器内置 Node.js。文档写无需单独安装 Node.js。不提供 AI 大模型 API。
  6. 支持本机、局域网或用户自行配置的隧道。插件不提供隧道服务。
  7. 商店与作者说明点名可接入 Codex CLI。同页还有其他客户端，本条不展开整份名单。

### 本条来源链接

- 官方商店页（store.cocos.com）：<https://store.cocos.com/app/detail/10014>（2026-11-17 打开为 HTTP 200）
- 作者论坛说明（forum.cocos.org，GameAIMaster，2026-11-16）：<https://forum.cocos.org/t/topic/178155>（2026-11-17 打开为 HTTP 200）
- 未发现公开 GitHub 或其它源代码仓库，本条不编造仓库地址。

## 2026-11-18 新增

本轮 1 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用，未安装。以下只记录已打开的 tag `v2.0.0` 文档，本仓库不安装、不执行该技能包。

### awesome-gamedev-agent-skills v2.0.0

- 资源：awesome-gamedev-agent-skills v2.0.0（仓库 gamedev-skills/awesome-gamedev-agent-skills）
- 类型：开源 Agent Skills 技能包（含 router 与学科/引擎/类型/工作流技能），不是基础查阅文档，也不是 Cocos 官方或 Codex 官方产品
- 评估：文档核对
- 采用结论：值得作为跨引擎「画风 / 手感 / 音效」方法技能的候选记录，供 Codex 在讨论设计与开发时按需读取。采用理由只针对学科技能，不针对类型（genre）技能，也不提供玩法建议。已打开的 v2.0.0 文档说明：共 79 个技能 + 一个 router；`npx skills add gamedev-skills/awesome-gamedev-agent-skills` 会安装 router 和全部 79 个技能。README 写明同一套 `SKILL.md` 可在 OpenAI Codex 等客户端原生加载；手拷贝时 Codex 的技能目录是 `.agents/skills/`（与 Gemini CLI、GitHub Copilot、Antigravity 共用该路径）。与本库痛点直接相关、且文档称为可跨引擎的学科技能包括：`create-game-assets`（先锁定视觉目标/风格说明与资产清单，再成套制作并做检查，而不是一次生成即视为可发布）、`game-feel`（震屏、顿帧、缓动、挤压拉伸、击退与分层视听反馈等）、`audio-design`（总线布局、响度、闪避、自适应音乐与音效变化；文档里的 Godot / Unity / FMOD/Wwise 映射是例子）。文档列出的 12 个受检引擎是 Godot、Unity、Unreal、Ebitengine、Phaser、PixiJS、three.js、Bevy、pygame、LÖVE、Defold、Roblox。`docs/VERSION-SUPPORT.md`（核实日 2026-11-11）没有 Cocos / Cocos Creator。本条不写成兼容 Cocos，也不把其中的 Unity / Godot / Phaser / 通用 Web 技能当作 Cocos 实现。router 对「自定义 / 专有 / 无目录技能的引擎」的路径（`router/references/custom-engines.md` 与 router SKILL §7）要求：保持现有引擎与工具链；学科技能描述的是可移植方法，其中点名的 Godot/Unity 绑定只是例子，不是要求安装或迁移到那些引擎；不要把未知引擎做成 Godot 脚手架。Cocos 项目若未被识别为这 12 个引擎之一，应走这条路径，而不是套用其它引擎技能里的 API。README 也提醒：若代理已有很多技能，优先只装 router 与「你的引擎」捆绑，而不是全部安装。该仓库没有 Cocos 引擎捆绑。本条不建议把 79 个技能整包装进用户的游戏仓库。未在本用户项目试用，未安装。
- 发布/更新日：GitHub Release `v2.0.0` 发布于 2026-11-11T14:00:52Z，即 2026-11-11 22:00:52（Asia/Shanghai）。这是相对 2026-06-26 的 v1.1.0 的一次实质更新（质量重写 + 新技能 + 路由与评测），不是本窗口内对已有本库条目的版本修订（本库此前未记录该仓库）。默认分支在 v2.0.0 之后还有 2026-11-11 / 2026-11-12 的 README 横幅与赞助商文档提交，没有更新的 Release。本条以 tag `v2.0.0` 为准，不把默认分支未发布提交记成新版本。
- 来源链接：见下方本条来源链接。下列链接均在 2026-11-18 打开为 HTTP 200。除仓库首页外，链接都指向 tag `v2.0.0`。
- 核实日（Asia/Shanghai）：2026-11-18
- 引擎版本与平台：该技能包不是 Cocos 构建或编辑器工具。官方受检引擎不含 Cocos，Cocos 兼容性未在来源中建立，记为不适用 / 未支持。本库的 Creator 版本与目标平台仍待确认。文档中的 Godot / Unity / 其它引擎基线不记成用户项目版本。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：Apache License 2.0（仓库 LICENSE 与 GitHub 元数据）。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 使用官方安装命令需要 Node.js 22.20 或更高版本（README）。命令为 `npx skills add gamedev-skills/awesome-gamedev-agent-skills`；`--list` 可先预览，`-g` 为全局，`-a <agent>` 指定客户端。README 举例有 `-a cursor`、`-a claude-code`、`-a gemini-cli`。
  2. 该命令会把 router 和全部 79 个技能写到客户端对应目录。手拷贝时，Codex 为项目内 `.agents/skills/`。
  3. 另有 Claude Code 插件市场安装方式；本条只转录，不展开为推荐。
  4. 本知识库与本轮自动化都不得替用户安装这些技能。

### 本条来源链接

- 仓库（github.com/gamedev-skills）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills>（2026-11-18 打开为 HTTP 200）
- Release v2.0.0（github.com/gamedev-skills）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/releases/tag/v2.0.0>（2026-11-18 打开为 HTTP 200；Published 2026-11-11T14:00:52Z）
- CHANGELOG（tag v2.0.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v2.0.0/CHANGELOG.md>（2026-11-18 打开为 HTTP 200）
- README（tag v2.0.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v2.0.0/README.md>（2026-11-18 打开为 HTTP 200）
- LICENSE（tag v2.0.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v2.0.0/LICENSE>（2026-11-18 打开为 HTTP 200，Apache License 2.0）
- 自定义引擎路径（tag v2.0.0）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v2.0.0/router/references/custom-engines.md>（2026-11-18 打开为 HTTP 200）
- router SKILL（tag v2.0.0，§7 为未知引擎回退）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v2.0.0/router/SKILL.md>（2026-11-18 打开为 HTTP 200）
- 版本支持表（tag v2.0.0）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v2.0.0/docs/VERSION-SUPPORT.md>（2026-11-18 打开为 HTTP 200）
- create-game-assets（tag v2.0.0）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v2.0.0/skills/disciplines/create-game-assets/SKILL.md>（2026-11-18 打开为 HTTP 200）
- game-feel（tag v2.0.0）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v2.0.0/skills/disciplines/game-feel/SKILL.md>（2026-11-18 打开为 HTTP 200）
- audio-design（tag v2.0.0）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v2.0.0/skills/disciplines/audio-design/SKILL.md>（2026-11-18 打开为 HTTP 200）

## 2026-12-25 新增

本轮 3 条。都不是基础查阅资源，不进入基础查阅资源表。评估均为文档核对，未在本用户项目试用。以下依赖与权限只记录文档所述，本仓库不安装、不执行第三方代码。

### Cocos CLI 可选游戏开发 Agent 与 `cocos tools`（commit 1ad5d11 / PR #1077）

- 资源：Cocos CLI 可选游戏开发 Agent 与 `cocos tools`（仓库 `cocos/cocos-cli`，PR #1077，commit `1ad5d11`）
- 类型：官方 Cocos CLI 内置可选游戏开发 Agent 技能包、项目 Hook 与本地试玩/验收 CLI 工具链（非基础查阅文档）
- 评估：文档核对
- 采用结论：值得作为官方 Cocos 开发测试与交付验收闭环的候选工具链记录。未合并 PR #24 已记录 `0.2.0-beta.4`（2026-12-21 发布）；本条记录其后合并进 `main` 的 PR #1077（2026-12-24）。commit `1ad5d11` 的 `package.json` 版本号仍为 `0.2.0-beta.4`。2026-12-25 的 Releases API 最新 GitHub Release 仍是 `0.2.0-beta.4`，尚未切新 Release。`cocos agent install`（及 `--with-browser`）按项目 opt-in 安装，生成 `AGENTS.md`、`docs/game-agent/cocos-game-development/GUIDE.md`（已有 `.agents/skills/cocos-game-development/` 时沿用原布局）、`tools/cocos-game-development/` 与 `.cocos-agent/` SHA256 清单，支持 `cocos agent update` 增量更新核验，并用 `cocos tools` 统一提供引擎能力查询、资源检查与 Web 自动试玩（`playtest bind` / `--serve` / `--playtest-proof`）。README-zh.md 列出的直接调用示例包括 `cocos tools engine-update check`、`cocos tools capabilities`、`cocos tools check-assets`、`cocos tools playtest --serve`。本条不改写 2026-11-13 的 0.2.0-beta.1 记录。不提供玩法建议。未在本用户项目试用。
- 发布/更新日：2026-12-24。PR #1077 合并日为 2026-12-24T08:44:35Z，Asia/Shanghai 为 2026-12-24 16:44。合并提交 `1ad5d116ac3fea7857b9ba9f9f36d562ac3f962a` 的说明为 “feat(agent): add opt-in Cocos game development Agent (#1077)”，`committer.date` 为 2026-12-24T08:44:34Z。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-25 打开为 HTTP 200。源码与文档链接指向 commit `1ad5d11`。
- 核实日（Asia/Shanghai）：2026-12-25
- 引擎版本与平台：仓库 `package.json` 写 `engines.vscode >= 1.107.1`、`engines.pink >= 0.0.2.5`。`docs/zh/cocos-game-tools.md` 写默认安装沿用 Node.js 22.17 或更高版本；`README-zh.md` 环境要求写 Node.js 22.17.0，游戏开发 Agent 节写 Node.js 22.17.0 或以上。自动 Web 试玩按需准备 Playwright 与 Chromium/Chrome，可指定独立 `--sdk` 与 `--engine-path`。已打开的 Agent / 工具文档未限定单一 Cocos Creator 3.x/4.x，也未点名特定小程序平台。同一 commit 的 `engine-compatibility.json` 仍写 `"stable": "~4.0.0"`，这是 CLI 来源声明，不记为用户项目版本。目标引擎版本与平台对本用户项目仍为待确认。各小游戏平台、TapTap 应用分发、TapTap 小游戏不是同一件事。Hook 配置（`.github/hooks/`、`chat.useHooks`）面向 PinK 工作区，未声明 Codex 原生 Hook 兼容。生成的 `AGENTS.md`、专题 Markdown 与 `cocos tools` CLI 命令可作为 Codex 协作与验收流程的候选参考。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：MIT License（`LICENSE` 文件，Copyright (c) 2025 SUD）。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. Node.js >= 22.17.0。文档原句并存：环境要求写 22.17.0，Agent 接入写 22.17.0 或以上，工具说明写 22.17 或更高版本。
  2. 本机 Git，用于暂存区检查。`docs/zh/cocos-game-tools.md` 写开发者可以用现有 Git 运行暂存区检查。
  3. 仅在需要自动 Web 试玩时需 Playwright 及本机 Chromium/Chrome。`--with-browser` 可通过 npm 按需准备。
  4. 安装会写入工程 `AGENTS.md`、`docs/game-agent/`、`tools/cocos-game-development/`、`.github/hooks/`、`.vscode/settings.json` 与 `.cocos-agent/`。
  5. 不要写成已在本用户环境执行。不要运行 `cocos agent install`、`cocos tools` 或浏览器试玩。

### 本条来源链接

- PR #1077：<https://github.com/cocos/cocos-cli/pull/1077>（2026-12-25 打开为 HTTP 200；`merged_at` 2026-12-24T08:44:35Z，合并提交 `1ad5d11`）
- Commit 1ad5d11：<https://github.com/cocos/cocos-cli/commit/1ad5d11>（2026-12-25 打开为 HTTP 200）
- 中文工具文档（docs/zh/cocos-game-tools.md）：<https://github.com/cocos/cocos-cli/blob/1ad5d11/docs/zh/cocos-game-tools.md>（2026-12-25 打开为 HTTP 200）
- 中文 README（README-zh.md）：<https://github.com/cocos/cocos-cli/blob/1ad5d11/README-zh.md>（2026-12-25 打开为 HTTP 200）
- LICENSE：<https://github.com/cocos/cocos-cli/blob/1ad5d11/LICENSE>（2026-12-25 打开为 HTTP 200，MIT License）
- package.json（commit 1ad5d11）：<https://github.com/cocos/cocos-cli/blob/1ad5d11/package.json>（2026-12-25 经仓库文件读取；`version` 为 `0.2.0-beta.4`，`engines.vscode` 为 `>=1.107.1`，`engines.pink` 为 `>=0.0.2.5`）
- engine-compatibility.json（commit 1ad5d11）：<https://github.com/cocos/cocos-cli/blob/1ad5d11/engine-compatibility.json>（2026-12-25 经仓库文件读取；`stable` 为 `~4.0.0`）
- Releases API（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli/releases?per_page=5>（2026-12-25 打开为 HTTP 200；最新 Release 仍为 `0.2.0-beta.4`，`published_at` 2026-12-21T06:42:23Z）

### copse2 运行时驱动更新（commit 29f8c2e，含 8b05bcb）

- 资源：copse2（仓库 `aaronhg/copse2`，commit `29f8c2ee09d95dead103c7c6b6f84d951ddb87c6`，含前置提交 `8b05bcb07922b4181280e7205c192d0e535cae82`）
- 类型：运行中 Cocos Creator 3.x / PixiJS 8 网页画布游戏的 MCP Server、运行时驱动与 CI 回放工具更新（非基础查阅文档，非编辑器插件）
- 评估：文档核对
- 采用结论：值得作为 Cocos Web 预览/自动化回归测试的能力补强记录。未合并 PR #24 已记录 `copse2 v0.1.0`（commit `6fe96e4`，2026-12-22）；本条记录其后 2026-12-23 的两笔实质功能与缺陷修复提交。2026-12-25 的 Releases 与 Tags 列表仍为空，仓库仍无 GitHub tag/release。commit 上 `package.json` 的 `version` 仍为 `0.1.0`。本条不改写未合并 PR #24 中的旧记录。采用理由只写这两笔提交说明与同 commit 已打开文档。不提供玩法建议。未在本用户项目试用。
  1. `8b05bcb`：`press`、`interactive`、`find` 与 `until reachable` 支持识别无 `cc.Button` 但挂有业务触摸监听的节点（`touch: true`），排除引擎自身监听（mask/scroll/slider/editbox/richtext）。`patch` 支持 `[object, 'method']`，并在同一时间线 / `patch_clear` 下管理；提交说明写可避免拦截自身依赖的 `Date.now` / `Array.prototype.push` 导致死循环，并恢复继承 setter。`get` / `call` 遇到错误选择器返回结构化 `{ok:false, reason:'bad-selector'}` 与写法提示。同一提交还写：对缺少部分类的旧版 `cc` 运行时，按注册名查找组件、`probe()` 告警、提供 `copse.install`，且不被后加载的 `window.cc` 覆盖。
  2. `29f8c2e`：组件声明 `interactable: false` 时，`press` 返回 `disabled`（提交说明写此前会误报 ok 却无反应）；`force` 仍可按下。`interactive()` 会显示该状态，`find` 在要求 enabled 时等待。
- 发布/更新日：2026-12-23。`8b05bcb` 的 `author.date` 与 `committer.date` 都是 2026-12-23T12:02:02Z；`29f8c2e` 的 `author.date` 与 `committer.date` 都是 2026-12-23T12:23:35Z。两笔都在 PR #24 所记 `6fe96e4` 之后。2026-12-25 默认分支最新提交仍是 `29f8c2e`。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-25 打开为 HTTP 200。源码与文档链接指向 commit `29f8c2e`，前置提交页单独列出。
- 核实日（Asia/Shanghai）：2026-12-25
- 引擎版本与平台：README 写面向运行中的 Cocos Creator 3.x 或 PixiJS 8 网页画布游戏。`docs/ENGINES.md` 写 Pixi 侧 measured on pixi 8.14.1，且 Pixi 8 only。`8b05bcb` 新增对缺少部分类的旧版 `cc` 运行时的兼容。已打开文档没有点名微信、抖音或其他小程序真机运行时。目标 Creator 版本与小程序平台对本用户项目仍为待确认。各小游戏平台、TapTap 应用分发、TapTap 小游戏不是同一件事。不把工具声明的 3.x 记为用户项目版本。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：MIT License（`LICENSE` 文件，Copyright (c) 2026 aaron）。`package.json` 的 `license` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 沿用仓库文档所述的 Node.js 运行环境与浏览器调试端口 / MCP 本地进程接入方式，需注入运行中网页画布会话。
  2. README 写先 `npm install && npm run build`，再以 `node /abs/path/to/copse2/src/cli.js mcp` 作为 MCP Server。`docs/MCP.md` 写登录后的游戏可由用户用 `--remote-debugging-port=9222` 启动 Chrome，再 `connect({attach:true, browserURL:"http://127.0.0.1:9222", match:"<part of the url>"})`；其他情况 `connect({url})` 会启动 Chrome。
  3. `package.json` 没有 `engines` 字段。`peerDependencies.puppeteer-core` 为 `>=22`，且标为 optional。
  4. 不要写成已在本用户环境执行。不要运行 `npm install`、`npm run build`、MCP 接入或附着 Chrome。

### 本条来源链接

- Commit 8b05bcb：<https://github.com/aaronhg/copse2/commit/8b05bcb>（2026-12-25 打开为 HTTP 200；完整 SHA `8b05bcb07922b4181280e7205c192d0e535cae82`）
- Commit 29f8c2e：<https://github.com/aaronhg/copse2/commit/29f8c2e>（2026-12-25 打开为 HTTP 200；完整 SHA `29f8c2ee09d95dead103c7c6b6f84d951ddb87c6`）
- LICENSE：<https://github.com/aaronhg/copse2/blob/29f8c2e/LICENSE>（2026-12-25 打开为 HTTP 200，MIT License）
- README（commit 29f8c2e）：<https://github.com/aaronhg/copse2/blob/29f8c2e/README.md>（2026-12-25 打开为 HTTP 200；写 Cocos Creator 3.x 或 PixiJS 8）
- docs/MCP.md（commit 29f8c2e）：<https://github.com/aaronhg/copse2/blob/29f8c2e/docs/MCP.md>（2026-12-25 打开为 HTTP 200）
- docs/SELECTORS.md（commit 29f8c2e）：<https://github.com/aaronhg/copse2/blob/29f8c2e/docs/SELECTORS.md>（2026-12-25 打开为 HTTP 200；写 `bad-selector`）
- docs/ENGINES.md（commit 29f8c2e）：<https://github.com/aaronhg/copse2/blob/29f8c2e/docs/ENGINES.md>（2026-12-25 打开为 HTTP 200；写 Pixi 8 only）
- package.json（commit 29f8c2e）：<https://github.com/aaronhg/copse2/blob/29f8c2e/package.json>（2026-12-25 经仓库文件读取；`version` 0.1.0，`license` MIT）
- Releases API（api.github.com）：<https://api.github.com/repos/aaronhg/copse2/releases>（2026-12-25 经 GitHub 接口读取；空数组）
- Tags API（api.github.com）：<https://api.github.com/repos/aaronhg/copse2/tags>（2026-12-25 经 GitHub 接口读取；空数组）

### sfx-skill v0.5.2（含 v0.5.1）

- 资源：sfx-skill v0.5.2（仓库 `owoevan-dev/sfx-skill`，含 2026-12-18 的 v0.5.1）
- 类型：跨引擎游戏音效与角色无词语音合成 Agent Skill（支持 Codex 等，非基础查阅文档）
- 评估：文档核对
- 采用结论：值得作为音效与角色语音管线的稳定性更新记录。未合并 PR #17 已记录 `v0.5.0`（2026-12-11）；本条记录 7 天窗口内的 `v0.5.2`（2026-12-20）实质修复，同一条覆盖 `v0.5.1`，不另开条目。本条不改写未合并 PR #17 中的 v0.5.0 记录。针对 `v0.5.0` 引入的角色无词语音（Voices）在低沉/大型声线音节衔接处爆音（crackle）的问题：Release v0.5.1 写已处理音节衔接爆音，Release v0.5.2 写 “0.5.1 was meant to remove that crackle and did not”。v0.5.2 改为稳态气息、去除独立辅音高频噪声、清辅音以静音间隔过渡。CHANGELOG `## 0.5.2` 还写：一层包络若在声源发声前关闭，或只留下低于 -150 dB 的残留，该层现为静音；此前电平步骤会把残留抬到上限。升级后需重新渲染语音，并同步更新时间轴与 Web 播放器代码。导入音库切勿裁掉开头静音，以免打乱清辅音节奏。不提供玩法建议。未在本用户项目试用。
- 发布/更新日：2026-12-20。GitHub Release `sfx-skill 0.5.2` 的 `published_at` 为 2026-12-20T10:36:08Z，`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `c28bc08c4242a95b73c959f5f8fca47b953f7ab7`，`assets` 长度为 0。v0.5.1 的 `published_at` 为 2026-12-18T14:10:35Z，`target_commitish` 为 `a602f227119e70c8cd118ab727a9a0238b8547fe`。2026-12-25 的 Releases API 最新仍为 `v0.5.2`。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-25 打开为 HTTP 200。源码与文档链接指向 tag `v0.5.2`。
- 核实日（Asia/Shanghai）：2026-12-25
- 引擎版本与平台：跨引擎通用。输出音频文件与时间轴数据。README 导出句列出 Godot、Unity、Unreal、Roblox 和网页。已打开的 README、CHANGELOG 与 LICENSE 没有点名 Cocos Creator，也没有点名微信、TapTap 等小游戏目标。Release Notes 明确给出 Codex 更新命令 `npx skills add owoevan-dev/sfx-skill`。README Install 节另写 Codex 为 `codex plugin marketplace add owoevan-dev/sfx-skill` 再 `codex plugin add sfx-skill@sfx-skill`。两处原文都记下。目标引擎版本与平台仍为待确认。各小游戏平台、TapTap 应用分发、TapTap 小游戏不是同一件事。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：MIT License（`LICENSE` 文件，Copyright (c) 2026 sfx-skill contributors）。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 沿用 `sfx-skill` 既有 Python / 可选 Surge XT 渲染依赖。README 写需要 Python 3.10 或更新版本，以及 NumPy。可选 music-skill 安装会带入 Surge XT；各 skill 可单独工作。
  2. 录音包仍停留在 `0.1.3` Release，无需重新下载录音包。
  3. Codex 更新需执行 `npx skills add owoevan-dev/sfx-skill`。本仓库不执行。
  4. 不要写成已在本用户环境执行。不要安装该 skill，不要渲染音频，不要下载录音包。

### 本条来源链接

- Release v0.5.2：<https://github.com/owoevan-dev/sfx-skill/releases/tag/v0.5.2>（2026-12-25 打开为 HTTP 200；`published_at` 2026-12-20T10:36:08Z）
- Release v0.5.1：<https://github.com/owoevan-dev/sfx-skill/releases/tag/v0.5.1>（2026-12-25 打开为 HTTP 200；`published_at` 2026-12-18T14:10:35Z。本条不另开该版本条目）
- CHANGELOG.md（v0.5.2）：<https://github.com/owoevan-dev/sfx-skill/blob/v0.5.2/CHANGELOG.md>（2026-12-25 打开为 HTTP 200）
- LICENSE（v0.5.2）：<https://github.com/owoevan-dev/sfx-skill/blob/v0.5.2/LICENSE>（2026-12-25 打开为 HTTP 200，MIT License）
- README（tag v0.5.2）：<https://github.com/owoevan-dev/sfx-skill/blob/v0.5.2/README.md>（2026-12-25 打开为 HTTP 200；写 Python 3.10+、Codex 安装命令与导出目标）
- Releases API（api.github.com）：<https://api.github.com/repos/owoevan-dev/sfx-skill/releases?per_page=5>（2026-12-25 打开为 HTTP 200；最新为 `v0.5.2`，其下为 `v0.5.1`、`v0.5.0`）
