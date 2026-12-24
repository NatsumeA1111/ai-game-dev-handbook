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

## 2026-11-19 新增

本轮 1 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用，未安装。以下依赖与权限只记录文档所述，本仓库不安装、不执行。

### Funplay MCP for Cocos v0.7.5

- 资源：Funplay MCP for Cocos v0.7.5（仓库 FunplayAI/funplay-cocos-mcp）
- 类型：Cocos Creator 编辑器扩展 / MCP 工具（含内置 project skills），不是基础查阅文档
- 评估：文档核对
- 采用结论：这是已记录的 Codex + Cocos 编辑器联调候选接入点的实质更新，值得追加文档核对。README（tag v0.7.5）写明：内置 skill 仍是 `funplay-cocos-mcp-workflow`（v4）与 `funplay-cocos-ui-composition`（现为 v5）；Project Skills 覆盖全部 12 个一键客户端（含 Antigravity）；Codex 与 Antigravity 共用 `.agents/skills`，可迁移旧内置 skill 且保留原文件。UI v5 覆盖把整页设计稿拆成可编辑 prefab，并按区域做忠实度检查，有助于画风/界面一致性核对。v0.7.4 的 Game View 截图修复与此核对相关。v0.7.5 让 Codex 可与 Antigravity 共用 `.agents/skills` 的一键安装。未在本用户项目试用。本条不改写 2026-11-12 的 v0.7.2 记录。
- 发布/更新日：GitHub Release v0.7.5 发布于 2026-11-18T10:00:29Z，CHANGELOG 日期为 2026-11-18。本条以 v0.7.5 为准。同一 7 天窗口内还有 v0.7.3 与 v0.7.4，不另开条目。
  1. CHANGELOG 写 v0.7.3 为 2026-11-17，GitHub Release 发布于 2026-11-18T04:36:30Z。新增内置 Cocos UI Skill v5：引导把整页设计稿转成可编辑、响应式 prefab；覆盖资源复用、独立导航层、可复用列表行，并按区域对照 Cocos 预览截图做忠实度检查；缺图时可选生图。
  2. CHANGELOG 写 v0.7.4 为 2026-11-17，GitHub Release 发布于 2026-11-18T06:44:31Z。修复 #28：Game View 截图能识别 Windows 风格路径和 URL 编码的 WebView preload 路径；游戏截图使用可见的原生 Game View 或 Cocos GameCanvas；没有游戏渲染表面时报错。
  3. v0.7.5：为 Google Antigravity 提供一键 MCP 配置，把项目级 Streamable HTTP 端点写入 `.agents/mcp_config.json`；Configure + Skills 会把缺失的内置 skill 安装到 `.agents/skills`，Antigravity 与 Codex 都可发现该目录。
  2026-11-19 打开的 Cocos 商店页显示版本 v0.7.2，最近更新时间 2026-11-10，标价免费，Creator 版本要求 v3.8.8。本条的 v0.7.5 以 GitHub Release 为准。
- 来源链接：见下方本条来源链接。下列链接均在 2026-11-19 打开为 HTTP 200。除仓库首页与 Cocos 商店页外，链接都指向 tag `v0.7.5`。
- 核实日（Asia/Shanghai）：2026-11-19
- 引擎版本与平台：与 2026-11-12 的 v0.7.2 条目保持一致，并基于本轮核对。Cocos 商店页仍写 Creator 版本要求 v3.8.8；仓库 README 徽章写 3.8+。4.0 兼容性在已核来源中未说明，待确认。目标平台待确认。README 明确该扩展是 Editor-only，不应作为游戏运行时依赖打进构建包。商店页的 Android / iOS / HTML5 标签不记为该扩展的运行平台。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.7.5 的 LICENSE 为 MIT License；Cocos 商店页标价为免费。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 需在 Cocos Creator 中安装扩展（商店或 GitHub Release zip，并校验 `SHA256SUMS.txt`）。2026-11-19 商店页仍为 v0.7.2；若要 v0.7.5，应以 GitHub Release 为准并校验校验和。
  2. 编辑器内嵌 HTTP MCP；README 示例为 `http://127.0.0.1:8765/` ，新项目使用项目派生端口，占用则回退。
  3. Codex 一键配置仍写入 `$CODEX_HOME/config.toml`（默认 `~/.codex/config.toml`），示例为 `[mcp_servers.funplay_cocos]`，`url = "http://127.0.0.1:8765/"`。Antigravity 一键配置写入项目 `.agents/mcp_config.json`。
  4. Configure + Skills 可能安装上述内置 skill；Codex 与 Antigravity 共用 `.agents/skills`，旧内置可迁移且不删除原文件。
  5. 全局安装会写入 `~/.CocosCreator/builtin-extensions/<Creator version>/funplay-cocos-mcp`。
  6. `execute_javascript` 安全检查默认开启，但不是完整沙箱，可被 `safety_checks: false` 关闭；扩展内没有额外审批开关，MCP 工具会直接执行。文件工具限制在当前项目根目录。

### 本条来源链接

- 仓库（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp>（2026-11-19 打开为 HTTP 200）
- Release v0.7.5（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp/releases/tag/v0.7.5>（2026-11-19 打开为 HTTP 200；Published 2026-11-18T10:00:29Z）
- CHANGELOG（tag v0.7.5 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.7.5/CHANGELOG.md>（2026-11-19 打开为 HTTP 200）
- README（tag v0.7.5 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.7.5/README.md>（2026-11-19 打开为 HTTP 200）
- LICENSE（tag v0.7.5 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.7.5/LICENSE>（2026-11-19 打开为 HTTP 200，MIT License）
- Cocos 商店页（store.cocos.com，页面显示 v0.7.2）：<https://store.cocos.com/app/detail/8913>（2026-11-19 打开为 HTTP 200）
- CHANGELOG（tag v0.7.5 blob）：<https://github.com/FunplayAI/funplay-cocos-mcp/blob/v0.7.5/CHANGELOG.md>（2026-11-19 打开为 HTTP 200）
- README（tag v0.7.5 blob）：<https://github.com/FunplayAI/funplay-cocos-mcp/blob/v0.7.5/README.md>（2026-11-19 打开为 HTTP 200）
- LICENSE（tag v0.7.5 blob）：<https://github.com/FunplayAI/funplay-cocos-mcp/blob/v0.7.5/LICENSE>（2026-11-19 打开为 HTTP 200）

## 2026-11-24 新增

本轮 1 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在本用户项目试用，未安装。以下依赖与权限只记录文档与源码所述，本仓库不安装、不执行。

### @alanwalk/cocos-cli v1.0.0

- 资源：@alanwalk/cocos-cli v1.0.0（仓库 alanwalk/cocos-cli，npm 包 `@alanwalk/cocos-cli`）
- 类型：第三方命令行工具（含 Funplay MCP 安装与客户端注册辅助），不是基础查阅文档，也不是官方 `cocos/cocos-cli` 或官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是 2026-11-23 首次公开发布的第三方 CLI，专门补齐已记录的 Funplay MCP 与官方 Creator 命令行构建之间的安装、生命周期和检查入口，值得追加文档核对。README 与 CHANGELOG 写明：可用本机 Creator 3.8.8 模板创建 2D/3D 项目；离线检查 `.meta`、重复 UUID 与无效序列化引用，查找资源引用，只读查看或比较 Prefab；用 Creator 导出的构建配置走原生命令行打包；`cocos mcp setup/update` 从 Funplay 官方 GitHub Release 安装或更新扩展（校验 `SHA256SUMS.txt`），`ensure/status/doctor/stop/restart` 管理编辑器与 MCP 连接，`register --client` 可为 11 种 Agent 客户端注册 MCP，并可加 `--skills` 安装 Funplay 内置 skill；`mcp preview` 在独立 Edge/Chrome 窗口打开当前场景并采集该标签页运行日志。MCP 场景编辑、资源管理和预览能力仍由已记录的 Funplay MCP 提供，本工具是配套的安装与连接层，不是另一套编辑器协议。未在本用户项目试用。本条不得记成官方 Cocos CLI 的新版本。
- 发布/更新日：GitHub Release v1.0.0 发布于 2026-11-23T14:47:24Z；CHANGELOG 日期为 2026-11-23；npm 包 `@alanwalk/cocos-cli@1.0.0` 发布于 2026-11-23T14:59:35Z。仓库创建于 2026-11-23T04:25:42Z。本条以 v1.0.0 为准。
- 来源链接：见下方本条来源链接。下列链接均在 2026-11-24 打开为 HTTP 200。除仓库首页与 npm 页外，源码与文档链接都指向 tag `v1.0.0`。
- 核实日（Asia/Shanghai）：2026-11-24
- 引擎版本与平台：README 写主要验收版本为 Creator 3.8.8；按项目声明的版本查找编辑器，并搜索 Windows 和 macOS 的常见安装目录，自定义位置可用 `--editor`。作者 VALIDATION.md 称 2026-11-23 在 Windows + Node.js v26.3.0 上验证了创建、离线检查、Web Desktop 构建及项目级 Funplay/Codex 注册；并写明 macOS、其他构建平台，以及真实编辑器中的未保存保护、正常退出和重启仍是独立验收项。4.0 及其他 Creator 版本兼容性在已核来源中未作为已验收范围，待确认。目标平台待确认。构建需要 Creator 支持的 GUI 环境。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v1.0.0 的 LICENSE 为 MIT License（Copyright (c) 2026 alanwalk）；npm 页亦标 MIT。以各站点条款为准。
- 依赖与权限（仅文档与 tag v1.0.0 源码所述，本仓库不安装、不执行）：
  1. Node.js >= 20（`package.json` `engines`）。浏览器预览文档建议 Node.js 22 或更高（需支持内置 WebSocket），并需要本机安装 Edge 或 Chrome。
  2. 全局安装命令为 `npm install -g @alanwalk/cocos-cli`，也可 `npx @alanwalk/cocos-cli`。包的 bin 名为 `cocos`。官方仓库 `cocos/cocos-cli`（本库已记录 0.2.0-beta.1）的 `package.json` 同样把 bin 设为 `cocos`。两者同时出现在 PATH 时会争用同一命令名。
  3. `cocos mcp setup [--global]` / `update` 会请求 `https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/releases/latest`，下载对应 `Funplay.CocosMcp.<tag>.zip` 与 `SHA256SUMS.txt` 并校验 SHA256。项目级安装路径为 `<项目>/extensions/funplay-cocos-mcp`；`--global` 安装路径为 `~/.CocosCreator/builtin-extensions/<Creator版本>/funplay-cocos-mcp`。文档写连接以 Funplay 0.7.6 接口为基准。
  4. `cocos mcp register --client <客户端> [--skills]` 会写入对应 Agent 的 MCP 配置；Codex 为 `.codex/config.toml`。加 `--skills` 时通过已安装的 Funplay 扩展安装其内置 project skills。
  5. `cocos open` / `build` 会启动本机 Creator 进程。`mcp preview` 使用临时浏览器配置打开游戏标签页，将 Console、未捕获异常和浏览器报告的网络错误写入项目 `temp/cocos-cli/preview-*.jsonl`，单次上限 8 MiB。
  6. 运行时依赖为 `commander@14.0.3` 与 `fflate@0.8.3`。未设置 `COCOS_MCP_PORT` 且没有 Funplay 配置文件时，端口按项目派生；已有配置文件省略 `portMode` 时，Funplay 使用固定端口。

### 本条来源链接

- 仓库（github.com/alanwalk）：<https://github.com/alanwalk/cocos-cli>（2026-11-24 打开为 HTTP 200）
- Release v1.0.0（github.com/alanwalk）：<https://github.com/alanwalk/cocos-cli/releases/tag/v1.0.0>（2026-11-24 打开为 HTTP 200；Published 2026-11-23T14:47:24Z）
- npm 包（npmjs.com）：<https://www.npmjs.com/package/@alanwalk/cocos-cli>（2026-11-24 打开为 HTTP 200；1.0.0 发布于 2026-11-23T14:59:35Z）
- CHANGELOG（tag v1.0.0 raw）：<https://raw.githubusercontent.com/alanwalk/cocos-cli/v1.0.0/CHANGELOG.md>（2026-11-24 打开为 HTTP 200）
- README（tag v1.0.0 raw）：<https://raw.githubusercontent.com/alanwalk/cocos-cli/v1.0.0/README.md>（2026-11-24 打开为 HTTP 200）
- LICENSE（tag v1.0.0 raw）：<https://raw.githubusercontent.com/alanwalk/cocos-cli/v1.0.0/LICENSE>（2026-11-24 打开为 HTTP 200，MIT License）
- package.json（tag v1.0.0 raw）：<https://raw.githubusercontent.com/alanwalk/cocos-cli/v1.0.0/package.json>（2026-11-24 打开为 HTTP 200）
- 验收文档（tag v1.0.0 raw）：<https://raw.githubusercontent.com/alanwalk/cocos-cli/v1.0.0/docs/VALIDATION.md>（2026-11-24 打开为 HTTP 200）
- 构建说明（tag v1.0.0 raw）：<https://raw.githubusercontent.com/alanwalk/cocos-cli/v1.0.0/docs/BUILD_HANDOFF.md>（2026-11-24 打开为 HTTP 200）
- CHANGELOG（tag v1.0.0 blob）：<https://github.com/alanwalk/cocos-cli/blob/v1.0.0/CHANGELOG.md>（2026-11-24 打开为 HTTP 200）
- README（tag v1.0.0 blob）：<https://github.com/alanwalk/cocos-cli/blob/v1.0.0/README.md>（2026-11-24 打开为 HTTP 200）

## 2026-11-25 新增

本轮 1 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在本用户项目试用，未安装。以下依赖与权限只记录文档所述，本仓库不安装、不执行。

### sfx-skill v0.2.0

- 资源：sfx-skill v0.2.0（仓库 owoevan-dev/sfx-skill）
- 类型：跨引擎游戏音效 Agent Skill（含可编辑分层项目与本地渲染脚本），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是 2026-11-22 首次公开发布的音效设计 skill，本条以 2026-11-24 发布的 v0.2.0 为准，用来补已有知识库里的音效流程缺口。文档写明：不使用音频生成模型，而是由 agent 把每个音效写成可编辑的分层项目（起音、主体、低频、尾音等），用合成音色和可选的 CC0 现场录音渲染变体，把整组调到同一响度，做成接缝可测量的循环，并生成单文件试听页供人听写反馈。项目文件可重复渲染得到同样的音频。安装方式包括 Codex（`codex plugin marketplace add owoevan-dev/sfx-skill` 与 `codex plugin add sfx-skill@sfx-skill`）以及其他 agent 的 `npx skills add owoevan-dev/sfx-skill`。官方导出目标是 Godot、Unity、Unreal、Roblox 和网页，另有不绑定引擎的 `generic`（16-bit 与 24-bit WAV）。已核来源没有 Cocos Creator 的导出目标或导入设置说明，本条不得记成兼容 Cocos。标准音频文件能否按项目需要导入 Creator，待确认。作者写明 Unreal 和 Roblox 的导出是依照官方文档制作，尚未在这两个引擎中实际打开；作者 CI 声称在 Linux、macOS 与 Windows、Python 3.10 到 3.14 上跑测试，并把 Godot 导出实际导入 Godot。这些都是作者自称的验收，不能当作本库或本用户项目的试用通过，也不标推荐已验证。v0.2.0 增加可选的 music-skill / Surge XT 层、读取游戏配乐以便音效引用主题、以及试听页的中日韩英多语言等；同一 7 天窗口内的 v0.1.0–v0.1.3 不另开条目。未在本用户项目试用。
- 发布/更新日：GitHub Release v0.1.0 发布于 2026-11-22T06:41:09Z（首次公开发布）；v0.2.0 发布于 2026-11-24T16:16:32Z（Asia/Shanghai 为 2026-11-25 00:16）。CHANGELOG 中 0.2.0 节未另写日期。本条以 v0.2.0 为准。
- 来源链接：见下方本条来源链接。下列链接均在 2026-11-25 打开，返回正常。除仓库首页外，源码与文档链接都指向 tag `v0.2.0`。
- 核实日（Asia/Shanghai）：2026-11-25
- 引擎版本与平台：已核文档未点名 Cocos Creator，也未点名微信、TapTap 等小游戏目标。导出目标为 Godot、Unity、Unreal、Roblox、网页和 `generic`。运行环境是开发者本机，渲染在 CPU 上离线完成，不需要 GPU。需要 Python 3.10 以上和 NumPy。目标平台待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.2.0 的 LICENSE 为 MIT License（Copyright (c) 2026 sfx-skill contributors）。第三方条款见 THIRD_PARTY_NOTICES.md。可选录音来自 FSD50K 中作者在 Freesound 上声明为 CC0 的条目；FSD50K 数据集整体为 CC BY 4.0，本项目只选用其中的 CC0 录音。可选 Surge XT 为 GPL-3.0-or-later，其 FAQ 称用它做出的声音归使用者。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. Python 3.10 以上，以及 NumPy（在已安装的 skill 目录执行 `python -m pip install -r skills/sound-effects/requirements.txt`；`doctor` 会打印命令）。
  2. Codex 安装为 `codex plugin marketplace add owoevan-dev/sfx-skill` 再 `codex plugin add sfx-skill@sfx-skill`。其他 agent 可用 `npx skills add owoevan-dev/sfx-skill`，或把 `skills/sound-effects` 复制到该 agent 的 skills 文件夹。
  3. 可选：PATH 上的 FFmpeg，用于导出或导入 Ogg、MP3、FLAC。
  4. 可选录音库：仅在用户同意后，从本项目 GitHub Release 或 Zenodo 上的 FSD50K 下载一次，文档写下载 2.9 GB，导入后连同压缩包约占 7.2 GB；每个文件比对公开校验码。文档写渲染全程离线，不会把数据发送出去。
  5. 可选：[music-skill](https://github.com/owoevan-dev/music-skill)（music-production）与 Surge XT，用于采样乐器层和 Surge 层。未安装时仍可用合成音色。
  6. skill 在开发者本机运行自己的 Python 脚本和已安装的 FFmpeg。不要把这一点写成已在本用户环境验证。

### 本条来源链接

- 仓库（github.com/owoevan-dev）：<https://github.com/owoevan-dev/sfx-skill>（2026-11-25 打开，返回正常）
- Release v0.2.0（github.com/owoevan-dev）：<https://github.com/owoevan-dev/sfx-skill/releases/tag/v0.2.0>（2026-11-25 打开，返回正常；Published 2026-11-24T16:16:32Z）
- Release v0.1.0（github.com/owoevan-dev）：<https://github.com/owoevan-dev/sfx-skill/releases/tag/v0.1.0>（2026-11-25 打开，返回正常；Published 2026-11-22T06:41:09Z）
- CHANGELOG（tag v0.2.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.2.0/CHANGELOG.md>（2026-11-25 打开，返回正常）
- README 简体中文（tag v0.2.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.2.0/README.zh-CN.md>（2026-11-25 打开，返回正常）
- LICENSE（tag v0.2.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.2.0/LICENSE>（2026-11-25 打开，返回正常，MIT License）
- 导出说明（tag v0.2.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.2.0/skills/sound-effects/references/export.md>（2026-11-25 打开，返回正常）
- SKILL.md（tag v0.2.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.2.0/skills/sound-effects/SKILL.md>（2026-11-25 打开，返回正常）
- 第三方说明（tag v0.2.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.2.0/THIRD_PARTY_NOTICES.md>（2026-11-25 打开，返回正常）
- 隐私说明（tag v0.2.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.2.0/PRIVACY.md>（2026-11-25 打开，返回正常）
- CHANGELOG（tag v0.2.0 blob）：<https://github.com/owoevan-dev/sfx-skill/blob/v0.2.0/CHANGELOG.md>（2026-11-25 打开，返回正常）
- README 简体中文（tag v0.2.0 blob）：<https://github.com/owoevan-dev/sfx-skill/blob/v0.2.0/README.zh-CN.md>（2026-11-25 打开，返回正常）
- 可选配套 music-skill 仓库（github.com/owoevan-dev）：<https://github.com/owoevan-dev/music-skill>（2026-11-25 打开，返回正常；本条不单独归档 music-skill）

## 2026-11-26 新增

本轮 1 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在本用户项目试用，未安装。以下依赖与权限只记录文档所述，本仓库不安装、不执行。

### so-hot-right-now v0.2.0

- 资源：so-hot-right-now v0.2.0（仓库 mrsharpoblunto/so-hot-right-now，npm 包 `@thestraylight/so-hot-right-now`）
- 类型：TypeScript 热路径检查器 / Agent Skills（文档写明 Codex 与 Claude Code 均可读同一 Agent Skills 格式），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是 2026-11-25 首次公开发布的热路径检查器，本条以 npm 与 git tag 的 v0.2.0 为准，用来补已有知识库里与性能预算相关的流程缺口。文档写明：按项目配置的引擎入口（roots）沿类型可解析的调用图，检查每帧或每 tick 热路径中的分配、闭包、字符串比较和哈希查找；可用 baseline 文件记录已有问题计数，新增问题会使检查失败，计数下降后也要重新记录 baseline，否则检查同样失败。函数需标记 `@hot` 或 `@hotIgnore <reason>`；匹配不到的根可以写成 `@hot <caller>`；也可用一行 `// hot-path: allow <reason>` 接受单个问题。提供两个 skill：`hot-paths`（编写与修复热路径）和 `hot-paths-setup`（接入配置、寻找 roots、写 config、记录 baseline）。`npx so-hot-right-now skills` 会复制到 `.claude/skills/`（Claude Code）和 `.agents/skills/`（Codex 及其他 Agent Skills 工具）；可用 `--target claude`、`--target codex` 或指定文件夹，也可用 `--global` 复制到用户主目录对应技能目录。也可 `codex plugin marketplace add mrsharpoblunto/so-hot-right-now` 再 `codex plugin add so-hot-right-now@so-hot-right-now`。README 写明 Codex 读取仓库 `.claude-plugin/` 下的 marketplace 文件，一份清单同时给两个 agent。已核来源未点名 Cocos Creator。内置 preset 仅为 browser、webgpu、react、audioWorklet，本条不得记成兼容 Cocos。Creator 工程的 TypeScript 版本、tsconfig 布局，以及更新循环能否配置为 roots，待确认。v0.2.0 相对此前增加 TypeScript 7 原生后端（发布提交写明通过原生后端支持 TypeScript 7，并使 typescript 成为 peer dependency；纳入该 tag 的前一提交为批量处理 TypeScript 7 的类型与符号请求）。同一 7 天窗口内的 npm 0.1.0 与 0.1.1 不另开条目。未在本用户项目试用。
- 发布/更新日：仓库创建于 2026-11-25T21:03:04Z。npm 包首次公开为 `@thestraylight/so-hot-right-now@0.1.0`，发布于 2026-11-25T21:49:04.589Z；0.1.1 发布于 2026-11-25T22:03:06.672Z。git tag `v0.2.0` 指向 commit `3567b1977aa33a69656f881b1530e5a7c72c7099`，该提交时间为 2026-11-25T22:44:43Z。标签页在 2026-11-26 打开为 HTTP 200，页面为 tagged this；GitHub Releases API 列表为空，因此不要写成正式 GitHub Release 对象。发布渠道以 npm 为准。npm `@thestraylight/so-hot-right-now@0.2.0` 发布于 2026-11-25T22:51:21.455Z（Asia/Shanghai 为 2026-11-26 06:51）。registry 的 `dist-tags.latest` 为 0.2.0，该版本 `gitHead` 与上述 tag commit 一致。本条以 v0.2.0 为准。
- 来源链接：见下方本条来源链接。除 npm 包页外，下列链接均在 2026-11-26 打开为 HTTP 200。npm 包页直接请求返回 HTTP 403（Cloudflare 拦截页），不记成页面不存在；包的存在与版本以 registry 为准。除仓库首页、npm 包页与 registry 外，源码与文档链接都指向 tag `v0.2.0`。
- 核实日（Asia/Shanghai）：2026-11-26
- 引擎版本与平台：已核文档未点名 Cocos Creator，也未点名微信、TapTap 等小游戏目标。检查器读取 `tsconfig.json` 所包含的 TypeScript/JavaScript；peer 依赖 TypeScript >= 5.0（文档称支持 5.x、6.x、7.x，并使用项目已安装的 TypeScript 版本）。需要 Node.js >= 22.18。运行在开发者本机的检查/lint 流程，不是游戏运行时依赖。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.2.0 的 LICENSE 为 MIT License（Copyright (c) 2026 Glenn Conner）。npm 0.2.0 元数据与 `plugins/so-hot-right-now/.claude-plugin/plugin.json` 亦标 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. Node.js >= 22.18。`typescript` 为 peer dependency（>= 5.0），检查器使用项目安装的 TypeScript。
  2. 开发依赖安装示例为 `pnpm add -D @thestraylight/so-hot-right-now typescript`，然后 `npx so-hot-right-now init`，会在当前目录写入 `hot-path.config.mjs`（应放在 `tsconfig.json` 所在目录）。
  3. 常用命令：`npx so-hot-right-now report`、`npx so-hot-right-now baseline`、`npx so-hot-right-now`（相对 baseline 检查，文档建议放入 lint 脚本）。
  4. 技能复制与 Codex plugin 安装命令见采用结论。不要把这些命令写成已在本用户环境执行或验证。
  5. 运行时依赖为 `picomatch`（tag v0.2.0 的 `package.json` 写 `^4.0.7`）。文档写明：只跟踪类型检查器能解析的调用；经 `any` 或计算属性名的调用会中止向下走图。
  6. `init`、skills 复制和 Codex plugin 安装会在项目或用户目录写入配置/技能文件。不要把这一点写成已在本用户环境验证。

### 本条来源链接

- 仓库（github.com/mrsharpoblunto）：<https://github.com/mrsharpoblunto/so-hot-right-now>（2026-11-26 打开为 HTTP 200）
- Git tag 页（不是正式 GitHub Release 对象）：<https://github.com/mrsharpoblunto/so-hot-right-now/releases/tag/v0.2.0>（2026-11-26 打开为 HTTP 200，页面为 tagged this。同日 GitHub Releases API `GET /repos/mrsharpoblunto/so-hot-right-now/releases` 返回 HTTP 200 且正文为 `[]`，`releases/tags/v0.2.0` 返回 HTTP 404）
- npm 包页（www.npmjs.com）：<https://www.npmjs.com/package/@thestraylight/so-hot-right-now>（2026-11-26 直接请求返回 HTTP 403，页面为 Cloudflare 拦截，不记成页面不存在；包与版本以 registry 为准）
- npm registry：<https://registry.npmjs.org/@thestraylight/so-hot-right-now>（2026-11-26 打开为 HTTP 200；`dist-tags.latest` 为 0.2.0；0.2.0 发布于 2026-11-25T22:51:21.455Z；`gitHead` 为 `3567b1977aa33a69656f881b1530e5a7c72c7099`）
- jsDelivr package.json（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@thestraylight/so-hot-right-now@0.2.0/package.json>（2026-11-26 打开为 HTTP 200，version 0.2.0，license MIT）
- jsDelivr README（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@thestraylight/so-hot-right-now@0.2.0/README.md>（2026-11-26 打开为 HTTP 200）
- LICENSE（tag v0.2.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.2.0/LICENSE>（2026-11-26 打开为 HTTP 200，MIT License）
- README（tag v0.2.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.2.0/README.md>（2026-11-26 打开为 HTTP 200）
- package.json（tag v0.2.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.2.0/package.json>（2026-11-26 打开为 HTTP 200）
- plugin.json（tag v0.2.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.2.0/plugins/so-hot-right-now/.claude-plugin/plugin.json>（2026-11-26 打开为 HTTP 200，version 0.2.0，license MIT）
- marketplace.json（tag v0.2.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.2.0/.claude-plugin/marketplace.json>（2026-11-26 打开为 HTTP 200）
- hot-paths SKILL.md（tag v0.2.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.2.0/plugins/so-hot-right-now/skills/hot-paths/SKILL.md>（2026-11-26 打开为 HTTP 200）
- hot-paths-setup SKILL.md（tag v0.2.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.2.0/plugins/so-hot-right-now/skills/hot-paths-setup/SKILL.md>（2026-11-26 打开为 HTTP 200）
- rules.md（tag v0.2.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.2.0/plugins/so-hot-right-now/skills/hot-paths/rules.md>（2026-11-26 打开为 HTTP 200）
- docs/plugins.md（tag v0.2.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.2.0/docs/plugins.md>（2026-11-26 打开为 HTTP 200）
- LICENSE（tag v0.2.0 blob）：<https://github.com/mrsharpoblunto/so-hot-right-now/blob/v0.2.0/LICENSE>（2026-11-26 打开为 HTTP 200）
- README（tag v0.2.0 blob）：<https://github.com/mrsharpoblunto/so-hot-right-now/blob/v0.2.0/README.md>（2026-11-26 打开为 HTTP 200）
- package.json（tag v0.2.0 blob）：<https://github.com/mrsharpoblunto/so-hot-right-now/blob/v0.2.0/package.json>（2026-11-26 打开为 HTTP 200）

## 2026-11-27 新增

本轮 2 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在本用户项目试用，未安装。以下依赖与权限只记录文档所述，本仓库不安装、不执行。

### game-audio-free v0.1.0

- 资源：game-audio-free v0.1.0（仓库 YakirLove/game-audio-free）
- 类型：游戏音频 Agent Skill（文档写明适用于 Codex 与 Claude Code），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是 2026-11-25 首次打 tag 的公开版本，用来补音效/音频流程缺口，且路径与已记录的 sfx-skill v0.2.0 不同：本工具按游戏事件复用已有音频、本地合成、检索可免费使用的素材，或走有免费额度的云端模型，并写入相对路径的事件清单 `assets/audio/audio-manifest.json`。文档列出五类：plinkfx 本地合成短交互/奖励音（预设 CC0，首次会按需获取 pinned `plinkfx@0.3.0`）；sfx-sources 联网检索脚步/齿轮等录音（按原格式保存，压缩音频校验需要 ffmpeg）；Stable Audio 3 Small-SFX 可选本地生成独特效果（需单独 checkout、模型访问；免费社区许可的商用受年度营收门槛约束，文档写 USD 1 million）；Google Lyria RealTime 生成器乐背景；Gemini TTS 生成台词/播报。安装示例为在游戏项目根目录 `npx skills add YakirLove/game-audio-free`。终端示例中，Codex 项目级脚本目录为 `.agents/skills/game-audio-free/scripts`，Claude Code 为 `.claude/skills/game-audio-free/scripts`。基础合成需要 Python 3.10+、Node.js 18+ 和 npm。云端两条用使用者自己的 `GEMINI_API_KEY`，经 `uv run --script` 按需准备 Python 3.11+ 与 pinned `google-genai==3.6.1`；文档写若预算仅限免费额度应使用免费层项目密钥，不要自动改用付费模型。Lyria RealTime 为实验预览，配额与定价可能调整；默认 Flash TTS 模型有免费层，启用结算的项目可能计费。下载素材会记录 source_url、source_id、license 与所需 credit；`--loop` 只标记待核循环，需实际确认接缝后才用 `confirm-loop` 写入 `loop_verified`。README 写作者在临时游戏项目中生成并解码了投币、胜利提示和 Mixkit 齿轮锁定声，并检查了重复运行复用；Lyria 与 Gemini TTS 使用模拟服务响应验证；Stable Audio 只验证了命令参数及缺少 CLI 的处理，真实推理需要模型访问。这些是作者自述，不能当作本用户项目的试用通过。已核来源未点名 Cocos Creator。game-audio-free 仓库编写的 Skill 与脚本为 MIT；音频素材、上游工具和模型分别遵循其发布者条款。
- 发布/更新日：仓库创建于 2026-11-25T03:26:31Z。GitHub Release `v0.1.0` 发布于 2026-11-25T03:28:08Z（Asia/Shanghai 为 2026-11-25 11:28）。git tag `v0.1.0` 指向 commit `40eadabc936798c1cb68d1eb830cf440366ba6e1`。本条以 v0.1.0 为准。
- 来源链接：见下方本条来源链接。下列链接在 2026-11-27 打开为 HTTP 200，除非另有说明。除仓库首页与 Release 页外，源码与文档链接指向 tag `v0.1.0`。
- 核实日（Asia/Shanghai）：2026-11-27
- 引擎版本与平台：已核文档未点名 Cocos Creator，也未点名微信、TapTap 等小游戏目标。默认把结果写到游戏项目的 `assets/audio/`，可用 `--out-dir` 更换。目标平台待确认。Creator 兼容性待确认。运行在开发者本机的技能/脚本，不是游戏运行时依赖。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.1.0 的 LICENSE 为 MIT License（Copyright (c) 2026 YakirLove）。game-audio-free 仓库编写的 Skill 和脚本采用该许可。音频素材、上游工具和模型分别遵循其发布者的条款（文档举例：plinkfx 预设 CC0；sfx-sources 按素材原许可，含 Mixkit Sound Effects Free License、Freesound CC0/CC BY；Stable Audio 社区许可有商用营收门槛）。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 基础音效：Python 3.10+、Node.js 18+、npm。安装示例 `npx skills add YakirLove/game-audio-free`。
  2. 合成命令会按需获取 pinned plinkfx npm CLI（文档写 `plinkfx@0.3.0`）。相同输入会复用已校验文件。
  3. 检索/下载走网络；压缩音频校验需要 ffmpeg。首次搜索会把校验过的上游 Python helper 缓存到 `~/.cache/game-audio-free/`（或 `XDG_CACHE_HOME`）。可用 `GAME_AUDIO_FREE_SFX_SCRIPT` 指向已有 `scripts/sfx.py`。
  4. Stable Audio 路线可选：需单独按上游说明安装 CLI、`uv sync`、Hugging Face 访问 Small-SFX 权重（可能 `hf auth login`），首次推理会下载模型。
  5. Google 音乐/语音：环境变量 `GEMINI_API_KEY` 必须是使用者自己的密钥。`uv run --script` 在隔离环境准备 SDK；或在 Python 3.11+ 虚拟环境安装 `google-genai==3.6.1`。不要把密钥写入本仓库。文档写不要自动改用付费模型。
  6. 上述安装与脚本会在项目目录写入技能文件和 `assets/audio/` 下的音频与清单，也可能写入用户缓存目录。不要写成已在本用户环境执行或验证。

### 本条来源链接

- 仓库（github.com/YakirLove）：<https://github.com/YakirLove/game-audio-free>（2026-11-27 打开为 HTTP 200）
- GitHub Release v0.1.0（github.com/YakirLove）：<https://github.com/YakirLove/game-audio-free/releases/tag/v0.1.0>（2026-11-27 打开为 HTTP 200；发布于 2026-11-25T03:28:08Z）
- LICENSE（tag v0.1.0 raw）：<https://raw.githubusercontent.com/YakirLove/game-audio-free/v0.1.0/LICENSE>（2026-11-27 打开为 HTTP 200，MIT License）
- LICENSE（tag v0.1.0 blob）：<https://github.com/YakirLove/game-audio-free/blob/v0.1.0/LICENSE>（2026-11-27 打开为 HTTP 200）
- README.md（tag v0.1.0 raw）：<https://raw.githubusercontent.com/YakirLove/game-audio-free/v0.1.0/README.md>（2026-11-27 打开为 HTTP 200）
- README.md（tag v0.1.0 blob）：<https://github.com/YakirLove/game-audio-free/blob/v0.1.0/README.md>（2026-11-27 打开为 HTTP 200）
- README.en.md（tag v0.1.0 raw）：<https://raw.githubusercontent.com/YakirLove/game-audio-free/v0.1.0/README.en.md>（2026-11-27 打开为 HTTP 200）
- SKILL.md（tag v0.1.0 raw）：<https://raw.githubusercontent.com/YakirLove/game-audio-free/v0.1.0/skills/game-audio-free/SKILL.md>（2026-11-27 打开为 HTTP 200）
- SKILL.md（tag v0.1.0 blob）：<https://github.com/YakirLove/game-audio-free/blob/v0.1.0/skills/game-audio-free/SKILL.md>（2026-11-27 打开为 HTTP 200）
- providers.md（tag v0.1.0 raw）：<https://raw.githubusercontent.com/YakirLove/game-audio-free/v0.1.0/skills/game-audio-free/references/providers.md>（2026-11-27 打开为 HTTP 200）
- plinkfx（github.com/maximilianfeix）：<https://github.com/maximilianfeix/plinkfx>（2026-11-27 打开为 HTTP 200）
- plinkfx skill 目录（github.com/maximilianfeix）：<https://github.com/maximilianfeix/plinkfx/tree/main/skills/plinkfx>（2026-11-27 打开为 HTTP 200）
- sfx-sources（github.com/sxhzju）：<https://github.com/sxhzju/sfx>（2026-11-27 打开为 HTTP 200）
- Mixkit SFX 许可（mixkit.co）：<https://mixkit.co/license/#sfxFree>（2026-11-27 打开为 HTTP 200）
- Stable Audio 3（github.com/Stability-AI）：<https://github.com/Stability-AI/stable-audio-3>（2026-11-27 打开为 HTTP 200）
- Stability 许可（stability.ai）：<https://stability.ai/license>（2026-11-27 打开为 HTTP 200）
- Small-SFX 权重页（huggingface.co）：<https://huggingface.co/stabilityai/stable-audio-3-small-sfx>（2026-11-27 打开为 HTTP 200）
- Google RealTime music 文档（ai.google.dev）：<https://ai.google.dev/gemini-api/docs/realtime-music-generation>（2026-11-27 打开为 HTTP 200；最终转到 <https://aistudio.google.com/docs/realtime-music-generation>，仍为 HTTP 200）
- Gemini speech 文档（ai.google.dev）：<https://ai.google.dev/gemini-api/docs/speech-generation>（2026-11-27 打开为 HTTP 200；最终转到 <https://aistudio.google.com/docs/speech-generation>，仍为 HTTP 200）
- Google 定价（ai.google.dev）：<https://ai.google.dev/gemini-api/docs/pricing>（2026-11-27 打开为 HTTP 200；最终转到 <https://aistudio.google.com/docs/pricing>，仍为 HTTP 200）
- Lyria cookbook（github.com/google-gemini）：<https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_started_LyriaRealTime.ipynb>（2026-11-27 打开为 HTTP 200）
- AI Studio keys 页（aistudio.google.com）：<https://aistudio.google.com/apikey>（2026-11-27 直接请求被重定向到 Google 登录页，不记成页面不存在，也不记成已登录后的内容）

### so-hot-right-now v0.3.0

- 资源：so-hot-right-now v0.3.0（仓库 mrsharpoblunto/so-hot-right-now，npm 包 `@thestraylight/so-hot-right-now`）
- 类型：TypeScript 热路径检查器 / Agent Skills（文档写明 Codex 与 Claude Code 均可读同一 Agent Skills 格式），与 v0.2.0 条相同；不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是已记录 v0.2.0 之后的实质更新。2026-11-26 的 so-hot-right-now v0.2.0 条目保持原样。v0.3.0 新增第三个 skill `hot-paths-optimize`：用可测量的循环改数据模型，直到主循环走到符合规则的热路径；并写明不得用 `@hotIgnore` 或 `// hot-path: allow` 描述当前设计来隐瞒问题、不得在未阅读和修复前打 `@hot`、以及保留/回退和停止条件。既有 `hot-paths` 与 `hot-paths-setup` 仍在。安装与技能复制/plugin 命令与 v0.2.0 文档一致（`npx so-hot-right-now skills` 复制到 `.claude/skills/` 与 `.agents/skills/`；也可用 `codex plugin marketplace add mrsharpoblunto/so-hot-right-now` 再 `codex plugin add so-hot-right-now@so-hot-right-now`）。纳入该 tag 的提交还包括：跟随 union receiver 上的调用到各成员方法、跟随重载调用并接受可空 match index，以及把标记过的 inline/container 轮次经验写入文档。检查器主体仍是按 roots 沿类型可解析调用图，查找热路径中的分配、闭包、字符串比较和哈希查找；仍用 baseline。已核来源仍未点名 Cocos Creator。内置 preset 仍为 browser、webgpu、react、audioWorklet，本条不得记成兼容 Cocos。Creator 工程的 TypeScript 版本、tsconfig 布局，以及更新循环能否配置为 roots，仍待确认。未在本用户项目试用。
- 发布/更新日：git tag `v0.3.0` 指向 commit `c1a52d09d1d303d317351249c8aafe52487dea0b`，该提交时间为 2026-11-26T20:01:17Z。标签页在 2026-11-27 打开为 HTTP 200；同日经 GitHub 已认证接口 `listReleases` 返回空列表 `[]`，`getReleaseByTag(v0.3.0)` 返回 HTTP 404，因此不要写成正式 GitHub Release 对象。发布渠道以 npm 为准。npm `@thestraylight/so-hot-right-now@0.3.0` 发布于 2026-11-26T20:03:51.252Z（Asia/Shanghai 为 2026-11-27 04:03）。registry 的 `dist-tags.latest` 为 0.3.0，该版本 `gitHead` 与上述 tag commit 一致，license 为 MIT。www.npmjs.com 包页直接请求返回 HTTP 403（Cloudflare 拦截页），不记成页面不存在；包与版本以 registry 为准。
- 来源链接：见下方本条来源链接。除 npm 包页外，下列链接均在 2026-11-27 打开为 HTTP 200。npm 包页直接请求返回 HTTP 403（Cloudflare 拦截页），不记成页面不存在；包与版本以 registry 为准。除仓库首页、npm 包页与 registry 外，源码与文档链接都指向 tag `v0.3.0`。
- 核实日（Asia/Shanghai）：2026-11-27
- 引擎版本与平台：已核事实与 v0.2.0 条一致。已核文档未点名 Cocos Creator，也未点名微信、TapTap 等小游戏目标。检查器读取 `tsconfig.json` 所包含的 TypeScript/JavaScript；peer 依赖 TypeScript >= 5.0（文档称支持 5.x、6.x、7.x，并使用项目已安装的 TypeScript 版本）。需要 Node.js >= 22.18。运行在开发者本机的检查/lint 流程，不是游戏运行时依赖。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.3.0 的 LICENSE 为 MIT License（Copyright (c) 2026 Glenn Conner）。npm 0.3.0 元数据与 `plugins/so-hot-right-now/.claude-plugin/plugin.json`（version 0.3.0）亦标 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 与 v0.2.0 文档所述相同。不要写成已在本用户环境执行。
  2. 运行时依赖仍为 `picomatch`（tag v0.3.0 的 package.json 写 `^4.0.7`）。
  3. 文档仍写明：只跟踪类型检查器能解析的调用；经 `any` 或计算属性名的调用会中止向下走图。
  4. `init`、skills 复制和 Codex plugin 安装会在项目或用户目录写入配置/技能文件。

### 本条来源链接

- 仓库（github.com/mrsharpoblunto）：<https://github.com/mrsharpoblunto/so-hot-right-now>（2026-11-27 打开为 HTTP 200）
- Git tag 页（不是正式 GitHub Release 对象）：<https://github.com/mrsharpoblunto/so-hot-right-now/releases/tag/v0.3.0>（2026-11-27 打开为 HTTP 200。同日已认证接口 `listReleases` 返回空列表 `[]`，`getReleaseByTag(v0.3.0)` 与 `releases/tags/v0.3.0` 为 HTTP 404）
- npm 包页（www.npmjs.com）：<https://www.npmjs.com/package/@thestraylight/so-hot-right-now>（2026-11-27 直接请求返回 HTTP 403，页面为 Cloudflare 拦截页，不记成页面不存在；包与版本以 registry 为准）
- npm registry：<https://registry.npmjs.org/@thestraylight/so-hot-right-now>（2026-11-27 打开为 HTTP 200；`dist-tags.latest` 为 0.3.0；0.3.0 发布于 2026-11-26T20:03:51.252Z；`gitHead` 为 `c1a52d09d1d303d317351249c8aafe52487dea0b`；license 为 MIT）
- jsDelivr package.json（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@thestraylight/so-hot-right-now@0.3.0/package.json>（2026-11-27 打开为 HTTP 200，version 0.3.0，license MIT）
- jsDelivr README（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@thestraylight/so-hot-right-now@0.3.0/README.md>（2026-11-27 打开为 HTTP 200）
- LICENSE（tag v0.3.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.3.0/LICENSE>（2026-11-27 打开为 HTTP 200，MIT License）
- README（tag v0.3.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.3.0/README.md>（2026-11-27 打开为 HTTP 200）
- package.json（tag v0.3.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.3.0/package.json>（2026-11-27 打开为 HTTP 200）
- plugin.json（tag v0.3.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.3.0/plugins/so-hot-right-now/.claude-plugin/plugin.json>（2026-11-27 打开为 HTTP 200，version 0.3.0，license MIT）
- marketplace.json（tag v0.3.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.3.0/.claude-plugin/marketplace.json>（2026-11-27 打开为 HTTP 200）
- hot-paths SKILL.md（tag v0.3.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.3.0/plugins/so-hot-right-now/skills/hot-paths/SKILL.md>（2026-11-27 打开为 HTTP 200）
- hot-paths-setup SKILL.md（tag v0.3.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.3.0/plugins/so-hot-right-now/skills/hot-paths-setup/SKILL.md>（2026-11-27 打开为 HTTP 200）
- hot-paths-optimize SKILL.md（tag v0.3.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.3.0/plugins/so-hot-right-now/skills/hot-paths-optimize/SKILL.md>（2026-11-27 打开为 HTTP 200）
- rules.md（tag v0.3.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.3.0/plugins/so-hot-right-now/skills/hot-paths/rules.md>（2026-11-27 打开为 HTTP 200）
- docs/plugins.md（tag v0.3.0 raw）：<https://raw.githubusercontent.com/mrsharpoblunto/so-hot-right-now/v0.3.0/docs/plugins.md>（2026-11-27 打开为 HTTP 200）
- LICENSE（tag v0.3.0 blob）：<https://github.com/mrsharpoblunto/so-hot-right-now/blob/v0.3.0/LICENSE>（2026-11-27 打开为 HTTP 200）
- README（tag v0.3.0 blob）：<https://github.com/mrsharpoblunto/so-hot-right-now/blob/v0.3.0/README.md>（2026-11-27 打开为 HTTP 200）
- package.json（tag v0.3.0 blob）：<https://github.com/mrsharpoblunto/so-hot-right-now/blob/v0.3.0/package.json>（2026-11-27 打开为 HTTP 200）

## 2026-11-30 新增

本轮 1 条。不是基础查阅资源。评估为文档核对。未在项目试用。以下依赖与权限只记录文档所述，本仓库不安装、不执行。

### sfx-skill v0.3.0

- 资源：sfx-skill v0.3.0（仓库 owoevan-dev/sfx-skill）
- 类型：跨引擎游戏音效 Agent Skill（含可编辑分层项目与本地渲染脚本），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是已记录的 sfx-skill v0.2.0 的实质更新，不是新项目。2026-11-29 正式打出 git tag `v0.3.0` 并发布 GitHub Release（此前 2026-11-26 的默认分支提交曾提到 0.3.0 shelves，当时尚无标签，未归档）。v0.3.0 让 agent 用 `sfx.py readout` 把每个音效的频谱读成可精确引用的数字（十个倍频带随时间的能量、稳定音高及音名、突然上升；可用 `--view decay` 看衰减，或 `--view compare` 对比前后渲染），用 `eq` 的 `low_shelf` / `high_shelf` 做搁架均衡，并用 `sfx.py music theme.mid` 从任意程序导出的标准 MIDI 文件引用主题（不再只依赖 music-skill 项目）。从 Zenodo 导入 FSD50K 自带集合时，也会筛录音说明中的成人内容。发布说明写：用 0.2.0 做的项目渲染结果相同；录音包仍使用 0.1.3 Release，没有新的录音下载。安装方式仍包括 Codex（`codex plugin marketplace add owoevan-dev/sfx-skill` 与 `codex plugin add sfx-skill@sfx-skill`，以及其他 agent 的 `npx skills add owoevan-dev/sfx-skill`）。官方导出目标仍是 Godot、Unity、Unreal、Roblox 和网页，另有不绑定引擎的 `generic`。已核来源（README、README.zh-CN、export.md、SKILL.md）没有 Cocos Creator 的导出目标或导入设置说明，本条不得记成兼容 Cocos。未在本用户项目试用。
- 发布/更新日：git tag `v0.3.0` 指向 commit `56d2136d2f794402feefa82786bc94a0e02bf73f`（提交说明为 “Read sounds as numbers, quote MIDI files and add shelves for 0.3.0”，提交时间 2026-11-26T18:29:40Z）。GitHub Release `sfx-skill 0.3.0` 发布于 2026-11-29T20:48:01Z（Asia/Shanghai 为 2026-11-30 04:48）。CHANGELOG 的 0.3.0 节未另写日期。本条以 GitHub Release v0.3.0 为准。
- 来源链接：见下方本条来源链接。下列链接均在 2026-11-30 打开，返回正常。除仓库首页外，源码与文档链接都指向 tag `v0.3.0`。
- 核实日（Asia/Shanghai）：2026-11-30
- 引擎版本与平台：与 v0.2.0 条一致。已核文档未点名 Cocos Creator，也未点名微信、TapTap 等小游戏目标。导出目标为 Godot、Unity、Unreal、Roblox、网页和 `generic`。运行环境是开发者本机，渲染在 CPU 上离线完成，不需要 GPU。需要 Python 3.10 以上和 NumPy。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.3.0 的 LICENSE 为 MIT License（Copyright (c) 2026 sfx-skill contributors）。第三方条款见 THIRD_PARTY_NOTICES.md。可选录音来自 FSD50K 中作者在 Freesound 上声明为 CC0 的条目；FSD50K 数据集整体为 CC BY 4.0，本项目只选用其中的 CC0 录音。可选 Surge XT 为 GPL-3.0-or-later，其 FAQ 称用它做出的声音归使用者。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 与 v0.2.0 文档所述相同。不要写成已在本用户环境执行。
  2. Python 3.10 以上，以及 NumPy（在已安装的 skill 目录执行 `python -m pip install -r skills/sound-effects/requirements.txt`；`doctor` 会打印命令）。
  3. Codex 安装为 `codex plugin marketplace add owoevan-dev/sfx-skill` 再 `codex plugin add sfx-skill@sfx-skill`。其他 agent 可用 `npx skills add owoevan-dev/sfx-skill`，或把 `skills/sound-effects` 复制到该 agent 的 skills 文件夹。
  4. 可选：PATH 上的 FFmpeg，用于导出或导入 Ogg、MP3、FLAC。
  5. 可选录音库：仅在用户同意后下载；发布说明写录音包仍停留在 0.1.3 Release，没有新的录音需要下载。文档写下载 2.9 GB，导入后连同压缩包约占 7.2 GB；每个文件比对公开校验码。从 Zenodo 导入 FSD50K 自带集合时，也会筛说明中的成人内容。文档写渲染全程离线，不会把数据发送出去。
  6. 可选：[music-skill](https://github.com/owoevan-dev/music-skill)（music-production）与 Surge XT。未安装时仍可用合成音色，并可用标准 MIDI 文件引用主题。
  7. skill 在开发者本机运行自己的 Python 脚本和已安装的 FFmpeg。不要把这一点写成已在本用户环境验证。

### 本条来源链接

- 仓库（github.com/owoevan-dev）：<https://github.com/owoevan-dev/sfx-skill>（2026-11-30 打开，返回正常）
- Release v0.3.0（github.com/owoevan-dev）：<https://github.com/owoevan-dev/sfx-skill/releases/tag/v0.3.0>（2026-11-30 打开，返回正常；Published 2026-11-29T20:48:01Z）
- CHANGELOG（tag v0.3.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.3.0/CHANGELOG.md>（2026-11-30 打开，返回正常）
- README 简体中文（tag v0.3.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.3.0/README.zh-CN.md>（2026-11-30 打开，返回正常）
- LICENSE（tag v0.3.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.3.0/LICENSE>（2026-11-30 打开，返回正常，MIT License）
- 导出说明（tag v0.3.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.3.0/skills/sound-effects/references/export.md>（2026-11-30 打开，返回正常）
- SKILL.md（tag v0.3.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.3.0/skills/sound-effects/SKILL.md>（2026-11-30 打开，返回正常）
- 第三方说明（tag v0.3.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.3.0/THIRD_PARTY_NOTICES.md>（2026-11-30 打开，返回正常）
- 隐私说明（tag v0.3.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.3.0/PRIVACY.md>（2026-11-30 打开，返回正常）
- CHANGELOG（tag v0.3.0 blob）：<https://github.com/owoevan-dev/sfx-skill/blob/v0.3.0/CHANGELOG.md>（2026-11-30 打开，返回正常）
- README 简体中文（tag v0.3.0 blob）：<https://github.com/owoevan-dev/sfx-skill/blob/v0.3.0/README.zh-CN.md>（2026-11-30 打开，返回正常）
- 可选配套 music-skill 仓库（github.com/owoevan-dev）：<https://github.com/owoevan-dev/music-skill>（2026-11-30 打开，返回正常；本条不单独归档 music-skill）

## 2026-12-01 新增

本轮 1 条。不是基础查阅资源。评估为文档核对。未在项目试用。以下依赖与权限只记录文档所述，本仓库不安装、不执行。

### music-skill v0.12.0

- 资源：music-skill v0.12.0（仓库 owoevan-dev/music-skill）
- 类型：跨引擎游戏/影像器乐 Agent Skill（含可编辑乐谱与本地渲染脚本），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是该项目首次记入本知识库，不是已有条目的修订。仓库创建于 2026-11-02；此前 0.9.x 与 0.10.0（2026-11-26 发布）被判断为作曲与测量方面的增量，且当轮已归档 sfx-skill 与 game-audio-free，未凑数收录。2026-11-30T21:24:47Z 正式打出 git tag `v0.12.0` 并发布 GitHub Release（随后的 0.11.0 发布于 2026-11-29T10:35:29Z，0.12.0 是目前最新正式版）。v0.12.0 的实质更新包括：新作品默认写入 `"performance": {"version": 2}`（`studio.py start`），渲染时使用一份带演奏默认的副本——各声部统一的速度线（在主导乐句末、段落前和收束处放松；可按曲或声部关闭），有两档以上录音力度的延音预设会做起伏，钢琴按和声踏板并理顺旋律声部，吉他和弦采用扫弦，摇滚/流行/放克中通用 MIDI 套件与鼓机的背拍略晚；项目文件仍保留所写音符，`effective.json` 记录应用或跳过的原因；没有 `performance.version: 2` 的旧工程不会自动套用这些默认。支持按段落变换拍号（`clock.meters`），计划可读 `builds` / `fades` 与段落 `intensity`，并增加按风格的写作词表（`studio.py vocabulary --style S --seed N`，覆盖 12 个家族；文档写明 J-pop、folk、game 和 Chinese 目前仍然较薄）。SKILL.md 增加 “Making it sound played and written”，并在第 6 步要求第一轮前检查各声部。它要解决的问题是：让 agent 按可编辑的音符写出原创器乐（含游戏循环、片头或场景配乐），而不是用音频生成模型生成整段不可逐音修改的音频；交付 MP3、WAV、MIDI、分轨和工程文件，改一个音后只重渲染受影响部分。文档写循环会把混响尾折回起点，并把循环点写入 Godot 与 RPG Maker 所采用形式的 WAV 和 Ogg，也可按层拆出循环。安装方式包括 Codex（`codex plugin marketplace add owoevan-dev/music-skill` 与 `codex plugin add music-skill@music-skill`，以及其他 agent 的 `npx skills add owoevan-dev/music-skill`）。已核来源（README、README.zh-CN、SKILL.md、outputs.md、plugin.json）没有点名 Cocos Creator，也没有点名微信、TapTap 等小游戏导出目标或导入设置，本条不得记成兼容 Cocos。未在本用户项目试用。配套的 [sfx-skill](https://github.com/owoevan-dev/sfx-skill) 已另条记录，本条不重复归档。
- 发布/更新日：git tag `v0.12.0` 指向 commit `79a00f5aa99bddaf0c064b66eddf6b145f1538d6`。GitHub Release `music-skill 0.12.0` 发布于 2026-11-30T21:24:47Z（Asia/Shanghai 为 2026-12-01 05:24）。CHANGELOG 将 0.12.0 记为 2026-12-01。tag 上的 `.claude-plugin/plugin.json` 的 version 为 0.12.0。本条以 GitHub Release v0.12.0 为准。
- 来源链接：见下方本条来源链接。仓库首页、Release 页以及下列 raw 链接均在 2026-12-01 打开，返回正常。除仓库首页与 Release 页外，源码与文档链接都指向 tag `v0.12.0`。同路径的 github.com blob 页在本次核查中部分返回 HTTP 503，内容以 tag 的 raw 与 GitHub Contents API 为准，不把 blob 503 写成页面不存在。
- 核实日（Asia/Shanghai）：2026-12-01
- 引擎版本与平台：已核文档未点名 Cocos Creator，也未点名微信、TapTap 等小游戏目标。循环点的文档写法是 Godot 与 RPG Maker 所采用形式的 WAV 和 Ogg；另可导出 MIDI、分轨、MP3 与 WAV。运行环境是开发者本机，渲染在 CPU 上离线完成，不需要 GPU。需要 Python 3.10 以上和 NumPy，以及 FluidSynth 2.x 与带 MP3 编码器的 FFmpeg 6.0 以上。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.12.0 的 LICENSE 为 MIT License（Copyright (c) 2026 music-skill contributors）。plugin.json 的 license 字段为 `MIT AND GPL-3.0-or-later`，因为 `surge_host.py`、`surgefx_host.py` 与加载它们的 pedalboard 为 GPL-3.0-or-later；文档写 GPL 覆盖这些程序，不覆盖经它们做出的音乐。第三方音源与工具条款见 THIRD_PARTY.md。文档写：录制类音源为 CC0，或 Iowa 电子音乐工作室录音的 free for any use without restrictions；钢片琴为 Unlicense；MuseScore MS Basic 为 MIT；可选 Surge XT 与 Surge XT Effects 为 GPL-3.0-or-later。示例作品与录音为 CC0 1.0。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。
  2. Python 3.10 以上，以及 NumPy（文档建议用虚拟环境执行 `python -m pip install -r skills/music-production/requirements.txt`）。可选钢琴卷帘图需要 Pillow。
  3. Codex 安装为 `codex plugin marketplace add owoevan-dev/music-skill` 再 `codex plugin add music-skill@music-skill`。其他 agent 可用 `npx skills add owoevan-dev/music-skill`，或把 `skills/music-production` 复制到该 agent 的 skills 文件夹。
  4. 渲染器按文档在本机安装一次：Windows x64 由 `bootstrap.py` 下载钉扎的 FluidSynth、FFmpeg 以及默认的 Surge XT（约 55 MB）和 3,008 个音色（约 217 MB，可用 `--no-surge-catalog` 或 `--no-surge` 跳过）；Linux / macOS 使用系统包（文档示例：`sudo apt install fluidsynth ffmpeg libarchive-tools`，macOS 为 `brew install fluid-synth ffmpeg`）。文档写 macOS 上 Homebrew 的 `ffmpeg` 不能写出游戏循环的 `loop.ogg`，需要 `ffmpeg-full`。
  5. 音源库：文档写全部 31 个库下载约 3.6 GB、安装后约 8 GB，源码包若保留则需约 12 GB 空间；可用 `--only orchestra|band|world|examples` 或按库名安装。下载需一次性联网，并按钉扎的 SHA-256 校验；之后渲染离线。文档写下载只来自 GitHub 及其下载主机、PyPI 的 files.pythonhosted.org，以及在 `--from-source` 时的 University of Iowa（theremin.music.uiowa.edu），并拒绝转向其他主机。
  6. 文档写 skill 在开发者本机运行自己的 Python 脚本、FluidSynth、FFmpeg 和可选的 Surge XT。无账号、无遥测、不上传（PRIVACY.md）。不要把这一点写成已在本用户环境验证。

### 本条来源链接

- 仓库（github.com/owoevan-dev）：<https://github.com/owoevan-dev/music-skill>（2026-12-01 打开，返回正常）
- Release v0.12.0（github.com/owoevan-dev）：<https://github.com/owoevan-dev/music-skill/releases/tag/v0.12.0>（2026-12-01 打开，返回正常；Published 2026-11-30T21:24:47Z）
- 示例录音 examples-6（github.com/owoevan-dev）：<https://github.com/owoevan-dev/music-skill/releases/tag/examples-6>（2026-12-01 打开，返回正常；与 v0.12.0 同时发布，不是本条版本号）
- CHANGELOG（tag v0.12.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.12.0/CHANGELOG.md>（2026-12-01 打开，返回正常）
- README（tag v0.12.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.12.0/README.md>（2026-12-01 打开，返回正常）
- README 简体中文（tag v0.12.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.12.0/README.zh-CN.md>（2026-12-01 打开，返回正常）
- LICENSE（tag v0.12.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.12.0/LICENSE>（2026-12-01 打开，返回正常，MIT License）
- PRIVACY（tag v0.12.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.12.0/PRIVACY.md>（2026-12-01 打开，返回正常）
- 第三方说明（tag v0.12.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.12.0/THIRD_PARTY.md>（2026-12-01 打开，返回正常）
- SKILL.md（tag v0.12.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.12.0/skills/music-production/SKILL.md>（2026-12-01 打开，返回正常）
- plugin.json（tag v0.12.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.12.0/.claude-plugin/plugin.json>（2026-12-01 打开，返回正常，version 0.12.0）
- 已另条记录的配套 sfx-skill 仓库（github.com/owoevan-dev）：<https://github.com/owoevan-dev/sfx-skill>（2026-12-01 打开，返回正常；本条不单独再归档 sfx-skill）

## 2026-12-02 新增

本轮 3 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录文档所述，本仓库不安装、不执行。

### sfx-skill v0.4.0

- 资源：sfx-skill v0.4.0（仓库 owoevan-dev/sfx-skill）
- 类型：跨引擎游戏音效 Agent Skill（含可编辑分层项目与本地渲染脚本），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是已记录的 sfx-skill v0.2.0 与 v0.3.0 的实质更新，不是新项目。同一 7 天窗口内不为更早版本另开条目。相对 v0.3.0，以 tag v0.4.0 的 CHANGELOG 为准的增量是：1. 试听页可对照上一轮渲染：`render --previous render_1`（或 audition）把每个音效标成已改、只改了响度、相同或新增；已改的音效把上一版和新版并排播放（循环在同一位置对齐，“previous, then this”先后播放），并显示本轮要求和改动（`--round`）。上一轮渲染只读不写，也不再为它设计更多音效。2. 在已安装 music-skill 0.11 或更新版时，一层可走 Surge XT 效果（`surge_fx`，1 到 4 个、共十九种效果）。结果按 `render --record-takes` 录进 `surge_takes`，之后渲染不再依赖 Surge。3. FFmpeg 按 PATH 目录顺序查找；Windows 下工作目录里的 `ffmpeg` 不再优先，除非 PATH 包含该目录。导出时明确告诉 FFmpeg 文件类型，不让它随便打开别的文件。另有：试听页按渲染分开笔记，同名旧目录里的新渲染不带旧笔记；WAV 录音库可不依赖 FFmpeg 渲染，包括一份未指定 FFmpeg 的配置；缺 NumPy 时提示在项目文件夹外运行 pip；缺 music-skill 且用得上时，指南会问一次，并说明体积（Surge XT 约 1 GB，全部音源库大约最多 12 GB）和来源地址，拒绝会被记在项目里。安装方式仍包括 Codex（`codex plugin marketplace add owoevan-dev/sfx-skill` 再 `codex plugin add sfx-skill@sfx-skill`）以及其他 agent 的 `npx skills add owoevan-dev/sfx-skill`。官方导出目标仍是 Godot、Unity、Unreal、Roblox、网页和 `generic`。已核来源（README、README.zh-CN、SKILL.md、plugin.json、CHANGELOG、export.md）没有点名 Cocos Creator，也没有点名微信、TapTap 等小游戏导出目标或导入设置，本条不得记成兼容 Cocos。标准音频文件能否按项目需要导入 Creator，待确认。未在本用户项目试用。配套 music-skill 已另条记录，本条不重复归档，也不收录 music-skill v0.12.1。
- 发布/更新日：git tag `v0.4.0` 指向 commit `03c0d295b3e7ed5e0b5d51a37b34d178cd4d3a31`（提交说明为 “Play the previous version and Surge XT's effects for 0.4.0”，提交时间 2026-12-01T11:35:30Z）。GitHub Release `sfx-skill 0.4.0` 发布于 2026-12-01T12:04:11Z（Asia/Shanghai 为 2026-12-01 20:04）。tag 上 `.claude-plugin/plugin.json` 的 version 为 0.4.0。本条以 GitHub Release v0.4.0 为准。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-02 打开，返回正常。除仓库首页与 Release 页外，源码与文档链接都指向 tag `v0.4.0`。
- 核实日（Asia/Shanghai）：2026-12-02
- 引擎版本与平台：已核文档未点名 Cocos Creator，也未点名微信、TapTap 等小游戏目标。导出目标为 Godot、Unity、Unreal、Roblox、网页和 `generic`。运行环境是开发者本机。需要 Python 3.10 以上和 NumPy。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.4.0 的 LICENSE 为 MIT License（Copyright (c) 2026 sfx-skill contributors）。plugin.json 的 license 为 MIT。第三方条款见 THIRD_PARTY_NOTICES.md。可选录音来自 FSD50K 中作者在 Freesound 上声明为 CC0 的条目；该数据集整体为 CC BY 4.0，本项目文档写只选用其中的 CC0 录音。可选 Surge XT 与 Surge XT Effects（及 pedalboard）在该说明中为 GPL-3.0-or-later 与 GPL-3.0；说明写 Surge 的 FAQ 称用它做出的声音归使用者。这些录音和 Surge 不在本仓库内捆绑。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。
  2. Python 3.10 以上，以及 NumPy（文档写在仓库目录执行 `python -m pip install -r skills/sound-effects/requirements.txt`；已安装的 skill 目录内也有 `requirements.txt`，`doctor` 会打印命令）。CHANGELOG 写：没有 NumPy 时，提示在项目文件夹外运行 pip。
  3. Codex 安装为 `codex plugin marketplace add owoevan-dev/sfx-skill` 再 `codex plugin add sfx-skill@sfx-skill`。其他 agent 可用 `npx skills add owoevan-dev/sfx-skill`，或把 `skills/sound-effects` 复制到该 agent 的 skills 文件夹。
  4. 可选：PATH 上的 FFmpeg，用于导出或导入 Ogg、MP3、FLAC。CHANGELOG 写按 PATH 目录顺序查找；WAV 录音库可以不依赖 FFmpeg 渲染。
  5. 可选录音库：仅在用户同意后下载；README 写来源是本项目的 Release 或数据集在 Zenodo 的记录，每个文件比对公开校验码。文档写渲染离线，不会把数据发送出去。
  6. 可选：已安装的 music-skill（music-production）0.11 或更新版，以及由它的安装带入的 Surge XT，用于采样乐器层、Surge 层和 `surge_fx`。未安装时仍可用合成音色。CHANGELOG 写：缺省且用得上时，指南会问一次，并给出 Surge XT 约 1 GB、全部音源库大约最多 12 GB 及来源，拒绝会记在项目里。配套 music-skill 已另条记录。
  7. skill 在开发者本机运行自己的 Python 脚本和已安装的 FFmpeg。不要把这一点写成已在本用户环境验证。

### 本条来源链接

- 仓库（github.com/owoevan-dev）：<https://github.com/owoevan-dev/sfx-skill>（2026-12-02 打开，返回正常）
- Release v0.4.0（github.com/owoevan-dev）：<https://github.com/owoevan-dev/sfx-skill/releases/tag/v0.4.0>（2026-12-02 打开，返回正常；GitHub API `published_at` 为 2026-12-01T12:04:11Z，名称 `sfx-skill 0.4.0`）
- CHANGELOG（tag v0.4.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.4.0/CHANGELOG.md>（2026-12-02 打开，返回正常）
- README（tag v0.4.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.4.0/README.md>（2026-12-02 打开，返回正常）
- README 简体中文（tag v0.4.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.4.0/README.zh-CN.md>（2026-12-02 打开，返回正常）
- LICENSE（tag v0.4.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.4.0/LICENSE>（2026-12-02 打开，返回正常，MIT License）
- SKILL.md（tag v0.4.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.4.0/skills/sound-effects/SKILL.md>（2026-12-02 打开，返回正常）
- plugin.json（tag v0.4.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.4.0/.claude-plugin/plugin.json>（2026-12-02 打开，返回正常，version 0.4.0，license MIT）
- 导出说明（tag v0.4.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.4.0/skills/sound-effects/references/export.md>（2026-12-02 打开，返回正常）
- 第三方说明（tag v0.4.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.4.0/THIRD_PARTY_NOTICES.md>（2026-12-02 打开，返回正常）

### pixelsmith v0.1.0

- 资源：pixelsmith v0.1.0（仓库 lightvu25/pixelsmith）
- 类型：像素画清理/调色盘锁定/补丁动画 CLI + Agent Skill，不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是 2026-12-01 首次公开发布的像素画流程工具，用来补已有知识库里画风/美术一致性（调色盘锁定、逐帧漂移、AI 图噪点）的流程缺口。文档写的是改流程，不是用生成模型直接出最终像素画：确定性工具做机械步骤，agent 只在小型文本网格 `.pgrid`（一字符一像素，`.` 为透明）上做美术决定。三步是：把嘈杂图 `clean` 成锁定调色盘的索引精灵；新帧用 `patch` 在上一帧上做少量已校验编辑、禁止整帧重画；每步后 `lint`，只修被标出的问题。项目级 `style.json`（`pixelsmith init`）统一调色盘、尺寸、像素密度（pixels-per-unit）、光线和描边。导出 GIF、PNG 精灵表和 Aseprite 风格 JSON。技能文件在 `skills/pixelsmith/SKILL.md`，文档写适用于 Claude Code 以及任何能读 `SKILL.md` 的 agent。作者自己列出的限制，本条不改写成已验证：尚无公开发表的 agent 评测（有单元测试和评测协议，但作者未测量 agent 使用后的提升）；README 清洗对比图是脚本模拟的损坏（`examples/slime/make_dirty.py`），不是真实模型输出；调色盘提取是启发式；lint 不是审美判断，作者写它衡量的是一致性，阈值是启发式，尚未在大量真实动画上校准；Aseprite 集成为基于文件的 GIF、PNG 和 JSON，尚无原生 `.aseprite` 写出，文档中的导入步骤未对每个 Aseprite 版本核实；Unity 导入脚本是实验性的，作者写明尚未在真实 Unity 项目中编译。已核来源（README、SKILL.md）点名的是 Aseprite 和 Unity，没有点名 Cocos Creator，也没有点名微信、TapTap 等小游戏导入设置，本条不得记成兼容 Cocos。Roadmap 写引擎适配目前止于 Unity，Godot 等仍是计划。导出的 PNG/精灵表能否按项目需要导入 Creator，待确认。未在本用户项目试用。
- 发布/更新日：GitHub Release v0.1.0 发布于 2026-12-01T03:57:40Z（Asia/Shanghai 为 2026-12-01 11:57），正文为 “First release”。git tag `v0.1.0` 指向 commit `2cf92697b8b31edcedeacf4fe287c895ef618395`（提交说明为 “updated py version”，提交时间 2026-12-01T03:50:00Z）。Release API 的 `target_commitish` 字段为分支名 `main`；按 tag 解开的提交是上述 SHA。本条以 GitHub Release v0.1.0 为准。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-02 打开，返回正常。除仓库首页与 Release 页外，源码与文档链接都指向 tag `v0.1.0`。
- 核实日（Asia/Shanghai）：2026-12-02
- 引擎版本与平台：已核文档点名 Aseprite 与 Unity，未点名 Cocos Creator，也未点名微信、TapTap 等小游戏目标。Roadmap 写引擎适配目前止于 Unity，Godot 等仍是计划。Install、徽章和 Limitations 对 Python 版本的写法不一致，见依赖项，不裁成单一版本断言。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.1.0 的 LICENSE 为 MIT License（Copyright (c) 2026 pixelsmith contributors）。README 的 License 节写 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。
  2. 文档 Install 写 `git clone https://github.com/lightvu25/pixelsmith && cd pixelsmith` 后 `pip install .`，注明 Python 3.9+，依赖只有 Pillow 和 numpy。
  3. README 徽章写 Python 3.12+。Limitations 写在 Linux + Python 3.12 开发测试，CI 覆盖 Windows、macOS 和 Python 3.9。这三处写法如实记下，不裁成单一版本断言。
  4. 技能安装文档示例是 `cp -r skills/pixelsmith ~/.claude/skills/pixelsmith`（Claude Code；同节也写了项目内 `<project>/.claude/skills/`）。未提供独立的 `codex plugin marketplace` 命令。Codex 用法只能是：把该技能目录放到 agent 的 skills 目录，并让 agent 先读 `SKILL.md`。

### 本条来源链接

- 仓库（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith>（2026-12-02 打开，返回正常）
- Release v0.1.0（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/tag/v0.1.0>（2026-12-02 打开，返回正常；GitHub API `published_at` 为 2026-12-01T03:57:40Z，正文 “First release”）
- git tag 树 v0.1.0（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/tree/v0.1.0>（2026-12-02 打开，返回正常）
- LICENSE（tag v0.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.1.0/LICENSE>（2026-12-02 打开，返回正常，MIT License）
- README（tag v0.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.1.0/README.md>（2026-12-02 打开，返回正常）
- SKILL.md（tag v0.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.1.0/skills/pixelsmith/SKILL.md>（2026-12-02 打开，返回正常）

### game-polish v4.1

- 资源：game-polish v4.1（仓库 nhnpro/game-polish）
- 类型：引擎无关的游戏 UI/UX 与手感（game feel）Agent Skill（checklists + 核查脚本），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：用来补已有知识库里手感调参、UI 品质和可复查流程的缺口。文档描述两阶段灰盒优先流程（Stage A：框定与分流、100% 安全区预算、单色灰盒、W3C DTCG 2025.10 美术槽位交接、响应式重排、Geometry Gate；Stage B：美术与触感、非回归 diff、知觉视觉 QA 与如实报告），三个 profile（`greybox` / `prototype` / `ship`），以及按用例的通过/失败清单和可脚本化检查。安装说明写明兼容 Agent Skills，并点名 Cursor / Codex / Antigravity 及其他 agent：把打包后的技能目录放到工作区或 skills 目录，并要求 agent 在做游戏 UI 或反馈工作前先读 `SKILL.md`。也可用 `python3 tools/package_skill.py --zip` 打包；Claude Code 复制到 `~/.claude/skills/game-polish/`；也提到 Agents CLI（`npx skills`）。文档称核心规则（度量、比例、时序、行为）引擎无关，但 Geometry Gate 的现成适配器只有 Web、Godot 4、Unity 6/7、Unreal Engine 5；`examples/` 是网页。已核来源（README、SKILL.md）没有点名 Cocos Creator，也没有点名微信、TapTap 等小游戏，本条不得记成兼容 Cocos。Creator 兼容性待确认。网页侧检查依赖 Playwright 等工具。README 的 Maintain & Verify 列出作者自称的 eval 通过数字，本条不把这些数字写成我方实测，也不把清单条目数量当成采用理由。采用理由是可复用的灰盒流程、按用例的通过/失败检查，以及文档中的安装与边界。未在本用户项目试用。
- 发布/更新日：仓库创建于 2026-11-27T04:57:33Z（Asia/Shanghai 为 2026-11-27）。本轮以 git tag `v4.1` 为准。该 tag 为附注标签，解开后指向 commit `7413c9925d2817c8050a9c59b9a73099180a0707`（提交时间 2026-12-01T15:46:22Z，Asia/Shanghai 为 2026-12-01 23:46）。同日稍早有 tag `v4.0`，解开后指向 `52feddeaf9123c9c6ad81406eaa021dcfe53a176`（2026-12-01T14:33:39Z），不为 v4.0 另开条目。2026-12-02 的 GitHub Releases 列表为空，`releases/tags/v4.1` 为 HTTP 404，没有 GitHub Release 对象，不记成 Release 发布事件。SKILL.md frontmatter 的 version 为 "4.1"。本条以 git tag v4.1 为准。
- 来源链接：见下方本条来源链接。仓库首页、git tag 树以及下列 raw 链接均在 2026-12-02 打开，返回正常。除仓库首页外，源码与文档链接都指向 tag `v4.1`。`releases/tag/v4.1` 的 HTML 同日返回 HTTP 200，但 Releases API 表明它不是正式 Release 对象。
- 核实日（Asia/Shanghai）：2026-12-02
- 引擎版本与平台：文档称核心规则引擎无关。Geometry Gate 的现成适配器为 Web、Godot 4、Unity 6/7、Unreal Engine 5。`examples/` 是网页。已核文档未点名 Cocos Creator，也未点名微信、TapTap 等小游戏目标。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v4.1 的 LICENSE 为 MIT License（Copyright (c) 2026 nhnpro）。SKILL.md frontmatter 的 license 为 MIT，version 为 "4.1"。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。不要安装或执行其 Python 或 Playwright 脚本。
  2. 文档 Install 写可用 `python3 tools/package_skill.py --zip` 打出技能目录或 zip。
  3. Claude Code：把 `dist/game-polish/`（或 `SKILL.md`、`LICENSE`、`checklists/`、`references/`、`scripts/`、`schemas/`、`examples/`、`sources.md`）复制到 `~/.claude/skills/game-polish/`。
  4. Agents CLI：文档写可用 `npx skills` 从本仓库或 `dist/game-polish/` 安装。
  5. Cursor / Codex / Antigravity 及其他 agent：把打包后的目录放到工作区或 skills 目录，并让 agent 在做游戏 UI 或反馈工作前先读 `SKILL.md`。
  6. 网页侧 Geometry Gate 检查脚本写明使用 Playwright。文档中的原生适配器目录为 Godot、Unity 与 Unreal。

### 本条来源链接

- 仓库（github.com/nhnpro）：<https://github.com/nhnpro/game-polish>（2026-12-02 打开，返回正常；API `created_at` 为 2026-11-27T04:57:33Z）
- git tag 树 v4.1（github.com/nhnpro）：<https://github.com/nhnpro/game-polish/tree/v4.1>（2026-12-02 打开，返回正常；按 tag 解开的提交为 `7413c9925d2817c8050a9c59b9a73099180a0707`。本条版本依据是这个 git tag，不是 GitHub Release）
- 标签页 URL（不是正式 GitHub Release 对象）：<https://github.com/nhnpro/game-polish/releases/tag/v4.1>（2026-12-02 打开为 HTTP 200，页面标题为 “Release v4.1 · nhnpro/game-polish · GitHub”。同日 Releases 列表为空，`releases/tags/v4.1` 为 HTTP 404）
- LICENSE（tag v4.1 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v4.1/LICENSE>（2026-12-02 打开，返回正常，MIT License）
- README（tag v4.1 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v4.1/README.md>（2026-12-02 打开，返回正常）
- SKILL.md（tag v4.1 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v4.1/SKILL.md>（2026-12-02 打开，返回正常，frontmatter license MIT，version "4.1"）

## 2026-12-03 新增

本轮 3 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档里的原句，本仓库不安装、不登录、不执行。

### TapTap CLI（官方）v2026.12.1

- 资源：TapTap CLI（官方）v2026.12.1（npm 包 `@taptap/cli`）
- 类型：TapTap 官方命令行工具 / 随版本提供的 AI Agent Skills，不是基础查阅文档，也不是 Cocos 引擎工具
- 评估：文档核对
- 采用结论：相对已记录的 v2026.11.13，这一版补的是测试、构建之后的发布与提审自查，不替代 Cocos 工程内构建。未在本用户项目试用，未安装。官方站点中文更新日志 2026-12-01（章节版本 `v2026.12.1`）写：用 `app +readiness` 检查游戏还缺哪些上架资料、哪些资质在审核，以及审核通过后的上线安排；符合办理条件的 H5、Spark 和 Tap 小游戏可用 `qualification get-privacy-progress` 分别查看本次隐私声明的审核进度和线上生效的声明；首次办理时，确认游戏不处理个人信息后，可在 CLI 保存声明草稿，再用包体扫描并提交审核。同一节写多账号：用 `profile list` 查看已配置的账号，用 `profile use <name>` 切换默认账号；如果只有本次操作需要使用另一个账号，可给命令加上 `--profile <name>`。英文更新日志同一日期、同一版本号，对应句子是 missing store materials、qualifications under review、release scheduled after approval，以及 eligible H5、Spark and Tap Mini Games 的 current privacy review 与 declaration in effect。包内 CHANGELOG `[v2026.12.1] - 2026-12-01` 另写 “Scripts can set a distinct exit code for submission blockers.”；这句退出码只在包内 CHANGELOG，官方更新日志正文没有。包内 CHANGELOG 的隐私一条写：在支持的网关上，开发者还可从 CLI 保存初始的 no-processing draft。包内 `affordance/qualification.md` 写：Windows-only 和普通 APK 游戏走申请资质里的 Privacy Compliance；混合包体类型要跟资质评估返回的材料域走；用 `--format pretty` 或 `--json`；读 `review_state`（当前申请）与 `effective_state`（线上声明）。同文件把保存草稿、包体扫描和提交分成不同操作。README.zh.md 的 Skills 表把提审准备度（`app +readiness`）写在 `taptap-app-edit` 下。官方命令参考页能核对到 `taptap-cli profile list`（以 JSON 数组列出本地配置）、`taptap-cli profile add --name <name> [--use]`（创建命名配置，加 `--use` 可同时切换）、`taptap-cli profile use <name>`（按名称切换；`taptap-cli profile use -` 切回上一个配置）、`taptap-cli profile rename <old-name> <new-name>`、`taptap-cli profile remove <name>`（删除本地配置及其保存的凭据）。该页的 `--profile` 出现在 `taptap-cli bot list` 行：「可用 --profile 指定账号配置」。该页文本没有 `app +readiness`，也没有 `get-privacy-progress`。这两条命令的来源是官方更新日志、包内 CHANGELOG、README.zh.md 和 `affordance/qualification.md`，不要写成命令参考已经收录。命令参考和官方首页里的 `app analyze-status` 不是 `app +readiness`。
- 发布/更新日：这个 CLI 不是本窗口首次发布（npm `time.created` 为 `2026-08-28T11:51:15.775Z`）。本条记最近窗口内的实质更新，以 npm 最新正式版为准。`dist-tags.latest` 为 `2026.12.1`。`time["2026.12.1"]` 为 `2026-12-02T11:24:42.436Z`（Asia/Shanghai 为 2026-12-02 19:24）。官方站点更新日志章节日期与包内 CHANGELOG 版本日期均为 2026-12-01。同窗口还有 v2026.11.29（npm `time["2026.11.29"]` 为 `2026-11-30T12:23:08.346Z`），不另开一条。包内 CHANGELOG `[v2026.11.29] - 2026-11-29` 记的是 `--data` 漏写 `@` 时的修正提示、多进程共享图片上传限流，以及 `app save-changes` 在预览或提交时指出无效字段并列出可用选项。v2026.11.24–v2026.11.27 的成员权限、预约里程碑不作为本条采用理由。
- 来源链接：见下方本条来源链接。各条写明 2026-12-03 的核对结果。
- 核实日（Asia/Shanghai）：2026-12-03
- 引擎版本与平台：这是 TapTap 开发者中心 CLI，不是 Cocos 构建工具，引擎版本不适用。目标平台仍待确认。各小游戏平台、TapTap 应用分发、TapTap 小游戏不是同一件事。新命令明确点名符合办理条件的 H5、Spark 和 Tap 小游戏可用于隐私声明进度查询，不把目标平台改写成已经确定是 Tap 小游戏。包内 README.zh.md 的功能表仍写「上传和管理 APK、Windows、H5 包」；该表不改写成已列出 Tap 小游戏上传。当前目标不记成 TapTap 小游戏或 TapTap 应用分发。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：包内 LICENSE 为 MIT License（Copyright (c) 2026 TapTap）。README.zh.md 有 MIT 徽章。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不登录、不执行）：
  1. 不要写成已在本用户环境执行。不写入任何凭证。
  2. npm 分发版要求 Node.js v16+。官方文档首页的安装命令仍是 `npm i -g @taptap/cli --registry=https://registry.npmjs.org/`（同页 pnpm 示例同样带该 registry），并写明更新需要能访问 npm registry 和全局 npm 包写入权限。包内 README.zh.md 的 npm 安装示例是 `npm i -g @taptap/cli`，没有 `--registry`。两处写法如实记下。
  3. 需已注册并完成必要认证的 TapTap 开发者账号。官方首页写 `taptap-cli auth login` 会在本地保存凭据；README.zh.md 的 `auth login` 行写「在本机保存登录凭证（token）」。
  4. 官方首页写 AI 能力说明（Skill）随 CLI 一起提供，并与当前 CLI 版本严格对应。查看用 `taptap-cli skills list`，更新并同步用 `taptap-cli update`。README.zh.md 仍写可运行 `npx skills add taptap/cli -a universal`。
  5. 官方首页和命令参考仍把写操作的 `--dry-run` 写成预览，把 `--yes` 写成确认后执行的示例。这是文档写法，不是本仓库已执行的结果。

### 本条来源链接

- 官方文档（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/>（2026-12-03 打开为 HTTP 200）
- 官方更新日志（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/changelog/>（2026-12-03 打开为 HTTP 200）
- 官方英文更新日志（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/en/changelog/>（2026-12-03 打开为 HTTP 200）
- 官方命令参考（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/command-reference/>（2026-12-03 打开为 HTTP 200。页面文本有上述 profile 命令；没有 `app +readiness`，也没有 `get-privacy-progress`）
- 官方 Skill 参考（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/skill-reference/>（2026-12-03 打开为 HTTP 200）
- npm registry 元数据（registry.npmjs.org）：<https://registry.npmjs.org/@taptap/cli>（2026-12-03 打开为 HTTP 200。据此读取 `dist-tags.latest` 与 version time）
- npm 包页（www.npmjs.com）：<https://www.npmjs.com/package/@taptap/cli>。2026-12-03 直接请求为 HTTP 403，不记成页面不存在。
- 包内 CHANGELOG（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.1/CHANGELOG.md>（2026-12-03 打开为 HTTP 200）
- 包内 README.zh.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.1/README.zh.md>（2026-12-03 打开为 HTTP 200）
- 包内 LICENSE（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.1/LICENSE>（2026-12-03 打开为 HTTP 200，MIT License）
- 包内 affordance/qualification.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.1/affordance/qualification.md>（2026-12-03 打开为 HTTP 200）
- 不作为来源：<https://github.com/taptap/cli>（2026-12-03 打开为 HTTP 404）

### pixelsmith v0.1.1

- 资源：pixelsmith v0.1.1（仓库 lightvu25/pixelsmith）
- 类型：像素画清理/调色盘锁定/补丁动画 CLI + Agent Skill，不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：相对已记录的 v0.1.0，版本依据是 git tag / GitHub Release `v0.1.1`，不是 `v0.2.0`。这一 tag 把画风一致性从项目 `style.json` 扩展到 `brief.json`。tag 上 CHANGELOG.md 的 `## 0.2.0`（Smoother animation and a settings file）写：`pixelsmith brief init/ask/set/show/check/prompt/fill`，未填字段变成 agent 向用户提出的问题，不擅自猜测；`clean --brief` 与 `anim new --brief` 读取它。同一节写动画风格 `sketch` / `limited` / `smooth` / `snappy`（`snappy` 写明 hit-stop；`sketch` 是只有关键姿势、检查放宽），`anim build --keys-only` 只构建关键姿势的素描通过，平滑度 lint `no-ease` / `too-few-frames` / `uniform-timing`（除非风格要求，否则关闭），以及 `anim retime`（拉长极端帧、沿曲线缓动一段，或设定帧率，不改像素）。这些对应画风一致性与手感/时序可复查，不是换一个生成模型。同一文件在 `## 0.2.0` 之上还有 `## Unreleased`，开头写 “Motion analysis, brief wiring, and evaluation tooling”。这是 tag v0.1.1 树上 CHANGELOG.md 里的 Unreleased 节，不是另有更新的 Release。该节里的评测数字不写成我方实测，也不当作采用理由。作者自己列出的限制，本条不改写成已验证：尚无公开发表的 agent 评测，也尚无人工运动评分，视觉平滑度主张仍等待盲目人工评分；清洗对比图是模拟损坏（`examples/slime/make_dirty.py`），不是真实模型输出；调色盘提取是启发式；lint 不是审美判断，运动检查对肢体弧线相对直线、躯干自遮挡、旋转、调色盘循环，以及时长被缓动时的刚性零重叠运动仍盲；in-between 像素仍由 agent 写；Aseprite 集成仍是基于文件的 GIF、PNG 和 JSON，尚无原生 `.aseprite` 写出，导入步骤也未在 CI 里对每个 Aseprite 版本核实；Unity 导入器未在真实 Unity 项目中测试，也未在 CI 中编译。Roadmap 写引擎适配目前止于 Unity，Godot 等仍是计划。已核 README 与 SKILL.md 点名 Aseprite 和 Unity，没有点名 Cocos Creator，也没有点名微信、TapTap 等小游戏导入，本条不得记成兼容 Cocos。导出的 PNG/精灵表能否按项目需要导入 Creator，待确认。未在本用户项目试用。文档回归如实记下：v0.1.1 README 的安装命令和 CI 徽章把仓库写成 `https://github.com/<your-username>/pixelsmith`，这是占位符，不改写成已指向 lightvu25。
- 发布/更新日：本条以 git tag / GitHub Release `v0.1.1` 为准。2026-12-03 的标签页与 Tags API 只有 `v0.1.1` 和 `v0.1.0`，没有 tag 或 Release `v0.2.0`。GitHub API `git/ref/tags/v0.1.1` 的 object type 为 commit，SHA 为 `de3896ee20210872a1597902d0d5a4730139f354`，没有附注标签可再剥一层；该 SHA 与 commits/v0.1.1.atom 最新提交一致。提交说明为 “chore: expand .gitignore for eval outputs, Windows, IDEs, and Unity”，提交时间 2026-12-02T04:23:58Z（Asia/Shanghai 为 2026-12-02 12:23）。Release API 的 `name` 为 PixelsmithBeta，`tag_name` 为 `v0.1.1`，`published_at` 为 2026-12-02T04:31:11Z（Asia/Shanghai 为 2026-12-02 12:31），`body` 为空字符串，`prerelease` 为 true，`draft` 为 false，`target_commitish` 为分支名 `main`。releases.atom 该条目 `updated` 同为 2026-12-02T04:31:11Z，标题 PixelsmithBeta，正文 “No content.”。tag 上 `pyproject.toml` 的 `project.version` 是 `0.2.0`。同 tag 的 CHANGELOG.md 已有 `## 0.2.0`，其上还有 `## Unreleased`。这是版本号不一致，不把本条写成已发布 tag 或 Release `v0.2.0`。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-03 打开。除仓库首页、Release 页、标签页和 atom 外，源码与文档链接都指向 tag `v0.1.1`。
- 核实日（Asia/Shanghai）：2026-12-03
- 引擎版本与平台：已核 README 与 SKILL.md 点名 Aseprite 与 Unity，未点名 Cocos Creator，也未点名微信、TapTap 等小游戏目标。Roadmap 写引擎适配目前止于 Unity，Godot 等仍是计划。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.1.1 的 LICENSE 为 MIT License（Copyright (c) 2026 pixelsmith contributors）。README 的 License 节写 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。
  2. 文档 Install 写 clone 后 `pip install .`，注释为 Python 3.12+，依赖只有 Pillow 和 numpy。clone 地址在 README 里是占位符 `https://github.com/<your-username>/pixelsmith`，CI 徽章链接同一占位符。不把该命令改写成 lightvu25。
  3. tag 上 `pyproject.toml` 的 `requires-python` 为 `>=3.12`，依赖为 Pillow 与 numpy。徽章也写 Python 3.12+。
  4. Limitations 写在 Linux 和 Windows 上用 Python 3.12 本地测过；macOS 也写进 `.github/workflows/ci.yml`，但作者写明 GitHub Actions matrix 还没在 GitHub 上跑过。这是作者陈述，不是本仓库实测。
  5. 技能仍在 `skills/pixelsmith/SKILL.md`。文档示例是把该目录复制到 agent 的 skills 目录（Claude Code 示例为 `cp -r skills/pixelsmith ~/.claude/skills/pixelsmith`，同节也写了 `~/.claude/skills/` 与项目内 `<project>/.claude/skills/`）。未提供独立的 `codex plugin marketplace` 命令。

### 本条来源链接

- 仓库（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith>（2026-12-03 打开为 HTTP 200）
- Release v0.1.1（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/tag/v0.1.1>（2026-12-03 打开为 HTTP 200）
- 标签页（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/tags>（2026-12-03 打开为 HTTP 200；页面上的 release 链接只有 `v0.1.1` 和 `v0.1.0`）
- Tags API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/tags?per_page=10>（2026-12-03 打开为 HTTP 200；返回的 tag 只有 `v0.1.1` 与 `v0.1.0`）
- Releases API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/releases/tags/v0.1.1>（2026-12-03 打开为 HTTP 200；`published_at` 2026-12-02T04:31:11Z，`prerelease` true，`body` 为空）
- releases.atom（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases.atom>（2026-12-03 打开为 HTTP 200；v0.1.1 条目标题 PixelsmithBeta，正文 “No content.”，`updated` 2026-12-02T04:31:11Z）
- git ref（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/git/ref/tags/v0.1.1>（2026-12-03 打开为 HTTP 200；object type 为 commit，SHA `de3896ee20210872a1597902d0d5a4730139f354`）
- commits atom（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/commits/v0.1.1.atom>（2026-12-03 打开为 HTTP 200；最新提交为上述 SHA）
- git tag 树 v0.1.1（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/tree/v0.1.1>（2026-12-03 打开为 HTTP 200）
- LICENSE（tag v0.1.1 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.1.1/LICENSE>（2026-12-03 打开为 HTTP 200，MIT License）
- README（tag v0.1.1 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.1.1/README.md>（2026-12-03 打开为 HTTP 200）
- CHANGELOG（tag v0.1.1 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.1.1/CHANGELOG.md>（2026-12-03 打开为 HTTP 200）
- pyproject.toml（tag v0.1.1 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.1.1/pyproject.toml>（2026-12-03 打开为 HTTP 200，`project.version` 为 `0.2.0`）
- SKILL.md（tag v0.1.1 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.1.1/skills/pixelsmith/SKILL.md>（2026-12-03 打开为 HTTP 200）

### game-polish v7.2

- 资源：game-polish v7.2（仓库 nhnpro/game-polish）
- 类型：引擎无关的游戏 UI/UX 与手感（game feel）Agent Skill（checklists + 核查脚本），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：相对 2026-12-02 已记录的 v4.1，本条以 git tag `v7.2` 为准。同一天的 v5.0–v7.1 不另开条目，也不把这些中间版本标签说明里对具体作品的拆解当作采用理由。v7.2 README 相对 v4.1 的可复用流程增量是：流程从两阶段灰盒优先扩成三阶段 From-Scratch Pipeline，新增 Stage 0（多屏信息架构、`screen_flow.json` 导航图、4-plane HUD 分配、60-30-10 art bible、Style Anchor、component kit），以及 `init_game_ui.py` 脚手架和 `check_flow_graph.py`。后者的文档写 `launch -> play <= 2` taps、0 unreachable/dead-end screens、guarded destructive edges。Stage A/B、三个 profile（`greybox` / `prototype` / `ship`）和 Geometry Gate 适配器集合与 v4.1 同类。安装说明仍点名 Cursor / Codex / Antigravity 及其他 agent，以及 `python3 tools/package_skill.py --zip`。README 的清单条数、规则条数和 Maintain & Verify 中的自评数字不写成我方实测，也不当作采用理由。未在本用户项目试用。
- 发布/更新日：git tag `v7.2` 是附注标签。标签对象 SHA 为 `77b7a225c6647d3bd64c0d296741b864785318da`，解开后指向 commit `d02949b2406072f4843e8e097fcd2114b03b4061`。标签说明为 “game-polish v7.2”，标签日期 2026-12-02T09:12:47Z（Asia/Shanghai 为 2026-12-02 17:12）。commits/v7.2.atom 最新提交即该 SHA，说明为 “v7.2: game-art-craft §12 — natural sculpted rims, seamless nav rails, true Z-depth, single focal point & diegetic framing”。SKILL.md frontmatter 的 license 为 MIT，`metadata.version` 为 "7.2"。tag 上没有 CHANGELOG.md，raw 请求为 HTTP 404，正文为 “404: Not Found”，不伪造更新日志。releases.atom 有 v7.2 条目：`updated` 2026-12-02T09:12:47Z，标题 v7.2，正文 “game-polish v7.2”。同日 GitHub Releases API 列表为 HTTP 200 且正文 `[]`，`https://api.github.com/repos/nhnpro/game-polish/releases/tags/v7.2` 为 HTTP 404。因此本条版本依据是 git tag v7.2，不记成已存在的 GitHub Release 对象。HTML `releases/tag/v7.2` 为 HTTP 200。v5.0–v7.1 的附注标签日期都在 2026-12-02（UTC），不另开条目。
- 来源链接：见下方本条来源链接。除另行注明的 404 外，下列链接均在 2026-12-03 打开为 HTTP 200。除仓库首页、atom 和 API 外，源码与文档链接都指向 tag `v7.2`。
- 核实日（Asia/Shanghai）：2026-12-03
- 引擎版本与平台：README 称核心规则引擎无关（度量、比例、时序、行为）。现成 Geometry Gate 适配器为 Web、Godot 4、Unity 6/7、Unreal Engine 5。SKILL.md 写规则可用于任何引擎或语言，并写 `examples/` 只是网页。已核 README 与 SKILL.md 没有点名 Cocos Creator，也没有点名微信、TapTap 等小游戏，本条不得记成兼容 Cocos。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v7.2 的 LICENSE 为 MIT License（Copyright (c) 2026 nhnpro）。SKILL.md frontmatter 的 license 为 MIT，`metadata.version` 为 "7.2"。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。不要安装或执行其 Python 或 Playwright 脚本。
  2. 文档 Install 写可用 `python3 tools/package_skill.py --zip` 打出技能目录或 zip。
  3. Claude Code：把 `dist/game-polish/`（或 `SKILL.md`、`LICENSE`、`checklists/`、`references/`、`scripts/`、`schemas/`、`examples/`、`sources.md`）复制到 `~/.claude/skills/game-polish/`。
  4. Agents CLI：文档写可用 `npx skills` 从本仓库或 `dist/game-polish/` 安装。
  5. Cursor / Codex / Antigravity 及其他 agent：把打包后的目录放到工作区或 skills 目录，并让 agent 在做游戏 UI 或反馈工作前先读 `SKILL.md`。
  6. 网页侧 Geometry Gate 检查脚本写明使用 Playwright。文档中的原生适配器目录为 Godot、Unity 与 Unreal。

### 本条来源链接

- 仓库（github.com/nhnpro）：<https://github.com/nhnpro/game-polish>（2026-12-03 打开为 HTTP 200）
- git tag 树 v7.2（github.com/nhnpro）：<https://github.com/nhnpro/game-polish/tree/v7.2>（2026-12-03 打开为 HTTP 200；按附注标签解开的提交为 `d02949b2406072f4843e8e097fcd2114b03b4061`。本条版本依据是这个 git tag）
- 标签页 URL（不是正式 GitHub Release 对象）：<https://github.com/nhnpro/game-polish/releases/tag/v7.2>（2026-12-03 打开为 HTTP 200。同日 Releases API 列表为空，`releases/tags/v7.2` 为 HTTP 404）
- Releases API 列表（api.github.com）：<https://api.github.com/repos/nhnpro/game-polish/releases?per_page=5>（2026-12-03 打开为 HTTP 200，正文 `[]`）
- 按 tag 取 Release（api.github.com，不存在）：<https://api.github.com/repos/nhnpro/game-polish/releases/tags/v7.2>（2026-12-03 打开为 HTTP 404）
- releases.atom（github.com/nhnpro）：<https://github.com/nhnpro/game-polish/releases.atom>（2026-12-03 打开为 HTTP 200；v7.2 条目 `updated` 2026-12-02T09:12:47Z，标题 v7.2，正文 “game-polish v7.2”）
- commits atom（github.com/nhnpro）：<https://github.com/nhnpro/game-polish/commits/v7.2.atom>（2026-12-03 打开为 HTTP 200；最新提交为上述 SHA）
- git tag 对象（api.github.com）：<https://api.github.com/repos/nhnpro/game-polish/git/ref/tags/v7.2>（2026-12-03 打开为 HTTP 200；object type 为 tag，SHA `77b7a225c6647d3bd64c0d296741b864785318da`，再解开为上述 commit）
- LICENSE（tag v7.2 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v7.2/LICENSE>（2026-12-03 打开为 HTTP 200，MIT License）
- README（tag v7.2 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v7.2/README.md>（2026-12-03 打开为 HTTP 200）
- SKILL.md（tag v7.2 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v7.2/SKILL.md>（2026-12-03 打开为 HTTP 200，frontmatter license MIT，metadata.version "7.2"）
- CHANGELOG.md（tag v7.2 raw，不存在）：<https://raw.githubusercontent.com/nhnpro/game-polish/v7.2/CHANGELOG.md>（2026-12-03 打开为 HTTP 404，正文 “404: Not Found”）

## 2026-12-04 新增

本轮 2 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档里的原句，本仓库不安装、不执行。

### pixelsmith v0.2.0

- 资源：pixelsmith v0.2.0（仓库 lightvu25/pixelsmith）
- 类型：像素画清理/调色盘锁定/补丁动画 CLI + Agent Skill，不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：相对已记录的 v0.1.1，版本依据是 git tag / GitHub Release `v0.2.0`。本条采用理由只写这一 tag / Release 树上相对 v0.1.1 的可复查流程增量，对应画风一致性与可复查导出，不是换一个生成模型。以 Release 正文以及 tag 上 README、SKILL.md 实际写出的能力为准：语义解剖（稳定部件 ID、层次、关节、重叠、分离、遮挡与空腔，`pixelsmith anatomy check|preview|lock`）；渲染层与底涂契约（隐藏前景层时保持连续性，`pixelsmith layers propose|check|preview`，分层动画与隔离回放）；分层 PNG 导出（`pixelsmith-layer-manifest/1` 的 `manifest.json` 与 `layers/<layer_id>/frame_NNN.png`，同时保留扁平 frames/sheet/GIF；文档写对每帧做 RGBA 合成等价检查）。tag 与 Release 是 `v0.2.0`，`pyproject.toml` 的 `project.version` 也是 `0.2.0`；但 tag 上 CHANGELOG.md 把 Semantic Anatomy（M1）、Render Layers & Underpainting（M2）、Layered PNG Export（M3-A）以及运动分析写在 `## Unreleased` 下，而 `## 0.2.0` 仍是旧的 “Smoother animation and a settings file”（brief.json、animation styles、`anim retime` 等）。这些 `## 0.2.0` 旧内容在 v0.1.1 的树上已经出现过，并已写入 2026-12-03 的 v0.1.1 条目，不作为本条新的采用理由。`## Unreleased` 不是另有已发布 tag 或 Release `v0.3.0`。作者释放正文和 CHANGELOG 里的评测数字是作者陈述，不写成我方实测，也不当作采用理由，包括 held-out 8/8、0 false positives、249 passed / 2 skipped、0 pixel differences，以及 clean archive 在新虚拟环境通过。作者自己列出的限制，本条不改写成已验证：lint 检查一致性而非审美；原生 `.aseprite` 写出仍推迟；Unity 测试未在 CI 中编译；README 写在 Windows + Python 3.14 上验证过，CHANGELOG 的 Unreleased 节也写 verified on Windows + Python 3.14，与安装注释的 Python 3.12+ 并存；视觉运动质量按作者原文仍待人工评阅（Unreleased 节写 “visual motion quality remains pending human review where noted”）。文档回归如实记下，不作为主要采用理由：v0.2.0 README 的安装命令已改为 `git clone https://github.com/lightvu25/pixelsmith.git && cd pixelsmith` 然后 `pip install .`，不再使用 v0.1.1 README 里的占位符 `https://github.com/<your-username>/pixelsmith`。已核 README 与 SKILL.md 点名 Aseprite 与 Unity（SKILL description 点名 Aseprite 与 Unity 2D），没有点名 Cocos Creator，也没有点名微信、TapTap 等小游戏，本条不得记成兼容 Cocos。未在本用户项目试用。未安装。
- 发布/更新日：本条以 git tag / GitHub Release `v0.2.0` 为准。git tag `v0.2.0` 是轻量标签。`git/ref/tags/v0.2.0` 的 object type 为 commit，SHA 为 `0295f6c1689036682efc456c00b8f2636fcd2144`，没有附注标签可再剥一层。该提交说明为 “M3: implement layered PNG export, manifest verification, and clean archive gate”，提交时间 2026-12-03T11:53:24Z（Asia/Shanghai 为 2026-12-03 19:53）。commits/v0.2.0.atom 最新提交即该 SHA，说明同为该句。Release API 的 `tag_name` 为 v0.2.0，`name` 为 pixelsmith，`published_at` 为 2026-12-03T13:43:44Z（Asia/Shanghai 为 2026-12-03 21:43），`prerelease` 为 true，`draft` 为 false，`target_commitish` 为分支名 `main`。releases.atom 该条目标题 pixelsmith，`updated` 同为 2026-12-03T13:43:44Z。tag 上 `pyproject.toml` 的 `project.version` 是 `0.2.0`。同 tag 的 CHANGELOG.md 已有 `## 0.2.0`，其上还有 `## Unreleased`。这是 changelog 节与已发布 tag 的错位，不把 `## Unreleased` 写成另有 tag 或 Release `v0.3.0`。2026-12-04 的 Tags API 只有 `v0.2.0`、`v0.1.1`、`v0.1.0`，没有更新的 tag。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-04 打开。除仓库首页、Release 页、标签页和 atom 外，源码与文档链接都指向 tag `v0.2.0`。
- 核实日（Asia/Shanghai）：2026-12-04
- 引擎版本与平台：已核 README 与 SKILL.md 点名 Aseprite 与 Unity（SKILL description 点名 Unity 2D），未点名 Cocos Creator，也未点名微信、TapTap 等小游戏目标。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.2.0 的 LICENSE 为 MIT License（Copyright (c) 2026 pixelsmith contributors）。README 的 License 节写 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。不要安装或执行该项目的 Python 包、测试或脚本。
  2. 文档 Install 写 `git clone https://github.com/lightvu25/pixelsmith.git && cd pixelsmith` 后 `pip install .`，注释为 Python 3.12+（Linux、macOS、Windows），只用 Pillow 和 numpy。
  3. tag 上 `pyproject.toml` 的 `requires-python` 为 `>=3.12`，依赖为 Pillow 与 numpy。徽章也写 Python 3.12+。
  4. README 的 Notes & Limitations 写在 Windows + Python 3.14 上验证过。CHANGELOG 的 Unreleased 节也写 verified on Windows + Python 3.14。这与安装注释的 Python 3.12+ 并存。这是作者陈述，不是本仓库实测。
  5. 技能仍在 `skills/pixelsmith/SKILL.md`。安装示例仍是复制到 agent skills 目录。Claude Code：`cp -r skills/pixelsmith ~/.claude/skills/pixelsmith`。Gemini / Antigravity / 项目内：`cp -r skills/pixelsmith .agent/skills/pixelsmith`。未提供独立的 `codex plugin marketplace` 命令。

### 本条来源链接

- 仓库（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith>（2026-12-04 打开为 HTTP 200）
- Release v0.2.0（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/tag/v0.2.0>（2026-12-04 打开为 HTTP 200）
- 标签页（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/tags>（2026-12-04 打开为 HTTP 200）
- Tags API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/tags?per_page=10>（2026-12-04 打开为 HTTP 200；返回的 tag 只有 `v0.2.0`、`v0.1.1` 与 `v0.1.0`）
- Releases API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/releases/tags/v0.2.0>（2026-12-04 打开为 HTTP 200；`tag_name` v0.2.0，`name` pixelsmith，`published_at` 2026-12-03T13:43:44Z，`prerelease` true，`draft` false，`target_commitish` 为 `main`）
- releases.atom（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases.atom>（2026-12-04 打开为 HTTP 200；v0.2.0 条目标题 pixelsmith，`updated` 2026-12-03T13:43:44Z）
- git ref（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/git/ref/tags/v0.2.0>（2026-12-04 打开为 HTTP 200；object type 为 commit，SHA `0295f6c1689036682efc456c00b8f2636fcd2144`）
- commits atom（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/commits/v0.2.0.atom>（2026-12-04 打开为 HTTP 200；最新提交为上述 SHA，说明 “M3: implement layered PNG export, manifest verification, and clean archive gate”）
- git tag 树 v0.2.0（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/tree/v0.2.0>（2026-12-04 打开为 HTTP 200）
- LICENSE（tag v0.2.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.2.0/LICENSE>（2026-12-04 打开为 HTTP 200，MIT License）
- README（tag v0.2.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.2.0/README.md>（2026-12-04 打开为 HTTP 200）
- CHANGELOG（tag v0.2.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.2.0/CHANGELOG.md>（2026-12-04 打开为 HTTP 200）
- pyproject.toml（tag v0.2.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.2.0/pyproject.toml>（2026-12-04 打开为 HTTP 200，`project.version` 为 `0.2.0`）
- SKILL.md（tag v0.2.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v0.2.0/skills/pixelsmith/SKILL.md>（2026-12-04 打开为 HTTP 200）

### game-polish v8.1

- 资源：game-polish v8.1（仓库 nhnpro/game-polish）
- 类型：引擎无关的游戏 UI/UX 与手感（game feel）Agent Skill（checklists + 核查脚本），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：相对 2026-12-03 已记录的 v7.2，本条以 git tag `v8.1` 为准。v7.3、v7.4、v7.5、v8.0 为同一窗口（均在 2026-12-03 UTC）的中间标签，不另开条目，合并写入本条。标签说明、展示案例、具体作品拆解和自评分数不作为采用理由。采用理由只写 README「What is in it」与 SKILL 相对 v7.2 的可复用流程增量。其一，Stage A 在 Responsive Relayout 之外，README「What is in it」写成 Responsive Relayout 与 PC↔Mobile Topology Inversion，即文档中的跨平台拓扑反转流程，不写成已适配某个小游戏平台或 Cocos。SKILL frontmatter description 没有单独点名这一短语；SKILL 正文 Stage A 第 4 步仍写 Responsive Test & Relayout / Restructure，并写 topology breaks 时重排。`references/adaptive-responsive.md` 的 §13 标题是 “Invert control topology across PC and mobile instead of shrinking desktop HUDs”。该节里对具体商业作品的点名不作为采用理由。其二，Stage B 新增强制 De-Webification Pass，把 SaaS 顶栏、pill badge、原生下拉、空图标盒等网页骨架转成游戏 UI 工艺检查。README 把 `check_static.py` 写成 static slop 与 De-Webification 扫描，并写明包含 native `<select>`、kebab、pill-badge，以及 `Active`/`Inactive` 状态徽章。SKILL 正文 Stage B 第 6 步与第 18 条 non-negotiable 也写 De-Webification。其三，运行时检查在已有 Playwright Geometry Gate 之上，README 写 `check_web_runtime.py` 增加 `--walk-screens` 多页/标签遍历与 `--probe-triggers` 模态检查。SKILL 正文 Stage B 第 7 步的示例命令包含 `--walk-screens`。同 tag 的脚本参数说明把 `--walk-screens` 写成点击每个主导航标签并检查几何，把 `--probe-triggers` 写成在 `--walk-screens` 期间点击选择器以检查打开的模态。其四，README「What is in it」新增 `scripts/bake_ui_textures.py`，写成程序化无缝纹理与 9-slice chrome 烘焙脚本。该文件在 tag 上存在。文件开头文档字符串仍写 “game-polish (v7.5)” 并列出 6 个主题，同文件的预设表另有 `hextech-brass`。不把 README 的主题数量、清单条数或规则条数写成我方清点，也不安装或执行该脚本。README 与展示里的 15/15、0-Defect Walk、checklist 条数、规则条数、evals 分数等是作者陈述，不写成我方实测，也不当作采用理由。未在本用户项目试用。
- 发布/更新日：git tag `v8.1` 是附注标签。标签对象 SHA 为 `90cfa5ebd9533bbbaab5893fe0d009e40dbbe29b`，解开后指向 commit `d32eec4055924a42a6aa7d5a3d9feaf23f4a1027`。标签日期 2026-12-03T09:47:14Z（Asia/Shanghai 为 2026-12-03 17:47）。标签说明为 “game-polish v8.1: Riot TFT PC & Mobile cross-platform architecture, hextech-brass 9-slice baker preset & auto-battler genre”。这是标签说明，不把其中的具体作品拆解当作采用理由。commits/v8.1.atom 最新提交即该 SHA，提交时间 2026-12-03T09:47:13Z。SKILL.md frontmatter 的 license 为 MIT，`metadata.version` 为 "8.1"。README 标题为 game-polish (v8.1)。tag 上没有 CHANGELOG.md，raw 请求为 HTTP 404，正文为 “404: Not Found”，不伪造更新日志。2026-12-04 已认证的 GitHub Releases API 列表为空（0 条）。同日 `https://api.github.com/repos/nhnpro/game-polish/releases?per_page=5` 为 HTTP 200，正文 `[]`。`https://api.github.com/repos/nhnpro/game-polish/releases/tags/v8.1` 为 HTTP 404，正文 “Not Found”。因此本条版本依据是 git tag v8.1，不记成已存在的 GitHub Release 对象。HTML `releases/tag/v8.1` 为 HTTP 200。releases.atom 有 v8.1 条目：`updated` 2026-12-03T09:47:14Z，标题 v8.1。同一窗口的中间附注标签日期为 v7.3 `2026-12-03T03:36:35Z`、v7.4 `2026-12-03T05:12:02Z`、v7.5 `2026-12-03T06:37:28Z`、v8.0 `2026-12-03T07:55:34Z`，均在 2026-12-03（UTC），不另开条目。
- 来源链接：见下方本条来源链接。除另行注明的 404 外，下列链接均在 2026-12-04 打开为 HTTP 200。除仓库首页、atom 和 API 外，源码与文档链接都指向 tag `v8.1`。
- 核实日（Asia/Shanghai）：2026-12-04
- 引擎版本与平台：README 称核心规则引擎无关（度量、比例、时序、行为）。现成 Geometry Gate 适配器仍为 Web、Godot 4、Unity 6/7、Unreal Engine 5。SKILL.md 写规则可用于任何引擎或语言，并写 `examples/` 只是网页。已核 README 与 SKILL.md 没有点名 Cocos Creator，也没有点名微信、TapTap 等小游戏，本条不得记成兼容 Cocos。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v8.1 的 LICENSE 为 MIT License（Copyright (c) 2026 nhnpro）。SKILL.md frontmatter 的 license 为 MIT，`metadata.version` 为 "8.1"。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。不要安装或执行其 Python 或 Playwright 脚本，包括 `scripts/bake_ui_textures.py`。
  2. 文档 Install 写可用 `python3 tools/package_skill.py --zip` 打出技能目录或 zip。
  3. Claude Code：把 `dist/game-polish/`（或 `SKILL.md`、`LICENSE`、`checklists/`、`references/`、`scripts/`、`schemas/`、`examples/`、`sources.md`）复制到 `~/.claude/skills/game-polish/`。
  4. Agents CLI：文档写可用 `npx skills` 从本仓库或 `dist/game-polish/` 安装。
  5. Cursor / Codex / Antigravity 及其他 agent：把打包后的目录放到工作区或 skills 目录，并让 agent 在做游戏 UI 或反馈工作前先读 `SKILL.md`。
  6. 网页侧 Geometry Gate 检查脚本写明使用 Playwright。文档中的原生适配器目录为 Godot、Unity 与 Unreal。

### 本条来源链接

- 仓库（github.com/nhnpro）：<https://github.com/nhnpro/game-polish>（2026-12-04 打开为 HTTP 200）
- git tag 树 v8.1（github.com/nhnpro）：<https://github.com/nhnpro/game-polish/tree/v8.1>（2026-12-04 打开为 HTTP 200；按附注标签解开的提交为 `d32eec4055924a42a6aa7d5a3d9feaf23f4a1027`。本条版本依据是这个 git tag）
- 标签页 URL（不是正式 GitHub Release 对象）：<https://github.com/nhnpro/game-polish/releases/tag/v8.1>（2026-12-04 打开为 HTTP 200。同日已认证 Releases API 列表为空，`releases/tags/v8.1` 为 HTTP 404）
- Releases API 列表（api.github.com）：<https://api.github.com/repos/nhnpro/game-polish/releases?per_page=5>（2026-12-04 打开为 HTTP 200，正文 `[]`。已认证的 list_releases 同日也是 0 条）
- 按 tag 取 Release（api.github.com，不存在）：<https://api.github.com/repos/nhnpro/game-polish/releases/tags/v8.1>（2026-12-04 打开为 HTTP 404，正文 “Not Found”）
- releases.atom（github.com/nhnpro）：<https://github.com/nhnpro/game-polish/releases.atom>（2026-12-04 打开为 HTTP 200；v8.1 条目 `updated` 2026-12-03T09:47:14Z，标题 v8.1）
- commits atom（github.com/nhnpro）：<https://github.com/nhnpro/game-polish/commits/v8.1.atom>（2026-12-04 打开为 HTTP 200；最新提交为上述 SHA）
- git tag 对象（api.github.com）：<https://api.github.com/repos/nhnpro/game-polish/git/ref/tags/v8.1>（2026-12-04 打开为 HTTP 200；object type 为 tag，SHA `90cfa5ebd9533bbbaab5893fe0d009e40dbbe29b`，再解开为上述 commit）
- LICENSE（tag v8.1 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v8.1/LICENSE>（2026-12-04 打开为 HTTP 200，MIT License）
- README（tag v8.1 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v8.1/README.md>（2026-12-04 打开为 HTTP 200，标题 game-polish (v8.1)）
- SKILL.md（tag v8.1 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v8.1/SKILL.md>（2026-12-04 打开为 HTTP 200，frontmatter license MIT，metadata.version "8.1"）
- CHANGELOG.md（tag v8.1 raw，不存在）：<https://raw.githubusercontent.com/nhnpro/game-polish/v8.1/CHANGELOG.md>（2026-12-04 打开为 HTTP 404，正文 “404: Not Found”）
- check_static.py（tag v8.1 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v8.1/scripts/check_static.py>（2026-12-04 打开为 HTTP 200。只读文档，未执行）
- check_web_runtime.py（tag v8.1 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v8.1/scripts/check_web_runtime.py>（2026-12-04 打开为 HTTP 200。只读参数说明，未执行）
- bake_ui_textures.py（tag v8.1 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v8.1/scripts/bake_ui_textures.py>（2026-12-04 打开为 HTTP 200。只读文档，未执行）
- adaptive-responsive.md（tag v8.1 raw）：<https://raw.githubusercontent.com/nhnpro/game-polish/v8.1/references/adaptive-responsive.md>（2026-12-04 打开为 HTTP 200；§13 标题为跨 PC 与 mobile 的控制拓扑反转）

## 2026-12-07 新增

本轮 3 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档里的原句，本仓库不安装、不执行。

### Funplay MCP for Cocos v0.7.8

- 资源：Funplay MCP for Cocos v0.7.8（仓库 FunplayAI/funplay-cocos-mcp，npm 包 funplay-cocos-mcp）
- 类型：Cocos Creator 编辑器扩展 / MCP 工具（含内置 project skills），不是基础查阅文档
- 评估：文档核对
- 采用结论：这是已记录的 Codex + Cocos 编辑器联调候选接入点的实质更新。上次入库是 2026-11-19 的 v0.7.5。本条不改写 2026-11-12 的 v0.7.2 记录，也不改写 v0.7.5 记录。本条主要采用理由是 v0.7.8 新增可从 MCP 配置并运行 Creator Builder 任务的工具：`get_build_config`、`build_project`、`save_build_config`；并修复 `get_build_status`，使其读取 Creator 原生任务列表，报告各任务进度、输出路径和失败日志。Release 正文与 tag 上 CHANGELOG 的 [0.7.8] 都是这两句。这与开发、测试和发布流程相关。同一窗口内的中间版本并入本条，但不作为主要采用理由。v0.7.6（CHANGELOG 日期 2026-11-18；GitHub Release 名称 `v0.7.6`，`published_at` 2026-11-19T06:57:30Z，`prerelease` 为 false）为 Pi 1.0+ 一键写入项目级 Streamable HTTP 到 `.pi/mcp.json`；Configure + Skills 把缺失的内置 skill 安装到共用的 `.agents/skills`。v0.7.7（CHANGELOG 日期 2026-12-01；GitHub Release 名称 `v0.7.7`，`published_at` 2026-12-01T12:41:47Z，`prerelease` 为 false）在场景未加载时轮询 `get_editor_state` 返回 `scene: null`，且不在 Creator 里记场景错误（PR #29）。此前筛选已判断这是增量修复，不单独成条。次要变更：为 Creator 扩展管理器增加图标和中英文资源描述。tag 上 package.json 的 `editor` 字段为 `>=3.8.0`；同 tag 的 `readme.en.md` 写 Requires Cocos Creator 3.8.0 or later，`readme.zh.md` 写需要 Cocos Creator 3.8.0 或更高版本；`logo.png` 在该 tag 上存在。这是文档与 manifest 声明，不是本仓库实测。README 与 README_CN 仍点名 Codex。未在本用户项目试用。同 tag README 的 Before You Start 写默认 `core` 档暴露 42 个工具、`full` 为全部 109 个工具，Highlights 写 106 Built-in Tools。这是同页数字并存，本条不把任一数字当作我方清点，也不当作采用理由。
- 发布/更新日：轻量 tag `v0.7.8`。`git/ref/tags/v0.7.8` 的 object type 为 commit，SHA 为 `8a440e1f62c9d464583fba1b9bfd1c0c443d5a58`。GitHub Release 名称 `v0.7.8`，`published_at` 2026-12-04T07:16:10Z（Asia/Shanghai 为 2026-12-04 15:16），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`。CHANGELOG 将 [0.7.8] 记为 2026-12-03。npm registry 包文档的 `time["0.7.8"]` 为 2026-12-04T07:19:04.866Z；`dist-tags.latest` 为 `0.7.8`。tag 上 package.json 的 `version` 为 `0.7.8`；registry 上该版本的 `gitHead` 同为上述 SHA。2026-12-07 打开的 Cocos 商店页仍显示版本 v0.7.7，最近更新时间 2026-12-01，Creator版本要求 v3.8.8，标价免费。本条的 v0.7.8 以 GitHub Release 与 npm registry 为准。`https://www.npmjs.com/package/funplay-cocos-mcp` 直接请求返回 HTTP 403，正文是 Cloudflare 拦截页（标题 “Just a moment...”），不记成页面不存在；包与版本以 registry 为准。
- 来源链接：见下方本条来源链接。除另行注明的 HTTP 403 外，下列仓库首页、Release 页、raw、registry 与商店页均在 2026-12-07 用 HTTP GET 打开为 200。除仓库首页、Release 页、商店页、registry 与 Releases API 外，源码与文档链接都指向 tag `v0.7.8`。同路径已打开的 github.com blob 页（CHANGELOG、README、README_CN、LICENSE、package.json）也是 HTTP 200。
- 核实日（Asia/Shanghai）：2026-12-07
- 引擎版本与平台：商店页仍写 Creator版本要求 v3.8.8。仓库 README 与 README_CN 的徽章写 Cocos Creator 3.8+。v0.7.8 的扩展 manifest（package.json 的 `editor`）声明 `>=3.8.0`；`readme.en.md` 与 `readme.zh.md` 写 3.8.0 或更高版本。这些是来源声明，并存记下。4.0 兼容性在已核来源中未说明，待确认。目标平台待确认。Creator 兼容性（对用户项目）保持待确认。本仓库全局「Cocos Creator 版本：待确认」不因本条改写。README 写明该扩展是 Editor-only，用于自动化 Cocos Creator，不应给最终游戏包添加运行时依赖。商店页「支持平台」一栏写的是 `Android | IOS | HTML5`，不记为该扩展的运行平台。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.7.8 的 LICENSE 为 MIT License（Copyright (c) 2026 Funplay）。package.json 的 `license` 字段为 `MIT`。商店页标价为免费。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。不要安装或执行该扩展、npm 包、脚本或测试。
  2. 需在 Cocos Creator 中安装扩展。2026-12-07 商店页仍为 v0.7.7。要用 v0.7.8，应以 GitHub Release 的 `Funplay.CocosMcp.v0.7.8.zip` 为准。Release 正文的校验命令是 `shasum -a 256 -c SHA256SUMS.txt`，同页还列出 `release-manifest.json`。README 写非 git 安装是从 GitHub Releases 下载 `Funplay.CocosMcp.v<version>.zip`，解压后把 `funplay-cocos-mcp` 放进项目 `extensions/`。
  3. 编辑器内嵌 HTTP MCP。README 写新项目使用 `20000–29999` 内的稳定项目派生端口；已保存配置保留固定端口（包括 `8765`）。示例 URL 仍为 `http://127.0.0.1:8765/`。配置端口被占用时，先看已有 listener 是否属于同一个 Cocos 项目；同项目复用，无关 listener 才回退到下一个本地端口。应使用面板显示的实际 URL。
  4. Codex 一键配置仍写入 `$CODEX_HOME/config.toml`（默认 `~/.codex/config.toml`）。示例为 `[mcp_servers.funplay_cocos]`，`url = "http://127.0.0.1:8765/"`。README 写手动参考示例时，要把旧名称 `funplay_cocos` 和端口 `8765` 换成面板显示的名称和 URL。
  5. 全局安装路径：macOS / Linux 为 `~/.CocosCreator/builtin-extensions/<Creator version>/funplay-cocos-mcp`，Windows 为 `%USERPROFILE%\.CocosCreator\builtin-extensions\<Creator version>\funplay-cocos-mcp`。一键更新与 Install for All Projects 会下载 GitHub Release zip 并校验 `SHA256SUMS.txt`。
  6. Project Skills 管理内置 `funplay-cocos-mcp-workflow`（v4）与 `funplay-cocos-ui-composition`（v5）。README 写覆盖全部 13 个一键客户端。Codex、Antigravity 与 Pi 共用 `.agents/skills`。
  7. README 写，若客户端要本地 stdio，可在编辑器服务已启动后 `npm install -g funplay-cocos-mcp`，或 `npx funplay-cocos-mcp --url http://127.0.0.1:8765/`，把 stdio 桥到编辑器内 HTTP。package.json 的 `engines.node` 为 `>=18`。本条不执行这些命令。
  8. `execute_javascript` 安全检查默认开启，会拦截明显的删除/截断、原始可写流、路径穿越、用户/系统绝对路径和 `child_process`。这是防护栏，不是完整沙箱；单次调用可传 `safety_checks: false`。已暴露的 MCP 工具会直接执行，扩展内没有额外审批开关。文件工具和 `cocos://asset/path/...` 资源限制在当前 Cocos 项目根目录。

### 本条来源链接

- 仓库（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp>（2026-12-07 打开为 HTTP 200）
- Release v0.7.8（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp/releases/tag/v0.7.8>（2026-12-07 打开为 HTTP 200）
- Releases API v0.7.8（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/releases/tags/v0.7.8>（2026-12-07 打开为 HTTP 200；`name` v0.7.8，`published_at` 2026-12-04T07:16:10Z，`prerelease` false，`draft` false）
- Releases API v0.7.6（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/releases/tags/v0.7.6>（2026-12-07 打开为 HTTP 200；`published_at` 2026-11-19T06:57:30Z，`prerelease` false）
- Releases API v0.7.7（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/releases/tags/v0.7.7>（2026-12-07 打开为 HTTP 200；`published_at` 2026-12-01T12:41:47Z，`prerelease` false）
- git ref（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/git/ref/tags/v0.7.8>（2026-12-07 打开为 HTTP 200；object type 为 commit，SHA `8a440e1f62c9d464583fba1b9bfd1c0c443d5a58`）
- CHANGELOG（tag v0.7.8 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.7.8/CHANGELOG.md>（2026-12-07 打开为 HTTP 200；[0.7.8] 日期 2026-12-03）
- README（tag v0.7.8 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.7.8/README.md>（2026-12-07 打开为 HTTP 200）
- README_CN（tag v0.7.8 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.7.8/README_CN.md>（2026-12-07 打开为 HTTP 200）
- LICENSE（tag v0.7.8 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.7.8/LICENSE>（2026-12-07 打开为 HTTP 200，MIT License）
- package.json（tag v0.7.8 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.7.8/package.json>（2026-12-07 打开为 HTTP 200；`version` 0.7.8，`editor` 为 `>=3.8.0`）
- readme.en.md（tag v0.7.8 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.7.8/readme.en.md>（2026-12-07 打开为 HTTP 200；写 Cocos Creator 3.8.0 or later）
- readme.zh.md（tag v0.7.8 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.7.8/readme.zh.md>（2026-12-07 打开为 HTTP 200；写 Cocos Creator 3.8.0 或更高版本）
- logo.png（tag v0.7.8 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.7.8/logo.png>（2026-12-07 打开为 HTTP 200）
- npm registry 版本 0.7.8：<https://registry.npmjs.org/funplay-cocos-mcp/0.7.8>（2026-12-07 打开为 HTTP 200；`version` 0.7.8，`gitHead` 为上述 SHA）
- npm registry 包文档（含 time 与 dist-tags）：<https://registry.npmjs.org/funplay-cocos-mcp>（2026-12-07 打开为 HTTP 200；`dist-tags.latest` 为 `0.7.8`，`time["0.7.8"]` 为 2026-12-04T07:19:04.866Z）
- npmjs.com 包页（Cloudflare 拦截，不记成不存在）：<https://www.npmjs.com/package/funplay-cocos-mcp>（2026-12-07 直接请求为 HTTP 403）
- Cocos 商店页（store.cocos.com，页面显示 v0.7.7）：<https://store.cocos.com/app/detail/8913>（2026-12-07 打开为 HTTP 200；版本 v0.7.7，最近更新时间 2026-12-01，Creator版本要求 v3.8.8）

### music-skill v0.13.0

- 资源：music-skill v0.13.0（仓库 owoevan-dev/music-skill）
- 类型：跨引擎游戏/影像器乐 Agent Skill（含可编辑乐谱与本地渲染脚本），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是已记录的 music-skill v0.12.0 的实质更新，不是新项目。本条不改写 2026-12-01 的 v0.12.0 记录。v0.12.1（GitHub Release 名称 `music-skill 0.12.1`，`published_at` 2026-12-01T09:16:38Z，`prerelease` 为 false）此前已被判断为一次修调速取整的增量，不单独成条，也不作为本条采用理由。本条采用理由只写 v0.13.0 相对 v0.12.0 的可复查能力增量，以 Release 正文与 tag 上 CHANGELOG 为准。1. `character`：文档写 19 个预设，把延音独奏声部的 take 按谐波加噪声模型重塑为另一套琴体、弓或气息噪声，并在乐器本身带颤音时换一套颤音，每个音保留录音起音；音符、时间和电平保持谱面所写。CHANGELOG 括号内的名单是 Iowa 的 violin、viola、cello、double bass、clarinets、alto and bass flutes、horn、bass trombone，VSCO 的 flute、trumpet、solo violin、clarinet、oboe，VCSL 的 tenor saxophone，cello_bigcat 的 cello，erhu，以及 sax_bear 的 baritone saxophone。本条不把这份名单再加总成另一个数字。声部用 `{"seed": "<曲名>"}` 为每首曲子固定演奏者。默认不启用，因为作者写明没有测量表明重塑比原录音更好（CHANGELOG：nothing measured shows a rebuilt take sounds as good as the recording）。`character=None` 保留原录音。CHANGELOG 还写：seed 只在对真实演奏者测过的范围内抽取；没有测量依据的琴体频段和噪声不抽取；oboe、萨克斯和二胡在读到来源前不抽颤音。首次渲染会在该次渲染的缓存里建一个小库（文档写数十秒、每个预设 18 到 74 MB），之后复用，`clean` 会删除。这些秒数和体积是作者陈述，不是本仓库实测。2. Makeovers（`character.makeover`，并写 `character.purpose`）：`bigger`、`toward_erhu`、`section`、`breath`、`glass`。超出 character 范围时按声明的用途使用；agent 要写明目的，审查列出每个被改造的声部及其目的；默认没有。3. Lite banks：`fetch_soundbanks.py --tier lite`。每个 take 单独以 Ogg Vorbis（quality 6）打进 SoundFont（SF3）。CHANGELOG 与 README 写全部 31 个库下载约 1.6 GB、安装后约 1.0 GB（README 写 about 1 GB installed），按完整库的电平播放。默认仍是 `full`，因为 lite 有损；CHANGELOG 写尚未做 ITU-R BS.1387 感知音质测量。`--tier minimal` 不安装可选库。没有 FFmpeg 的 libvorbis 解码，或 lite 与锁定 hash 不符时，该库仍装完整版。六个 FreePats 库的 lite 在安装时从已校验的完整库转换。已构建的 lite 在 Release `soundbanks-2`（名称 Sound banks 2 (lite editions)，`published_at` 2026-12-04T09:24:23Z，`prerelease` 为 false）。该 Release 正文写 25 个库、0.9 GB；六个 FreePats 没有现成资源。SKILL.md 另写全部库的 lite 大约 3 GB、完整构建大约 12 GB。这三处数字都是文档所述，本条不把它们折成我方实测。4. `vary`：`song.part(...)` 里未指定预设的声部，按支配其音色的风格，在指南列为等价的 bass、guitar、kit 或 piano 预设中为该曲抽取，并加一点 `mix.eq` 色彩；CHANGELOG 写 lo-fi 钢琴会抽 upright 并记下这个决定。5. 一行两音色见 `references/sound-selection.md`（标题 One line on two sounds）：一条线可以由两个声部一起演奏，配对按曲子的用词从库里选，没有默认配对。6. 修复可记，但不是首要采用理由：Iowa 拨弦与打击音符现在能发声（重建的 `iowa_strings` build b5 与 `iowa_perc` build b4）；38 个 Surge XT 补丁从高出写谱一个八度改回写谱音高。CHANGELOG 还写 `pop-and-ballad.md` 曾把 sax_bear 称作 tenor，它是 baritone。作者在 CHANGELOG 里给出的秒数、毫秒和键数是作者陈述，不写成我方实测，也不当作采用理由。升级注意按 CHANGELOG 与 Release 原文记下，见本条依赖与权限，不是本仓库实测。已核来源（README、README.zh-CN、SKILL.md、CHANGELOG、plugin.json）没有点名 Cocos Creator，也没有点名微信、TapTap 等小游戏导出目标，本条不得记成兼容 Cocos。安装方式仍包括 Codex（`codex plugin marketplace add owoevan-dev/music-skill` 再 `codex plugin add music-skill@music-skill`）以及其他 agent 的 `npx skills add owoevan-dev/music-skill`。未在本用户项目试用。
- 发布/更新日：轻量 tag `v0.13.0`。`git/ref/tags/v0.13.0` 的 object type 为 commit，SHA 为 `31d6949a4856c6c8a98e735b5886e55dd0af7876`。GitHub Release 名称 `music-skill 0.13.0`，`published_at` 2026-12-04T17:48:13Z（Asia/Shanghai 为 2026-12-05 01:48），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为该 commit SHA。CHANGELOG 将 [0.13.0] 记为 2026-12-05。tag 上 `.claude-plugin/plugin.json` 的 `version` 为 `0.13.0`；`skills/music-production/SKILL.md` 的 `metadata.version` 也是 `0.13.0`。本条以 GitHub Release v0.13.0 为准。
- 来源链接：见下方本条来源链接。仓库首页、Release v0.13.0、Release soundbanks-2，以及下列 raw 均在 2026-12-07 打开为 HTTP 200。除仓库首页与 Release 页外，源码与文档链接都指向 tag `v0.13.0`。本次已打开的同路径 blob 页（CHANGELOG、README、THIRD_PARTY.md）为 HTTP 200。`THIRD_PARTY_NOTICES.md` 的 raw 为 HTTP 404，正文 “404: Not Found”；其 blob 页也是 HTTP 404。该 tag 的第三方说明文件是 `THIRD_PARTY.md`。
- 核实日（Asia/Shanghai）：2026-12-07
- 引擎版本与平台：已核 README、README.zh-CN、SKILL.md、CHANGELOG 与 plugin.json 没有点名 Cocos Creator，也没有点名微信、TapTap。循环点按该 tag 再核：README 与 README.zh-CN 写，游戏项目可循环，渲染把混响尾折回循环起点，并把循环点写入 Godot 与 RPG Maker 所读取形式的 WAV 和 Ogg，每个段落有 cue point，也可按层拆出循环。SKILL.md 写交接包含游戏循环的 `loop.wav` / `loop.ogg` 与循环点，没有再点名引擎。运行环境是开发者本机。README 写不需要 GPU。需要 Python 3.10 以上和 NumPy；SKILL frontmatter compatibility 写 FluidSynth 2.x 与 FFmpeg 6 or newer，Windows x64 用钉扎的便携构建，Linux 与 macOS 用系统包。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.13.0 的 LICENSE 为 MIT License（Copyright (c) 2026 music-skill contributors）。plugin.json 的 `license` 字段为 `MIT AND GPL-3.0-or-later`。SKILL.md frontmatter 的 license 写 `MIT; scripts/surge_host.py and scripts/surgefx_host.py are GPL-3.0-or-later`。README 写本项目自有代码与文档为 MIT，例外是这两个宿主；`surge_host.py` 与 `surgefx_host.py` 为 GPL-3.0-or-later，加载它们的 pedalboard 为 GPL-3.0。文档写 GPL 覆盖这些程序，不覆盖经它们做出的音乐。第三方条款见该 tag 的 THIRD_PARTY.md。文档写：录制类音源为 CC0，或 Iowa 录音 free for any use without restrictions，或钢片琴为 Unlicense；MuseScore MS Basic 为 MIT；可选 Surge XT 与 Surge XT Effects 为 GPL-3.0-or-later。示例作品与录音为 CC0 1.0，README 仍指向 Release examples-6。lite 版保留原库的名称、版权和条款。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。不要安装该 skill，也不要运行其 Python 脚本、下载音色库或渲染。
  2. Python 3.10 以上，以及 NumPy。README 的安装节写 Linux / macOS 可用 `python3 -m venv .venv` 后 `python -m pip install -r skills/music-production/requirements.txt`。钢琴卷帘图另需 Pillow（`python -m pip install pillow`）。Debian / Ubuntu 的文档示例先写 `sudo apt install python3-venv`。
  3. Codex 安装为 `codex plugin marketplace add owoevan-dev/music-skill` 再 `codex plugin add music-skill@music-skill`。文档写更新是 `codex plugin marketplace upgrade music-skill`，然后再 `codex plugin add music-skill@music-skill`。其他 agent 为 `npx skills add owoevan-dev/music-skill`，更新为 `npx skills update`。也可以把 `skills/music-production` 复制到该 agent 的 skills 文件夹。
  4. 渲染器按文档在本机安装一次。Windows x64 由 `bootstrap.py` 下载钉扎的 FluidSynth、FFmpeg，以及默认的 Surge XT 与 Surge XT Effects（约 55 MB）和 3,008 个音色（约 217 MB，可用 `--no-surge-catalog` 或 `--no-surge` 跳过）。Linux / macOS 使用系统包（文档示例：`sudo apt install fluidsynth ffmpeg libarchive-tools`，macOS 为 `brew install fluid-synth ffmpeg`），Surge XT 仍按 Windows 的方式下载（Linux 写的是 x86-64）。文档写 macOS 上 Homebrew 的 `ffmpeg` 不能写出游戏循环的 `loop.ogg`，需要 `ffmpeg-full`，并在 bootstrap 上加 `--ffmpeg "$(brew --prefix ffmpeg-full)/bin/ffmpeg"`。
  5. 音色库需要联网下载并按钉扎的 SHA-256 校验，之后渲染离线。README 写全部 31 个完整库下载约 3.6 GB、安装后约 8 GB；若不加 `--delete-sources`，下载留在 runtime 文件夹，需预留约 12 GB。`--tier lite` 时 README 与 CHANGELOG 写全部 31 个库下载约 1.6 GB、安装后约 1.0 GB；默认仍是 full。SKILL.md 把全部库的 lite 写成大约 3 GB、完整构建大约 12 GB，与 README / CHANGELOG 的 lite 数字并存，本条不折算。`--tier minimal` 不安装可选库。`fetch_soundbanks.py --tier lite` 按 Release soundbanks-2 的说明，对照 `skills/music-production/references/soundbank-lock.json` 用大小和 SHA-256 校验。Linux / macOS 的系统 FFmpeg 做 FreePats 的 lite 时可能对不上锁定 hash，那时保留完整版。
  6. README 写下载只来自 github.com 及其下载主机（api.github.com、raw.githubusercontent.com、objects.githubusercontent.com、release-assets.githubusercontent.com）、PyPI 的 files.pythonhosted.org，以及 `--from-source` 时的 University of Iowa（theremin.music.uiowa.edu），并拒绝转到其他主机。SKILL.md compatibility 写安装需要 shell、一次联网，以及一个会留下来的文件夹。
  7. 升级后的变化以 CHANGELOG [0.13.0] 与 Release 正文为准，不是本仓库实测。每个声部会再合成一次：读库代码为了 SF3 改过，Surge XT 声部的缓存键现在带上目录里的八度；会变化的 Surge XT 声部和效果会重新随机细节。SF3 按 Ogg 流本身读取（CHANGELOG 写默认库的压缩采样曾被少数读取器当成 PCM）。那 38 个被修正的补丁会比 0.12 低八度；若旧曲按错误音高写成，要把该声部写高八度。另有 10 个补丁在六次试奏里有五次被读成偏高，仍保持原八度，并在 `studio.py sounds` 标成 “may sound an octave over what is written”。重建后的 Iowa 库要再跑 `fetch_soundbanks.py`（`--only iowa_strings,iowa_perc`）才会安装并写出新配置；在此之前这些预设仍播放旧构建。CHANGELOG 写这些预设上的声部会更早出声，提前量是录音里击奏前被裁掉的房间声；四段拨弦 take 少了击弦前 3 到 9 毫秒的安静上升，两面软锣切在缓慢上升的边上。Release 正文写不必重新安装工具，示例录音仍是 0.12.0 的。
  8. README 与 PRIVACY.md 写：在开发者本机运行自己的 Python 脚本、FluidSynth、FFmpeg 和可选的 Surge XT；无服务器、无账号、无遥测、不上传。不要把这一点写成已在本用户环境验证。

### 本条来源链接

- 仓库（github.com/owoevan-dev）：<https://github.com/owoevan-dev/music-skill>（2026-12-07 打开为 HTTP 200）
- Release v0.13.0（github.com/owoevan-dev）：<https://github.com/owoevan-dev/music-skill/releases/tag/v0.13.0>（2026-12-07 打开为 HTTP 200）
- Releases API v0.13.0（api.github.com）：<https://api.github.com/repos/owoevan-dev/music-skill/releases/tags/v0.13.0>（2026-12-07 打开为 HTTP 200；`name` music-skill 0.13.0，`published_at` 2026-12-04T17:48:13Z，`prerelease` false，`target_commitish` 为 `31d6949a4856c6c8a98e735b5886e55dd0af7876`）
- Releases API v0.12.1（api.github.com）：<https://api.github.com/repos/owoevan-dev/music-skill/releases/tags/v0.12.1>（2026-12-07 打开为 HTTP 200；`published_at` 2026-12-01T09:16:38Z，`prerelease` false；不单独成条）
- git ref（api.github.com）：<https://api.github.com/repos/owoevan-dev/music-skill/git/ref/tags/v0.13.0>（2026-12-07 打开为 HTTP 200；object type 为 commit，SHA `31d6949a4856c6c8a98e735b5886e55dd0af7876`）
- Release soundbanks-2（github.com/owoevan-dev）：<https://github.com/owoevan-dev/music-skill/releases/tag/soundbanks-2>（2026-12-07 打开为 HTTP 200；名称 Sound banks 2 (lite editions)，`published_at` 2026-12-04T09:24:23Z；lite 构建所在，不是本条版本号）
- CHANGELOG（tag v0.13.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.13.0/CHANGELOG.md>（2026-12-07 打开为 HTTP 200；[0.13.0] 日期 2026-12-05）
- README（tag v0.13.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.13.0/README.md>（2026-12-07 打开为 HTTP 200）
- README 简体中文（tag v0.13.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.13.0/README.zh-CN.md>（2026-12-07 打开为 HTTP 200）
- LICENSE（tag v0.13.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.13.0/LICENSE>（2026-12-07 打开为 HTTP 200，MIT License）
- PRIVACY（tag v0.13.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.13.0/PRIVACY.md>（2026-12-07 打开为 HTTP 200）
- 第三方说明 THIRD_PARTY.md（tag v0.13.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.13.0/THIRD_PARTY.md>（2026-12-07 打开为 HTTP 200）
- THIRD_PARTY_NOTICES.md（tag v0.13.0 raw，不存在）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.13.0/THIRD_PARTY_NOTICES.md>（2026-12-07 打开为 HTTP 404，正文 “404: Not Found”）
- SKILL.md（tag v0.13.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.13.0/skills/music-production/SKILL.md>（2026-12-07 打开为 HTTP 200；`metadata.version` 为 `0.13.0`）
- sound-selection.md（tag v0.13.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.13.0/skills/music-production/references/sound-selection.md>（2026-12-07 打开为 HTTP 200；One line on two sounds 写没有默认配对）
- plugin.json（tag v0.13.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/music-skill/v0.13.0/.claude-plugin/plugin.json>（2026-12-07 打开为 HTTP 200；`version` 0.13.0，`license` 为 `MIT AND GPL-3.0-or-later`）

### pixelcore v0.2.0

- 资源：pixelcore v0.2.0（仓库 xikhar/pixelcore）
- 类型：像素画构图/光照/校验 Agent Skill（附带零依赖 WebGL2 引擎与无头脚本），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是该项目首次记入本知识库。GitHub 仓库 API 的 `created_at` 为 2026-12-04T00:52:37Z（Asia/Shanghai 为 2026-12-04 08:52），`private` 为 false，默认分支为 `main`。2026-12-04 筛选时因尚无 git tag / Release，按本库不归档未打 tag 的默认分支而跳过。2026-12-05T21:00:44Z 正式发布 GitHub Release `pixelcore 0.2.0`（`prerelease` 为 false）。采用理由是补画风与美术一致性的流程缺口。它和已记录的 pixelsmith（调色盘锁定、文本网格 `.pgrid`、Aseprite/Unity）不是同一条管线。pixelcore 的方法是用平面、表面（形状、形体、材质）和计算光照算子组成每一帧。README 列出的算子包括 key、fill、lamps、cast and contact shadow、haze、reflection、gloss、light through、bloom，以及任意绘制形状的运动算子。附带的零依赖 WebGL2 引擎计算光照并吸附到设定调色盘。README 写 Nothing is drawn from sprite sheets。v0.2.0 相对未入库的 0.1.0，CHANGELOG 与 Release 都写这是一次冷启动试用后的修复发布：0.1.0 被用来做了一张静帧、一条循环、一个小游戏和一张角色表，那些构建里出的问题在引擎、脚本和给 agent 的说明里修了。本条只记可复查的流程增量。1. `new-project.mjs --kind <still|loop|film|game|character|ui>` 按交付类型给一份已经能跑的起始页；不加 `--kind` 时仍是原来的灰色 starter。0.1.0 是每个任务都拆同一个游戏 demo。2. `ref.mjs --route <kind>` 按类型逐步印出该读的参考。文档写每条路线 9 到 66 KB。`ref.mjs <file> <§>` 只印一节。3. 默认光照与阴影：投影随物体高度（`keyLight()` 按主光高度和形体沿光线的长度决定投射）；短影在靠近投射体的地方是全本影，只有软边够一整像素时才软；薄顶可用 `cast: 'cover'` 遮住下方；第一帧的调色盘保住主光、每盏灯以及两者一起在每种材质上的颜色，灯池不再裂成另一种色相的环；灯自身的光默认落到说明里一直要求的 90 到 130，而不是白盘；天空盒画成自己一层上的七段色带。4. 多面角色可读：正反面有脚的宽度，吻部从背后收到头后、从正面收到眼线以下，眼睛留在头内；交叉的细腿默认远腿降两档，仍是两条腿；模型表按视角检查，CHANGELOG 写新增 `view-drawn`、`limb-split`、`whole-px`。5. 交接与验收：Release 写 `round.mjs --handover` 是唯一交接方式，回合为 NOT DONE 时拒绝，`--early "why"` 可以放行并记下原因。CHANGELOG 写捕获标记之前回答 `HAND OVER REFUSED` 并写出未完成项，过了标记则印 `HAND OVER: OK`。6. 检查：`shot.mjs --strict` 是错误检查，控制台错误、异常、失败请求或 GL 错误时退出码 3；`record.mjs` 测运动（`--check` 与 `--motion`），自动放大取偶数倍，`--pix-fmt yuv444p` 保留逐像素颜色，并在循环长度不对时打出 `--check LOOP LENGTH`。作者评测、画廊效果和 “Tested on one machine” 都不写成我方实测，也不当作采用理由。已核 README 与 SKILL.md 没有点名 Codex、Cocos Creator、微信或 TapTap，本条不得记成兼容 Cocos。未在本用户项目试用。
- 发布/更新日：附注标签 `v0.2.0`。`git/ref/tags/v0.2.0` 的 object type 为 tag，tag object SHA 为 `9947b80eff9663c4ab6e0cbfe9bd34c7efb4ba59`。该标签说明为 “pixelcore 0.2.0”，tagger 日期 2026-12-05T20:56:28Z，指向 commit `d6ed15e496217985402e6ef0f6c37bb6d35d7b42`。GitHub Release 名称 `pixelcore 0.2.0`，`published_at` 2026-12-05T21:00:44Z（Asia/Shanghai 为 2026-12-06 05:00），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`。SKILL.md 的 `metadata.version` 为 `"0.2.0"`。CHANGELOG 以该 frontmatter 版本为准，`## 0.2.0` 即本条。本条以 GitHub Release v0.2.0 为准。
- 来源链接：见下方本条来源链接。仓库首页、Release 页，以及下列 raw 与 API 均在 2026-12-07 打开为 HTTP 200。除仓库首页、Release 页和仓库 API 外，源码与文档链接都指向 tag `v0.2.0`。同路径已打开的 github.com blob 页（README、CHANGELOG、LICENSE、SKILL.md）也是 HTTP 200。
- 核实日（Asia/Shanghai）：2026-12-07
- 引擎版本与平台：已核 README 与 SKILL.md 没有点名 Cocos Creator，也没有点名微信、TapTap，也没有点名 Codex。目标平台待确认。Creator 兼容性待确认。README 写查看作品需要带 WebGL2 的浏览器；脚本需要 Node.js 22 或更新（无头驱动用 Node 内置 WebSocket）以及 Chrome 或 Chromium，可用 `CHROME` 指定路径。可选 `ffmpeg` 用于 MP4 与 GIF，在 `PATH` 或常见安装位置查找，`PX_FFMPEG` 可覆盖；没有 ffmpeg 时 `record` 写 PNG 帧。引擎是 WebGL2 与 Web Audio，README 写 146 个无依赖的普通 ES 模块。这些是来源声明，不是本仓库实测。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.2.0 的 LICENSE 为 MIT License（Copyright (c) 2026 Shikhar）。README 的 License 节写 MIT。SKILL.md frontmatter 的 license 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。不要安装该 skill，也不要运行其 Node 脚本、无头 Chrome、ffmpeg 或 `selftest.mjs`。
  2. README Install 写：`npx skills add xikhar/pixelcore`（当前项目）、`npx skills add xikhar/pixelcore -g`（用户级）、`npx skills add xikhar/pixelcore -a claude-code`。手动安装是把 `skills/pixelcore/` 复制到 `~/.claude/skills/pixelcore/`（Claude Code），或复制到 agent 的 skills 目录。README 的例子是 `.agents/skills/pixelcore/`。该例子没有点名 Codex，本条不把它写成已官方声明支持 Codex。已核 README 与 SKILL.md 没有 `codex plugin marketplace` 命令。
  3. README Requirements 写：查看用任何带 WebGL2 的浏览器；脚本用 Node.js 22 或更新，以及 Chrome 或 Chromium；ffmpeg 可选。引擎写明没有要安装的 npm 包、打包器或 CDN。已核 README Requirements 没有另写一条网络权限。`npx skills add` 是文档里的安装命令。
  4. 已知限制按 CHANGELOG「Known limits」与 Release 正文记录，不改写成已验证。`lone-px` 在画面孤立像素超过 1% 时仍开放。CHANGELOG 写技能自带画廊九张引擎渲染里有六张被 `look.mjs` 读成 1.4% 到 2.0%（另三张 0.8% 到 1.0%），所以一帧可以长得像画廊仍过不了这一项；可测量项不能勾掉，捕获标记前的交接要用 `--early "why"`。没有 `--check` 的录音按步长判断接缝，精确循环上若有按保持步长转动的部件，仍可能读出 `SEAM CHECK`；`record.mjs … --check` 之后，回合读最新的结论。仍有检查看不到的情况：单一色相的几条宽带灯池、同一物体的缩放或镜像副本、没有 box 的运动体。CHANGELOG 还写：高于投射上限的物体只投到上限；薄直立物的影子是几像素宽的半调带；帽檐或头发下的一条脸仍可能被当成可读的脸；移动摄像机时不测量运动体；`look.mjs` 把平面叫成 `bg1`、`bg2`，回合和计划叫 `mid`、`far`。完整的“每项检查没看见什么”在 `references/checks.md` §1.1。作者写只在一台机器上试过：macOS、Node.js 26、headless Chrome 158、ffmpeg 9。Node.js 22，以及把真实 0.1.0 项目的 `engine/` 换成这一版，作者写未试（只在 0.1.0 的 starter 页上跑过：能加载、能步进、无错误）。这些都是作者陈述。
  5. 升级说明按 Release 与 CHANGELOG「Upgrading from 0.1.0」记录，不是本仓库实测。按原来的方式再安装，或手动换掉已安装的 `pixelcore` 文件夹。没有删除或改名 0.1.0 的脚本旗标；变的是默认值、工具打印的行，以及引擎的默认画法。用 0.1.0 做的项目保留自己的 `engine/`，直到把该目录换成这一版的 `assets/engine/`。旧引擎仍留在项目里时，新脚本还能跑，但回合读不到页面的光，灯的检查有一部分读不到。CHANGELOG 有一张默认值对照表，并写了能退回旧行为的旗标，例如未指定锚点时不再自动挑画廊图（`--anchor auto` 才是旧行为）、游戏项目的 `round` / `shot` 先走 60 tick（`--step 0` 回到第 0 tick）、灯更暗（挂灯玻璃 110，原先 200；灯串 120，原先 170）。表里其余行以该 tag 的 CHANGELOG 为准，本条不把它们写成已在项目里核对过。

### 本条来源链接

- 仓库（github.com/xikhar）：<https://github.com/xikhar/pixelcore>（2026-12-07 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/xikhar/pixelcore>（2026-12-07 打开为 HTTP 200；`created_at` 2026-12-04T00:52:37Z，`private` false，`default_branch` main）
- Release v0.2.0（github.com/xikhar）：<https://github.com/xikhar/pixelcore/releases/tag/v0.2.0>（2026-12-07 打开为 HTTP 200）
- Releases API v0.2.0（api.github.com）：<https://api.github.com/repos/xikhar/pixelcore/releases/tags/v0.2.0>（2026-12-07 打开为 HTTP 200；`name` pixelcore 0.2.0，`published_at` 2026-12-05T21:00:44Z，`prerelease` false，`draft` false）
- git ref（api.github.com）：<https://api.github.com/repos/xikhar/pixelcore/git/ref/tags/v0.2.0>（2026-12-07 打开为 HTTP 200；object type 为 tag，SHA `9947b80eff9663c4ab6e0cbfe9bd34c7efb4ba59`）
- git tag 对象（api.github.com）：<https://api.github.com/repos/xikhar/pixelcore/git/tags/9947b80eff9663c4ab6e0cbfe9bd34c7efb4ba59>（2026-12-07 打开为 HTTP 200；指向 commit `d6ed15e496217985402e6ef0f6c37bb6d35d7b42`，tagger 日期 2026-12-05T20:56:28Z）
- README（tag v0.2.0 raw）：<https://raw.githubusercontent.com/xikhar/pixelcore/v0.2.0/README.md>（2026-12-07 打开为 HTTP 200）
- CHANGELOG（tag v0.2.0 raw）：<https://raw.githubusercontent.com/xikhar/pixelcore/v0.2.0/CHANGELOG.md>（2026-12-07 打开为 HTTP 200）
- LICENSE（tag v0.2.0 raw）：<https://raw.githubusercontent.com/xikhar/pixelcore/v0.2.0/LICENSE>（2026-12-07 打开为 HTTP 200，MIT License）
- SKILL.md（tag v0.2.0 raw）：<https://raw.githubusercontent.com/xikhar/pixelcore/v0.2.0/skills/pixelcore/SKILL.md>（2026-12-07 打开为 HTTP 200；`metadata.version` 为 `"0.2.0"`，frontmatter license 为 MIT）

## 2026-12-10 新增

本轮 1 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档与 tag 上源码里的原句，本仓库不安装、不下载 wheel、不执行 CLI。

### pixelsmith v1.1.0

- 资源：pixelsmith v1.1.0（仓库 lightvu25/pixelsmith）
- 类型：像素画清理/调色盘锁定/补丁动画 CLI + Agent Skill，不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：相对已记录的 v0.2.0，版本依据是 git tag / GitHub Release `v1.1.0`，不是包内仍写着的 `0.2.0`。本条采用理由只写这一 tag 上、相对知识库 2026-12-04 已记录 v0.2.0 的可复用流程增量，服务于画风/美术一致性与角色动作质检。不提供玩法建议。Release 正文把 Choreography V1 与 Semantic Anatomy（M1）、Render Layers（M2）、Layered Export（M3-A）写在同一节。M1/M2/M3 已写入 2026-12-04 的 v0.2.0 条目，不作为本条新的采用理由。tag 上 CHANGELOG.md 顶部仍是 `## Unreleased`，其下先是 Semantic anatomy、Render Layers 与 Layered PNG Export，没有 `## 1.0.0` 或 `## 1.1.0`。作者在 CHANGELOG 与 `docs/plans/PLAN-motion-operator-system.md` 里的评测数字不写成我方实测，也不当作采用理由。1. 九域视觉合同。`skills/pixelsmith/references/visual-planning.md` 写在绘制或修复非平凡资产前建立 Visual Contract `visual_plan.json`（schema `pixelsmith-visual-plan/1`）。九域为 intent、planes、anatomy、shape、form、materials、palette_light、pixel_grammar、motion。同一文件写计划文件内禁止 `"approved"` 或 `"approval*"` 键。人工母稿批准单独放在 SHA-256 绑定的 `master_acceptance.json`（schema `pixelsmith-master-acceptance/1`）。tag 上 `src/pixelsmith/visual_plan.py` 的必填字段为 schema、master_path、master_sha256、reviewer、date、rating、verdict、reviewed_scales。CLI 有 `pixelsmith plan verify-master-gate`。同一参考的 `export` 执行档写明验证 SHA-256 `master_acceptance.json`。校验函数在母稿哈希与记录的 `master_sha256` 不一致时失败，信息为 master sprite changed since acceptance。这是把“先确认母稿再做动作”落成可核对的哈希门禁。v0.2.0 的 SKILL 已有 “Get the user's approval of the master before animating”；tag v1.1.0 的 SKILL.md 仍有这句。这句话本身不是新能力。新的是独立的哈希绑定验收文件和 `verify-master-gate`。2. Choreography V1。`choreography.json` 的 schema 为 `pixelsmith-choreography/1`。`src/pixelsmith/choreo.py` 的模块说明写该 schema 不允许 `"approved"` / `"approval*"` 键，并拒绝把 `"impact"` / `"Impact"` 当作阶段名。阶段词表 `V1_PHASES` 为 neutral、anticipation、strike、follow_through、recovery、contact、down、passing、up、inhale、peak、exhale、settle。CLI 为 `pixelsmith choreo init|check|silhouettes|review-pack`，另有 `choreo verify-acceptance`。后者的帮助文本与 `src/pixelsmith/review_pack.py` 写的是另一份哈希绑定记录，schema `pixelsmith-acceptance/1`，函数说明写 detects any input drift。它不是 `master_acceptance.json`。`skills/pixelsmith/references/pixel-art-failure-modes.md` 把动作缺陷连到检查码：近乎静止/身体不参与（pose-distinctness、body-participation、arc-continuity）、武器脱离或 1px 角落握持（grip-contact-insufficient，`motion_contract.grip_contacts`，该参考写 `min_contact_edges >= 3`）、材质/发光丢失（material-color-conservation）。同 tag 的 `src/pixelsmith/qa.py` `check_grip_contracts` 在 `min_contact_edges` 省略时默认 2，并用 4-connected contact edges 与该值比较，不足则代码 `grip-contact-insufficient`；注释写 diagonal-only 1px touch is insufficient。文档里的 `>= 3` 是该参考要求声明的下限，不是省略字段时的代码默认值。这是动作一致性的检查与返工范围，不是玩法建议。3. 有界修复与溯源。同一 failure-modes 参考写 `pixelsmith repair snapshot`、`repair_scope.json`、`pixelsmith repair check`，以及 `pixelsmith trace SPEC --frame F --at X,Y`。CLI 帮助文本把 `trace` 写成 query multi-hop pixel provenance，把 `repair` 写成 two-level repair scope snapshots and invariance checks。Release 正文写 provenance-tracked QA，并写 Multi-hop pixel provenance（`.ptrace.npz`）。4. 可选的 Motion Operator System，只作为次要说明。schema `pixelsmith-motion-plan/1`。`skills/pixelsmith/references/motion-operators.md` 与 CLI 有 `pixelsmith motion init|check|bake`。次级运动算子包括 `spring_follow` 与 `wind`（`motion_field` 还列出 gravity、impulse、water_current）。`docs/plans/PLAN-motion-operator-system.md` 写 Tier-4 人工视觉验收仍是 `PENDING_HUMAN_REVIEW`，并写 Automated technical checks do not self-certify artistic appeal。不把次级运动写成已验证的手感方案，也不把它当主要采用理由。tag 上 CLI 还注册了 `import-aseprite`、`tile check`、`ui check`、`bg check`、`vfx check`，以及 `anim build --aseprite`。README Notes 与 Release 正文仍写 native `.aseprite` writing remains deferred。这些命令不作为本条采用理由。默认分支在该 tag 之后还有未打 tag 的提交。本条不归档那些提交。已核 README 标题点名 Aseprite 与 Unity；SKILL description 点名 Aseprite 与 Unity 2D。已核这两份没有点名 Codex，也没有点名 Cocos Creator、微信、TapTap。本条不得记成兼容 Cocos，也不得写成官方支持 Codex。未在本用户项目试用。未安装。
- 发布/更新日：本条以 git tag / GitHub Release `v1.1.0` 为准。git tag `v1.1.0` 是轻量标签。`git/ref/tags/v1.1.0` 的 object type 为 commit，SHA 为 `bb4d85883fbde5f6d53dc5b39c912f4809b4edbf`，没有附注标签可再剥一层。该提交说明为 “fixed build and ci”，提交时间 2026-12-09T04:14:15Z（Asia/Shanghai 为 2026-12-09 12:14）。Release API 的 `tag_name` 为 v1.1.0，`name` 为 pixelsmith v1.1.0，`published_at` 为 2026-12-09T05:52:32Z（Asia/Shanghai 为 2026-12-09 13:52），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`。同日更早的 GitHub Release `v1.0.0` 不另开条目。它的 `name` 为 pixelsmith v1.0.0，`published_at` 为 2026-12-09T02:27:08Z（Asia/Shanghai 为 2026-12-09 10:27），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`，正文长度为 0。轻量标签 `v1.0.0` 指向 commit `6e6fbd35084edda1e72557dcaa0b03da2a351306`，提交说明为 “configure Chogeography”，提交时间 2026-12-08T12:26:30Z（Asia/Shanghai 为 2026-12-08 20:26）。这是同一发布窗口里的中间发布，Release 正文为空。2026-12-10 的 Tags API（`per_page=20`）返回 6 个 tag：`v1.1.0`、`v1.0.0`、`v0.3.0`、`v0.2.0`、`v0.1.1`、`v0.1.0`。其中 `v0.3.0` 是更早的轻量标签，SHA 为 `68e64887f615c3e752cebfa20b28797733815500`；其 Release `published_at` 为 2026-12-04T15:07:59Z（Asia/Shanghai 为 2026-12-04 23:07），`prerelease` 为 true，`draft` 为 false，正文为 “Update optimization token”。本条不另开 v0.3.0 条目，也不把它当作版本依据或采用理由。tag v1.1.0 上 `pyproject.toml` 的 `project.version` 与 `src/pixelsmith/__init__.py` 的 `__version__` 仍是 `"0.2.0"`。这是包内版本字符串与 git tag / Release 不一致，不把包内 `0.2.0` 写成相对本 tag 的另一个已发布版本。知识库 2026-12-04 的 pixelsmith v0.2.0 条目记录的是当时的 git tag / Release `v0.2.0`，本条不改写那一条。Release v1.1.0 的 `assets` 数组长度为 0。正文点名 `pixelsmith-1.1.0-py3-none-any.whl` 与 `pixelsmith-skill-v1.1.0.zip`，但本条不把这两个文件名记成已附在该 Release 上的可下载资产。仓库 API 的 `default_branch` 为 `main`，`pushed_at` 为 2026-12-09T11:53:01Z（Asia/Shanghai 为 2026-12-09 19:53），晚于 v1.1.0 的提交时间与 Release。本条不归档该 tag 之后未打 tag 的默认分支提交。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-10 打开为 HTTP 200。除仓库首页、Release 页、仓库 API、Tags API 与 Releases API 外，源码与文档链接都指向 tag `v1.1.0`。同路径已打开的 github.com blob 页（README、SKILL.md、CHANGELOG、LICENSE、pyproject.toml、`__init__.py`、visual-planning.md、pixel-art-failure-modes.md、motion-operators.md、PLAN-motion-operator-system.md、CREDITS.md）也是 HTTP 200。
- 核实日（Asia/Shanghai）：2026-12-10
- 引擎版本与平台：已核 README 标题点名 Aseprite 与 Unity，SKILL description 点名 Aseprite 与 Unity 2D。未点名 Cocos Creator，也未点名微信、TapTap，也未点名 Codex。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v1.1.0 的 LICENSE 为 MIT License（Copyright (c) 2026 pixelsmith contributors）。README 的 License 节写 MIT。`pyproject.toml` 的 `license.text` 为 MIT。代码与文档以该 MIT 文本为准。同 tag 的 CREDITS.md 按类别列出视觉参考作者名，没有写这些参考图的许可证。捆绑的视觉参考图授权未在 CREDITS 中写明，本条不自行授予，也不复制那些图片。以各站点条款为准。
- 依赖与权限（仅文档与 tag 上源码所述，本仓库不安装、不下载、不执行）：
  1. 不要写成已在本用户环境执行。不要安装或执行该项目的 Python 包、wheel、测试或 CLI，包括 `pixelsmith --version`。
  2. Release 正文写 Python CLI 为 `pixelsmith-1.1.0-py3-none-any.whl`，requires Python 3.12+，并给出 `pip install pixelsmith-1.1.0-py3-none-any.whl`。同一正文写 AI Agent Skill 为 `pixelsmith-skill-v1.1.0.zip`，是 standalone skill prompt and references，需另行安装上面的 Python CLI。2026-12-10 该 Release 的 `assets` 数组长度为 0。本条不把这两个文件名记成已附在 Release 上的可下载资产，也未下载。
  3. README Install 写 Python 3.12+，运行依赖 `Pillow>=10.0` 与 `numpy>=1.24`。tag 上 `pyproject.toml` 的 `requires-python` 为 `>=3.12`，依赖为 `Pillow>=10.0` 与 `numpy>=1.24`。README 的 Notes 写在 Windows + Python 3.14 上验证过。这是作者陈述，不是本仓库实测。
  4. 技能安装示例：Claude Code 为 `unzip pixelsmith-skill-v<version>.zip -d ~/.claude/skills/`。Gemini / Antigravity / 项目内为 `unzip pixelsmith-skill-v<version>.zip -d .agent/skills/`。README 写该 zip 只含技能提示与参考，不捆绑 Python CLI。从完整仓库复制时，README 还写 `cp -r skills/pixelsmith ~/.claude/skills/pixelsmith` 与 `cp -r skills/pixelsmith .agent/skills/pixelsmith`。未提供独立的 `codex plugin marketplace` 命令。本条不把它写成官方支持 Codex。
  5. README 另写可 `git clone https://github.com/lightvu25/pixelsmith.git` 后 `pip install .`。本条不执行该命令。

### 本条来源链接

- 仓库（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith>（2026-12-10 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith>（2026-12-10 打开为 HTTP 200；`default_branch` main，`pushed_at` 2026-12-09T11:53:01Z）
- Release v1.1.0（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/tag/v1.1.0>（2026-12-10 打开为 HTTP 200）
- Release v1.0.0（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/tag/v1.0.0>（2026-12-10 打开为 HTTP 200）
- Releases API v1.1.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/releases/tags/v1.1.0>（2026-12-10 打开为 HTTP 200；`name` pixelsmith v1.1.0，`published_at` 2026-12-09T05:52:32Z，`prerelease` false，`draft` false，`assets` 长度为 0）
- Releases API v1.0.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/releases/tags/v1.0.0>（2026-12-10 打开为 HTTP 200；`name` pixelsmith v1.0.0，`published_at` 2026-12-09T02:27:08Z，`prerelease` false，`draft` false，正文长度为 0）
- Releases API v0.3.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/releases/tags/v0.3.0>（2026-12-10 打开为 HTTP 200；`published_at` 2026-12-04T15:07:59Z，`prerelease` true，`draft` false，正文 “Update optimization token”。本条不另开该版本条目）
- Tags API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/tags?per_page=20>（2026-12-10 打开为 HTTP 200；返回 `v1.1.0`、`v1.0.0`、`v0.3.0`、`v0.2.0`、`v0.1.1`、`v0.1.0`）
- git ref v1.1.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/git/ref/tags/v1.1.0>（2026-12-10 打开为 HTTP 200；object type 为 commit，SHA `bb4d85883fbde5f6d53dc5b39c912f4809b4edbf`）
- git ref v1.0.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/git/ref/tags/v1.0.0>（2026-12-10 打开为 HTTP 200；object type 为 commit，SHA `6e6fbd35084edda1e72557dcaa0b03da2a351306`）
- git ref v0.3.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/git/ref/tags/v0.3.0>（2026-12-10 打开为 HTTP 200；object type 为 commit，SHA `68e64887f615c3e752cebfa20b28797733815500`）
- commit v1.1.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/commits/bb4d85883fbde5f6d53dc5b39c912f4809b4edbf>（2026-12-10 打开为 HTTP 200；说明 “fixed build and ci”，`committer.date` 2026-12-09T04:14:15Z）
- commit v1.0.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/commits/6e6fbd35084edda1e72557dcaa0b03da2a351306>（2026-12-10 打开为 HTTP 200；说明 “configure Chogeography”，`committer.date` 2026-12-08T12:26:30Z）
- README（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/README.md>（2026-12-10 打开为 HTTP 200）
- SKILL.md（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/skills/pixelsmith/SKILL.md>（2026-12-10 打开为 HTTP 200）
- CHANGELOG（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/CHANGELOG.md>（2026-12-10 打开为 HTTP 200；顶部为 `## Unreleased`，没有 `## 1.0.0` 或 `## 1.1.0`）
- LICENSE（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/LICENSE>（2026-12-10 打开为 HTTP 200，MIT License）
- pyproject.toml（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/pyproject.toml>（2026-12-10 打开为 HTTP 200，`project.version` 为 `0.2.0`）
- `__init__.py`（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/src/pixelsmith/__init__.py>（2026-12-10 打开为 HTTP 200，`__version__` 为 `0.2.0`）
- visual-planning.md（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/skills/pixelsmith/references/visual-planning.md>（2026-12-10 打开为 HTTP 200）
- pixel-art-failure-modes.md（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/skills/pixelsmith/references/pixel-art-failure-modes.md>（2026-12-10 打开为 HTTP 200）
- motion-operators.md（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/skills/pixelsmith/references/motion-operators.md>（2026-12-10 打开为 HTTP 200）
- PLAN-motion-operator-system.md（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/docs/plans/PLAN-motion-operator-system.md>（2026-12-10 打开为 HTTP 200；Tier-4 仍为 `PENDING_HUMAN_REVIEW`）
- CREDITS.md（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/CREDITS.md>（2026-12-10 打开为 HTTP 200；列出视觉参考作者名，未写参考图许可证）
- visual_plan.py（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/src/pixelsmith/visual_plan.py>（2026-12-10 打开为 HTTP 200。只读 schema，未执行）
- choreo.py（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/src/pixelsmith/choreo.py>（2026-12-10 打开为 HTTP 200。只读阶段词表，未执行）
- cli.py（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/src/pixelsmith/cli.py>（2026-12-10 打开为 HTTP 200。只读子命令说明，未执行）
- qa.py（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/src/pixelsmith/qa.py>（2026-12-10 打开为 HTTP 200。只读 `check_grip_contracts`，未执行）
- review_pack.py（tag v1.1.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.1.0/src/pixelsmith/review_pack.py>（2026-12-10 打开为 HTTP 200。只读 `pixelsmith-acceptance/1`，未执行）

## 2026-12-14 新增

本轮 2 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档里的原句，本仓库不安装、不下载 wheel、不执行 CLI，也不克隆第三方仓库。

### pixelsmith v1.3.0

- 资源：pixelsmith v1.3.0（仓库 lightvu25/pixelsmith）
- 类型：像素画清理/调色盘锁定/补丁动画与场景运动 CLI + Agent Skill，不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是已记录的 pixelsmith v1.1.0（以及更早的 v0.1.0、v0.1.1、v0.2.0）的实质更新，不是新项目。同一发布窗口内的 v1.2.0 只在本条注明，不另开条目。采用理由只写 tag v1.3.0 上、相对知识库 2026-12-10 已记录 v1.1.0 的可复用流程增量，服务于画风/美术一致性与动作一致性检查。不提供玩法建议。CHANGELOG 里的作者自述不写成我方实测。本条不改写已有条目。1. v1.2.0 只作窗口说明。GitHub Release v1.2.0 的正文长度为 0。tag v1.3.0 的 CHANGELOG `## 1.2.0` 写自适应多尺度细节层级 `detail_hierarchy`（primary、secondary、tertiary、micro）、子层 `layers[].details[]`、四个通用算子 `oscillate`、`pivot_rotate`、`brightness_pulse`、`pixel_pulse`，以及 `promote_to_layer`（默认 false）。该节标题写 three-form Form A/B/C packaging。同一节还写自适应细节 QA、`skills/pixelsmith/references/detail-and-micro-animation.md`，以及示例 `examples/clockwork_console_demo/`。这些都不另开条目。2. 场景共享运动场与确定性循环运动。CHANGELOG `## 1.3.0` 与 Release 正文写顶层 `scene.fields[]`，种类为 `wind`、`water_current`、`gravity`、`impulse`。CHANGELOG 还写逐对象 RK4 循环弹簧（`response_mode: "spring"`）、`pivot_rotate` 的角度迟滞，以及平面锚定的有序 Bayer 抖动，用来去掉雾气闪烁。3. 深度感知的场景光照、阴影、平面反射与依赖 DAG。CHANGELOG 写按拓扑序、并做环检查的层求值，独立于视觉 `z` 序；点名 `occlude_by_layers`、`cast_shadow`，以及挂到水源的 `planar_reflection`。Release 写在保持视觉 `z` 序的同时做这套求值，并写保持 Form A/B/C 的 `.aseprite` 对照。4. 覆盖合同、时间维度场景 QA 与审阅包。CHANGELOG 写 `coverage_contract`（`backing_layers`、`contour_reserve_px`、`motion-coverage-tear`）用来防内部撕裂；统一的可见状态 temporal churn 与 A-B-A；`visual_plan.motion.motion_hierarchy` 的 quiet-layer 检查；交互式原生 `1x` HTML 审阅包命令 `pixelsmith scene review-pack`。同一段还写 `pixelsmith scene verify-acceptance`。5. 新增 `skills/pixelsmith/references/natural-motion-and-taxonomy.md`。Release 与 SKILL.md 写四类运动：Articulated、Environmental Drift、Mechanical、Fluid。该参考的表头写作 Articulated Motion、Environmental Drift、Mechanical Motion、Fluid Motion。植被规则是六层：trunk、primary branches、secondary branches、leaf clusters、individual leaves、leaf tips；单叶绕叶柄枢轴，而不是整片平移。参考写明禁止用水平像素行平移（horizontal pixel-row shifting）或无锚点的整冠层滑动代替关节运动；Release 正文用 shearing 一词，CHANGELOG 用 shifting，参考里两词都出现。云、雾的漂移预算是 6 秒循环内大约画面宽度的 `0.5%–1.5%`，并与上升的蒸汽分开。文末标题为 Mandatory Animation Quality Gates (Pre-Delivery Checklist)，并写不能只因为 `scene build` 或 QA 退出码为 0 就当成完成。这是动作与画面一致性的检查范围，不是玩法建议。Release 与 CHANGELOG 还写了展示画廊（Botanical Research Biodome，以及 Celestial Archmage、Moonblade Sentinel、Arcane Mechanist、Clockwork Beetle Knight、Shadow Rogue）。画廊是示例，不作为本条采用理由。SKILL.md 的 description 自称 Engine-agnostic，同一句写 for any game engine，并点名可编辑的 Aseprite 工程。`pyproject.toml` 的 description 点名 Aseprite 和 Unity。README 标题同时写 Engine-agnostic 与 `.aseprite` / Unity，Quick Start 指向 `skills/pixelsmith/references/unity-export.md`；SKILL 的交接表也指向该文件。已打开的 README、CHANGELOG、LICENSE、pyproject.toml、SKILL.md 与 natural-motion-and-taxonomy.md 没有点名 Cocos Creator，也没有点名微信、TapTap，也没有点名 Codex。作者自称 engine-agnostic 或 for any game engine，本条不改写成兼容 Cocos，也不写成官方支持 Codex。未在本用户项目试用。未安装。
- 发布/更新日：本条以 git tag / GitHub Release `v1.3.0` 为准。git tag `v1.3.0` 是轻量标签。`git/ref/tags/v1.3.0` 的 object type 为 commit，SHA 为 `8f62d7496aaf767726fc2ed55c6812f7fdfd6b57`。该提交说明为 “updated physic logic”，`committer.date` 为 2026-12-12T12:35:23Z（Asia/Shanghai 为 2026-12-12 20:35）。Release API 的 `tag_name` 为 v1.3.0，`name` 为 pixelsmith v1.3.0，`published_at` 为 2026-12-12T12:55:20Z（Asia/Shanghai 为 2026-12-12 20:55），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`，`assets` 长度为 0。同一窗口的 Release `v1.2.0` 不另开条目。它的 `name` 为 pixelsmith v1.2.0，`published_at` 为 2026-12-11T08:36:38Z（Asia/Shanghai 为 2026-12-11 16:36），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`，正文长度为 0，`assets` 长度为 0。轻量标签 `v1.2.0` 指向 commit `d512e689a96622a1764c2e4edafa6a5760dad307`，提交说明为 “added how it works”，`committer.date` 为 2026-12-11T01:01:00Z（Asia/Shanghai 为 2026-12-11 09:01）。2026-12-14 的 Tags API（`per_page=20`）返回 8 个 tag，顺序为 `v1.3.0`、`v1.2.0`、`v1.1.0`、`v1.0.0`、`v0.3.0`、`v0.2.0`、`v0.1.1`、`v0.1.0`。tag v1.3.0 上 `pyproject.toml` 的 `project.version` 为 `"1.3.0"`，`requires-python` 为 `>=3.12`。知识库 2026-12-10 的 pixelsmith v1.1.0 条目记录的是当时 tag 上仍写着的 `0.2.0`；本条不改写那一条，也不把当时的包内字符串说成 v1.3.0 的版本。仓库 API 的 `default_branch` 为 `main`，`pushed_at` 为 2026-12-12T13:43:08Z（Asia/Shanghai 为 2026-12-12 21:43）。默认分支在该 tag 之后还有未打 tag 的提交 `378c9ff391da`（说明 “updated ci”，`committer.date` 2026-12-12T13:42:55Z）。本条不归档该提交。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-14 打开为 HTTP 200。除仓库首页、Release 页、仓库 API、Tags API、提交 API 与 Releases API 外，源码与文档链接都指向 tag `v1.3.0`。
- 核实日（Asia/Shanghai）：2026-12-14
- 引擎版本与平台：已核 README 标题点名 Aseprite 与 Unity，并指向 `unity-export.md`。SKILL description 自称 Engine-agnostic，同一句点名 Aseprite，并写 for any game engine；交接表指向 `unity-export.md`。`pyproject.toml` 的 description 点名 Aseprite 与 Unity。已打开文档未点名 Cocos Creator，也未点名微信、TapTap，也未点名 Codex。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v1.3.0 的 LICENSE 为 MIT License（Copyright (c) 2026 pixelsmith contributors）。README 的 License 节写 MIT。`pyproject.toml` 的 `license.text` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不下载、不执行）：
  1. 不要写成已在本用户环境执行。不要安装或执行该项目的 Python 包、wheel、测试或 CLI，包括 `pixelsmith --version`。不要克隆该仓库。
  2. Release 正文写 Python CLI 为 `pixelsmith-1.3.0-py3-none-any.whl`，requires Python 3.12+，并给出 `pip install pixelsmith-1.3.0-py3-none-any.whl`。同一正文写技能 zip 为 `pixelsmith-skill-v1.3.0.zip`，解压到 `~/.claude/skills/`（Claude Code）或 `.agent/skills/`（Gemini / Antigravity）。2026-12-14 该 Release 的 `assets` 数组长度为 0。本条不把这两个文件名记成已附在该 Release 上的可下载资产，也未下载。
  3. README Install 写 Python 3.12+，运行依赖 `Pillow>=10.0` 与 `numpy>=1.24`。tag 上 `pyproject.toml` 的 `requires-python` 为 `>=3.12`，依赖为 `Pillow>=10.0` 与 `numpy>=1.24`。README 推荐安装写的是带版本占位符的 `pip install pixelsmith-<version>-py3-none-any.whl`，技能 zip 同样解压到 `~/.claude/skills/` 或 `.agent/skills/`。从源码安装写的是 `git clone` 后 `pip install -e ".[dev]"`，再 `cp -r skills/pixelsmith ~/.claude/skills/pixelsmith`。本条不执行这些命令。
  4. 未提供独立的 `codex plugin marketplace` 命令。`pyproject.toml` 的 keywords 含 `claude-code`，不含 Codex。本条不把它写成官方支持 Codex。
  5. README Notes 写在 Windows + Python 3.14 上测试过。这是作者陈述，不是本仓库实测。

### 本条来源链接

- 仓库（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith>（2026-12-14 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith>（2026-12-14 打开为 HTTP 200；`default_branch` main，`license.spdx_id` MIT，`pushed_at` 2026-12-12T13:43:08Z）
- Release v1.3.0（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/tag/v1.3.0>（2026-12-14 打开为 HTTP 200）
- Release v1.2.0（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/tag/v1.2.0>（2026-12-14 打开为 HTTP 200）
- Releases API v1.3.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/releases/tags/v1.3.0>（2026-12-14 打开为 HTTP 200；`name` pixelsmith v1.3.0，`published_at` 2026-12-12T12:55:20Z，`prerelease` false，`draft` false，`assets` 长度为 0）
- Releases API v1.2.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/releases/tags/v1.2.0>（2026-12-14 打开为 HTTP 200；`name` pixelsmith v1.2.0，`published_at` 2026-12-11T08:36:38Z，`prerelease` false，`draft` false，正文长度为 0，`assets` 长度为 0。本条不另开该版本条目）
- Tags API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/tags?per_page=20>（2026-12-14 打开为 HTTP 200；返回 `v1.3.0`、`v1.2.0`、`v1.1.0`、`v1.0.0`、`v0.3.0`、`v0.2.0`、`v0.1.1`、`v0.1.0`）
- git ref v1.3.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/git/ref/tags/v1.3.0>（2026-12-14 打开为 HTTP 200；object type 为 commit，SHA `8f62d7496aaf767726fc2ed55c6812f7fdfd6b57`）
- git ref v1.2.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/git/ref/tags/v1.2.0>（2026-12-14 打开为 HTTP 200；object type 为 commit，SHA `d512e689a96622a1764c2e4edafa6a5760dad307`）
- commit v1.3.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/commits/8f62d7496aaf767726fc2ed55c6812f7fdfd6b57>（2026-12-14 打开为 HTTP 200；说明 “updated physic logic”，`committer.date` 2026-12-12T12:35:23Z）
- commit v1.2.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/commits/d512e689a96622a1764c2e4edafa6a5760dad307>（2026-12-14 打开为 HTTP 200；说明 “added how it works”，`committer.date` 2026-12-11T01:01:00Z）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/commits?sha=main&per_page=5>（2026-12-14 打开为 HTTP 200；最新为 `378c9ff391da`，“updated ci”，晚于 tag v1.3.0。本条不归档该提交）
- README（tag v1.3.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.3.0/README.md>（2026-12-14 打开为 HTTP 200）
- CHANGELOG（tag v1.3.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.3.0/CHANGELOG.md>（2026-12-14 打开为 HTTP 200；顶部为 `## 1.3.0`，其下有 `## 1.2.0`）
- LICENSE（tag v1.3.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.3.0/LICENSE>（2026-12-14 打开为 HTTP 200，MIT License）
- pyproject.toml（tag v1.3.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.3.0/pyproject.toml>（2026-12-14 打开为 HTTP 200，`project.version` 为 `1.3.0`）
- SKILL.md（tag v1.3.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.3.0/skills/pixelsmith/SKILL.md>（2026-12-14 打开为 HTTP 200）
- natural-motion-and-taxonomy.md（tag v1.3.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.3.0/skills/pixelsmith/references/natural-motion-and-taxonomy.md>（2026-12-14 打开为 HTTP 200）

### sfx-skill v0.5.0

- 资源：sfx-skill v0.5.0（仓库 owoevan-dev/sfx-skill）
- 类型：跨引擎游戏音效 Agent Skill（含可编辑分层项目与本地渲染脚本），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是已记录的 sfx-skill v0.4.0（以及 v0.2.0、v0.3.0）的实质更新，不是新项目。采用理由是音效流程里的角色对话语音、与文字同步的计时文件，以及同一项目里统一的声音设定。不提供玩法建议。本条不改写已有条目，也不把作者自称的引擎导入写成我方实测。相对 v0.4.0，以 tag v0.5.0 的 CHANGELOG `## 0.5.0` 与 Release `sfx-skill 0.5.0` 为准的增量是：1. 项目可为角色命名风格化声音。种类为 human、critter、robot、whisper。`references/voices.md` 的字段名是 `size`、`pitch`、`range`、`rate`、`breath`、`rough`。CHANGELOG 与 Release 的散文把 `rate` 称为 pace，把 `rough` 称为 roughness；记录以字段名为准，并保留这两份散文用词。voices.md 写每条声音都是为游戏角色风格化的，never imitates a real person，也不生成可听懂的言语或歌唱。只给名字、其余用默认值时，是一个偏轻、比口语更快的角色。同一文件给六个角色起点，从 sprite 到 brute。2. `babble` 把任意语言、任意文字系统的文本转成虚构音节，文档写没有语言名单。CHANGELOG 写同一个词在该方言里听起来总是一样。`emotion` 在 CHANGELOG 里改变 pace、pitch 与 range；voices.md 的情绪表还改变 breath 与 rough。疑问句上扬。每次渲染为文本的每个字符记起止，写在 `resolved.json`，导出时在每个文件旁写 `<file>.timing.json`，供对话框随声音显示文字。3. `blips` 把同一句台词做成每字符一个短音，并使用同一套计时。声音可以带该声音的 `bank`，CHANGELOG 写最多 64 个音节、每个变体一个。`references/voices.md` 写 `count` at most 64。导出列出游戏播放所需的 pace 与停顿。指南里的播放示例是 GDScript（Godot 4）、C#（该文件标明 Godot 4 .NET）和 JavaScript（网页）。`call` 是生物的 idle murmur、alert、attack、hurt cry 或 death。4. 试听页把台词放在对话框里，按计时表随片段播放逐字显示；bank 的卡片可以播放当场输入的任意一行。5. `validate` 在找到 music-production 的表时，于任何渲染之前对照一层上的 Surge XT 效果；某个效果、控件或取值会被录音拒绝时先点名，找不到表时也会说明。会中止一层渲染的问题（库、包或录音不在，录音需要的 FFmpeg 不在，乐器没有配置，多段录音的许可不能放进同一文件）在建立目录之前停止，以便同一名字可以再用；更晚才停下的渲染会留下目录，并提示渲染到新目录。Release 写 Projects made with 0.4.0 render the same。CHANGELOG 同版还有几项不作为采用理由：`sfxkit` 增加 `voice`、`blips`、`call`、`bank`；`samples` 在包不在库中时点名 `--library`；导入库目录时放入 `.gdignore`；未给 `--config` 时，`render`、`banks` 与 `doctor` 从 `MUSIC_SKILL_CONFIG` 读取 music-production 的配置。安装以 README 的 Install 节为准：Codex 是 `codex plugin marketplace add owoevan-dev/sfx-skill` 再 `codex plugin add sfx-skill@sfx-skill`；其他 agent 是 `npx skills add owoevan-dev/sfx-skill`，或复制 `skills/sound-effects`。同一 README 的 Quick start 把 Codex 和其他 agent 写成一句 `npx skills add owoevan-dev/sfx-skill`。Release 的更新说明对 Claude Code 写 `claude plugin marketplace update sfx-skill` 与 `claude plugin update sfx-skill@sfx-skill`，对 Codex 和其他 agent 写再跑一次 `npx skills add owoevan-dev/sfx-skill`。三处原文都记下，不并成一条。官方导出目标在 `references/export.md` 与 SKILL.md 的 export 命令中为 Godot、Unity、Unreal、Roblox、网页和 `generic`。README 的 How it works 导出句只列 Godot、Unity、Unreal、Roblox 和网页，该句没有写 `generic`。已核来源（README、SKILL.md、export.md、voices.md、CHANGELOG）没有点名 Cocos Creator，也没有点名微信、TapTap 等小游戏导出目标或导入设置，本条不得记成兼容 Cocos。标准音频文件能否按项目需要导入 Creator，待确认。未在本用户项目试用。
- 发布/更新日：git tag `v0.5.0` 是轻量标签。`git/ref/tags/v0.5.0` 的 object type 为 commit，SHA 为 `f447df84f36b4fa0bc022bad9c4cae4265d2f0a0`。该提交说明为 “Character voices that talk without words for 0.5.0”，`committer.date` 为 2026-12-11T19:22:34Z（Asia/Shanghai 为 2026-12-12 03:22）。GitHub Release `sfx-skill 0.5.0` 的 `published_at` 为 2026-12-11T19:56:12Z（Asia/Shanghai 为 2026-12-12 03:56），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `f447df84f36b4fa0bc022bad9c4cae4265d2f0a0`，`assets` 长度为 0。tag 上 `.claude-plugin/plugin.json` 的 version 为 0.5.0。2026-12-14 的 Tags API（`per_page=20`）最新为 `v0.5.0`，其下有 `v0.4.0`、`v0.3.0`、`v0.2.0`。默认分支近期提交的第一条就是该 tag 的提交。仓库 API 的 `pushed_at` 为 2026-12-11T19:56:12Z，与该 Release 的 `published_at` 相同。本条以 GitHub Release v0.5.0 为准。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-14 打开为 HTTP 200。除仓库首页、Release 页、仓库 API、Tags API 与 Releases API 外，源码与文档链接都指向 tag `v0.5.0`。
- 核实日（Asia/Shanghai）：2026-12-14
- 引擎版本与平台：已核文档未点名 Cocos Creator，也未点名微信、TapTap 等小游戏目标。`references/export.md` 的导出目标为 Godot、Unity、Unreal、Roblox、网页和 `generic`。README 的导出概述句列出前五个，没有在该句写 `generic`。运行环境是开发者本机。需要 Python 3.10 以上和 NumPy。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.5.0 的 LICENSE 为 MIT License（Copyright (c) 2026 sfx-skill contributors）。plugin.json 的 license 为 MIT。第三方条款见 THIRD_PARTY_NOTICES.md。可选录音来自 FSD50K 中作者在 Freesound 上声明为 CC0 的条目；该说明写数据集整体为 CC BY 4.0，本项目文档写只选用其中的 CC0 录音。可选 Surge XT 与 Surge XT Effects（及 pedalboard）在该说明中为 GPL-3.0-or-later 与 GPL-3.0；说明写 Surge 的 FAQ 称用它做出的声音归使用者。这些录音和 Surge 不在本仓库内捆绑。同一说明的 Data 节另写：`babble.py` 含 Unicode 15.1 字符库数据，许可为 Unicode License v3；`voice.py` 的元音目标来自 Hillenbrand 等人 1995 年测量的描述统计，经 Santiago Barreda 的副本、在 Jim Hillenbrand 许可下以 MIT 提供。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。
  2. Python 3.10 以上，以及 NumPy（文档写在仓库目录执行 `python -m pip install -r skills/sound-effects/requirements.txt`；已安装的 skill 目录内也有 `requirements.txt`，`doctor` 会打印命令）。
  3. README Install 节：Codex 为 `codex plugin marketplace add owoevan-dev/sfx-skill` 再 `codex plugin add sfx-skill@sfx-skill`。其他 agent 为 `npx skills add owoevan-dev/sfx-skill`，或把 `skills/sound-effects` 复制到该 agent 的 skills 文件夹。Quick start 另写 Codex 和其他 agent 都用 `npx skills add owoevan-dev/sfx-skill`。Release 的更新说明对 Codex 和其他 agent 写再跑一次该 `npx` 命令。
  4. 可选：PATH 上的 FFmpeg，用于导出或导入 Ogg、MP3、FLAC。
  5. 可选录音库：仅在用户同意后下载；README 写来源是本项目的 Release 或数据集在 Zenodo 的记录，每个文件比对公开校验码。文档写渲染离线，不会把数据发送出去。Release 写录音包仍在 0.1.3 release，本版没有新的录音要下载。
  6. 可选：已安装的 music-skill（music-production），以及由它的安装带入的 Surge XT。未安装时仍可用合成音色。配套 music-skill 已另条记录，本条不重复归档。
  7. skill 在开发者本机运行自己的 Python 脚本和已安装的 FFmpeg。不要把这一点写成已在本用户环境验证。

### 本条来源链接

- 仓库（github.com/owoevan-dev）：<https://github.com/owoevan-dev/sfx-skill>（2026-12-14 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/owoevan-dev/sfx-skill>（2026-12-14 打开为 HTTP 200；`default_branch` main，`license.spdx_id` MIT，`pushed_at` 2026-12-11T19:56:12Z）
- Release v0.5.0（github.com/owoevan-dev）：<https://github.com/owoevan-dev/sfx-skill/releases/tag/v0.5.0>（2026-12-14 打开为 HTTP 200）
- Releases API v0.5.0（api.github.com）：<https://api.github.com/repos/owoevan-dev/sfx-skill/releases/tags/v0.5.0>（2026-12-14 打开为 HTTP 200；`name` sfx-skill 0.5.0，`published_at` 2026-12-11T19:56:12Z，`prerelease` false，`draft` false，`target_commitish` 为 commit `f447df84f36b4fa0bc022bad9c4cae4265d2f0a0`，`assets` 长度为 0）
- Tags API（api.github.com）：<https://api.github.com/repos/owoevan-dev/sfx-skill/tags?per_page=20>（2026-12-14 打开为 HTTP 200；最新为 `v0.5.0`，SHA `f447df84f36b4fa0bc022bad9c4cae4265d2f0a0`）
- git ref v0.5.0（api.github.com）：<https://api.github.com/repos/owoevan-dev/sfx-skill/git/ref/tags/v0.5.0>（2026-12-14 打开为 HTTP 200；object type 为 commit，SHA `f447df84f36b4fa0bc022bad9c4cae4265d2f0a0`）
- commit v0.5.0（api.github.com）：<https://api.github.com/repos/owoevan-dev/sfx-skill/commits/f447df84f36b4fa0bc022bad9c4cae4265d2f0a0>（2026-12-14 打开为 HTTP 200；说明 “Character voices that talk without words for 0.5.0”，`committer.date` 2026-12-11T19:22:34Z）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/owoevan-dev/sfx-skill/commits?sha=main&per_page=3>（2026-12-14 打开为 HTTP 200；第一条即 tag v0.5.0 的提交）
- CHANGELOG（tag v0.5.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.5.0/CHANGELOG.md>（2026-12-14 打开为 HTTP 200）
- README（tag v0.5.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.5.0/README.md>（2026-12-14 打开为 HTTP 200）
- README 简体中文（tag v0.5.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.5.0/README.zh-CN.md>（2026-12-14 打开为 HTTP 200）
- LICENSE（tag v0.5.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.5.0/LICENSE>（2026-12-14 打开为 HTTP 200，MIT License）
- SKILL.md（tag v0.5.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.5.0/skills/sound-effects/SKILL.md>（2026-12-14 打开为 HTTP 200）
- plugin.json（tag v0.5.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.5.0/.claude-plugin/plugin.json>（2026-12-14 打开为 HTTP 200，version 0.5.0，license MIT）
- voices.md（tag v0.5.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.5.0/skills/sound-effects/references/voices.md>（2026-12-14 打开为 HTTP 200）
- 导出说明（tag v0.5.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.5.0/skills/sound-effects/references/export.md>（2026-12-14 打开为 HTTP 200）
- 第三方说明（tag v0.5.0 raw）：<https://raw.githubusercontent.com/owoevan-dev/sfx-skill/v0.5.0/THIRD_PARTY_NOTICES.md>（2026-12-14 打开为 HTTP 200）

## 2026-12-15 新增

本轮 1 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档里的原句，本仓库不安装、不执行 `npx skills`，不安装 Playwright，也不克隆第三方仓库。

### awesome-gamedev-agent-skills v3.0.1

- 资源：awesome-gamedev-agent-skills v3.0.1（仓库 gamedev-skills/awesome-gamedev-agent-skills）。同一条注明 v3.0.0，不另开条目。
- 类型：开源 Agent Skills 技能包（含 router 与学科/引擎/类型/工作流技能），不是基础查阅文档，也不是 Cocos 官方或 Codex 官方产品
- 评估：文档核对
- 采用结论：这是已记录的 awesome-gamedev-agent-skills v2.0.0 的实质更新，不是新项目。本条不改写 2026-11-18 的 v2.0.0 记录。同一窗口的 v3.0.0 并入本条。适用阶段是开发测试、手感调参、音效检查和美术一致性。实际解决的问题只写下面 1 至 4 项已打开的技能正文，第 5 项只注明 v3.0.1 的安装方式变化。CHANGELOG 的 `[3.0.0] — Game Loop` 写 “Make a game from a prompt”：告诉编程代理想玩什么，Game Loop 可以选引擎、做出游戏、试操作，再用每次 playtest 决定下一步。README 写 Game Loop is new in 3.0，可以从一个粗略想法选引擎、做出可玩版本，并经 playtest 打磨；已有项目则保持其引擎和版本。这是发布说明里的项目定位。本条不把它作为采用理由，不摘录其中的玩法提示，也不提供玩法建议。README “How we checked skill selection” 写的 410 次请求和选择比例，以及各技能 Version notes 的 Last verified，都是作者陈述，不是本仓库实测。热度不记成价值。1. 新增 `web-game-playtest`。tag v2.0.0 的同路径在 2026-12-15 打开为 HTTP 404。tag v3.0.0 与 tag v3.0.1 上该 `SKILL.md` 的 git blob SHA 同为 `83f5837bb4b42ab1e2b10bd1fb0837962dc5baa1`。正文写在运行中的构建里证明一条短玩家路径。先确定可观察的 before → input → after，包含一条失败或替代路径，再在同一标签页重启，并检查一次动作仍然只计一次；同一段写，在聚焦的按钮上按住激活键时，原生按键重复可能产生多次点击。检查整个视口：控件挡住玩家、空白渲染器、文字裁切、布局跳动。短笔记本的例子是 1024 × 600，手机检查两种朝向，并写触摸模拟不能测量手机 GPU 速度。读取页面异常、控制台错误、失败请求和 HTTP 失败。状态变化须与截图一致。可保存 plan、截图、可选无声 WebM（`--video`）和 `report.json`；可用保存的 `plan.json` 在新目录重放。CHANGELOG 的 Added 句还写保存 errors，并把报告给 Game Loop。Version notes 写 Last verified 2026-12-14 with Node.js 24 and Playwright 1.66。运行器需要 Node 22+、`playwright` 或 `@playwright/test` 之一，以及该包的 Chromium，或已安装的 Chrome 或 Edge。2. `game-feel` 相对 tag v2.0.0 重写了工作流。两个 3.0 tag 的 blob SHA 同为 `a2bffff20e9f7d3d62bd48615b5af199d2b07c3a`。工作流写：效果关闭时先试交互；一次只试一处改动；效果仍在进行时重复该动作，然后切换场景，检查 time scale、相机和精灵回到原值，并试冻结期间的迟到输入在恢复后是否登记；静音，以及减少震动、闪烁和运动时，结果仍可读。顿帧一节写使用一个速度所有者。独立示例把最慢速度保持到最后的截止时间，退出时恢复之前的速度。Gotchas 写共享一个截止时间，并恢复第一次顿帧之前正处于生效中的速度。示例标明 Godot 4.7–4.8 与 Unity 6.3。description 自称 engine-neutral。本条不把这句写成兼容 Cocos。Version notes 写 Godot 示例于 2026-12-14 在 4.7.2 与 4.8 上做了 headless 测试，Unity 代码需要项目检查。这是作者陈述。3. `audio-design` 在测量步骤后新增小型浏览器游戏检查。两个 3.0 tag 的 blob SHA 同为 `2c1671f011ae42ed38decae740abfda294e6f5d5`。原文写经真实输入触发第一个声音，检查挂起的 `AudioContext`、切换标签后没有声音，以及重启后重复播放。测试用 AnalyserNode 接在 master gain 之后，在重复提示音期间采样，用来检查数字信号通路，并写明这不能判断混音在手机上听起来如何。避免再接一条到扬声器的连接。description 写 Engine-neutral，并点名 Godot、Unity 与 FMOD/Wwise 的对照。模式示例仍是 Godot 4.7 GDScript，并写 Unity 6.3 LTS 与中间件对照跟在每条之后。Version notes 的 Last verified 为 2026-11-30。4. `create-game-assets` 在核心流程开头新增按媒介缩放的一段。两个 3.0 tag 的 blob SHA 同为 `57eedb126975166737c33db4307b7163c05dfc33`。原文写在目标尺寸上看真实游玩，检查动画包围盒、焦点、触控目标，以及运动中两个重要物体是否仍可区分。旋转的地标可能改变指针下 SVG 元素的包围盒，点击区域要在整段动画中保持稳定。矢量路径和生成几何跳过栅格工具。Version notes 的 Last verified 为 2026-11-30。5. v3.0.1 的 CHANGELOG 只增加 `[3.0.1] — One project download`：快速开始为当前项目安装完整技能库和 router；单一项目下载包含同一套技能，给读取项目文件夹的应用。上面四份 `SKILL.md` 的 blob 在 v3.0.0 与 v3.0.1 上相同。安装原文见依赖与权限，不另开条目。目录以 CHANGELOG 为准：catalog now has 82 skills plus the router。README 写 82 skills across 12 engines；仓库布局写 `skills/` 为 82 specialized skills，`router/` 为 master router。README 引擎分组是 Godot、Unity、Unreal、Ebitengine、Web engines（Phaser、PixiJS、three.js）和 Other engines（Bevy、pygame、LÖVE、Defold、Roblox）。已打开的 README 与 `docs/VERSION-SUPPORT.md` 没有点名 Cocos 或 Cocos Creator。
- 发布/更新日：本条以 git tag / GitHub Release `v3.0.1` 为准，并在同一条记下 `v3.0.0`。两个 tag 的 `git/ref` object type 都是 commit。`v3.0.1` 的 SHA 为 `3c9662a0a9b2a20ca064035571e51d5fc990e569`，提交说明为 “Simplify installation with one command and one project download (#91)”，`committer.date` 为 2026-12-14T20:03:46Z（Asia/Shanghai 为 2026-12-15 04:03:46）。Release API 的 `name` 为 Awesome GameDev 3.0.1 — Meet Game Loop，`published_at` 为 2026-12-14T20:06:26Z（Asia/Shanghai 为 2026-12-15 04:06:26），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `3c9662a0a9b2a20ca064035571e51d5fc990e569`，`assets` 长度为 1，名称 `gamedev-skills.zip`，size 为 1782935。`v3.0.0` 的 SHA 为 `407d4b2a92df62e9889654669cf273b309ed979f`，提交说明为 “Prepare Awesome GameDev 3.0 release notes and three-game cover (#89)”，`committer.date` 为 2026-12-14T16:42:22Z（Asia/Shanghai 为 2026-12-15 00:42:22）。该提交只改 `CHANGELOG.md`、`README.md` 和三张封面图。Release API 的 `name` 为 Awesome GameDev 3.0 — Game Loop，`published_at` 为 2026-12-14T16:42:52Z（Asia/Shanghai 为 2026-12-15 00:42:52），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `407d4b2a92df62e9889654669cf273b309ed979f`，`assets` 长度为 7：`game-loop.zip`、`game-starter-plugin.zip`、`game-visuals.zip`、`my-game-claude-code.zip`、`my-game-codex.zip`、`SHA256SUMS.txt`、`web-game-playtest.zip`。2026-12-15 打开的 Release v3.0.0 正文已经指向 v3.0.1 的项目 ZIP，并把安装命令写成带 `-y` 的整库命令；tag v3.0.0 上的 README 与 `docs/INSTALLATION.md` 仍写分开的 Codex / Claude Code starter zip。本条同时记下这两处原文，不把发布页后改的正文说成 tag 文件。2026-12-15 的 Tags API（`per_page=20`）顺序为 `v3.0.1`、`v3.0.0`、`v2.0.0`、`v1.1.0`、`v1.0.0`。仓库 API 的 `default_branch` 为 `main`，`pushed_at` 为 2026-12-14T20:12:57Z（Asia/Shanghai 为 2026-12-15 04:12:57）。默认分支在 tag v3.0.1 之后还有未打 tag 的提交 `badbc5682364`（说明 “Refresh the README cover for desktop and mobile (#90)”，`committer.date` 2026-12-14T20:12:57Z）。Release v3.0.1 正文里的封面图 URL 使用该后续提交。本条不把该提交记成 v3.0.1 的 tag，也不归档它的 README。
- 来源链接：见下方本条来源链接。除标明 HTTP 404 的 tag v2.0.0 playtest 路径外，下列链接均在 2026-12-15 打开为 HTTP 200。技能、CHANGELOG、README、安装文档、版本表和 LICENSE 的 raw 链接按各条目所写的 tag。比较用的 v2.0.0 与 v3.0.0 文件也在当天打开。
- 核实日（Asia/Shanghai）：2026-12-15
- 适用阶段：开发测试、手感调参、音效检查、美术一致性。Game Loop 从提示生成整款游戏的流程不作为本条采用理由。
- 引擎版本与平台：`docs/VERSION-SUPPORT.md`（tag v3.0.1）文首写 Checked 2026-12-14。表内新项目基线为 Godot 4.8、Godot 4.8 + .NET 10、Unity 6.3 LTS / 6000.3（6000.3.30f1，released 2026-12-03）、Unreal Engine 5.9、Ebitengine v2.10.7 / Go 1.25+、Phaser 4.3（4.3.0）、PixiJS 8.23（8.23.0）、three.js r187（npm 0.187.0）、Bevy 0.20（0.20.1）/ Rust 1.97.1+、pygame-ce 2.5.8、LÖVE 11.5、Defold 1.14.2、Roblox（Creator Hub review 2026-11-30，Luau 0.750）。同一表的 Roblox 工具行还有 Rojo 7.7.1、selene 0.33.0、luau-lsp 1.71.0、Lune 0.11.2。表中没有 Cocos / Cocos Creator。这里的 Creator Hub 是 Roblox 文档链接，不是 Cocos Creator。同一文件写现有项目保持已声明的引擎版本和 lockfile，除非用户要求迁移。本库的 Cocos Creator 版本与目标平台仍待确认。本条不写成兼容 Cocos，也不把 Godot、Unity、Phaser 或通用 Web 技能当作 Cocos 实现。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v3.0.1 的 LICENSE 为 Apache License Version 2.0。README 的 License 节写 Apache-2.0，并指向 `NOTICE`。仓库 API 的 `license.spdx_id` 为 Apache-2.0。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不下载后执行、不克隆）：
  1. 不要写成已在本用户环境执行。不要运行 `npx skills add`，不要安装 Playwright 或 `@playwright/test`，不要解压发布包，也不要执行其中的脚本。
  2. tag v3.0.1 的 `docs/INSTALLATION.md` 写 skills CLI 需要 Node.js 22.20 or later。Make a game 的命令是 `npx skills add gamedev-skills/awesome-gamedev-agent-skills -y`。同一节写安装器检测编程代理，并把 82 skills and the router 加到当前项目。省略 `-y` 可以逐个选择技能，或在替换同名文件前查看更新。
  3. 无终端的新项目：文档给的下载地址是 <https://gamedev-skills.github.io/awesome-gamedev-agent-skills/downloads/gamedev-skills.zip>。解压后在编程代理中打开 **My Game**，保留隐藏文件夹。文档写该文件夹适用于读取 `.agents/skills/` 或 `.claude/skills/` 的应用。2026-12-15 该地址打开为 HTTP 200，`Content-Length` 为 1782935，`Content-Type` 为 `application/x-zip-compressed`。未解压。
  4. Release v3.0.1 的资产下载地址是 <https://github.com/gamedev-skills/awesome-gamedev-agent-skills/releases/download/v3.0.1/gamedev-skills.zip>。2026-12-15 打开为 HTTP 200。Release API 的 size 同为 1782935。Release 正文也指向这个地址。与第 3 点的站点地址大小相同。未解压，未比对文件哈希，不把两处写成已证明字节相同。
  5. Codex：同一安装文档的 “Gemini CLI & Codex CLI (shared location)” 写两者都读 `.agents/skills/`，一份副本同时服务两边。该节命令是 `npx skills add gamedev-skills/awesome-gamedev-agent-skills -a gemini-cli`，注释为 `or: -a codex`。Codex CLI 用 `/skills` 列出，或提及 `$godot-tilemap`。这只是转录。
  6. tag v3.0.0 的 README 快速开始仍是分开下载 `my-game-codex.zip` 与 `my-game-claude-code.zip`，完整库命令不带 `-y`，另有 `npx skills add gamedev-skills/awesome-gamedev-agent-skills --skill game-loop game-visuals web-game-playtest -a codex -a claude-code -y`。tag v3.0.0 的 `docs/INSTALLATION.md` 同样写这两个 starter zip，以及 `npx skills add gamedev-skills/awesome-gamedev-agent-skills --skill game-loop game-visuals web-game-playtest -a codex -y`。这些文件与上面第 2、3 点的 v3.0.1 原文不同。2026-12-15 的 Release v3.0.0 API 正文则已经写成 `npx skills add gamedev-skills/awesome-gamedev-agent-skills -y`，并让无终端读者下载 v3.0.1 的项目 ZIP。
  7. `web-game-playtest` 写从已安装 `playwright` 或 `@playwright/test` 的受信任目录运行该技能的 `scripts/playtest.mjs`，并写把测试依赖留在游戏生产包之外。离线模式和服务器模式都写明不是沙箱。本条未运行该脚本。
  8. CHANGELOG 的 Install docs 句写到 Codex skill-listing budget。本轮打开的 tag v3.0.0 与 tag v3.0.1 `docs/INSTALLATION.md` 没有这句。未打开站点上的 install pages，不把未打开页面的句子写成已核对。

### 本条来源链接

- 仓库（github.com/gamedev-skills）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills>（2026-12-15 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills>（2026-12-15 打开为 HTTP 200；`default_branch` main，`license.spdx_id` Apache-2.0，`pushed_at` 2026-12-14T20:12:57Z）
- Release v3.0.1（github.com/gamedev-skills）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/releases/tag/v3.0.1>（2026-12-15 打开为 HTTP 200）
- Release v3.0.0（github.com/gamedev-skills）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/releases/tag/v3.0.0>（2026-12-15 打开为 HTTP 200）
- Releases API v3.0.1（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/releases/tags/v3.0.1>（2026-12-15 打开为 HTTP 200；`name` Awesome GameDev 3.0.1 — Meet Game Loop，`published_at` 2026-12-14T20:06:26Z，`prerelease` false，`draft` false，`target_commitish` `3c9662a0a9b2a20ca064035571e51d5fc990e569`，`assets` 长度为 1）
- Releases API v3.0.0（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/releases/tags/v3.0.0>（2026-12-15 打开为 HTTP 200；`name` Awesome GameDev 3.0 — Game Loop，`published_at` 2026-12-14T16:42:52Z，`prerelease` false，`draft` false，`target_commitish` `407d4b2a92df62e9889654669cf273b309ed979f`，`assets` 长度为 7。本条不另开该版本条目）
- Tags API（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/tags?per_page=20>（2026-12-15 打开为 HTTP 200；返回 `v3.0.1`、`v3.0.0`、`v2.0.0`、`v1.1.0`、`v1.0.0`）
- git ref v3.0.1（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/git/ref/tags/v3.0.1>（2026-12-15 打开为 HTTP 200；object type 为 commit，SHA `3c9662a0a9b2a20ca064035571e51d5fc990e569`）
- git ref v3.0.0（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/git/ref/tags/v3.0.0>（2026-12-15 打开为 HTTP 200；object type 为 commit，SHA `407d4b2a92df62e9889654669cf273b309ed979f`）
- commit v3.0.1（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/commits/3c9662a0a9b2a20ca064035571e51d5fc990e569>（2026-12-15 打开为 HTTP 200；说明 “Simplify installation with one command and one project download (#91)”，`committer.date` 2026-12-14T20:03:46Z）
- commit v3.0.0（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/commits/407d4b2a92df62e9889654669cf273b309ed979f>（2026-12-15 打开为 HTTP 200；说明 “Prepare Awesome GameDev 3.0 release notes and three-game cover (#89)”，`committer.date` 2026-12-14T16:42:22Z）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/commits?sha=main&per_page=5>（2026-12-15 打开为 HTTP 200；最新为 `badbc5682364`，“Refresh the README cover for desktop and mobile (#90)”，晚于 tag v3.0.1。本条不归档该提交）
- CHANGELOG（tag v3.0.1 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.0.1/CHANGELOG.md>（2026-12-15 打开为 HTTP 200；顶部为 `## [3.0.1] — One project download`，其下有 `## [3.0.0] — Game Loop`）
- README（tag v3.0.1 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.0.1/README.md>（2026-12-15 打开为 HTTP 200）
- INSTALLATION（tag v3.0.1 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.0.1/docs/INSTALLATION.md>（2026-12-15 打开为 HTTP 200）
- VERSION-SUPPORT（tag v3.0.1 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.0.1/docs/VERSION-SUPPORT.md>（2026-12-15 打开为 HTTP 200；文首 Checked 2026-12-14）
- LICENSE（tag v3.0.1 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.0.1/LICENSE>（2026-12-15 打开为 HTTP 200，Apache License Version 2.0）
- CHANGELOG（tag v3.0.1 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.0.1/CHANGELOG.md>（2026-12-15 打开为 HTTP 200）
- README（tag v3.0.1 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.0.1/README.md>（2026-12-15 打开为 HTTP 200）
- INSTALLATION（tag v3.0.1 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.0.1/docs/INSTALLATION.md>（2026-12-15 打开为 HTTP 200）
- VERSION-SUPPORT（tag v3.0.1 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.0.1/docs/VERSION-SUPPORT.md>（2026-12-15 打开为 HTTP 200）
- LICENSE（tag v3.0.1 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.0.1/LICENSE>（2026-12-15 打开为 HTTP 200）
- web-game-playtest（tag v3.0.1 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.0.1/skills/web-engines/web-game-playtest/SKILL.md>（2026-12-15 打开为 HTTP 200）
- web-game-playtest（tag v3.0.1 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.0.1/skills/web-engines/web-game-playtest/SKILL.md>（2026-12-15 打开为 HTTP 200）
- game-feel（tag v3.0.1 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.0.1/skills/disciplines/game-feel/SKILL.md>（2026-12-15 打开为 HTTP 200）
- game-feel（tag v3.0.1 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.0.1/skills/disciplines/game-feel/SKILL.md>（2026-12-15 打开为 HTTP 200）
- audio-design（tag v3.0.1 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.0.1/skills/disciplines/audio-design/SKILL.md>（2026-12-15 打开为 HTTP 200）
- audio-design（tag v3.0.1 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.0.1/skills/disciplines/audio-design/SKILL.md>（2026-12-15 打开为 HTTP 200）
- create-game-assets（tag v3.0.1 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.0.1/skills/disciplines/create-game-assets/SKILL.md>（2026-12-15 打开为 HTTP 200）
- create-game-assets（tag v3.0.1 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.0.1/skills/disciplines/create-game-assets/SKILL.md>（2026-12-15 打开为 HTTP 200）
- game-feel（tag v2.0.0 raw，对照）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v2.0.0/skills/disciplines/game-feel/SKILL.md>（2026-12-15 打开为 HTTP 200）
- audio-design（tag v2.0.0 raw，对照）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v2.0.0/skills/disciplines/audio-design/SKILL.md>（2026-12-15 打开为 HTTP 200）
- create-game-assets（tag v2.0.0 raw，对照）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v2.0.0/skills/disciplines/create-game-assets/SKILL.md>（2026-12-15 打开为 HTTP 200）
- web-game-playtest（tag v2.0.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v2.0.0/skills/web-engines/web-game-playtest/SKILL.md>（2026-12-15 打开为 HTTP 404。该路径在 v2.0.0 不存在）
- CHANGELOG（tag v3.0.0 raw，对照安装差异）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.0.0/CHANGELOG.md>（2026-12-15 打开为 HTTP 200）
- README（tag v3.0.0 raw，对照安装差异）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.0.0/README.md>（2026-12-15 打开为 HTTP 200）
- INSTALLATION（tag v3.0.0 raw，对照安装差异）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.0.0/docs/INSTALLATION.md>（2026-12-15 打开为 HTTP 200）
- contents API，web-game-playtest，ref v3.0.1：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/contents/skills/web-engines/web-game-playtest/SKILL.md?ref=v3.0.1>（2026-12-15 打开为 HTTP 200；blob SHA `83f5837bb4b42ab1e2b10bd1fb0837962dc5baa1`）
- contents API，web-game-playtest，ref v3.0.0：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/contents/skills/web-engines/web-game-playtest/SKILL.md?ref=v3.0.0>（2026-12-15 打开为 HTTP 200；blob SHA 与 v3.0.1 相同）
- contents API，game-feel，ref v3.0.1：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/contents/skills/disciplines/game-feel/SKILL.md?ref=v3.0.1>（2026-12-15 打开为 HTTP 200；blob SHA `a2bffff20e9f7d3d62bd48615b5af199d2b07c3a`）
- contents API，game-feel，ref v3.0.0：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/contents/skills/disciplines/game-feel/SKILL.md?ref=v3.0.0>（2026-12-15 打开为 HTTP 200；blob SHA 与 v3.0.1 相同）
- contents API，audio-design，ref v3.0.1：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/contents/skills/disciplines/audio-design/SKILL.md?ref=v3.0.1>（2026-12-15 打开为 HTTP 200；blob SHA `2c1671f011ae42ed38decae740abfda294e6f5d5`）
- contents API，audio-design，ref v3.0.0：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/contents/skills/disciplines/audio-design/SKILL.md?ref=v3.0.0>（2026-12-15 打开为 HTTP 200；blob SHA 与 v3.0.1 相同）
- contents API，create-game-assets，ref v3.0.1：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/contents/skills/disciplines/create-game-assets/SKILL.md?ref=v3.0.1>（2026-12-15 打开为 HTTP 200；blob SHA `57eedb126975166737c33db4307b7163c05dfc33`）
- contents API，create-game-assets，ref v3.0.0：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/contents/skills/disciplines/create-game-assets/SKILL.md?ref=v3.0.0>（2026-12-15 打开为 HTTP 200；blob SHA 与 v3.0.1 相同）
- 项目下载 ZIP（gamedev-skills.github.io，INSTALLATION 所写地址）：<https://gamedev-skills.github.io/awesome-gamedev-agent-skills/downloads/gamedev-skills.zip>（2026-12-15 打开为 HTTP 200；`Content-Length` 1782935。未解压）
- Release 资产 ZIP（github.com/gamedev-skills）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/releases/download/v3.0.1/gamedev-skills.zip>（2026-12-15 打开为 HTTP 200。未解压）

## 2026-12-16 新增

本轮 3 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档里的原句。本仓库不安装、不执行第三方程序，不克隆第三方仓库。npm 包只从 registry 下载 tarball 后只读查看；发行包资产只核了 HTTP 状态，没有执行。

### Cocos Creator MCP Kit v0.5.0

- 资源：Cocos Creator MCP Kit v0.5.0（仓库 iceiko/cocos-creator-mcp-kit）。同一条注明 v0.1.0、v0.2.0、v0.3.0、v0.3.1、v0.3.2、v0.3.3、v0.4.0，不另开条目。
- 类型：社区 Cocos Creator MCP 服务与 Agent Skill，不是基础查阅文档，也不是 Cocos 官方或 Codex 官方产品
- 评估：文档核对
- 采用结论：仓库属 iceiko，不是 cocos 组织。tag v0.5.0 的 README 写 Independent community project。本条不写成 Cocos 官方工具。采用理由只写已打开的 tag v0.5.0 文档，服务于画风/美术一致性核对与开发测试。未在本用户项目试用。未安装。1. 内置 skill 在 README 中的名称是 Cocos Asset Impact。`skills/cocos-asset-impact/SKILL.md` 的 frontmatter `name` 为 `cocos-asset-impact`，description 写 Trace Cocos Creator assets and SpriteFrames to saved scenes, Prefabs and component fields，并写 Compare images changed in Git, find stale UUIDs and draft a retest checklist。README 写：重新生成的 `.meta` 可以让 Prefab 仍留着旧 SpriteFrame，即使新 UUID 的匹配数为 0（zero matches）。对照 Git 工作区与 `HEAD` 可得到 retest checklist。示例命令是 `node skills/cocos-asset-impact/scripts/trace.cjs --project "D:/Games/My Project" --base HEAD`。这是换图后的回归清单范围，不是玩法建议。2. `docs/workflows.md` 文首导航是 11 个锚点：Project、Compile、Scene、Assets、UI、Text、Animation、Spine、Preview、Capture、Verify。11 个二级标题原文依次是：Get to know a project · 初识工程；Trace a compilation error · 定位编译问题；Locate a node in a linked Prefab · 定位场景里的 Prefab 节点；Trace asset dependencies and users · 查依赖和引用；Check layout and touch targets · 检查布局和触控区；Find copy across scenes · 跨场景查文案；Inspect an animation clip · 检查动画片段；Check a Spine binding · 核对 Spine 绑定；Run both preview modes · 浏览器和编辑器预览；Capture a UI issue · 截图复查界面；Review, save and read back · 试跑、保存、回读和复原。动画节下另有三级标题 Create and sample a camera pan · 创建并采样相机动画。预览节下另有 Browser · 浏览器与 Game panel · 编辑器 Game 面板。记录以这些标题为准。README 面向 Codex、Claude Code、Cursor 开发 Cocos Creator 游戏。本地 MCP 服务支持 Creator 3.8.8 工程与 Node.js 22+，可以写文件，并写 Start with a read-only request in a trusted project copy。Codex 接入命令原文是 `npx --yes --ignore-scripts https://github.com/iceiko/cocos-creator-mcp-kit/releases/download/v0.5.0/kit.tgz connect --client codex --apply`。README 写该命令运行 GitHub release，安装到 `~/.cocos-creator-mcp-kit/`，并在缺失时创建工程配置。同一节写：该命令分别在 `.codex/config.toml`、`.mcp.json` 或 `.cursor/mcp.json` 建立 `cocos` 条目；已有不同配置返回 `conflict`。SECURITY.md 写 `connect --apply` 安装到 `~/.cocos-creator-mcp-kit/`，并在缺失时创建所选客户端的工程配置。本条不执行该命令。
- 发布/更新日：本条以 GitHub Release `v0.5.0` 为准。Release API 的 `name` 为 `v0.5.0 · Connect your Cocos project in one command · 一条命令接入编程助手`，`published_at` 为 2026-12-16T01:12:32Z（Asia/Shanghai 为 2026-12-16 09:12:32），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`。`/releases/latest` 的 `tag_name` 为 v0.5.0。资产 6 个：`cocos-creator-mcp-kit-0.5.0.zip`、`cocos-creator-mcp-kit-0.5.0.zip.sha256`、`cocos-creator-mcp-kit.mcpb`、`cocos-creator-mcp-kit.mcpb.sha256`、`kit.tgz`、`kit.tgz.sha256`。这 6 个下载地址在 2026-12-16 的 HEAD 均为 HTTP 200。未解压，未执行。git tag `v0.5.0` 是轻量标签，object type 为 commit，SHA 为 `9ac33b631defc2cf2ff68c57cf1f01895574d1ee`。该提交说明为 “feat: 在 Creator 工程里用一条命令接入编程助手”，`committer.date` 为 2026-12-16T01:09:00Z（Asia/Shanghai 为 2026-12-16 09:09:00）。仓库 API 的 `created_at` 为 2026-12-15T16:31:25Z（Asia/Shanghai 为 2026-12-16 00:31:25），`license.spdx_id` 为 MIT，`pushed_at` 为 2026-12-16T01:38:58Z。默认分支在该 tag 之后还有未打 tag 的提交 `d188d808c731`（“docs: 补充 v0.5.0 发行包校验值并区分两种接入方式”，`committer.date` 2026-12-16T01:14:15Z）和 `506b0b273921`（“docs: 从接入命令直达编辑器桥并核对 Creator 就绪状态”，`committer.date` 2026-12-16T01:38:47Z）。本条不归档这两个提交，文档以 tag v0.5.0 为准。同一窗口不另开条目。releases.atom 没有 `published` 元素，各条目的 `updated` 为：v0.5.0 标题同 Release `name`，`updated` 2026-12-16T01:12:32Z（与 `published_at` 相同）；v0.4.0 标题 `v0.4.0 · Review changed sprites and find stale UUIDs · 换图回归与旧引用定位`，`updated` 2026-12-16T00:16:25Z（与 `published_at` 相同）；v0.3.3 标题 `v0.3.3 · Check your Cocos project and trace assets with Node.js alone`，`updated` 2026-12-15T23:22:57Z（与 `published_at` 相同）；v0.3.2 标题 `v0.3.2 · Trace assets offline and keep your place when switching languages`，`updated` 2026-12-15T22:37:57Z（与 `published_at` 相同）；v0.3.1 标题 `v0.3.1 · 可检索的中文入口与资源查询引导`，atom `updated` 2026-12-15T22:27:13Z，Release `published_at` 为 2026-12-15T22:17:07Z；v0.3.0 标题 `Cocos Creator MCP Kit v0.3.0 · Trace assets from a browser or coding assistant`，`updated` 2026-12-15T20:45:34Z（与 `published_at` 相同）；v0.2.0 标题 `Cocos Creator MCP Kit v0.2.0 · Scenes, animation and project setup`，atom `updated` 2026-12-15T19:28:56Z，Release `published_at` 为 2026-12-15T19:15:20Z；v0.1.0 标题 `Prefab Proof v0.1.0 · Cocos Creator MCP`，atom `updated` 2026-12-15T18:00:40Z，Release `published_at` 为 2026-12-15T17:17:27Z。v0.3.1、v0.2.0、v0.1.0 的 atom `updated` 晚于对应 Release 的 `published_at`。本条同时记下这两套时间，不把 atom `updated` 改写成 `published_at`。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-16 打开为 HTTP 200。除仓库首页、Release 页、仓库 API、Tags API、Releases API 与 atom 外，源码与文档链接都指向 tag `v0.5.0`。
- 核实日（Asia/Shanghai）：2026-12-16
- 引擎版本与平台：已打开的 README、`package.json`、`docs/workflows.md` 与 skill 声明 Creator 3.8.8 与 Node.js 22+（`package.json` 的 `engines.node` 为 `>=22`）。这些文件没有说明其他 Creator 版本，也没有说明 4.0。本库的 Cocos Creator 版本与目标平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.5.0 的 LICENSE 为 MIT License（Copyright (c) 2026 Prefab Proof contributors）。`package.json` 的 `license` 为 MIT。仓库 API 的 `license.spdx_id` 为 MIT。THIRD_PARTY_NOTICES.md 写序列化与 Prefab 处理使用 `cocos/cocos-cli` 的一部分，并固定提交 `cde05f0f57db6a9df7d0ae65e03875efa21a1432`；该说明引用的上游许可证文本版权行是 Copyright (c) 2025 SUD。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。不要运行 `npx` 接入命令，不要解压后执行 CLI，也不要安装编辑器桥。
  2. SECURITY.md 写快捷命令用 npx 下载并运行指定版本的 `kit.tgz`。`--ignore-scripts` 关闭 npm 生命周期脚本。被选中的 CLI 仍以当前账号权限执行。
  3. 无头后端在注册组件时加载工程已编译脚本。Creator 可用当前用户权限运行导入的脚本与扩展。
  4. `cocos_exec` 默认关闭。只在需要的客户端设置 `COCOS_MCP_ALLOW_EXEC=1`。即使 `execEnabled` 为 false，`cocos_scene`、`cocos_ui`、`cocos_asset`、`cocos_refresh` 等领域操作仍可能运行工程代码。
  5. `asset_review` 的 `base` 与 skill 的 `--base` 会在选定仓库运行本地 Git。
  6. 打开场景、UI 检查和预览使用编辑器桥。README 的命令是 `node tools/cocos-mcp/cli.js install-bridge --project "D:/Games/My Project"`，再加 `--apply` 才会安装。本条不执行。

### 本条来源链接

- 仓库（github.com/iceiko）：<https://github.com/iceiko/cocos-creator-mcp-kit>（2026-12-16 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/iceiko/cocos-creator-mcp-kit>（2026-12-16 打开为 HTTP 200；`created_at` 2026-12-15T16:31:25Z，`license.spdx_id` MIT，`pushed_at` 2026-12-16T01:38:58Z）
- Release v0.5.0（github.com/iceiko）：<https://github.com/iceiko/cocos-creator-mcp-kit/releases/tag/v0.5.0>（2026-12-16 打开为 HTTP 200）
- Releases API v0.5.0（api.github.com）：<https://api.github.com/repos/iceiko/cocos-creator-mcp-kit/releases/tags/v0.5.0>（2026-12-16 打开为 HTTP 200；`published_at` 2026-12-16T01:12:32Z，`prerelease` false，`draft` false）
- Releases API latest（api.github.com）：<https://api.github.com/repos/iceiko/cocos-creator-mcp-kit/releases/latest>（2026-12-16 打开为 HTTP 200；`tag_name` v0.5.0）
- releases.atom（github.com/iceiko）：<https://github.com/iceiko/cocos-creator-mcp-kit/releases.atom>（2026-12-16 打开为 HTTP 200）
- Tags API（api.github.com）：<https://api.github.com/repos/iceiko/cocos-creator-mcp-kit/tags?per_page=20>（2026-12-16 打开为 HTTP 200）
- git ref v0.5.0（api.github.com）：<https://api.github.com/repos/iceiko/cocos-creator-mcp-kit/git/ref/tags/v0.5.0>（2026-12-16 打开为 HTTP 200；object type 为 commit，SHA `9ac33b631defc2cf2ff68c57cf1f01895574d1ee`）
- commit v0.5.0（api.github.com）：<https://api.github.com/repos/iceiko/cocos-creator-mcp-kit/commits/9ac33b631defc2cf2ff68c57cf1f01895574d1ee>（2026-12-16 打开为 HTTP 200）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/iceiko/cocos-creator-mcp-kit/commits?sha=main&per_page=5>（2026-12-16 打开为 HTTP 200；最新为 `506b0b273921`，晚于 tag v0.5.0。本条不归档该提交）
- README（tag v0.5.0 raw）：<https://raw.githubusercontent.com/iceiko/cocos-creator-mcp-kit/v0.5.0/README.md>（2026-12-16 打开为 HTTP 200）
- README（tag v0.5.0 blob）：<https://github.com/iceiko/cocos-creator-mcp-kit/blob/v0.5.0/README.md>（2026-12-16 打开为 HTTP 200）
- SECURITY.md（tag v0.5.0 raw）：<https://raw.githubusercontent.com/iceiko/cocos-creator-mcp-kit/v0.5.0/SECURITY.md>（2026-12-16 打开为 HTTP 200）
- SECURITY.md（tag v0.5.0 blob）：<https://github.com/iceiko/cocos-creator-mcp-kit/blob/v0.5.0/SECURITY.md>（2026-12-16 打开为 HTTP 200）
- LICENSE（tag v0.5.0 raw）：<https://raw.githubusercontent.com/iceiko/cocos-creator-mcp-kit/v0.5.0/LICENSE>（2026-12-16 打开为 HTTP 200，MIT License）
- LICENSE（tag v0.5.0 blob）：<https://github.com/iceiko/cocos-creator-mcp-kit/blob/v0.5.0/LICENSE>（2026-12-16 打开为 HTTP 200）
- package.json（tag v0.5.0 raw）：<https://raw.githubusercontent.com/iceiko/cocos-creator-mcp-kit/v0.5.0/package.json>（2026-12-16 打开为 HTTP 200，`license` MIT，`version` 0.5.0）
- THIRD_PARTY_NOTICES.md（tag v0.5.0 raw）：<https://raw.githubusercontent.com/iceiko/cocos-creator-mcp-kit/v0.5.0/THIRD_PARTY_NOTICES.md>（2026-12-16 打开为 HTTP 200）
- workflows.md（tag v0.5.0 raw）：<https://raw.githubusercontent.com/iceiko/cocos-creator-mcp-kit/v0.5.0/docs/workflows.md>（2026-12-16 打开为 HTTP 200）
- workflows.md（tag v0.5.0 blob）：<https://github.com/iceiko/cocos-creator-mcp-kit/blob/v0.5.0/docs/workflows.md>（2026-12-16 打开为 HTTP 200）
- Cocos Asset Impact SKILL.md（tag v0.5.0 raw）：<https://raw.githubusercontent.com/iceiko/cocos-creator-mcp-kit/v0.5.0/skills/cocos-asset-impact/SKILL.md>（2026-12-16 打开为 HTTP 200）
- Cocos Asset Impact SKILL.md（tag v0.5.0 blob）：<https://github.com/iceiko/cocos-creator-mcp-kit/blob/v0.5.0/skills/cocos-asset-impact/SKILL.md>（2026-12-16 打开为 HTTP 200）
- kit.tgz（github.com/iceiko）：<https://github.com/iceiko/cocos-creator-mcp-kit/releases/download/v0.5.0/kit.tgz>（2026-12-16 HEAD 为 HTTP 200。未执行）
- ZIP（github.com/iceiko）：<https://github.com/iceiko/cocos-creator-mcp-kit/releases/download/v0.5.0/cocos-creator-mcp-kit-0.5.0.zip>（2026-12-16 HEAD 为 HTTP 200。未解压）
- MCPB（github.com/iceiko）：<https://github.com/iceiko/cocos-creator-mcp-kit/releases/download/v0.5.0/cocos-creator-mcp-kit.mcpb>（2026-12-16 HEAD 为 HTTP 200。未执行）

### TapTap CLI（官方）v2026.12.15

- 资源：TapTap CLI（官方）v2026.12.15（npm 包 `@taptap/cli`）。同一条注明 v2026.12.14，不另开条目。
- 类型：TapTap 官方命令行工具 / 随版本提供的 AI Agent Skills，不是基础查阅文档，也不是 Cocos 引擎工具
- 评估：文档核对
- 采用结论：相对已记录的 v2026.12.1，这一版的采用理由是官方工具在开发测试与发布流程上的实质更新：官方文档查询、跨端能力矩阵、只读构建预检与静态检查、小游戏发布准备度，以及开发版本和自测二维码。它不是 Cocos 引擎工具。不写成兼容 Cocos。未在本用户项目试用。未安装。包内 CHANGELOG `[v2026.12.15] - 2026-12-15` 写：`development docs` 迁到官方 TapTap 小游戏文档站 `https://developer.taptap.cn/minigameapidoc/`，按需把 HTML 转成 Markdown，24 小时本地磁盘缓存，`--refresh`，离线回退，以及全文搜索（`--query`、`--api`、`--errno`、`--sources`、`--coverage`）；新增 `development capabilities` 与 `development check`，覆盖 Instant、H5、UrhoX 的跨运行时能力矩阵和本地静态扫描，并增强 `development build` 与 `development integrate`；新增 `app +ecosystem-status`、`app +bind-spark-project`、`package-management +create-mini-app-version`；`game-service` 新增 `achievement +publish` 与 `iap +check-readiness`。官方中文更新日志 2026-12-15、`v2026.12.15` 与英文更新日志同一日期、同一版本号相互对应。中文写：`development docs` 支持直接拉取和搜索官方开发文档，并用 `--errno` 解释常见客户端错误码；新增 `development capabilities` 和 `development check`，接入前查看各平台能力支持，开发时本地静态检查跨平台兼容性与常见联机问题，`development integrate` 新增成就和内购检查；`game-service` 新增成就（含一键发布检查与发布）、小游戏内购（含就绪检查、商品、简称、支付面板、发货回调与沙盒测试）、服务器域名白名单和云存档查询；排行榜补齐详情、修改、删除、测试白名单、玩家成绩查询与屏蔽及清分，分享模板支持修改和删除，广告配置支持创建激励视频广告位；`app +ecosystem-status` 一次查看小游戏和 H5 游戏在多端的发布准备度与待办项；`package-management +create-mini-app-version` 从已上传包体创建小游戏开发版本并可一并生成自测二维码，同时支持管理小游戏自测用户白名单、最低基础库版本和屏幕方向。英文对应句是 fetches and searches official development documentation、`--errno`、platform support、local code scan、achievement and IAP prerequisites、guided publish checks and publishing、mini-game IAP readiness checks、cross-platform release readiness and missing items for Tap Mini Games and H5 games、optional self-test QR code。中英站点正文一致。与包内 CHANGELOG 的差异如实记下，不并成一句：官方站点该日章节没有写出 `app +bind-spark-project`，也没有写出 `--refresh`、24 小时缓存和 `--coverage` 这几个参数名；包内 CHANGELOG 没有把排行榜删除、分享模板修改删除、激励视频广告位、自测用户白名单、最低基础库和屏幕方向写成单独句子。包内 `skills/taptap-development/references/build-and-static-check.md` 写构建预检适用 Instant (`mini_app`)、H5 (`h5`)、UrhoX (`spark` / TapTap 制造)。`mini_app` 以根或 `dist/build/public` 下的 `game.json` 识别。findings 表包括 `game_json_invalid`、`subpackage_root_missing`、`package_size_exceeded`（可打包总字节数 > 60 MiB）、`ios_wasm_split_recommended`、`sourcemap_present`，同表还有 `orientation_missing_or_invalid`、`index_html_missing`、`h5_size_exceeded`（H5 包体 > 300 MiB）、`project_json_invalid`、`urhox_managed_by_maker`。该文件写 `inspect` 与 `check` 都只读。`skills/taptap-development/SKILL.md` 写「小游戏/H5 是首批适用场景」。已打开的包内 Markdown（CHANGELOG、README、上述 skill 与 references）没有点名 Cocos。各平台 CLI 二进制里的内嵌文档索引含有 path `/dev/engine/Cocos-Laya-Egret/`、title「Cocos/Laya/Egret引擎适配」、heading「Cocos Creator 适配」，以及「Android 小游戏运行时（Unity / Cocos / Laya / Egret）注入全局 tap.* 桥。」这是只读扫描二进制字符串看到的内嵌索引，不是执行结果。本条不据此写成兼容 Cocos。同窗口的 v2026.12.14 不另开条目。官方中文与英文更新日志都把该日写成 Windows 包体启动配置继承：`upload-pc-package` 新增 `--inherit-launch-configs`。包内 CHANGELOG `[v2026.12.14] - 2026-12-14` 写该参数复用同一 Windows 分支上一个有效包的完整 `launch_configs`，并与 `--launch-exe`、`--launch-arg` 互斥。上次入库的 TapTap CLI 是 v2026.12.1。npm 在二者之间还有 `2026.12.2`、`2026.12.3`、`2026.12.7`、`2026.12.8`、`2026.12.10`。这些版本不作为本条采用理由，也不另开条目。
- 发布/更新日：这个 CLI 不是本窗口首次发布（npm `time.created` 为 `2026-08-28T11:51:15.775Z`）。`dist-tags.latest` 为 `2026.12.15`。`time["2026.12.15"]` 为 `2026-12-15T06:47:19.700Z`（Asia/Shanghai 为 2026-12-15 14:47:19.700）。`dist-tags.beta` 为 `2026.12.14-beta.3`，`time["2026.12.14-beta.3"]` 为 `2026-12-15T13:21:53.915Z`（Asia/Shanghai 为 2026-12-15 21:21:53.915），晚于 latest 的发布时间。同名窗口内还有 `2026.12.14-beta.1`（`2026-12-14T08:11:45.926Z`）与 `2026.12.14-beta.2`（`2026-12-15T10:39:48.739Z`）。beta 不另开条目。`time["2026.12.14"]` 为 `2026-12-14T08:34:09.720Z`（Asia/Shanghai 为 2026-12-14 16:34:09.720）。`package.json` 的 `version` 为 `2026.12.15`。
- 来源链接：见下方本条来源链接。除另行注明的 HTTP 403 与 HTTP 404 外，下列链接均在 2026-12-16 打开为 HTTP 200。
- 核实日（Asia/Shanghai）：2026-12-16
- 引擎版本与平台：这是 TapTap 开发者中心 CLI，不是 Cocos 构建工具，引擎版本不适用。目标平台仍待确认。各小游戏平台、TapTap 应用分发、TapTap 小游戏不是同一件事。新命令点名 Instant / 小游戏、H5 与 UrhoX（Spark / TapTap 制造），不把当前目标改写成已经确定是其中某一个。内嵌文档索引里的「Cocos Creator 适配」不记成已确认的 Creator 版本或目标平台。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：包内 LICENSE 为 MIT License（Copyright (c) 2026 TapTap）。`package.json` 的 `license` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不登录、不执行）：
  1. 不要写成已在本用户环境执行。不写入任何凭证。本轮只从 registry 下载 tarball 做只读查看，没有执行包内二进制或脚本。
  2. 需要已安装的 `taptap-cli`。npm 分发版 `engines.node` 为 `>=16`。包内 `skills/taptap-development/SKILL.md` 的 `requires.bins` 为 `taptap-cli`。
  3. 部分命令需要登录开发者账号。README.zh.md 写 `auth login` 在本机保存登录凭证（token）。
  4. 只读或本地检查：`development build inspect` 与 `development build check` 在 build-and-static-check.md 中写明都只读。`development check` 写静态扫描不运行代码。`app +ecosystem-status` 在 `ecosystem-readiness.md` 中写只读聚合。`game-service iap +check-readiness` 在 `iap.md` 中写只读，不修改配置，也不输出密钥明文。`development integrate --check` 在官方文档索引说明里写的是读取成就列表或内购配置。`development capabilities` 是能力矩阵查询。
  5. 会写入或发布的命令要与上一组分开。`app +bind-spark-project` 在 `taptap-app-edit` 的 SKILL.md 中与审核、发布并列，写明必须先 dry-run 或等待用户明确确认，并写 Spark 项目绑定不可逆。`package-management +create-mini-app-version` 会创建小游戏开发版本；`--dry-run` 预检失败时不会创建远端产物；`--qr-output` 在读回成功后把自测二维码写成 PNG。`game-service achievement +publish` 是发布流程：先读 `check-publish`，`publishable=false` 时不发送写请求，通过后才发布。`development docs` 默认会按需拉取官方页面并写入本地 24 小时缓存，`--refresh` 强刷，`--offline` 或 `--no-fetch` 不拉取正文。
  6. README 仍把可能有副作用的命令的 `--dry-run` 写成预览，把确认执行写成另一步。这是文档写法，不是本仓库已执行的结果。

### 本条来源链接

- 官方中文更新日志（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/changelog/>（2026-12-16 打开为 HTTP 200）
- 官方中文更新日志 Markdown（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/changelog/index.md>（2026-12-16 打开为 HTTP 200）
- 官方英文更新日志（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/en/changelog/>（2026-12-16 打开为 HTTP 200）
- 官方英文更新日志 Markdown（developer.taptap.cn）：<https://developer.taptap.cn/v3/cli/en/changelog/index.md>（2026-12-16 打开为 HTTP 200）
- npm registry 元数据（registry.npmjs.org）：<https://registry.npmjs.org/@taptap/cli>（2026-12-16 打开为 HTTP 200。据此读取 `dist-tags` 与 version time）
- npm 包页（www.npmjs.com）：<https://www.npmjs.com/package/@taptap/cli>。2026-12-16 直接请求为 HTTP 403，不记成页面不存在。
- 包内 CHANGELOG（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.15/CHANGELOG.md>（2026-12-16 打开为 HTTP 200）
- 包内 LICENSE（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.15/LICENSE>（2026-12-16 打开为 HTTP 200，MIT License）
- 包内 package.json（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.15/package.json>（2026-12-16 打开为 HTTP 200，`license` MIT，`version` 2026.12.15）
- 包内 README.zh.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.15/README.zh.md>（2026-12-16 打开为 HTTP 200）
- 包内 taptap-development SKILL.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.15/skills/taptap-development/SKILL.md>（2026-12-16 打开为 HTTP 200）
- 包内 build-and-static-check.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.15/skills/taptap-development/references/build-and-static-check.md>（2026-12-16 打开为 HTTP 200）
- 包内 official-docs-and-integrate.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.15/skills/taptap-development/references/official-docs-and-integrate.md>（2026-12-16 打开为 HTTP 200）
- 包内 ecosystem-readiness.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.15/skills/taptap-app-edit/references/ecosystem-readiness.md>（2026-12-16 打开为 HTTP 200）
- 包内 mini-app-version-workflow.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.15/skills/taptap-package-management/references/mini-app-version-workflow.md>（2026-12-16 打开为 HTTP 200）
- 包内 taptap-game-service SKILL.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.15/skills/taptap-game-service/SKILL.md>（2026-12-16 打开为 HTTP 200）
- 包内 achievement.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.15/skills/taptap-game-service/references/achievement.md>（2026-12-16 打开为 HTTP 200）
- 包内 iap.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.15/skills/taptap-game-service/references/iap.md>（2026-12-16 打开为 HTTP 200）
- 不作为来源：<https://github.com/taptap/cli>（2026-12-16 打开为 HTTP 404）

### pixelsmith v1.5.0

- 资源：pixelsmith v1.5.0（仓库 lightvu25/pixelsmith）。同一条注明 v1.4.0，不另开条目。
- 类型：像素画动作、枢轴旋转、临时动作特效与只读交付验收 CLI + Agent Skill，不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是已记录的 pixelsmith v1.3.0（以及更早的 v0.1.0、v0.1.1、v0.2.0、v1.1.0）的实质更新，不是新项目。本条不改写已有条目。v1.4.0 此前没有单独归档。它的 Release `published_at` 为 2026-12-14T05:29:44Z，`prerelease` 为 false，`assets` 长度为 0。CHANGELOG `## 1.4.0` 的标题是 Diagnostic character kinematics, key-pose acceptance scope separation, motion QA parity fixes, and native-1x 9-axis blind human evaluation tooling。该版本只在本条注明，不作为本条采用理由，也不另开条目。采用理由只写 tag v1.5.0 上、服务于画风/美术一致性与动作检查的增量。不提供玩法建议。Release 正文与 CHANGELOG 里的测试数字是作者陈述，不写成我方实测。1. 12 帧以上的动作模板。CHANGELOG 与 Release 写默认 `smooth` / `snappy` 脚手架升到 `12+` 帧，`attack_enemy` 为 `16+`，`death` 为 `14+`，并新增 `jump`、`attack_hero`、`attack_enemy`、`power_up` 模板。2. 像素画枢轴旋转。CHANGELOG 写 `rotate_part` / `rotate_segment`，3x3 超采样、调色盘锁定、关节接缝焊接。Release 写 3×3 supersampled outline-priority，关节缝 `<=1px`。两处用词都记下。3. 临时战斗/动作 VFX。两边都写 `vfx_smear_arc`、`vfx_swoosh`、`vfx_impact`、`vfx_dust`、`vfx_clear`，`LINEAGE_VFX_SMEAR = 8`。4. `pixelsmith anim draft` 用缓动曲线填充关键姿势之间尚未填写的 in-between。CHANGELOG 写 `--curve`、`--arc-lift`、`--overwrite`。5. 全身反僵硬与 3D 深度 QA。检查名包括 `frozen-torso-in-active-motion`、`single-limb-only-motion`、`high-frame-static-inflation`、`attack-missing-vfx-or-arc`、`receding-limb-contrast-flat`、`bg-flat-depth-planes`、`bg-missing-ground-contact`。6. 只读 Definition-of-Done `pixelsmith gate`。Release 写 `pixelsmith gate TARGET --profile deliver`。CHANGELOG 写 `--profile deliver|review`。Tier-4 盲评人工审查仍为 `PENDING_HUMAN_REVIEW`。7. 2.5D rig 草案。CHANGELOG 写 `pixelsmith-rig25d/1` 与 `pixelsmith rig draft`，把 Z-buffered 2.5D 光栅化成可编辑的 12 帧以上 M2 工程。Release 自称 This preview release。Release API 的 `prerelease` 为 false。两处都记下，不把正文里的 preview 改写成 API 的 prerelease 标志。作者陈述的自动化测试是 Release 正文中的 `692 passed, 4 skipped` locally on Windows (Python 3.14)。这不是本仓库实测。
- 发布/更新日：本条以 git tag / GitHub Release `v1.5.0` 为准。git tag `v1.5.0` 是轻量标签。`git/ref/tags/v1.5.0` 的 object type 为 commit，SHA 为 `073f33381b5689802ee6032db5a1111768027a0c`。该提交说明为 “Merge pull request #2 from lightvu25/feat/v1-5-0-universal-animation-quality”，`committer.date` 为 2026-12-15T03:24:39Z（Asia/Shanghai 为 2026-12-15 11:24:39）。Release API 的 `name` 为 pixelsmith v1.5.0，`published_at` 为 2026-12-15T03:34:24Z（Asia/Shanghai 为 2026-12-15 11:34:24），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`。资产 3 个：`pixelsmith-1.5.0-py3-none-any.whl`、`pixelsmith-skill-v1.5.0.zip`、`SHA256SUMS.txt`。这三个下载地址在 2026-12-16 的 HEAD 均为 HTTP 200。未安装 wheel，未解压 skill ZIP，未执行。releases.atom 中 v1.5.0 的 `updated` 为 2026-12-15T03:41:15Z，晚于 `published_at`。本条以 `published_at` 为发布时间，并记下 atom `updated`。2026-12-16 的 Tags API（`per_page=20`）顺序为 `v1.5.0`、`v1.4.0`、`v1.3.0`、`v1.2.0`、`v1.1.0`、`v1.0.0`、`v0.3.0`、`v0.2.0`、`v0.1.1`、`v0.1.0`。tag 上 `pyproject.toml` 的 `project.version` 为 `1.5.0`，`requires-python` 为 `>=3.12`。仓库 API 的 `default_branch` 为 `main`，`pushed_at` 为 2026-12-15T13:55:21Z。默认分支近期提交的第一条就是 tag v1.5.0 的提交。本条不把更晚的 `pushed_at` 写成另有未打 tag 的提交。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-16 打开为 HTTP 200。除仓库首页、Release 页、仓库 API、Tags API 与 Releases API 外，源码与文档链接都指向 tag `v1.5.0`。
- 核实日（Asia/Shanghai）：2026-12-16
- 引擎版本与平台：tag v1.5.0 的 SKILL.md description 自称 Engine-agnostic，并写 for any game engine，点名可编辑的 Aseprite 工程。README 标题同时写 Engine-agnostic 与 `.aseprite` / Unity。安装节把 skill ZIP 解压到 `~/.claude/skills/`（Claude Code）或 `.agent/skills/`（Gemini / Antigravity），没有写 Codex 专用路径。`pyproject.toml` 的 description 点名 Aseprite 与 Unity，keywords 含 `claude-code` 与 `mcp`，不含 Codex。已打开的 README、CHANGELOG、LICENSE、pyproject.toml 与 SKILL.md 没有点名 Cocos Creator，也没有点名 Codex。作者自称 Engine-agnostic 或 for any game engine，本条不改写成兼容 Cocos，也不写成官方支持 Codex。要求 Python 3.12+。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v1.5.0 的 LICENSE 为 MIT License（Copyright (c) 2026 pixelsmith contributors）。README 的 License 节写 MIT。`pyproject.toml` 的 `license.text` 为 MIT。仓库 API 的 `license.spdx_id` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不下载后执行、不克隆）：
  1. 不要写成已在本用户环境执行。不要安装或执行该项目的 Python 包、wheel、测试或 CLI，包括 `pixelsmith --version`。不要克隆该仓库。
  2. README 与 Release 写 Python 3.12+。运行依赖为 `Pillow>=10.0` 与 `numpy>=1.24`。Release 的安装示例是 `pip install pixelsmith-1.5.0-py3-none-any.whl`。本条未安装。
  3. skill ZIP 的解压目标是 `~/.claude/skills/` 或 `.agent/skills/`。未提供 Codex 专用安装路径，也没有独立的 `codex plugin marketplace` 命令。
  4. `pixelsmith gate` 在已打开的文档中写为只读验收。`--require-human-acceptance` 才会要求已签署的 Tier-4 验收；否则 Tier-4 保持 `PENDING_HUMAN_REVIEW`。本条不运行该命令。
  5. Release 写在 Windows + Python 3.14 上 `692 passed, 4 skipped`。README 写 Verified locally on Windows (Python 3.14)。这是作者陈述，不是本仓库实测。

### 本条来源链接

- 仓库（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith>（2026-12-16 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith>（2026-12-16 打开为 HTTP 200；`default_branch` main，`license.spdx_id` MIT，`pushed_at` 2026-12-15T13:55:21Z）
- Release v1.5.0（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/tag/v1.5.0>（2026-12-16 打开为 HTTP 200）
- Release v1.4.0（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/tag/v1.4.0>（2026-12-16 打开为 HTTP 200）
- Releases API v1.5.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/releases/tags/v1.5.0>（2026-12-16 打开为 HTTP 200；`name` pixelsmith v1.5.0，`published_at` 2026-12-15T03:34:24Z，`prerelease` false，`draft` false，`assets` 长度为 3）
- Releases API v1.4.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/releases/tags/v1.4.0>（2026-12-16 打开为 HTTP 200；`published_at` 2026-12-14T05:29:44Z，`prerelease` false，`assets` 长度为 0。本条不另开该版本条目）
- releases.atom（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases.atom>（2026-12-16 打开为 HTTP 200；v1.5.0 条目 `updated` 2026-12-15T03:41:15Z）
- Tags API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/tags?per_page=20>（2026-12-16 打开为 HTTP 200；最新为 `v1.5.0`）
- git ref v1.5.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/git/ref/tags/v1.5.0>（2026-12-16 打开为 HTTP 200；object type 为 commit，SHA `073f33381b5689802ee6032db5a1111768027a0c`）
- commit v1.5.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/commits/073f33381b5689802ee6032db5a1111768027a0c>（2026-12-16 打开为 HTTP 200）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/commits?sha=main&per_page=3>（2026-12-16 打开为 HTTP 200；第一条即 tag v1.5.0 的提交）
- README（tag v1.5.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.5.0/README.md>（2026-12-16 打开为 HTTP 200）
- README（tag v1.5.0 blob）：<https://github.com/lightvu25/pixelsmith/blob/v1.5.0/README.md>（2026-12-16 打开为 HTTP 200）
- CHANGELOG（tag v1.5.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.5.0/CHANGELOG.md>（2026-12-16 打开为 HTTP 200；顶部为 `## 1.5.0`，其下有 `## 1.4.0`）
- CHANGELOG（tag v1.5.0 blob）：<https://github.com/lightvu25/pixelsmith/blob/v1.5.0/CHANGELOG.md>（2026-12-16 打开为 HTTP 200）
- LICENSE（tag v1.5.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.5.0/LICENSE>（2026-12-16 打开为 HTTP 200，MIT License）
- LICENSE（tag v1.5.0 blob）：<https://github.com/lightvu25/pixelsmith/blob/v1.5.0/LICENSE>（2026-12-16 打开为 HTTP 200）
- pyproject.toml（tag v1.5.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.5.0/pyproject.toml>（2026-12-16 打开为 HTTP 200，`project.version` 为 `1.5.0`）
- SKILL.md（tag v1.5.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.5.0/skills/pixelsmith/SKILL.md>（2026-12-16 打开为 HTTP 200）
- SKILL.md（tag v1.5.0 blob）：<https://github.com/lightvu25/pixelsmith/blob/v1.5.0/skills/pixelsmith/SKILL.md>（2026-12-16 打开为 HTTP 200）
- wheel（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/download/v1.5.0/pixelsmith-1.5.0-py3-none-any.whl>（2026-12-16 HEAD 为 HTTP 200。未安装）
- skill ZIP（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/download/v1.5.0/pixelsmith-skill-v1.5.0.zip>（2026-12-16 HEAD 为 HTTP 200。未解压）
- SHA256SUMS.txt（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/download/v1.5.0/SHA256SUMS.txt>（2026-12-16 HEAD 为 HTTP 200）

## 2026-12-17 新增

本轮 1 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档里的原句。本仓库不安装、不执行第三方程序，不克隆第三方仓库。发行包资产只核了 HTTP 状态，没有下载、没有执行。

### pixelsmith v1.6.0

- 资源：pixelsmith v1.6.0（仓库 lightvu25/pixelsmith）。
- 类型：像素画动作、Mode M Soft Mold、逐帧 Z 序、Pass-3 修整与只读交付验收 CLI + Agent Skill，不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是已记录的 pixelsmith（v0.1.0、v0.1.1、v0.2.0、v1.1.0、v1.3.0、v1.5.0）的实质更新，不是新项目。本条不改写已有条目。tag v1.6.0 的 CHANGELOG 在 `## 1.6.0` 之下有 `## 1.5.1`，README 有 `### Previous: v1.5.1`。2026-12-17 的 Tags API（`per_page=20`）顺序为 `v1.6.0`、`v1.5.0`、`v1.4.0`、`v1.3.0`、`v1.2.0`、`v1.1.0`、`v1.0.0`、`v0.3.0`、`v0.2.0`、`v0.1.1`、`v0.1.0`，其中没有 `v1.5.1`。Releases API `releases/tags/v1.5.1` 为 HTTP 404。v1.5.1 只在本条注明，不作为本条采用理由，也不另开条目。采用理由只写 tag v1.6.0 上、服务于画风/美术一致性与角色动作检查的增量。不提供玩法建议。Release 正文里的测试数字是作者陈述，不写成我方实测。1. Mode M Soft Mold。Release、CHANGELOG 与 README 的 What's New 都写可选 `pixelsmith-mold/1`（`mode: "master_cage25d"`）。Release 写 `pixelsmith mold init|check|inspect|bake` 与 `pixelsmith rig draft --skin-master --mode soft-mold`。SKILL.md 把入口写成 `pixelsmith mold init SPEC --attach`、`pixelsmith mold check SPEC --strict`、`pixelsmith mold inspect SPEC -o guide/`、`pixelsmith mold bake SPEC -o baked/`，以及 `pixelsmith rig draft` 的 `--skin-master` 与 `--mode soft-mold`。`references/mold-and-2d-polish.md` 在 tag v1.6.0 存在；同路径在 tag v1.5.0 的 raw 为 HTTP 404。2. 逐帧动态 Z 序。Release、CHANGELOG 与 README 都写 `FrameSpec.layer_z_override`、`manifest.json` `"z_order"` 与 `.aseprite` cel `z_index` 往返。CHANGELOG 还写 `M2FrameState.layer_z_override`，以及 `{}` 显式回到静态 Z。SKILL.md 没有单独列出这三个字段名。`mold-and-2d-polish.md` 在适用情形与 mold 字段里写了 `layer_z_override`。3. Pass-3 2D 修整 DSL。Release、CHANGELOG 与 README 把 7 个 polish 动词写成 `limb_smear`、`sculpt_ribbon`、`sculpt_contour`、`relight_clusters`、`vfx_speed_lines`、`impact_flash`、`pixel_craft_clean`。已打开的 `references/patch-format.md` 与 `references/mold-and-2d-polish.md` 的 Pass-3 表列出的 7 条是 `ground_squash`、`exaggerate_part`、`limb_smear`、`sculpt_ribbon`、`sculpt_contour`、`relight_clusters`、`pixel_craft_clean`。`vfx_speed_lines` 出现在 `patch-format.md` 的战斗 VFX 表，也出现在 SKILL.md 的 VFX 句。`impact_flash` 这个名字在已打开的 SKILL.md、`patch-format.md`、`mold-and-2d-polish.md`、`animation-principles.md`、`pixel-art-failure-modes.md` 中没有出现。两套名单都记下，不并成一句。4. 按帧角色的意图 QA。Release、CHANGELOG 与 README 都列出 `part-missing`、`weapon-limb-length-drift`、`uncontrolled-calm-shimmer`、`rigid-spine-in-dynamic-motion`、`disconnected-attack-smear`、`weak-attack-anticipation-or-impact`。`references/pixel-art-failure-modes.md` 的 `## 6. Hybrid Mold & Anti-Stiffness QA Codes (`v1.6.0`)` 写了这 6 个：前 3 个在 Era-1 Tier-2 `ENFORCE`，后 3 个在 Era-2（Tier-3 `DETECT`，在 `pixelsmith gate SPEC --profile deliver` 升为 Tier-2 `FAIL`）。作者陈述的校准是这些文档里的 `8/8`。这不是本仓库实测。5. 破坏性变更。Release 与 CHANGELOG 都写 `pixelsmith gate --profile deliver` 在动态骨骼片段（`>= 48px`、`>= 10f`）上把 `rigid-spine-in-dynamic-motion`、`disconnected-attack-smear`、`weak-attack-anticipation-or-impact` 作为 Tier-2 FAIL，即使没有 `mold.json`。退出原句不完全相同。Release 写 `choreography.json` `part_roles["torso"] = "quiet"`（或 `"pinned_anchor"`），记在 `overridden_checks`。CHANGELOG 写 `part_roles["torso"] in ("quiet", "pinned_anchor")`，并写 bare auto-emitted `rigid_skeleton` 不会自动豁免有机体躯干。SKILL.md 与 `mold-and-2d-polish.md` 写 `part_roles["torso"] = "quiet"` 或 `"pinned_anchor"`。README 的 What's New 只写 `part_roles["torso"]="quiet"`。这些原句都记下。6. Agent Skill 同步。CHANGELOG 写新增 `skills/pixelsmith/references/mold-and-2d-polish.md`，并更新 `patch-format.md`、`pixel-art-failure-modes.md`、`animation-principles.md` 与 `SKILL.md`（`75` 行 `<= 110`）。已打开的 tag v1.6.0 `SKILL.md` 为 75 行，路由表含 `references/mold-and-2d-polish.md`。相对 tag v1.5.0 的同路径 raw，这三份已有参考正文不同：`animation-principles.md` 新增 `FrameSpec.role` 与 Mold、Inspect、Pass-3 循环；`patch-format.md` 新增 Pass-3 表；`pixel-art-failure-modes.md` 新增上述第 6 节。这是文件对照，不是执行 pixelsmith。7. Release 正文写 Mode S 纯 3D SDF 排在 v1.6.1，原句是 “Mode S pure-3D SDF sculpting is scheduled for `v1.6.1`.”。已打开的 CHANGELOG、README、SKILL.md 与上述 references 没有这句。60Hz 仍是待人工审查：Release 写 Live 60Hz GIF playback feel remains Tier-4 `PENDING_HUMAN_REVIEW`。CHANGELOG 写 Tier-4 live 60Hz motion playback remains `PENDING_HUMAN_REVIEW`。SKILL.md 写 live 60Hz `.gif` playback feel，并写 leave Tier-4 as `PENDING_HUMAN_REVIEW`。作者陈述的测试数字在 Release 正文：`818 passed, 4 skipped` locally，以及 fresh-venv clean `git archive` install 的 `817 passed, 5 skipped`。CHANGELOG 另写 Dual-Era 的 `4/4` 与 `2/2` `deliver` PASS。这些都不是本仓库实测。
- 发布/更新日：本条以 git tag / GitHub Release `v1.6.0` 为准。git tag `v1.6.0` 是轻量标签。`git/ref/tags/v1.6.0` 的 object type 为 commit，SHA 为 `e1fcf57042d85b9842a857ae984bfc68d67c2443`。该提交说明为 “Merge pull request #4 from lightvu25/feat/v1-6-0-hybrid-mold-2d-polish”，`committer.date` 为 2026-12-16T15:46:49Z（Asia/Shanghai 为 2026-12-16 23:46:49）。Release API 的 `name` 为 pixelsmith v1.6.0，`published_at` 为 2026-12-16T16:12:27Z（Asia/Shanghai 为 2026-12-17 00:12:27），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`。`assets` 长度为 0。Release 正文仍写 `pip install pixelsmith-1.6.0-py3-none-any.whl`、`unzip pixelsmith-skill-v1.6.0.zip`，并写 Verify downloads against `SHA256SUMS.txt`。这三个下载地址在 2026-12-17 的 HEAD 均为 HTTP 404：`pixelsmith-1.6.0-py3-none-any.whl`、`pixelsmith-skill-v1.6.0.zip`、`SHA256SUMS.txt`。本条不把它们写成可下载资产。未安装 wheel，未解压 skill ZIP，未执行。releases.atom 中 v1.6.0 的 `updated` 为 2026-12-16T16:12:27Z，与 `published_at` 相同。2026-12-17 的 Tags API（`per_page=20`）最新为 `v1.6.0`，其下为 `v1.5.0`。tag 上 `pyproject.toml` 的 `project.version` 为 `1.6.0`，`requires-python` 为 `>=3.12`。仓库 API 的 `default_branch` 为 `main`，`license.spdx_id` 为 MIT，`pushed_at` 为 2026-12-16T16:12:26Z（Asia/Shanghai 为 2026-12-17 00:12:26）。默认分支近期提交的第一条就是 tag v1.6.0 的提交。本条不把这个 `pushed_at` 写成另有未打 tag 的提交。
- 来源链接：见下方本条来源链接。除另行注明的 HTTP 404 外，下列链接均在 2026-12-17 打开为 HTTP 200。除仓库首页、Release 页、仓库 API、Tags API、Releases API、atom 与下载地址外，源码与文档链接都指向 tag `v1.6.0`。
- 核实日（Asia/Shanghai）：2026-12-17
- 引擎版本与平台：tag v1.6.0 的 SKILL.md description 自称 Engine-agnostic，并写 for any game engine，点名可编辑的 Aseprite 工程。README 标题同时写 Engine-agnostic 与 `.aseprite` / Unity。安装节把 skill ZIP 解压到 `~/.claude/skills/`（Claude Code）或 `.agent/skills/`（Gemini / Antigravity），没有写 Codex 专用路径。`pyproject.toml` 的 description 点名 Aseprite 与 Unity，keywords 含 `claude-code` 与 `mcp`，不含 Codex。已打开的 README、CHANGELOG、LICENSE、pyproject.toml、SKILL.md 与上述 references 没有点名 Cocos Creator，也没有点名 Codex。作者自称 Engine-agnostic 或 for any game engine，本条不改写成兼容 Cocos，也不写成官方支持 Codex。要求 Python 3.12+。目标平台待确认。Creator 兼容性待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v1.6.0 的 LICENSE 为 MIT License（Copyright (c) 2026 pixelsmith contributors）。README 的 License 节写 MIT。`pyproject.toml` 的 `license.text` 为 MIT。仓库 API 的 `license.spdx_id` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档原句，本仓库不安装、不下载后执行、不克隆）：
  1. 不要写成已在本用户环境执行。不要安装或执行该项目的 Python 包、wheel、测试或 CLI，包括 `pixelsmith --version`。不要克隆该仓库。
  2. README Install 原句：Requires **Python 3.12+** (`Pillow>=10.0` and `numpy>=1.24` install automatically). 同一节的 Releases 示例是 `pip install pixelsmith-<version>-py3-none-any.whl`，以及 `unzip pixelsmith-skill-v<version>.zip -d ~/.claude/skills/` 与 `unzip pixelsmith-skill-v<version>.zip -d .agent/skills/`。From Source 原句含 `pip install -e ".[dev]"` 与 `cp -r skills/pixelsmith ~/.claude/skills/pixelsmith`。
  3. Release 正文的安装示例是 `pip install pixelsmith-1.6.0-py3-none-any.whl` 与 `pixelsmith --version`，以及 `unzip pixelsmith-skill-v1.6.0.zip -d ~/.claude/skills/` 与 `unzip pixelsmith-skill-v1.6.0.zip -d .agent/skills/`。同一正文写 Verify downloads against `SHA256SUMS.txt`。2026-12-17 这三个下载地址的 HEAD 均为 HTTP 404，`assets` 长度为 0。本条未下载，也未执行。
  4. `pyproject.toml` 的 `requires-python` 为 `>=3.12`，`dependencies` 为 `Pillow>=10.0` 与 `numpy>=1.24`。SKILL.md 原句：Run `pixelsmith --version` once if CLI availability is unconfirmed (if missing, `pip install .` in this repo).
  5. SKILL.md 写 `pixelsmith gate TARGET --profile deliver`，并写 `--require-human-acceptance` enforces signed Tier-4 acceptance；otherwise Tier-4 stays `PENDING_HUMAN_REVIEW`。本条不运行该命令。
  6. Release 正文写 **Verified:** `818 passed, 4 skipped` locally (`817 passed, 5 skipped` in fresh-venv clean `git archive` install)。README Notes 写 Verified locally on Windows (Python 3.14)。这是作者陈述，不是本仓库实测。

### 本条来源链接

- 仓库（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith>（2026-12-17 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith>（2026-12-17 打开为 HTTP 200；`default_branch` main，`license.spdx_id` MIT，`pushed_at` 2026-12-16T16:12:26Z）
- Release v1.6.0（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/tag/v1.6.0>（2026-12-17 打开为 HTTP 200）
- Releases API v1.6.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/releases/tags/v1.6.0>（2026-12-17 打开为 HTTP 200；`name` pixelsmith v1.6.0，`published_at` 2026-12-16T16:12:27Z，`prerelease` false，`draft` false，`assets` 长度为 0）
- Releases API v1.5.1（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/releases/tags/v1.5.1>（2026-12-17 打开为 HTTP 404。CHANGELOG 与 README 有 1.5.1 小节，Tags API 没有 `v1.5.1`。本条不另开该版本条目）
- releases.atom（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases.atom>（2026-12-17 打开为 HTTP 200；v1.6.0 条目 `updated` 2026-12-16T16:12:27Z）
- Tags API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/tags?per_page=20>（2026-12-17 打开为 HTTP 200；最新为 `v1.6.0`，其下为 `v1.5.0`）
- git ref v1.6.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/git/ref/tags/v1.6.0>（2026-12-17 打开为 HTTP 200；object type 为 commit，SHA `e1fcf57042d85b9842a857ae984bfc68d67c2443`）
- commit v1.6.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/commits/e1fcf57042d85b9842a857ae984bfc68d67c2443>（2026-12-17 打开为 HTTP 200）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/commits?sha=main&per_page=3>（2026-12-17 打开为 HTTP 200；第一条即 tag v1.6.0 的提交）
- README（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/README.md>（2026-12-17 打开为 HTTP 200）
- README（tag v1.6.0 blob）：<https://github.com/lightvu25/pixelsmith/blob/v1.6.0/README.md>（2026-12-17 打开为 HTTP 200）
- CHANGELOG（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/CHANGELOG.md>（2026-12-17 打开为 HTTP 200；顶部为 `## 1.6.0`，其下有 `## 1.5.1`）
- CHANGELOG（tag v1.6.0 blob）：<https://github.com/lightvu25/pixelsmith/blob/v1.6.0/CHANGELOG.md>（2026-12-17 打开为 HTTP 200）
- LICENSE（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/LICENSE>（2026-12-17 打开为 HTTP 200，MIT License）
- LICENSE（tag v1.6.0 blob）：<https://github.com/lightvu25/pixelsmith/blob/v1.6.0/LICENSE>（2026-12-17 打开为 HTTP 200）
- pyproject.toml（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/pyproject.toml>（2026-12-17 打开为 HTTP 200，`project.version` 为 `1.6.0`）
- SKILL.md（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/skills/pixelsmith/SKILL.md>（2026-12-17 打开为 HTTP 200，75 行）
- SKILL.md（tag v1.6.0 blob）：<https://github.com/lightvu25/pixelsmith/blob/v1.6.0/skills/pixelsmith/SKILL.md>（2026-12-17 打开为 HTTP 200）
- mold-and-2d-polish.md（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/skills/pixelsmith/references/mold-and-2d-polish.md>（2026-12-17 打开为 HTTP 200）
- mold-and-2d-polish.md（tag v1.6.0 blob）：<https://github.com/lightvu25/pixelsmith/blob/v1.6.0/skills/pixelsmith/references/mold-and-2d-polish.md>（2026-12-17 打开为 HTTP 200）
- mold-and-2d-polish.md（tag v1.5.0 raw，对照）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.5.0/skills/pixelsmith/references/mold-and-2d-polish.md>（2026-12-17 打开为 HTTP 404。该路径在 v1.5.0 不存在）
- patch-format.md（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/skills/pixelsmith/references/patch-format.md>（2026-12-17 打开为 HTTP 200）
- patch-format.md（tag v1.6.0 blob）：<https://github.com/lightvu25/pixelsmith/blob/v1.6.0/skills/pixelsmith/references/patch-format.md>（2026-12-17 打开为 HTTP 200）
- animation-principles.md（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/skills/pixelsmith/references/animation-principles.md>（2026-12-17 打开为 HTTP 200）
- animation-principles.md（tag v1.6.0 blob）：<https://github.com/lightvu25/pixelsmith/blob/v1.6.0/skills/pixelsmith/references/animation-principles.md>（2026-12-17 打开为 HTTP 200）
- pixel-art-failure-modes.md（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/skills/pixelsmith/references/pixel-art-failure-modes.md>（2026-12-17 打开为 HTTP 200）
- pixel-art-failure-modes.md（tag v1.6.0 blob）：<https://github.com/lightvu25/pixelsmith/blob/v1.6.0/skills/pixelsmith/references/pixel-art-failure-modes.md>（2026-12-17 打开为 HTTP 200）
- wheel（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/download/v1.6.0/pixelsmith-1.6.0-py3-none-any.whl>（2026-12-17 HEAD 为 HTTP 404。未安装。不写成可下载）
- skill ZIP（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/download/v1.6.0/pixelsmith-skill-v1.6.0.zip>（2026-12-17 HEAD 为 HTTP 404。未解压。不写成可下载）
- SHA256SUMS.txt（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/download/v1.6.0/SHA256SUMS.txt>（2026-12-17 HEAD 为 HTTP 404。不写成可下载）

## 2026-12-18 新增

本轮 2 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档里的原句。本仓库不安装、不执行第三方程序，不克隆第三方仓库。

### GameDev Craft（commit 70bd3e4）

- 资源：GameDev Craft（仓库 ndragun92/gamedev-craft，默认分支提交 `70bd3e40346808d323a5b4c0b921cafe412a778f`）
- 类型：面向 Codex 与 Claude Code 的独立 Markdown Agent Skills 集合与游戏开发审查检查项，不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：直接补齐本库已有的一人开发跨游戏可复用 SOP、品质与发布控制与缺口自查，不提供具体玩法建议。未在本用户项目试用。未安装。采用理由只写 commit `70bd3e40346808d323a5b4c0b921cafe412a778f` 上已打开的文档。1. 整包审计。`skills/gamedev-craft-audit/SKILL.md` 写 Default to a **read-only review**，并写 Use **observed**, **inferred** and **untested** explicitly。README 的 Claude Code 示例写 Separate what you tested from what you inferred。同一 README 指向示例报告 `docs/example-audit.md`。该文件首句写 This is a fictional example。2. 先做样片再量产。README 技能表把 `gamedev-craft-vertical-slice` 写成 Decide what a prototype must prove, what to cut and why a player might return。3. 里程碑协作。README 写用 `gamedev-craft-director` to coordinate a playable milestone。4. 手感、视觉、音效、测试与发布。同一张技能表的 When to use it 包括 `gamedev-craft-feedback`（Tune hit feedback, resource alarms and reduced-motion alternatives）、`gamedev-craft-controls`（Trace missed inputs, focus changes, remapping and shortcut conflicts）、`gamedev-craft-movement`（Reconcile visible surfaces, collision, slopes and moving platforms）、`gamedev-craft-frame-pacing`（Investigate long frames, first-use stalls and adaptive quality）、`gamedev-craft-visual-readability`（Compare lighting, HUD treatments and effects at play scale）、`gamedev-craft-character-animation`（Match gait, contact and sound, or simplify an unreadable pose）、`gamedev-craft-audio`（Compare mixes, align signals and keep credits accurate）、`gamedev-craft-playtesting`（Reproduce feedback, isolate test tools and interpret drop-off）、`gamedev-craft-shipping`（Define ownership, review a release and write player-facing notes）、`gamedev-craft-loading`（Find the work behind a black screen or a stalled progress bar）、`gamedev-craft-recovery`（Shorten retries and make skips, checkpoints and scripted waits reliable）。5. 检查清单。`docs/lessons.md` 标题为 60 game development checks，表内编号为 1 到 60。文首写 Each question comes from an issue encountered while making Lullwood or Kringle。
- 发布/更新日：尚未发布 GitHub Release，也没有 tag。2026-12-18 的 Releases API（`per_page=20`）与 Tags API（`per_page=20`）都是空数组。本条以默认分支提交 `70bd3e40346808d323a5b4c0b921cafe412a778f` 为准。该提交说明为 “Add Game Director, a cross-client workflow and the website link”，`author.date` 与 `committer.date` 都是 2026-12-17T21:23:21Z（Asia/Shanghai 为 2026-12-18 05:23:21）。仓库 API 的 `default_branch` 为 `main`，`license.spdx_id` 为 MIT，`created_at` 为 2026-12-17T20:44:35Z，`pushed_at` 为 2026-12-17T21:23:27Z（Asia/Shanghai 为 2026-12-18 05:23:27）。默认分支提交列表（`per_page=100`）共 3 条，最新一条就是上述 SHA。更早两条是 `bab97be27e32`（2026-12-17T21:06:26Z，“Publish GameDev Craft with 18 portable skills and 60 game development checks”）与首次提交 `ecf4db8d2520`（2026-12-17T20:44:37Z，“Initial commit”，无 parent）。`created_at` 比首次提交早 2 秒。本条以首次提交的 `committer.date` 为仓库首次提交时间，不把 `created_at` 改写成同一次提交。上一提交的说明写 18 个 skill；本提交的 README 写 19 Agent Skills，并写 The audit works independently of the director and 17 specialist skills。本条以本提交的 README 与已核对的 19 个 `SKILL.md` 路径为准。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-18 打开为 HTTP 200。源码与文档链接都指向提交 `70bd3e40346808d323a5b4c0b921cafe412a778f`。
- 核实日（Asia/Shanghai）：2026-12-18
- 引擎版本与平台：README 写 The engine, rendering style and target devices come from your project。已打开的 README、LICENSE、`docs/lessons.md`、`docs/example-audit.md`、`skills/gamedev-craft-audit/SKILL.md` 与 `tools/install.py` 没有点名 Cocos Creator。这是通用、引擎无关的 Markdown 流程与审查规范，不包含 Cocos Creator 专项适配或引擎集成。本条不写成兼容 Cocos。Cocos Creator 版本与目标平台仍待确认。
- 是否已在项目试用：否（未在真实项目试用，不标试用通过）
- 是否已安装：否
- 授权：commit 上的 LICENSE 为 MIT License（Copyright (c) 2026 Nemanja Dragun）。README 写 Skills, code and written documentation are available under the MIT license。同一段写 Game screenshots have separate terms，指向 `assets/README.md`。本轮没有打开 `assets/README.md`，不把截图记成与代码同一份授权结论。仓库 API 的 `license.spdx_id` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档原句，本仓库不安装、不执行、不克隆）：
  1. 不要写成已在本用户环境执行。不要运行 `tools/install.py`，不要复制技能进游戏项目，不要克隆该仓库。
  2. README Installation 原句：Copy its entire folder from `skills/` to the appropriate location in **your game project**. No installer is required。Codex 示例目的地是 `.agents/skills/gamedev-craft-audit/SKILL.md`，调用为 `$gamedev-craft-audit`。Claude Code 示例目的地是 `.claude/skills/gamedev-craft-audit/SKILL.md`，调用为 `/gamedev-craft-audit`。跨项目个人目录是 `~/.agents/skills/` 与 `~/.claude/skills/`。同一节写 The skills follow the Agent Skills specification。
  3. 可选本地脚本 `tools/install.py` 的模块说明是 Copy selected Markdown skills to an existing project. No network or overwrite。README 写 Run these commands from the GameDev Craft directory with Python 3.12 or later，并写 The installer uses the standard library, makes no network requests and copies only skill Markdown. It checks all destinations before writing and refuses existing skill folders。脚本在 `sys.version_info < (3, 12)` 时退出，并写 Use Python 3.12 or newer, or copy the skill folder manually。`--dry-run` 的 help 是 List destinations without writing。目标目录已存在时抛出 Already present. Review the existing folder。
  4. README 写经验来自两款浏览器游戏 Lullwood 与 Kringle，并给出 opengame.io 链接。本轮没有打开这两个游戏页面，也不把页面上的玩法记成建议。

### 本条来源链接

- 仓库（github.com/ndragun92）：<https://github.com/ndragun92/gamedev-craft>（2026-12-18 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft>（2026-12-18 打开为 HTTP 200；`default_branch` main，`license.spdx_id` MIT，`created_at` 2026-12-17T20:44:35Z，`pushed_at` 2026-12-17T21:23:27Z）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft/commits?per_page=100>（2026-12-18 打开为 HTTP 200；共 3 条，最新为 `70bd3e40346808d323a5b4c0b921cafe412a778f`）
- commit 70bd3e4（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft/commits/70bd3e40346808d323a5b4c0b921cafe412a778f>（2026-12-18 打开为 HTTP 200；`committer.date` 2026-12-17T21:23:21Z）
- 首次提交（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft/commits/ecf4db8d2520>（2026-12-18 打开为 HTTP 200；`committer.date` 2026-12-17T20:44:37Z，无 parent）
- Releases API（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft/releases?per_page=20>（2026-12-18 打开为 HTTP 200；正文为 `[]`）
- Tags API（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft/tags?per_page=20>（2026-12-18 打开为 HTTP 200；正文为 `[]`）
- README（commit 70bd3e4 blob）：<https://github.com/ndragun92/gamedev-craft/blob/70bd3e40346808d323a5b4c0b921cafe412a778f/README.md>（2026-12-18 打开为 HTTP 200）
- README（commit 70bd3e4 raw）：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/70bd3e40346808d323a5b4c0b921cafe412a778f/README.md>（2026-12-18 打开为 HTTP 200）
- LICENSE（commit 70bd3e4 blob）：<https://github.com/ndragun92/gamedev-craft/blob/70bd3e40346808d323a5b4c0b921cafe412a778f/LICENSE>（2026-12-18 打开为 HTTP 200，MIT License）
- LICENSE（commit 70bd3e4 raw）：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/70bd3e40346808d323a5b4c0b921cafe412a778f/LICENSE>（2026-12-18 打开为 HTTP 200，MIT License）
- docs/lessons.md（commit 70bd3e4 blob）：<https://github.com/ndragun92/gamedev-craft/blob/70bd3e40346808d323a5b4c0b921cafe412a778f/docs/lessons.md>（2026-12-18 打开为 HTTP 200）
- docs/lessons.md（commit 70bd3e4 raw）：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/70bd3e40346808d323a5b4c0b921cafe412a778f/docs/lessons.md>（2026-12-18 打开为 HTTP 200；编号 1 到 60）
- docs/example-audit.md（commit 70bd3e4 blob）：<https://github.com/ndragun92/gamedev-craft/blob/70bd3e40346808d323a5b4c0b921cafe412a778f/docs/example-audit.md>（2026-12-18 打开为 HTTP 200）
- docs/example-audit.md（commit 70bd3e4 raw）：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/70bd3e40346808d323a5b4c0b921cafe412a778f/docs/example-audit.md>（2026-12-18 打开为 HTTP 200；首句为 fictional example）
- audit SKILL.md（commit 70bd3e4 blob）：<https://github.com/ndragun92/gamedev-craft/blob/70bd3e40346808d323a5b4c0b921cafe412a778f/skills/gamedev-craft-audit/SKILL.md>（2026-12-18 打开为 HTTP 200）
- audit SKILL.md（commit 70bd3e4 raw）：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/70bd3e40346808d323a5b4c0b921cafe412a778f/skills/gamedev-craft-audit/SKILL.md>（2026-12-18 打开为 HTTP 200）
- tools/install.py（commit 70bd3e4 blob）：<https://github.com/ndragun92/gamedev-craft/blob/70bd3e40346808d323a5b4c0b921cafe412a778f/tools/install.py>（2026-12-18 打开为 HTTP 200）
- tools/install.py（commit 70bd3e4 raw）：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/70bd3e40346808d323a5b4c0b921cafe412a778f/tools/install.py>（2026-12-18 打开为 HTTP 200。未执行）
- 其余 18 个 SKILL.md（commit 70bd3e4，只核了 HTTP 状态，没有通读正文）：`gamedev-craft-director`、`gamedev-craft-vertical-slice`、`gamedev-craft-loading`、`gamedev-craft-onboarding`、`gamedev-craft-recovery`、`gamedev-craft-controls`、`gamedev-craft-movement`、`gamedev-craft-level-design`、`gamedev-craft-encounters`、`gamedev-craft-loot`、`gamedev-craft-coop`、`gamedev-craft-audio`、`gamedev-craft-character-animation`、`gamedev-craft-feedback`、`gamedev-craft-visual-readability`、`gamedev-craft-frame-pacing`、`gamedev-craft-playtesting`、`gamedev-craft-shipping`。路径形式为 `https://raw.githubusercontent.com/ndragun92/gamedev-craft/70bd3e40346808d323a5b4c0b921cafe412a778f/skills/<name>/SKILL.md`。2026-12-18 的 HEAD 均为 HTTP 200。

### ply2d v0.1.1

- 资源：ply2d v0.1.1（仓库 danielwh2/ply2d）。同一条注明 v0.1.0 与 npm 上的 `0.0.0-stage` 占位，不另开条目。
- 类型：零 WebGL 2.5D 像素画 Sprite Stacking 渲染库、资源转换 CLI 与独立编码代理技能，不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：解决俯视角或 2.5D 像素资产要多角度旋转、逐角度手绘成本高且风格容易漂移的生产与验收问题。不提供具体玩法建议。未在本用户项目试用。未安装。采用理由只写 tag v0.1.1 上已打开的文档与 Release 正文。1. 来源可以是四视图视觉外壳，也可以是模型。README 写 Bring a `.glb`, `.obj`, `.vox`, `.aseprite`, or PNG slice strip。格式表另有一行 4 orthographic views，importer 为 `ply2d/importers/carve`，说明是 Visual-hull carving。`skills/sprite-stacking/SKILL.md` 写 Turns four orthographic views (top, side, front, back) into a visual-hull carved slice strip。2. 产出是 PNG 切片带和开放清单。README 写 `ply2d convert` writes an open `ply2d-stack/1` JSON manifest alongside each strip。3. v0.1.1 的增量写在 Release 正文：Vanilla controller 会在挂载时给普通 canvas 加上 `ply2d-canvas` 与键盘 `tabindex`；CLI 新增 `-v` / `--version`、直接检查和转换 `.stack.json`，并对 `--resolution`、`--colors`、`--frame`、`--sheet` 做整数边界校验。4. 交付前要看转盘。SKILL.md 原句是 Never ship a stack you have not rendered and looked at。同文件要求切开后先看 `check.png`，再写集成代码。
- 发布/更新日：本条以 GitHub Release `v0.1.1` 为准。Release API 的 `name` 为 ply2d v0.1.1，`published_at` 为 2026-12-17T23:14:05Z（Asia/Shanghai 为 2026-12-18 07:14:05），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`。git tag `v0.1.1` 是附注标签。tag 对象 SHA 为 `84da77556a814a7f2d7c77a952b71009e75c64bd`，`tagger.date` 为 2026-12-17T23:12:34Z（Asia/Shanghai 为 2026-12-18 07:12:34），指向 commit `d375859b6950fd9b33c91dbf69a991bbf1e4a784`。该提交说明为 “0.1.1”，`committer.date` 与 tagger 相同。npm `time["0.1.1"]` 为 2026-12-17T23:14:03.803Z（Asia/Shanghai 为 2026-12-18 07:14:03.803），比 Release `published_at` 早约 1 秒。三处时间都记下，不并成一个数字。同日首发的 `v0.1.0` 不另开条目。它的 Release `published_at` 为 2026-12-17T22:59:31Z（Asia/Shanghai 为 2026-12-18 06:59:31），`prerelease` 为 false，`draft` 为 false。附注标签的 `tagger.date` 为 2026-12-17T22:59:29Z，指向 commit `11b47df6c5e115287435f82f5c39dd6d81af46ed`。npm `time["0.1.0"]` 为 2026-12-17T23:03:37.693Z（Asia/Shanghai 为 2026-12-18 07:03:37.693）。npm 全量元数据里还有 `0.0.0-stage`，`time["0.0.0-stage"]` 与 `time.created` 都是 2026-12-17T23:00:59.875Z。该版本对象的 `description` 为 Temporary package placeholder for staged publishing，并带 `stub: true`。本轮没有打开 www.npmjs.com 页面。它不是本条采用理由。`dist-tags.latest` 为 `0.1.1`。仓库 API 的 `default_branch` 为 `main`，`license.spdx_id` 为 MIT，`created_at` 为 2026-11-20T14:32:43Z，`pushed_at` 为 2026-12-17T23:12:35Z。默认分支最新提交就是 tag v0.1.1 的 commit。tag 上 `package.json` 的 `version` 为 `0.1.1`。
- 来源链接：见下方本条来源链接。除另行注明的 HTTP 404 外，下列链接均在 2026-12-18 打开为 HTTP 200。除仓库首页、Release 页、仓库 API、Tags API、Releases API 与 npm 元数据外，源码与文档链接都指向 tag `v0.1.1`。
- 核实日（Asia/Shanghai）：2026-12-18
- 引擎版本与平台：README 的适配器表列出 Vanilla DOM（`ply2d` / `createSpriteStack`，plain 2D canvas）、React 18 / 19（`ply2d/react`）、Godot 4、Phaser 3 与 Unity。`package.json` 的 `peerDependencies.react` 为 `>=18 <20`，且 `peerDependenciesMeta.react.optional` 为 true。SKILL.md 的 description 点名 web Canvas, Godot, Unity or Phaser。tag v0.1.1 的文件树有 `adapters/godot`、`adapters/phaser`、`adapters/unity`，以及 `examples/vanilla` 与 `examples/react.tsx`。已打开的 README、LICENSE、`package.json`、SKILL.md 与这份文件树没有 Cocos Creator 适配器。本条不写成兼容 Cocos。PNG 切片带与开放的 `ply2d-stack/1` `.stack.json` 是文件格式；已列出的加载入口不含 Cocos。若用于 Cocos，需要项目自建切片渲染与加载层。Agent Skill 的安装原句是 copy the folder into `~/.claude/skills/` or `~/.agents/skills/`，客户端名单写 Claude Code, Codex, Cursor, OpenCode, Gemini CLI, Pi。Cocos Creator 版本与目标平台仍待确认。
- 是否已在项目试用：否（未在真实项目试用，不标试用通过）
- 是否已安装：否
- 授权：tag v0.1.1 的 LICENSE 为 MIT License（Copyright (c) 2026 Daniel White）。README 的 Licence 节写 MIT。`package.json` 的 `license` 为 MIT。npm 元数据的 `license` 为 MIT。仓库 API 的 `license.spdx_id` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档原句，本仓库不安装、不执行、不克隆）：
  1. 不要写成已在本用户环境执行。不要运行 `npm i ply2d`、`npx ply2d` 或 `npx skills add danielwh2/ply2d`。不要执行 Python 切片脚本。不要克隆该仓库。本轮没有下载 npm tarball。
  2. README Install 原句：Library and CLI (Node 20+ or any modern browser)，安装命令是 `npm i ply2d`。同一节写 React (`>= 18 < 20`) is an optional peer dependency. Vanilla JS, TypeScript, and the CLI have zero dependencies and do not require Python。`package.json` 没有 `dependencies` 字段。`engines.node` 为 `>=20`。徽章文案是 Zero runtime dependencies 与 No WebGL required。
  3. 技能安装原句：`npx skills add danielwh2/ply2d`，或 copy the folder into `~/.claude/skills/` or `~/.agents/skills/`。
  4. 四视图切片脚本。README 写 The Python 4-view slicer requires Python 3 with Pillow and NumPy (`pip install pillow numpy`)。SKILL.md 写 `scripts/views_to_slices.py` needs Python 3 with Pillow and NumPy。

### 本条来源链接

- 仓库（github.com/danielwh2）：<https://github.com/danielwh2/ply2d>（2026-12-18 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/danielwh2/ply2d>（2026-12-18 打开为 HTTP 200；`default_branch` main，`license.spdx_id` MIT，`created_at` 2026-11-20T14:32:43Z，`pushed_at` 2026-12-17T23:12:35Z）
- Release v0.1.1（github.com/danielwh2）：<https://github.com/danielwh2/ply2d/releases/tag/v0.1.1>（2026-12-18 打开为 HTTP 200）
- Release v0.1.0（github.com/danielwh2）：<https://github.com/danielwh2/ply2d/releases/tag/v0.1.0>（2026-12-18 打开为 HTTP 200。本条不另开该版本条目）
- Releases API v0.1.1（api.github.com）：<https://api.github.com/repos/danielwh2/ply2d/releases/tags/v0.1.1>（2026-12-18 打开为 HTTP 200；`published_at` 2026-12-17T23:14:05Z，`prerelease` false，`draft` false）
- Releases API v0.1.0（api.github.com）：<https://api.github.com/repos/danielwh2/ply2d/releases/tags/v0.1.0>（2026-12-18 打开为 HTTP 200；`published_at` 2026-12-17T22:59:31Z，`prerelease` false，`draft` false）
- Tags API（api.github.com）：<https://api.github.com/repos/danielwh2/ply2d/tags?per_page=20>（2026-12-18 打开为 HTTP 200；顺序为 `v0.1.1`、`v0.1.0`）
- git ref v0.1.1（api.github.com）：<https://api.github.com/repos/danielwh2/ply2d/git/ref/tags/v0.1.1>（2026-12-18 打开为 HTTP 200；object type 为 tag，SHA `84da77556a814a7f2d7c77a952b71009e75c64bd`）
- 附注标签 v0.1.1（api.github.com）：<https://api.github.com/repos/danielwh2/ply2d/git/tags/84da77556a814a7f2d7c77a952b71009e75c64bd>（2026-12-18 打开为 HTTP 200；`tagger.date` 2026-12-17T23:12:34Z，指向 commit `d375859b6950fd9b33c91dbf69a991bbf1e4a784`）
- 附注标签 v0.1.0（api.github.com）：<https://api.github.com/repos/danielwh2/ply2d/git/tags/a9c2caf6e00244e8438f26511fb217e5fe653feb>（2026-12-18 打开为 HTTP 200；`tagger.date` 2026-12-17T22:59:29Z，指向 commit `11b47df6c5e115287435f82f5c39dd6d81af46ed`）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/danielwh2/ply2d/commits?sha=main&per_page=3>（2026-12-18 打开为 HTTP 200；第一条即 tag v0.1.1 的提交）
- tag 文件树（api.github.com）：<https://api.github.com/repos/danielwh2/ply2d/git/trees/v0.1.1?recursive=1>（2026-12-18 打开为 HTTP 200；适配器目录为 godot、phaser、unity）
- README（tag v0.1.1 blob）：<https://github.com/danielwh2/ply2d/blob/v0.1.1/README.md>（2026-12-18 打开为 HTTP 200）
- README（tag v0.1.1 raw）：<https://raw.githubusercontent.com/danielwh2/ply2d/v0.1.1/README.md>（2026-12-18 打开为 HTTP 200）
- LICENSE（tag v0.1.1 blob）：<https://github.com/danielwh2/ply2d/blob/v0.1.1/LICENSE>（2026-12-18 打开为 HTTP 200，MIT License）
- LICENSE（tag v0.1.1 raw）：<https://raw.githubusercontent.com/danielwh2/ply2d/v0.1.1/LICENSE>（2026-12-18 打开为 HTTP 200，MIT License）
- package.json（tag v0.1.1 raw）：<https://raw.githubusercontent.com/danielwh2/ply2d/v0.1.1/package.json>（2026-12-18 打开为 HTTP 200；`version` 0.1.1，`license` MIT，无 `dependencies` 字段）
- sprite-stacking SKILL.md（tag v0.1.1 blob）：<https://github.com/danielwh2/ply2d/blob/v0.1.1/skills/sprite-stacking/SKILL.md>（2026-12-18 打开为 HTTP 200）
- sprite-stacking SKILL.md（tag v0.1.1 raw）：<https://raw.githubusercontent.com/danielwh2/ply2d/v0.1.1/skills/sprite-stacking/SKILL.md>（2026-12-18 打开为 HTTP 200）
- CHANGELOG.md（tag v0.1.1 raw）：<https://raw.githubusercontent.com/danielwh2/ply2d/v0.1.1/CHANGELOG.md>（2026-12-18 打开为 HTTP 404。该路径在 v0.1.1 不存在。增量以 Release 正文为准）
- npm 包元数据 0.1.1（registry.npmjs.org）：<https://registry.npmjs.org/ply2d/0.1.1>（2026-12-18 打开为 HTTP 200；`version` 0.1.1，`license` MIT，`gitHead` `d375859b6950fd9b33c91dbf69a991bbf1e4a784`）
- npm 包全量元数据（registry.npmjs.org）：<https://registry.npmjs.org/ply2d>（2026-12-18 打开为 HTTP 200；`dist-tags.latest` 为 0.1.1，`time["0.1.1"]` 为 2026-12-17T23:14:03.803Z）

## 2026-12-21 新增

本轮 3 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档里的原句。本仓库不安装、不执行第三方程序，不克隆第三方仓库。发行包资产只核了 HTTP 状态或 Release API 列出的文件名，没有下载、没有执行。

### awesome-gamedev-agent-skills v3.1.0

- 资源：awesome-gamedev-agent-skills v3.1.0（仓库 gamedev-skills/awesome-gamedev-agent-skills）
- 类型：开源 Agent Skills 技能包（含 router 与学科/引擎/类型/工作流技能），不是基础查阅文档，也不是 Cocos 官方或 Codex 官方产品
- 评估：文档核对
- 采用结论：这是已记录的 awesome-gamedev-agent-skills v3.0.1 的实质更新，不是新项目。本条不改写 2026-11-18 的 v2.0.0 记录，也不改写 2026-12-15 的 v3.0.1 记录。适用阶段是开发测试、手感调参、性能自查和跨对话续跑。不提供玩法建议。Game Loop 从提示生成整款游戏的流程不作为本条采用理由。README “How we checked skill selection” 写的 410 次请求和选择比例，是作者陈述，不是本仓库实测。热度不记成价值。采用理由只写 tag v3.1.0 上已打开的文档与 Release 正文。1. 技能自行启动。CHANGELOG `[3.1.0] - 2026-12-20 — Skills start on their own` 写 README、install guide 和站点上每一页安装说明都给出一行，加到项目 `AGENTS.md`（或 `CLAUDE.md` / `GEMINI.md`），让代理先打开 router。README 与 `docs/INSTALLATION.md` 的原文是 “For any game-development task, load the `router` skill first and follow the skill it points to.” README 写把这一行加到项目 `AGENTS.md`；Claude Code 在项目有 `CLAUDE.md` 时改读 `CLAUDE.md`，Gemini CLI 读 `GEMINI.md`。`docs/INSTALLATION.md` 的表把 Codex、Cursor (Grok Build)、GitHub Copilot 的放置文件写成 `AGENTS.md`。同一安装文档写 The installer doesn't write it, so add it yourself or ask your agent to。2. Router 按名称列出技能。CHANGELOG 写 The router lists every skill by name again, for apps that hide or cut skill descriptions, and tells the user which skill it is using。tag v3.1.0 的 `router/SKILL.md` 有 `## All skills`，首句是 Names only, for hosts that hide or cut descriptions. Open the one that fits by name。同一文件写 Tell the user in one short line which skills you're opening。检测表列出 Godot、Unity、Unreal、Ebitengine、Bevy、Phaser、PixiJS、three.js、Defold、LÖVE、pygame、Roblox，没有 Cocos。Gotchas 写 **Custom or unsupported engine.** Stay with it，并指向 `references/custom-engines.md`。该参考写用于 in-house engine、engine maker、unfamiliar framework，或 a known engine without a catalog skill，并写 The project remains on its existing engine。这是自定义引擎回退路径，不是 Cocos 适配。3. Game Loop 跨新对话续跑。CHANGELOG 写 It leaves the journal's location in the game's folder (kept out of Git and the project download)，并写 Every hand-over ends with a line that resumes the run from any chat。`skills/workflows/game-loop/SKILL.md` 写 When continuing earlier work, first run `scripts/game_loop.py status` from the game's folder。With no journal path it reads `.game-loop/journal`。交接句是 `Resume Game Loop from <absolute journal path>`。`references/checkpoints.md` 写 `start` writes the journal's absolute path to `.game-loop/journal` in the game's folder, so a new chat can find it. That folder ignores itself in Git. Leave it out of anything you ship。同一参考写 In a new chat, run `status` from the game's folder without a journal path. It reads `.game-loop/journal`。4. `prototype-fast`、`game-feel` 与 `performance-optimization` 恢复具体可核查项。CHANGELOG 原句是 get their concrete checks back。已打开的 tag v3.1.0 `prototype-fast/SKILL.md` 有 `## Verify`，列出从命令行启动、循环走完、调试 HUD 或 trace、原型目录之外没有改动、`BRIEF.md` 有 RESULT 行。`game-feel/SKILL.md` 的 Verify 步写 Fire the event twice 30 ms apart，并检查 time scale、trauma 与 scale tween 回到原值；换场景中途再查同一组值。description 自称 engine-neutral。本条不把这句写成兼容 Cocos。`performance-optimization/SKILL.md` 的 Core workflow 写把抱怨变成帧时数字、记录真实基线、在目标硬件上剖析接近发布的构建、分开工作时间与等待时间、先修最大成本、同一路线复测至少三轮、设预算并报告。这些检查项是文档所述，不是本仓库实测。5. 文档与基线。CHANGELOG 写 documented Codex plugin installs，以及 The install docs note Cursor's new name, Grok Build, and how its terminal app installs skills (`-a grok`)。Unity 6.7 LTS is the baseline for new Unity projects; 6.3 LTS stays supported for existing ones. The Godot skills were re-checked on Godot 4.8。Fixed 节写 `godot-multiplayer` keeps health and score on a synchronizer the server owns。已打开的 `godot-multiplayer/SKILL.md` 写 state the server decides (health, score) goes on one the server owns。这些引擎基线与 Godot 修复不记成 Cocos 结论。目录仍以 README 为准：82 skills across 12 engines。仓库布局写 `skills/` 为 82 specialized skills，`router/` 为 master router。已打开的 README、`docs/VERSION-SUPPORT.md`、`docs/INSTALLATION.md`、`router/SKILL.md` 与 `router/references/custom-engines.md` 没有点名 Cocos 或 Cocos Creator。未在本用户项目试用。
- 发布/更新日：本条以 git tag / GitHub Release `v3.1.0` 为准。轻量 tag `v3.1.0`。`git/ref/tags/v3.1.0` 的 object type 为 commit，SHA 为 `2edd54a2af7234030770e862b155057df79988be`。该提交说明为 “Release 3.1.0: skills start on their own and Game Loop resumes from a new chat (#110)”，`committer.date` 为 2026-12-20T21:23:05Z（Asia/Shanghai 为 2026-12-21 05:23:05）。Release API 的 `name` 为 Awesome GameDev 3.1 — Skills start on their own，`published_at` 为 2026-12-20T21:23:23Z（Asia/Shanghai 为 2026-12-21 05:23:23），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `2edd54a2af7234030770e862b155057df79988be`，`assets` 长度为 1，名称 `gamedev-skills.zip`，size 为 1798812。CHANGELOG 将 [3.1.0] 记为 2026-12-20。2026-12-21 的 Tags API（`per_page=20`）顺序为 `v3.1.0`、`v3.0.1`、`v3.0.0`、`v2.0.0`、`v1.1.0`、`v1.0.0`。仓库 API 的 `default_branch` 为 `main`，`license.spdx_id` 为 Apache-2.0，`pushed_at` 为 2026-12-20T21:23:22Z（Asia/Shanghai 为 2026-12-21 05:23:22）。本条以 GitHub Release v3.1.0 为准。
- 来源链接：见下方本条来源链接。除另行注明的未认证 HTTP 403 外，下列链接均在 2026-12-21 打开为 HTTP 200。除仓库首页、Release 页、仓库 API、Tags API、Releases API、git ref 与 commit API 外，源码与文档链接都指向 tag `v3.1.0`。同路径已打开的 github.com blob 页（CHANGELOG、README、INSTALLATION、VERSION-SUPPORT、LICENSE）也是 HTTP 200。
- 核实日（Asia/Shanghai）：2026-12-21
- 适用阶段：开发测试、手感调参、性能自查、跨对话续跑。Game Loop 从提示生成整款游戏的流程不作为本条采用理由。
- 引擎版本与平台：`docs/VERSION-SUPPORT.md`（tag v3.1.0）文首写 Last verified 2026-12-16。表内新项目基线为 Godot 4.8 stable、Godot 4.8 + .NET 10 SDK、Unity 6.7 LTS / 6000.7（6000.7.0f1, released 2026-12-09）for new projects，并写 Unity 6.3 LTS / 6000.3（6000.3.30f1, released 2026-12-03）stays supported for existing projects, until December 2027、Unreal Engine 5.9、Ebitengine v2.10.7 / Go 1.25+、Phaser 4.3（4.3.0）、PixiJS 8.23（8.23.0）、three.js r187（npm 0.187.0）、Bevy 0.20（0.20.1）/ Rust 1.97.1+、pygame-ce 2.5.8、LÖVE 11.5、Defold 1.14.2、Roblox（Creator Hub review 2026-11-30，Luau 0.750）。同一表的 Roblox 工具行还有 Rojo 7.7.1、selene 0.33.0、luau-lsp 1.71.0、Lune 0.11.2。表中没有 Cocos / Cocos Creator。这里的 Creator Hub 是 Roblox 文档链接，不是 Cocos Creator。同一文件写 Keep an existing project's declared engine version and lockfile unless the user asks for migration。官方受检引擎不含 Cocos。Cocos 兼容性未建立，记为不适用 / 未支持。仅可借其跨引擎方法论与 router 的自定义引擎回退路径参考，不把通用或非 Cocos 技能写成兼容 Cocos。本库的 Cocos Creator 版本与目标平台仍待确认。本条不把 Godot、Unity、Phaser 或通用 Web 技能当作 Cocos 实现。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v3.1.0 的 LICENSE 为 Apache License Version 2.0。README 的 License 节写 Apache-2.0，并指向 `NOTICE`。仓库 API 的 `license.spdx_id` 为 Apache-2.0。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不下载后执行、不克隆）：
  1. 不要写成已在本用户环境执行。不要运行 `npx skills add`，不要安装 Codex 插件，不要解压发布包，也不要执行其中的脚本。
  2. tag v3.1.0 的 `docs/INSTALLATION.md` 写 skills CLI 需要 Node.js 22.20 or later。Make a game 的命令是 `npx skills add gamedev-skills/awesome-gamedev-agent-skills -y`。同一节写安装器检测编程代理，并把 82 skills and the router 加到当前项目。省略 `-y` 可以逐个选择技能，或在替换同名文件前查看更新。
  3. 无终端的新项目：文档给的下载地址是 <https://gamedev-skills.github.io/awesome-gamedev-agent-skills/downloads/gamedev-skills.zip>。解压后在编程代理中打开 **My Game**，保留隐藏文件夹。文档写该下载包含与命令相同的 library and router，外加带 router 行的 `AGENTS.md`。该文件夹适用于读取 `.agents/skills/` 或 `.claude/skills/` 的应用。本轮没有打开该站点下载地址，也没有解压。
  4. Release v3.1.0 的资产名称是 `gamedev-skills.zip`。Release API 的 size 为 1798812。Release 正文指向 <https://github.com/gamedev-skills/awesome-gamedev-agent-skills/releases/download/v3.1.0/gamedev-skills.zip>。本轮没有下载该 ZIP，未比对文件哈希。
  5. Codex：同一安装文档的 “Gemini CLI & Codex CLI (shared location)” 写两者都读 `.agents/skills/`，一份副本同时服务两边。该节命令是 `npx skills add gamedev-skills/awesome-gamedev-agent-skills -a gemini-cli`，注释为 `or: -a codex`。Codex 也可以按原生插件安装：`codex plugin marketplace add gamedev-skills/awesome-gamedev-agent-skills`，再 `codex plugin add gamedev@awesome-gamedev-agent-skills`。Codex CLI 用 `/skills` 列出，或提及 `$router` 或 `$godot-tilemap`。这只是转录。
  6. Grok Build 终端：同一安装文档写 Cursor is now named Grok Build. Its terminal app reads `.grok/skills/` or `.claude/skills/` but not the project's `.agents/skills/`，所以 terminal users install with `-a grok`。命令原文是 `npx skills add gamedev-skills/awesome-gamedev-agent-skills -a grok -y`。本条不执行该命令。
  7. 手动复制：安装文档仍给出把技能目录复制到各客户端技能文件夹的做法。这会向客户端技能目录写入技能文件。本仓库不安装、不执行。

### 本条来源链接

- 仓库（github.com/gamedev-skills）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills>（2026-12-21 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills>（2026-12-21 经 GitHub 接口读取；`default_branch` main，`license.spdx_id` Apache-2.0，`pushed_at` 2026-12-20T21:23:22Z。同日未认证 GET 曾返回 HTTP 403，正文为 API rate limit exceeded，不记成仓库不存在）
- Release v3.1.0（github.com/gamedev-skills）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/releases/tag/v3.1.0>（2026-12-21 打开为 HTTP 200）
- Releases API v3.1.0（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/releases/tags/v3.1.0>（2026-12-21 打开为 HTTP 200；`name` Awesome GameDev 3.1 — Skills start on their own，`published_at` 2026-12-20T21:23:23Z，`prerelease` false，`draft` false，`target_commitish` `2edd54a2af7234030770e862b155057df79988be`，`assets` 长度为 1）
- Tags API（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/tags?per_page=20>（2026-12-21 打开为 HTTP 200；返回 `v3.1.0`、`v3.0.1`、`v3.0.0`、`v2.0.0`、`v1.1.0`、`v1.0.0`）
- git ref v3.1.0（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/git/ref/tags/v3.1.0>（2026-12-21 打开为 HTTP 200；object type 为 commit，SHA `2edd54a2af7234030770e862b155057df79988be`）
- commit v3.1.0（api.github.com）：<https://api.github.com/repos/gamedev-skills/awesome-gamedev-agent-skills/commits/2edd54a2af7234030770e862b155057df79988be>（2026-12-21 打开为 HTTP 200；说明 “Release 3.1.0: skills start on their own and Game Loop resumes from a new chat (#110)”，`committer.date` 2026-12-20T21:23:05Z）
- CHANGELOG（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/CHANGELOG.md>（2026-12-21 打开为 HTTP 200；顶部为 `## [3.1.0] - 2026-12-20 — Skills start on their own`）
- README（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/README.md>（2026-12-21 打开为 HTTP 200）
- INSTALLATION（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/docs/INSTALLATION.md>（2026-12-21 打开为 HTTP 200）
- VERSION-SUPPORT（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/docs/VERSION-SUPPORT.md>（2026-12-21 打开为 HTTP 200；文首 Last verified 2026-12-16）
- LICENSE（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/LICENSE>（2026-12-21 打开为 HTTP 200，Apache License Version 2.0）
- CHANGELOG（tag v3.1.0 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.1.0/CHANGELOG.md>（2026-12-21 打开为 HTTP 200）
- README（tag v3.1.0 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.1.0/README.md>（2026-12-21 打开为 HTTP 200）
- INSTALLATION（tag v3.1.0 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.1.0/docs/INSTALLATION.md>（2026-12-21 打开为 HTTP 200）
- VERSION-SUPPORT（tag v3.1.0 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.1.0/docs/VERSION-SUPPORT.md>（2026-12-21 打开为 HTTP 200）
- LICENSE（tag v3.1.0 blob）：<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/v3.1.0/LICENSE>（2026-12-21 打开为 HTTP 200）
- router SKILL.md（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/router/SKILL.md>（2026-12-21 打开为 HTTP 200）
- custom-engines.md（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/router/references/custom-engines.md>（2026-12-21 打开为 HTTP 200）
- game-loop SKILL.md（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/skills/workflows/game-loop/SKILL.md>（2026-12-21 打开为 HTTP 200）
- checkpoints.md（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/skills/workflows/game-loop/references/checkpoints.md>（2026-12-21 打开为 HTTP 200）
- prototype-fast SKILL.md（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/skills/workflows/prototype-fast/SKILL.md>（2026-12-21 打开为 HTTP 200）
- game-feel SKILL.md（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/skills/disciplines/game-feel/SKILL.md>（2026-12-21 打开为 HTTP 200）
- performance-optimization SKILL.md（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/skills/disciplines/performance-optimization/SKILL.md>（2026-12-21 打开为 HTTP 200）
- godot-multiplayer SKILL.md（tag v3.1.0 raw）：<https://raw.githubusercontent.com/gamedev-skills/awesome-gamedev-agent-skills/v3.1.0/skills/godot/godot-multiplayer/SKILL.md>（2026-12-21 打开为 HTTP 200）

### pixelcore v0.3.0

- 资源：pixelcore v0.3.0（仓库 xikhar/pixelcore）
- 类型：像素画构图/光照/校验 Agent Skill（附带零依赖 WebGL2 引擎与无头脚本），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是已记录的 pixelcore v0.2.0 的实质更新，不是新项目。本条不改写 2026-12-07 的 v0.2.0 记录。采用理由只写 tag v0.3.0 上已打开的文档与 Release 正文，服务于画风/美术一致性与动画视觉质检。不提供玩法建议。Release 与 CHANGELOG 里的测量数字、gallery 通过情况和 “Tested on one machine” 都是作者陈述，不写成我方实测。CHANGELOG `## 0.3.0` 写 Everything new is opt-in: a project made with 0.2.0 draws the same bytes on this engine, except for the fixes named under "Upgrading from 0.2.0"。1. 有序环境/色板过渡。CHANGELOG 写 `renderer.setEnvironmentSpread(prev, level, { cell, phase, window })`：每个 px 在自己的固定阈值低于 `level` 之前保持 `prev` 下的环境，之后换成当前环境；一个 px 只跨一次并保持已跨；屏幕上每个颜色都是两端之一的成品色，never a blend。`spreadStops({ count, frames, swap, fps, every, loop, light, palette })` 把整段 stop 铺在帧时钟上。`transitionPalettes(states, { keep, twin, maxTwin, max, names })` 一起做两端色板。Release 正文把 `setEnvironmentSpread` 写成 `renderer.setEnvironmentSpread(prev, level)`，并写 every colour on screen is a finished colour of one of the two, never a blend。两处签名都记下。2. 多层玩法平面投射阴影、具形日光束与烘焙后保留层。CHANGELOG 与 Release 都写 `setLayers(layers, { casters: 'all' })`，以及 `env.shafts.bars` 与 `keep: true`。CHANGELOG 还写 Plain `env.shafts` stays the haze it was。3. 角色与可读性。CHANGELOG 写 `createDog` 在 16 to 30 px 可读，十二个动作是时间的纯函数：stand, walk, trot, sit, lie, sleep, bow, bark, sniff, scratch, shake, pant。`ground: <tone>` 用于 `createBiped` 与 `createDog`；`createHero` 用 `legsOn: <tone>`，因为 hero 的 `ground` 仍是脚下的函数。Release 写 Legs that read on a dark ground。CHANGELOG 标题是 Legs that read on any ground。两处原句都记下。4. 录制帧差检查。CHANGELOG 与 Release 都写 `record.mjs --motion` reports the change per frame，并给出 mean, median, 95th percentile, max、五个最大步进及其帧，以及一行节奏：`comb`、`PULSE` 或 `LARGE STEP`。`--strip` 写出最大步进附近的六帧。5. 升级。Release 与 CHANGELOG 都有 “Upgrading from 0.2.0”。Release 写 The skill's own pages made with 0.2.0 (the starter, the five first pages, eleven scene pages of the test fixtures) draw the same bytes on the new engine，并列出可能不同的默认值与打印行。这些是作者陈述。已核 README 与 SKILL.md 没有点名 Codex、Cocos Creator、微信或 TapTap，本条不得记成兼容 Cocos。导出静态图或序列帧之后的 Cocos 导入与适配未在来源中验证。未在本用户项目试用。
- 发布/更新日：附注标签 `v0.3.0`。`git/ref/tags/v0.3.0` 的 object type 为 tag，tag object SHA 为 `c824d94d367165b6e9882a9067b3993bd053a81b`。该标签说明为 “pixelcore 0.3.0”，tagger 日期 2026-12-19T17:03:16Z（Asia/Shanghai 为 2026-12-20 01:03:16），指向 commit `8c77ab403d5a7bcc9e23e34b65d0e24f82d043ac`。该提交说明为 “pixelcore 0.3.0”，`committer.date` 为 2026-12-19T16:10:34Z（Asia/Shanghai 为 2026-12-20 00:10:34）。GitHub Release 名称 `pixelcore 0.3.0`，`published_at` 2026-12-19T17:07:51Z（Asia/Shanghai 为 2026-12-20 01:07:51），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`，`assets` 长度为 0。SKILL.md 的 `metadata.version` 为 `"0.3.0"`。CHANGELOG 以该 frontmatter 版本为准，`## 0.3.0` 即本条。2026-12-21 的 Tags API（`per_page=20`）顺序为 `v0.3.0`、`v0.2.0`。仓库 API 的 `default_branch` 为 `main`，`license.spdx_id` 为 MIT，`created_at` 为 2026-12-04T00:52:37Z，`pushed_at` 为 2026-12-19T17:03:18Z。本条以 GitHub Release v0.3.0 为准。
- 来源链接：见下方本条来源链接。除另行注明的未认证 HTTP 403 外，仓库首页、Release 页，以及下列 raw 与 blob 均在 2026-12-21 打开为 HTTP 200。除仓库首页、Release 页和仓库 API 外，源码与文档链接都指向 tag `v0.3.0`。同路径已打开的 github.com blob 页（README、CHANGELOG、LICENSE、SKILL.md）也是 HTTP 200。
- 核实日（Asia/Shanghai）：2026-12-21
- 引擎版本与平台：已核 README 与 SKILL.md 没有点名 Cocos Creator，也没有点名微信、TapTap，也没有点名 Codex。目标平台待确认。Creator 兼容性待确认。这是独立零依赖 WebGL2 像素资产与预览渲染管线，不是 Cocos Creator 运行时插件或构建工具。README 写查看作品需要带 WebGL2 的浏览器；脚本需要 Node.js 22 或更新（无头驱动用 Node 内置 WebSocket）以及 Chrome 或 Chromium，可用 `CHROME` 指定路径。可选 `ffmpeg` 用于 MP4 与 GIF，在 `PATH` 或常见安装位置查找，`PX_FFMPEG` 可覆盖；没有 ffmpeg 时 `record` 写 PNG 帧。引擎是 WebGL2 与 Web Audio，README 写 146 个无依赖的普通 ES 模块。这些是来源声明，不是本仓库实测。本库 Creator 版本与目标平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.3.0 的 LICENSE 为 MIT License（Copyright (c) 2026 Shikhar）。README 的 License 节写 MIT。SKILL.md frontmatter 的 license 为 MIT。仓库 API 的 `license.spdx_id` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。不要安装该 skill，也不要运行其 Node 脚本、无头 Chrome、ffmpeg 或 `selftest.mjs`。
  2. README Install 写：`npx skills add xikhar/pixelcore`（当前项目）、`npx skills add xikhar/pixelcore -g`（用户级）、`npx skills add xikhar/pixelcore -a claude-code`。手动安装是把 `skills/pixelcore/` 复制到 `~/.claude/skills/pixelcore/`（Claude Code），或复制到 agent 的 skills 目录。README 的例子是 `.agents/skills/pixelcore/`。该例子没有点名 Codex，本条不把它写成已官方声明支持 Codex。已核 README 与 SKILL.md 没有 `codex plugin marketplace` 命令。
  3. README Requirements 写：查看用任何带 WebGL2 的浏览器；脚本用 Node.js 22 或更新，以及 Chrome 或 Chromium；ffmpeg 可选。引擎写明没有要安装的 npm 包、打包器或 CDN。已核 README Requirements 没有另写一条网络权限。`npx skills add` 是文档里的安装命令。内置无头捕获、录制与检查脚本依赖本地运行环境。
  4. 已知限制按 CHANGELOG「Known limits」与 Release 正文记录，不改写成已验证。Release 写 Tested on one machine: macOS, Node.js 26, headless Chrome 159, ffmpeg 9.1. Windows and Node.js 22 were not run。这些都是作者陈述。
  5. 升级说明按 Release 与 CHANGELOG「Upgrading from 0.2.0」记录，不是本仓库实测。按原来的方式再安装，或手动换掉已安装的 `pixelcore` 文件夹。用 0.2.0 做的项目保留自己的 `engine/`，直到把该目录换成这一版的 `assets/engine/`。CHANGELOG 写 New and off by default: `setEnvironmentSpread`, `setLayers`' `casters`, `env.shafts.bars`, a layer's `keep`, `ground` on a body。

### 本条来源链接

- 仓库（github.com/xikhar）：<https://github.com/xikhar/pixelcore>（2026-12-21 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/xikhar/pixelcore>（2026-12-21 经 GitHub 接口读取；`created_at` 2026-12-04T00:52:37Z，`private` false，`default_branch` main，`license.spdx_id` MIT，`pushed_at` 2026-12-19T17:03:18Z。同日未认证 GET 曾返回 HTTP 403，正文为 API rate limit exceeded，不记成仓库不存在）
- Release v0.3.0（github.com/xikhar）：<https://github.com/xikhar/pixelcore/releases/tag/v0.3.0>（2026-12-21 打开为 HTTP 200）
- Releases API v0.3.0（api.github.com）：<https://api.github.com/repos/xikhar/pixelcore/releases/tags/v0.3.0>（2026-12-21 经 GitHub 接口读取；`name` pixelcore 0.3.0，`published_at` 2026-12-19T17:07:51Z，`prerelease` false，`draft` false，`assets` 长度为 0。同日未认证 GET 曾返回 HTTP 403，不记成 Release 不存在）
- Tags API（api.github.com）：<https://api.github.com/repos/xikhar/pixelcore/tags?per_page=20>（2026-12-21 打开为 HTTP 200；顺序为 `v0.3.0`、`v0.2.0`）
- git ref（api.github.com）：<https://api.github.com/repos/xikhar/pixelcore/git/ref/tags/v0.3.0>（2026-12-21 打开为 HTTP 200；object type 为 tag，SHA `c824d94d367165b6e9882a9067b3993bd053a81b`。同日更早的未认证 GET 曾返回 HTTP 403）
- git tag 对象（api.github.com）：<https://api.github.com/repos/xikhar/pixelcore/git/tags/c824d94d367165b6e9882a9067b3993bd053a81b>（2026-12-21 打开为 HTTP 200；指向 commit `8c77ab403d5a7bcc9e23e34b65d0e24f82d043ac`，tagger 日期 2026-12-19T17:03:16Z）
- commit v0.3.0（api.github.com）：<https://api.github.com/repos/xikhar/pixelcore/commits/8c77ab403d5a7bcc9e23e34b65d0e24f82d043ac>（2026-12-21 打开为 HTTP 200；说明 “pixelcore 0.3.0”，`committer.date` 2026-12-19T16:10:34Z）
- README（tag v0.3.0 raw）：<https://raw.githubusercontent.com/xikhar/pixelcore/v0.3.0/README.md>（2026-12-21 打开为 HTTP 200）
- README（tag v0.3.0 blob）：<https://github.com/xikhar/pixelcore/blob/v0.3.0/README.md>（2026-12-21 打开为 HTTP 200）
- CHANGELOG（tag v0.3.0 raw）：<https://raw.githubusercontent.com/xikhar/pixelcore/v0.3.0/CHANGELOG.md>（2026-12-21 打开为 HTTP 200）
- CHANGELOG（tag v0.3.0 blob）：<https://github.com/xikhar/pixelcore/blob/v0.3.0/CHANGELOG.md>（2026-12-21 打开为 HTTP 200）
- LICENSE（tag v0.3.0 raw）：<https://raw.githubusercontent.com/xikhar/pixelcore/v0.3.0/LICENSE>（2026-12-21 打开为 HTTP 200，MIT License）
- LICENSE（tag v0.3.0 blob）：<https://github.com/xikhar/pixelcore/blob/v0.3.0/LICENSE>（2026-12-21 打开为 HTTP 200）
- SKILL.md（tag v0.3.0 raw）：<https://raw.githubusercontent.com/xikhar/pixelcore/v0.3.0/skills/pixelcore/SKILL.md>（2026-12-21 打开为 HTTP 200；`metadata.version` 为 `"0.3.0"`，frontmatter license 为 MIT）
- SKILL.md（tag v0.3.0 blob）：<https://github.com/xikhar/pixelcore/blob/v0.3.0/skills/pixelcore/SKILL.md>（2026-12-21 打开为 HTTP 200）

### Funplay MCP for Cocos v0.8.0

- 资源：Funplay MCP for Cocos v0.8.0（仓库 FunplayAI/funplay-cocos-mcp，npm 包 funplay-cocos-mcp）。同一条注明 v0.7.9，不另开条目。
- 类型：Cocos Creator 编辑器扩展 / MCP 工具（含内置 project skills），不是基础查阅文档
- 评估：文档核对
- 采用结论：这是已记录的 Codex + Cocos 编辑器联调候选接入点的实质更新。上次入库是 2026-12-07 的 v0.7.8。本条不改写 2026-11-12 的 v0.7.2 记录，也不改写 v0.7.5 与 v0.7.8 记录。本条主要采用理由是 v0.8.0 对 `invoke_component_method` 的参数类型与工具 Schema 的修复。Release 正文与 tag 上 CHANGELOG 的 [0.8.0] 都写：`invoke_component_method` now accepts `argsJson` for mixed arguments such as `[42,true,{"x":1}]`. Use `args` for literal strings. The server still accepts native mixed arrays from existing clients。同一处 Fixed 写：Fixed missing array item types that could cause Gemini to reject the tool list when `invoke_component_method` or any of the five input simulation tools was enabled. Reconnect your MCP client after updating the Creator extension to refresh the tool definitions。README 的 Calling component methods 写：Use `"args": ["start", "001"]` for literal strings。For numbers, booleans, objects or nested arrays, use `"argsJson": "[42,true,{\"x\":1}]"` to preserve types in clients that validate input schemas, including Gemini。Supply only one field, or omit both for a method with no arguments。这与开发、测试流程相关。同一窗口内的 v0.7.9 并入本条，但不作为主要采用理由。v0.7.9（CHANGELOG 日期 2026-12-07；GitHub Release 名称 `v0.7.9`，`published_at` 2026-12-07T13:16:14Z，`prerelease` 为 false）修复 Restored Funplay menus on Cocos Creator 3.8.0 and adapted Builder to its embedded Node runtime and native task messages。此前本库没有单独记录 v0.7.9。tag 上 package.json 的 `editor` 字段为 `>=3.8.0`；同 tag 的 `readme.en.md` 写 Requires Cocos Creator 3.8.0 or later，`readme.zh.md` 写需要 Cocos Creator 3.8.0 或更高版本。这是文档与 manifest 声明，不是本仓库实测。README 与 README_CN 仍点名 Codex。未在本用户项目试用。同 tag README 的 Before You Start 写默认 `core` 档暴露 42 个工具、`full` 为全部 109 个工具。README_CN 的 Why This Project 写 109 个内置工具。这是同页或跨页数字，本条不把任一数字当作我方清点，也不当作采用理由。
- 发布/更新日：轻量 tag `v0.8.0`。`git/ref/tags/v0.8.0` 的 object type 为 commit，SHA 为 `f933c854a20255cde5329aa10a1edfea19a1c761`。该提交说明为 “Release v0.8.0”，`committer.date` 为 2026-12-15T10:28:29Z（Asia/Shanghai 为 2026-12-15 18:28:29）。GitHub Release 名称 `v0.8.0`，`published_at` 2026-12-15T10:29:21Z（Asia/Shanghai 为 2026-12-15 18:29:21），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`。CHANGELOG 将 [0.8.0] 记为 2026-12-15。npm registry 包文档的 `time["0.8.0"]` 为 2026-12-15T10:33:45.668Z；`dist-tags.latest` 为 `0.8.0`。tag 上 package.json 的 `version` 为 `0.8.0`；registry 上该版本的 `gitHead` 同为上述 SHA。2026-12-21 打开的 Cocos 商店页显示版本 v0.8.0，最近更新时间 2026-12-18，Creator版本要求 v3.8.8，标价免费。本条的 v0.8.0 以 GitHub Release 与 npm registry 为准，商店页日期与仓库声明并存记下。`https://www.npmjs.com/package/funplay-cocos-mcp` 直接请求返回 HTTP 403，正文是 Cloudflare 拦截页（标题 “Just a moment...”），不记成页面不存在；包与版本以 registry 为准。2026-12-21 的 Tags API（`per_page=10`）最新为 `v0.8.0`，其下为 `v0.7.9`、`v0.7.8`。
- 来源链接：见下方本条来源链接。除另行注明的 HTTP 403 外，下列仓库首页、Release 页、raw、registry 与商店页均在 2026-12-21 用 HTTP GET 打开为 200。除仓库首页、Release 页、商店页、registry 与 Releases API 外，源码与文档链接都指向 tag `v0.8.0`。同路径已打开的 github.com blob 页（CHANGELOG、README、LICENSE）也是 HTTP 200。
- 核实日（Asia/Shanghai）：2026-12-21
- 引擎版本与平台：商店页写 Creator版本要求 v3.8.8。仓库 README 与 README_CN 的徽章写 Cocos Creator 3.8+。v0.8.0 的扩展 manifest（package.json 的 `editor`）声明 `>=3.8.0`；`readme.en.md` 与 `readme.zh.md` 写 3.8.0 或更高版本。这些是来源声明，并存记下。4.0 兼容性在已核来源中未说明，待确认。目标平台待确认。Creator 兼容性（对用户项目）保持待确认。本仓库全局「Cocos Creator 版本：待确认」不因本条改写。不把工具声明的 3.8.0 或商店页的 v3.8.8 记为用户项目版本。README 写明该扩展是 Editor-only，用于自动化 Cocos Creator，不应给最终游戏包添加运行时依赖。README_CN 写这是一个仅限 Editor 的扩展。商店页「支持平台」一栏写的是 `Android | IOS | HTML5`，不记为该扩展的运行平台。npm 包声明 `engines.node` 为 `>=18`。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.8.0 的 LICENSE 为 MIT License（Copyright (c) 2026 Funplay）。package.json 的 `license` 字段为 `MIT`。npm 元数据的 `license` 为 MIT。商店页标价为免费。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。不要安装或执行该扩展、npm 包、脚本或测试。
  2. 需在 Cocos Creator 中安装扩展。要用 v0.8.0，应以 GitHub Release 的 `Funplay.CocosMcp.v0.8.0.zip` 为准。Release 正文的校验命令是 `shasum -a 256 -c SHA256SUMS.txt`，同页还列出 `release-manifest.json`。README 写非 git 安装是从 GitHub Releases 下载 `Funplay.CocosMcp.v<version>.zip`，解压后把 `funplay-cocos-mcp` 放进项目 `extensions/`。本轮没有下载该 ZIP，也没有执行校验命令。
  3. 编辑器内嵌 HTTP MCP。README 写新项目使用 `20000–29999` 内的稳定项目派生端口；已保存配置保留固定端口（包括 `8765`）。示例 URL 仍为 `http://127.0.0.1:8765/`。配置端口被占用时回退到下一个可用端口，应使用面板显示的实际 URL。
  4. Codex 一键配置仍写入 `$CODEX_HOME/config.toml`（默认 `~/.codex/config.toml`）。示例为 `[mcp_servers.funplay_cocos]`，`url = "http://127.0.0.1:8765/"`。README 写手动参考示例时，要把旧名称 `funplay_cocos` 和端口 `8765` 换成面板显示的名称和 URL。
  5. 全局安装路径：macOS / Linux 为 `~/.CocosCreator/builtin-extensions/<Creator version>/funplay-cocos-mcp`，Windows 为 `%USERPROFILE%\.CocosCreator\builtin-extensions\<Creator version>\funplay-cocos-mcp`。一键更新与 Install for All Projects 会下载 GitHub Release zip 并校验 `SHA256SUMS.txt`。
  6. Project Skills 管理内置 `funplay-cocos-mcp-workflow`（v4）与 `funplay-cocos-ui-composition`（v5）。README 写覆盖全部 13 个一键客户端。Codex、Antigravity 与 Pi 共用 `.agents/skills`。
  7. README 写，若客户端要本地 stdio，可在编辑器服务已启动后 `npm install -g funplay-cocos-mcp`，或 `npx funplay-cocos-mcp --url http://127.0.0.1:8765/`，把 stdio 桥到编辑器内 HTTP。package.json 的 `engines.node` 为 `>=18`。Release 正文还写 npm 发布 `funplay-cocos-mcp@0.8.0`，以及 MCP Registry `io.github.FunplayAI/funplay-cocos-mcp` version `0.8.0`。本条不执行这些命令，也没有打开 MCP Registry 页面。
  8. `execute_javascript` 安全检查默认开启，会拦截明显的删除/截断、原始可写流、路径穿越、用户/系统绝对路径和 `child_process`。这是防护栏，不是完整沙箱；单次调用可传 `safety_checks: false`。已暴露的 MCP 工具会直接执行，扩展内没有额外审批开关。文件工具和 `cocos://asset/path/...` 资源限制在当前 Cocos 项目根目录。文档所述权限包括 MCP 客户端读写当前 Creator 场景、调用组件方法、模拟输入及触发 Builder 构建任务。

### 本条来源链接

- 仓库（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp>（2026-12-21 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp>（2026-12-21 打开为 HTTP 200；`default_branch` main，`license.spdx_id` MIT，`pushed_at` 2026-12-15T10:28:43Z）
- Release v0.8.0（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp/releases/tag/v0.8.0>（2026-12-21 打开为 HTTP 200）
- Release v0.7.9（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp/releases/tag/v0.7.9>（2026-12-21 打开为 HTTP 200。本条不另开该版本条目）
- Releases API v0.8.0（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/releases/tags/v0.8.0>（2026-12-21 打开为 HTTP 200；`name` v0.8.0，`published_at` 2026-12-15T10:29:21Z，`prerelease` false，`draft` false）
- Releases API v0.7.9（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/releases/tags/v0.7.9>（2026-12-21 打开为 HTTP 200；`published_at` 2026-12-07T13:16:14Z，`prerelease` false）
- Tags API（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/tags?per_page=10>（2026-12-21 打开为 HTTP 200；最新为 `v0.8.0`，其下为 `v0.7.9`）
- git ref（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/git/ref/tags/v0.8.0>（2026-12-21 打开为 HTTP 200；object type 为 commit，SHA `f933c854a20255cde5329aa10a1edfea19a1c761`）
- commit v0.8.0（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/commits/f933c854a20255cde5329aa10a1edfea19a1c761>（2026-12-21 打开为 HTTP 200；说明 “Release v0.8.0”，`committer.date` 2026-12-15T10:28:29Z）
- CHANGELOG（tag v0.8.0 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.0/CHANGELOG.md>（2026-12-21 打开为 HTTP 200；[0.8.0] 日期 2026-12-15，其下有 [0.7.9] 日期 2026-12-07）
- CHANGELOG（tag v0.8.0 blob）：<https://github.com/FunplayAI/funplay-cocos-mcp/blob/v0.8.0/CHANGELOG.md>（2026-12-21 打开为 HTTP 200）
- CHANGELOG（tag v0.7.9 raw，对照）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.7.9/CHANGELOG.md>（2026-12-21 打开为 HTTP 200；[0.7.9] 日期 2026-12-07）
- README（tag v0.8.0 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.0/README.md>（2026-12-21 打开为 HTTP 200）
- README（tag v0.8.0 blob）：<https://github.com/FunplayAI/funplay-cocos-mcp/blob/v0.8.0/README.md>（2026-12-21 打开为 HTTP 200）
- README_CN（tag v0.8.0 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.0/README_CN.md>（2026-12-21 打开为 HTTP 200）
- LICENSE（tag v0.8.0 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.0/LICENSE>（2026-12-21 打开为 HTTP 200，MIT License）
- LICENSE（tag v0.8.0 blob）：<https://github.com/FunplayAI/funplay-cocos-mcp/blob/v0.8.0/LICENSE>（2026-12-21 打开为 HTTP 200）
- package.json（tag v0.8.0 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.0/package.json>（2026-12-21 打开为 HTTP 200；`version` 0.8.0，`editor` 为 `>=3.8.0`，`engines.node` 为 `>=18`）
- readme.en.md（tag v0.8.0 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.0/readme.en.md>（2026-12-21 打开为 HTTP 200；写 Cocos Creator 3.8.0 or later）
- readme.zh.md（tag v0.8.0 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.0/readme.zh.md>（2026-12-21 打开为 HTTP 200；写 Cocos Creator 3.8.0 或更高版本）
- npm registry 版本 0.8.0：<https://registry.npmjs.org/funplay-cocos-mcp/0.8.0>（2026-12-21 打开为 HTTP 200；`version` 0.8.0，`gitHead` 为上述 SHA，`engines.node` 为 `>=18`）
- npm registry 包文档（含 time 与 dist-tags）：<https://registry.npmjs.org/funplay-cocos-mcp>（2026-12-21 打开为 HTTP 200；`dist-tags.latest` 为 `0.8.0`，`time["0.8.0"]` 为 2026-12-15T10:33:45.668Z）
- npmjs.com 包页（Cloudflare 拦截，不记成不存在）：<https://www.npmjs.com/package/funplay-cocos-mcp>（2026-12-21 直接请求为 HTTP 403）
- Cocos 商店页（store.cocos.com，页面显示 v0.8.0）：<https://store.cocos.com/app/detail/8913>（2026-12-21 打开为 HTTP 200；版本 v0.8.0，最近更新时间 2026-12-18，Creator版本要求 v3.8.8）

## 2026-12-22 新增

本轮 3 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档里的原句。本仓库不安装、不执行第三方程序，不克隆第三方仓库。发行包与 npm 元数据只做只读查看，没有执行。

### TapTap CLI（官方）v2026.12.20

- 资源：TapTap CLI（官方）v2026.12.20（npm 包 `@taptap/cli`）。同一条覆盖 v2026.12.16、v2026.12.17 与 v2026.12.19，不另开条目。
- 类型：平台发布与小游戏/H5 排查 CLI + Agent Skill，不是基础查阅文档，也不是 Cocos 引擎工具
- 评估：文档核对
- 采用结论：这是已记录的 TapTap CLI v2026.12.15 的实质更新，不是新项目。本条不改写 2026-12-16 的 v2026.12.15 记录。采用理由只写已打开的 v2026.12.20 文档与 CHANGELOG，服务于测试、构建校验、提审发布与线上运营排查。不提供玩法建议。它不是 Cocos 引擎工具。不写成兼容 Cocos。未在本用户项目试用。未安装。涉及发布、绑定、提审等外部写操作前须经人工明确确认。1. v2026.12.20。包内 CHANGELOG `[v2026.12.20] - 2026-12-20` 写：The app editing Skill now guides agents to confirm the ad setting for the H5 or TapTap Maker build under review when the API exposes that choice (#319)。Use `development capabilities update` to check runtime support for `tap.getUpdateManager`. The H5 code checker now warns when a game calls this unsupported API (#335)。`package-management diagnose-package-type` now explains why a first H5 upload is blocked and suggests the next step (#330)。Mini-game build and upload checks now flag a missing or empty `game.js`. Use `development troubleshoot mini-app-package` to investigate a blank screen on a test device (#336)。官方中文更新日志 2026-12-20 写：提审 H5 或 TapTap 制造游戏时，若尚未设置小游戏广告，助手会请你确认是否开启；首次上传 H5 包体受阻、包体与所选平台冲突，或制造游戏隐私扫描受限时，CLI 会提示如何处理；小游戏构建和上传会检查 `game.js` 是否缺失或为空。H5 代码检查会提示不支持的 `tap.getUpdateManager` 调用。英文更新日志同一日期、同一版本号相互对应。中英站点没有写出 `development capabilities update`、`package-management diagnose-package-type` 与 `development troubleshoot mini-app-package` 这几个命令名；包内 CHANGELOG 没有把「包体与所选平台冲突」和「制造游戏隐私扫描受限」写成单独句子。两套原句都记下，不并成一句。2. v2026.12.19。包内 CHANGELOG 写：With `app +publish-game`, an explicit request to publish an H5 build or APK can upload the build, bind it, submit it for review and open configured platforms after approval (#338)。`upload-pc-package` and `upload-apk` now reject mismatched builds before transfer, including in dry runs. For Windows ZIPs, the CLI checks explicit and inherited launch paths and lists available executables on a mismatch。官方中文写：用 `app +publish-game` 上传 H5 或 APK 包体、绑定草稿并提审，审核通过后自动上线；上传 APK 或 Windows 包体前会检查文件类型。预览 H5 游戏时，可查看全屏布局和安全区建议。包内 CHANGELOG 另有 CI 节：Pull requests now run the shared AI review workflow (#339)。该 CI 句不作为采用理由。中英站点没有写出 dry run 拦截与 Windows ZIP 启动路径校验；包内 CHANGELOG 没有写出 H5 全屏布局和安全区建议。两套原句都记下。3. v2026.12.16 与 v2026.12.17。包内 CHANGELOG `[v2026.12.16]` 写 `taptap-cli new-version` 管理更新预约页、配置礼包并安排发布，以及 `taptap-cli image-gallery` 管理图集活动、浏览投稿、配置名次奖品，并在本地规划与校验画廊图集。`[v2026.12.17]` 写 `player-feedback +complain-reviews` 可预览最多 100 条投诉，确认后按相同理由分批提交最多 50 条，以及 `player-feedback get-complaint-candidates` 按原评价 ID 查询投诉状态。官方中文 2026-12-16 与 2026-12-17 对应写出 `new-version`、`image-gallery` 与国内商店批量投诉。2026-12-17 中英站点还写了 H5/WebGL 本地预览、小游戏局域网扫码、游戏生态服务批量同步、排行榜客户端编号与隐私声明扫描提示。这些句子在包内 CHANGELOG 的 `[v2026.12.17]` 中没有出现。两套原句都记下，不把站点多出的句子改写成包内 CHANGELOG 已写。npm 与两份更新日志在 v2026.12.15 之后没有 `2026.12.18`。`https://registry.npmjs.org/@taptap/cli/2026.12.18` 为 HTTP 404。
- 发布/更新日：npm `dist-tags.latest` 为 `2026.12.20`。`time["2026.12.20"]` 为 `2026-12-21T08:39:20.056Z`（Asia/Shanghai 为 2026-12-21 16:39:20.056）。包内 CHANGELOG 日期为 2026-12-20。官方中英文更新日志标题日期同为 2026-12-20。`time["2026.12.19"]` 为 `2026-12-21T03:09:44.358Z`。`time["2026.12.17"]` 为 `2026-12-18T10:22:38.909Z`。`time["2026.12.16"]` 为 `2026-12-16T08:19:02.297Z`。此前 2026-12-16 已归档 v2026.12.15。`package.json` 的 `version` 为 `2026.12.20`。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-22 打开为 HTTP 200。`@taptap/cli@2026.12.18` 的 registry 地址为 HTTP 404，不记成已发布版本。
- 核实日（Asia/Shanghai）：2026-12-22
- 适用阶段：测试、构建校验、提审发布与线上运营排查
- 引擎版本与平台：官方定位面向 TapTap 开发者。README 写覆盖账号与游戏、游戏创建、资料维护、上架资质、审核发布、包体管理等；包体管理写上传和管理 APK、Windows、H5 包。CHANGELOG 点名 H5、TapTap Maker / TapTap 制造与小游戏。不限定具体游戏引擎。已打开的 CHANGELOG、README.zh.md、`package.json` 与官方更新日志没有把本 CLI 写成 Cocos 构建工具。不代表与本库待确认的 Cocos Creator 版本已实测通过。各小游戏平台、TapTap 应用分发、TapTap 小游戏不是同一件事。Node.js `>=16`（README.zh.md 写 Node.js `v16`+；`package.json` 的 `engines.node` 为 `>=16`）。本库的 Cocos Creator 版本与目标平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：包内 LICENSE 为 MIT License（Copyright (c) 2026 TapTap）。`package.json` 的 `license` 为 MIT。npm registry 的 License 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不登录、不执行）：
  1. 不要写成已在本用户环境执行。不写入任何凭证。本轮只打开 registry、jsDelivr 与官方文档，没有执行包内二进制或脚本。
  2. `@taptap/cli` 通过 npm 安装。README 安装命令是 `npm i -g @taptap/cli`。`package.json` 的 bin 为 `taptap-cli`，指向 `scripts/run.js`。`engines.node` 为 `>=16`。
  3. 调用 TapTap 开放/开发者接口时需对应开发者账号凭据与网络访问。README 写已注册并完成必要认证的 TapTap 开发者账号。`auth login` 在本机保存登录凭证（token）。
  4. 写操作支持 `--dry-run` 预览。`app +publish-game`、包体上传、绑定与提审属于外部写操作。本条不执行这些命令。

### 本条来源链接

- npm registry 版本 2026.12.20：<https://registry.npmjs.org/@taptap/cli/2026.12.20>（2026-12-22 打开为 HTTP 200）
- npm registry 包文档（含 time 与 dist-tags）：<https://registry.npmjs.org/@taptap/cli>（2026-12-22 打开为 HTTP 200；`dist-tags.latest` 为 `2026.12.20`，`time["2026.12.20"]` 为 2026-12-21T08:39:20.056Z）
- npm registry 版本 2026.12.18：<https://registry.npmjs.org/@taptap/cli/2026.12.18>（2026-12-22 打开为 HTTP 404。更新日志与 npm 版本列表均无此版本）
- 包内 CHANGELOG（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.20/CHANGELOG.md>（2026-12-22 打开为 HTTP 200；顶部为 `[v2026.12.20] - 2026-12-20`）
- 包内 package.json（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.20/package.json>（2026-12-22 打开为 HTTP 200；`version` 2026.12.20，`license` MIT，`engines.node` 为 `>=16`，bin 为 `taptap-cli`）
- 包内 LICENSE（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.20/LICENSE>（2026-12-22 打开为 HTTP 200，MIT License）
- 包内 README.zh.md（cdn.jsdelivr.net）：<https://cdn.jsdelivr.net/npm/@taptap/cli@2026.12.20/README.zh.md>（2026-12-22 打开为 HTTP 200；写 Node.js `v16`+）
- 官方文档 Changelog：<https://developer.taptap.cn/v3/cli/changelog/>（2026-12-22 打开为 HTTP 200）
- 官方英文 Changelog：<https://developer.taptap.cn/v3/cli/en/changelog/>（2026-12-22 打开为 HTTP 200）
- 官方文档 Skill Reference：<https://developer.taptap.cn/v3/cli/skill-reference/>（2026-12-22 打开为 HTTP 200）

### GameDev Superpowers v0.6.0（commit fe73853）

- 资源：GameDev Superpowers（仓库 gamedev-superpowers/gamedev-superpowers，`.codex-plugin/plugin.json` 版本 `0.6.0`，commit `fe73853ff9500f4822524ad42b2354804028f9a9`）
- 类型：跨引擎通用游戏开发诊断与验证 Skill 插件（Codex / Claude Code / SKILL.md），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：针对模糊反馈做诊断与改后测量，契合跨游戏可复用 SOP 与手感/美术/音效质检需求。不提供玩法建议。未在本用户项目试用。未安装。采用理由只写 commit `fe73853ff9500f4822524ad42b2354804028f9a9` 上已打开的文档。1. `gamedev` 技能。SKILL.md 的 description 写 Method and technique reference for game development in any engine or language。工作流要求先读代码，把完成标准写成可测量结果，列出全部成因与不可破坏项，再检索课页做交叉核对。README 表把 “the jump sucks”、“combat feels weak”、“the art feels off”、“it lags when the boss spawns” 写成症状到检查项的例子。SKILL.md 写 `python scripts/find.py` searches 320 lessons。README 一处写 320 game development techniques across 30 chapters，另一处写 312 lessons。两处数字都记下，不并成一个。课页含 shipping bar：what a shipped version does that a first working version leaves out。2. `game-verify`。SKILL.md 写改前改后测量，引擎表只列 Godot 4、Unity 6、Unreal 5 与 Browser。已打开的 README、plugin.json、两份 SKILL.md 与 `hooks/game-project.sh` 没有点名 Cocos Creator。`game-verify` 的无头验证配方不含 Cocos Creator。Cocos 专用脚本记为不适用 / 未支持。仅跨引擎方法论与 Web 预览验证思路可参考。不可将其 `game-verify` 引擎脚本直接当作 Cocos 兼容工具使用。3. 会话 hook。README 写 `hooks/game-project.sh` 在会话启动时查找游戏项目文件名与清单，找到则加入短注。hook 正文按 Godot、Unity、Unreal、GameMaker、Defold、LÖVE、若干 web / Rust / Python / .NET / C/C++ 库以及浏览器 canvas 循环识别，没有 Cocos 或 `settings` / Creator 工程文件。这是 hook 识别范围，不是本仓库实测。
- 发布/更新日：尚未发布 GitHub Release，也没有 tag。2026-12-22 的 Releases 与 Tags 列表都是空数组。本条以 `.codex-plugin/plugin.json` 的 `version` `0.6.0` 与 commit SHA 记录。仓库 API 的 `created_at` 为 2026-12-16T12:04:54Z（Asia/Shanghai 为 2026-12-16 20:04:54），`license.spdx_id` 为 MIT，`default_branch` 为 `main`，`pushed_at` 为 2026-12-21T22:58:46Z。默认分支最新提交就是 `fe73853ff9500f4822524ad42b2354804028f9a9`。该提交说明为 “Merge pull request #106 from coffeewhistle/lesson/radiance-cascades”，`author.date` 与 `committer.date` 都是 2026-12-21T22:58:46Z（Asia/Shanghai 为 2026-12-22 06:58:46）。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-22 打开为 HTTP 200。源码与文档链接都指向 commit `fe73853ff9500f4822524ad42b2354804028f9a9`。
- 核实日（Asia/Shanghai）：2026-12-22
- 适用阶段：手感调参、美术/可读性排查、音效与性能诊断、改动前后量化验证
- 引擎版本与平台：官方支持 Codex 插件与 `SKILL.md` 代理。README 安装节列出 Claude Code、Codex，以及 Cursor, Gemini CLI, Copilot and other agents that read `SKILL.md`。`gamedev` 技能自称 any engine or language。plugin.json 的 keywords 为 gamedev、game-design、unity、unreal、godot、skills，没有 Cocos。`game-verify` 无头验证只覆盖 Godot、Unity、Unreal 与浏览器/Web。本条不写成兼容 Cocos。本库的 Cocos Creator 版本与目标平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：commit 上的 LICENSE 为 MIT License（Copyright (c) 2026 GameDev Superpowers contributors）。README 的 License 节指向 LICENSE。plugin.json 的 `license` 为 MIT。仓库 API 的 `license.spdx_id` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行、不克隆）：
  1. 不要写成已在本用户环境执行。不要运行 `codex plugin marketplace add`、`codex plugin add` 或 `npx skills add`。不要执行 `hooks/game-project.sh` 或 `python scripts/find.py`。不要克隆该仓库。
  2. Codex 安装原句：`codex plugin marketplace add gamedev-superpowers/gamedev-superpowers` 与 `codex plugin add gamedev-superpowers@gamedev-superpowers`。
  3. 其他代理：`npx skills add gamedev-superpowers/gamedev-superpowers`。README 写 `npx skills add` installs the skills without the hook。
  4. 插件含会话启动脚本 `hooks/game-project.sh`。README 写它是 POSIX shell script，reads file names and a few manifest files, writes nothing and uses no network。Codex asks you to review a plugin's hooks before they run。亦可把同一段说明写入项目 `AGENTS.md` 或 `CLAUDE.md` 以跳过 hook。
  5. 检索脚本：SKILL.md 写 `python scripts/find.py`，路径相对该 skill 目录。已打开的 `skills/gamedev/scripts/find.py` 首行是 `#!/usr/bin/env python3`，并写 Standard library only。README Develop 节写 Requires Python 3.11+ and Node 22+，那是仓库开发依赖，不改写成 skill 检索的最低版本。

### 本条来源链接

- 仓库主页：<https://github.com/gamedev-superpowers/gamedev-superpowers>（2026-12-22 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/gamedev-superpowers/gamedev-superpowers>（2026-12-22 经 GitHub 接口读取；`created_at` 2026-12-16T12:04:54Z，`license.spdx_id` MIT，`pushed_at` 2026-12-21T22:58:46Z，`default_branch` main）
- 提交 fe73853：<https://github.com/gamedev-superpowers/gamedev-superpowers/commit/fe73853ff9500f4822524ad42b2354804028f9a9>（2026-12-22 打开为 HTTP 200）
- commit API：<https://api.github.com/repos/gamedev-superpowers/gamedev-superpowers/commits/fe73853ff9500f4822524ad42b2354804028f9a9>（2026-12-22 经 GitHub 接口读取；`committer.date` 2026-12-21T22:58:46Z）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/gamedev-superpowers/gamedev-superpowers/commits?sha=main&per_page=3>（2026-12-22 经 GitHub 接口读取；第一条即 `fe73853ff9500f4822524ad42b2354804028f9a9`）
- Releases API（api.github.com）：<https://api.github.com/repos/gamedev-superpowers/gamedev-superpowers/releases>（2026-12-22 经 GitHub 接口读取；空数组）
- Tags API（api.github.com）：<https://api.github.com/repos/gamedev-superpowers/gamedev-superpowers/tags>（2026-12-22 经 GitHub 接口读取；空数组）
- README：<https://raw.githubusercontent.com/gamedev-superpowers/gamedev-superpowers/fe73853ff9500f4822524ad42b2354804028f9a9/README.md>（2026-12-22 打开为 HTTP 200）
- LICENSE：<https://raw.githubusercontent.com/gamedev-superpowers/gamedev-superpowers/fe73853ff9500f4822524ad42b2354804028f9a9/LICENSE>（2026-12-22 打开为 HTTP 200，MIT License）
- Codex 插件清单：<https://raw.githubusercontent.com/gamedev-superpowers/gamedev-superpowers/fe73853ff9500f4822524ad42b2354804028f9a9/.codex-plugin/plugin.json>（2026-12-22 打开为 HTTP 200；`version` 0.6.0，`license` MIT）
- gamedev SKILL.md：<https://raw.githubusercontent.com/gamedev-superpowers/gamedev-superpowers/fe73853ff9500f4822524ad42b2354804028f9a9/skills/gamedev/SKILL.md>（2026-12-22 打开为 HTTP 200）
- game-verify SKILL.md：<https://raw.githubusercontent.com/gamedev-superpowers/gamedev-superpowers/fe73853ff9500f4822524ad42b2354804028f9a9/skills/game-verify/SKILL.md>（2026-12-22 打开为 HTTP 200）
- hooks/game-project.sh：<https://raw.githubusercontent.com/gamedev-superpowers/gamedev-superpowers/fe73853ff9500f4822524ad42b2354804028f9a9/hooks/game-project.sh>（2026-12-22 打开为 HTTP 200。未执行）
- skills/gamedev/scripts/find.py：<https://raw.githubusercontent.com/gamedev-superpowers/gamedev-superpowers/fe73853ff9500f4822524ad42b2354804028f9a9/skills/gamedev/scripts/find.py>（2026-12-22 打开为 HTTP 200。未执行）

### GameDev Craft（commit 81f8576）

- 资源：GameDev Craft（仓库 ndragun92/gamedev-craft，commit `81f8576c1e7e24d97fc2ea39621a369d3888f760`）
- 类型：跨客户端、跨引擎通用游戏开发专项 Skill 集（文档核对增量更新），不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是已记录的 GameDev Craft（commit `70bd3e4`）的实质更新，不是新项目。本条不改写 2026-12-18 的记录。采用理由只写 commit `81f8576c1e7e24d97fc2ea39621a369d3888f760` 上已打开的文档。不提供玩法建议。未在本用户项目试用。未安装。1. 新增 `gamedev-craft-concept`。README 写 Starting a new game? Write its concept first with gamedev-craft-concept。技能表 When to use it 写 Write the concept and design bible first: pillars, loop, story, world, look and concept art the owner picks。SKILL.md 写分主题页：Overview、Story、World、Look and sound、Systems。Overview 含 The game in one sentence、named groups、Three pillars that every decision serves, phrased as rules a feature can pass or fail、The loop the player repeats, then a minute-by-minute walk through the first session。Look and sound 写风格用 plain visual terms，owner 选定 style target image 后再写入。文首写 The owner decides; record each decision with its date。Existing game 节写 Reconstruct the bible from the build, the code and any design notes，并写 Mark what the game already does, what was planned and what contradicts the stated direction。这与先把设计写成文档、锁定画风参考、再开发的工作流对应。2. 17 个专项技能补充 `Build it`。README 写 Each specialist also has a Build it section with structures and starting values taken from released games。提交说明写 Each of the 17 specialist skills gains a Build it section: the structure to build, labelled starting values from released games and the deterministic cases to automate。已打开的 17 个专项 `SKILL.md` 均有且仅有一处 `## Build it`。`tests/test_collection.py` 把 audit、concept、director 标为 GENERALISTS，并断言专项技能恰好有一处 `## Build it`。已打开的 audio、feedback 两份专项技能在 Build it 中给出起手参数，并写 When asked to implement, make the smallest change that works and add these deterministic cases as automated tests。`docs/evaluations.md` 新增 `## Implementation cases`。CONTRIBUTING.md 写 Give each specialist skill one `## Build it` section。这些是文档与仓库测试约束，不是本仓库实测。3. GPU 排队。提交说明写 Skills that run GPU work now queue it one job at a time。concept SKILL.md 写 On a local GPU, queue takes and run one job at a time after freeing memory held by other GPU programs。director SKILL.md 写 GPU work runs in one queue。character-animation 的 Build it 写 Queue GPU steps such as model generation, rigging and preview renders, and run them one at a time。README 正文没有单独写出这句 GPU 规则。
- 发布/更新日：尚未发布 GitHub Release，也没有 tag。2026-12-22 的 Releases 与 Tags 列表都是空数组。本条以 commit `81f8576c1e7e24d97fc2ea39621a369d3888f760` 为准。该提交说明为 “Add build guidance to every specialist skill and a concept skill”，`author.date` 与 `committer.date` 都是 2026-12-18T20:29:14Z（Asia/Shanghai 为 2026-12-19 04:29:14）。默认分支最新提交就是该 SHA。其 parent 是 `3657dd668099efae6ab61447f7cbbc8040020cee`（2026-12-18T09:53:07Z，“Add a security policy for private vulnerability reports”），再上一提交才是已归档的 `70bd3e40346808d323a5b4c0b921cafe412a778f`。安全政策提交不作为本条采用理由，也不另开条目。仓库 API 的 `default_branch` 为 `main`，`license.spdx_id` 为 MIT，`pushed_at` 为 2026-12-19T05:56:37Z（Asia/Shanghai 为 2026-12-19 13:56:37），晚于该提交的 `committer.date`。默认分支提交列表的第一条仍是 `81f8576`。本条不把更晚的 `pushed_at` 写成另有未列出的默认分支提交。此前 2026-12-18 已归档 commit `70bd3e4`。README 现写 20 Agent Skills，并写 The audit works independently of the director, the concept skill and 17 specialist skills。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-22 打开为 HTTP 200。源码与文档链接都指向 commit `81f8576` 或完整 SHA `81f8576c1e7e24d97fc2ea39621a369d3888f760`。
- 核实日（Asia/Shanghai）：2026-12-22
- 适用阶段：立项概念与设计圣经定稿、概念美术方向收敛、专项系统搭建与修复（音频、角色动画、操控、反馈、帧节奏等）
- 引擎版本与平台：README 写 The engine, rendering style and target devices come from your project。已打开的 README、LICENSE、concept SKILL.md 与上述专项 SKILL.md 没有点名 Cocos Creator。这是通用跨引擎/跨客户端工作流技能，未针对 Cocos Creator 适配或实测。本条不写成兼容 Cocos。Cocos 工程细节与平台限制仍需以项目档案为准。本库的 Cocos Creator 版本与目标平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：commit 上的 LICENSE 为 MIT License（Copyright (c) 2026 Nemanja Dragun）。README 写 Skills, code and written documentation are available under the MIT license。同一段写 Game screenshots have separate terms，指向 `assets/README.md`。本轮没有打开 `assets/README.md`，不把截图记成与代码同一份授权结论。仓库 API 的 `license.spdx_id` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行、不克隆）：
  1. 不要写成已在本用户环境执行。不要运行 `tools/install.py`，不要复制技能进游戏项目，不要克隆该仓库，也不要运行 `python -B -m unittest discover -s tests -v`。
  2. 安装方式与前次 commit `70bd3e4` 记录一致。README Installation 原句：Copy its entire folder from `skills/` to the appropriate location in **your game project**. No installer is required。Codex 示例目的地是 `.agents/skills/gamedev-craft-audit/SKILL.md`。Claude Code 示例目的地是 `.claude/skills/gamedev-craft-audit/SKILL.md`。可选本地脚本仍要求 Python 3.12 or later，并写 uses the standard library, makes no network requests and copies only skill Markdown。
  3. 本次新增规则：涉及 GPU 任务的技能按单任务排队执行，避免并发抢占本地显存。concept 技能还写 Never install image software, download models or create accounts without asking。
  4. README Testing and license 写行为评测见 `docs/evaluations.md`，仓库测试命令是 `python -B -m unittest discover -s tests -v`。本条未运行。

### 本条来源链接

- 仓库主页：<https://github.com/ndragun92/gamedev-craft>（2026-12-22 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft>（2026-12-22 经 GitHub 接口读取；`default_branch` main，`license.spdx_id` MIT，`pushed_at` 2026-12-19T05:56:37Z）
- 提交 81f8576：<https://github.com/ndragun92/gamedev-craft/commit/81f8576>（2026-12-22 打开为 HTTP 200）
- commit API：<https://api.github.com/repos/ndragun92/gamedev-craft/commits/81f8576c1e7e24d97fc2ea39621a369d3888f760>（2026-12-22 经 GitHub 接口读取；`committer.date` 2026-12-18T20:29:14Z）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft/commits?sha=main&per_page=5>（2026-12-22 经 GitHub 接口读取；最新为 `81f8576c1e7e24d97fc2ea39621a369d3888f760`，其下为 `3657dd668099` 与已归档的 `70bd3e403468`）
- Releases API（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft/releases>（2026-12-22 经 GitHub 接口读取；空数组）
- Tags API（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft/tags>（2026-12-22 经 GitHub 接口读取；空数组）
- README（commit 81f8576）：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/README.md>（2026-12-22 打开为 HTTP 200）
- LICENSE（commit 81f8576）：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/LICENSE>（2026-12-22 打开为 HTTP 200，MIT License）
- gamedev-craft-concept SKILL.md：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/skills/gamedev-craft-concept/SKILL.md>（2026-12-22 打开为 HTTP 200）
- gamedev-craft-audio SKILL.md：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/skills/gamedev-craft-audio/SKILL.md>（2026-12-22 打开为 HTTP 200；含 `## Build it`）
- gamedev-craft-feedback SKILL.md：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/skills/gamedev-craft-feedback/SKILL.md>（2026-12-22 打开为 HTTP 200；含 `## Build it`）
- gamedev-craft-character-animation SKILL.md：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/skills/gamedev-craft-character-animation/SKILL.md>（2026-12-22 打开为 HTTP 200；含 GPU 排队句）
- gamedev-craft-director SKILL.md：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/skills/gamedev-craft-director/SKILL.md>（2026-12-22 打开为 HTTP 200；含 GPU work runs in one queue）
- docs/evaluations.md：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/docs/evaluations.md>（2026-12-22 打开为 HTTP 200；含 Implementation cases）
- CONTRIBUTING.md：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/CONTRIBUTING.md>（2026-12-22 打开为 HTTP 200）
- tests/test_collection.py：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/tests/test_collection.py>（2026-12-22 打开为 HTTP 200。未执行）
- 其余 14 个专项 SKILL.md（commit 81f8576，只核了 HTTP 状态与是否含 `## Build it`）：`gamedev-craft-controls`、`gamedev-craft-coop`、`gamedev-craft-encounters`、`gamedev-craft-frame-pacing`、`gamedev-craft-level-design`、`gamedev-craft-loading`、`gamedev-craft-loot`、`gamedev-craft-movement`、`gamedev-craft-onboarding`、`gamedev-craft-playtesting`、`gamedev-craft-recovery`、`gamedev-craft-shipping`、`gamedev-craft-vertical-slice`、`gamedev-craft-visual-readability`。路径形式为 `https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/skills/<name>/SKILL.md`。2026-12-22 均为 HTTP 200，且各有一处 `## Build it`。

## 2026-12-23 新增

本轮 3 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档里的原句。本仓库不安装、不执行第三方程序，不克隆第三方仓库。发行包与 npm 元数据只做只读查看，没有执行。

### copse2 v0.1.0（commit 6fe96e4）

- 资源：copse2 v0.1.0（仓库 aaronhg/copse2，commit `6fe96e4f76766f32807449ce1454dc449d01f966`）
- 类型：面向运行中 Cocos Creator 3.x / PixiJS 8 网页画布游戏的 MCP Server、运行时驱动与 CI 脚本回放工具，不是基础查阅文档，也不是编辑器插件
- 评估：文档核对
- 采用结论：值得作为运行时测试、视口回归与 CI 回放的候选接入点记录。采用理由只写 commit `6fe96e4f76766f32807449ce1454dc449d01f966` 上已打开的文档。不提供玩法建议。未在本用户项目试用。未安装。1. 运行中游戏会话。README 写 Lets an AI agent, or a test, work inside a running Cocos Creator 3.x or PixiJS 8 canvas game: `eval` with the game's own helpers in scope, real browser input, and scripts that replay in CI。仓库 API 的 description 写 Lets an AI agent, or a test, work inside a running Cocos Creator 3.x or PixiJS 8 canvas game。`docs/MCP.md` 的工具表列出 `eval`、`input_click`、`input_touch`、`input_key`、`viewport`、`screenshot`、`logs`、`run_script`、`dump_script`。`viewport` 参数含 `width`、`height`、`scale`、`mobile` 与 `reset`。`screenshot` 参数含 `node`、`path`。`docs/MCP.md` 写 `synthTap()` in an eval is a touch inside the engine and goes through overlays; `input_*` is what a player does。2. 接入方式。README 与 `docs/MCP.md` 都写先 `npm install && npm run build`，再以 `node /abs/path/to/copse2/src/cli.js mcp` 作为 MCP Server。`docs/MCP.md` 写登录后的游戏可由用户用 `--remote-debugging-port=9222` 启动 Chrome 并登录，再 `connect({attach:true, browserURL:"http://127.0.0.1:9222", match:"<part of the url>"})`；其他情况 `connect({url})` launches a Chrome。已打开的 README、`docs/MCP.md`、`docs/ENGINES.md`、`docs/SELECTORS.md`、`docs/SCRIPTS.md`、`CLAUDE.md` 与 `package.json` 没有点名微信、抖音或其他小程序真机运行时。本条不写成支持那些运行时。3. 选择器修复。commit `6fe96e4` 说明为 “fix: selectors accept cc., sp. and dragonBones. class names, and refuse a path into a member”。正文写 The class was cut at the first dot, so cc.Label.string (as coir prints it) found no component, and a Skeleton, whose only name is sp.Skeleton, could not be read at all。同 commit 的 `docs/SELECTORS.md` 写 The engine's prefix may stay on, as coir prints it: `cc.Label.string` is `Label.string`。`sp.` and `dragonBones.` must stay on (`sp.Skeleton.timeScale`)。4. Pixi 实测范围。`docs/ENGINES.md` 写 Everything here was measured on pixi 8.14.1, dev and minified production builds，并写 Pixi 8 only: v7 differs in `label`, `eventMode` and what `getBounds()` returns。这是作者陈述，不是本仓库实测。`CLAUDE.md` 写 Not testable here: how it looks, timing and feel, physics, audio, state kept in closures。手感结论仍须另做测量，不把本工具写成手感已验证。
- 发布/更新日：尚未发布 GitHub Release，也没有 tag。2026-12-23 的 Releases 与 Tags 列表都是空数组。本条以 `package.json` 的 `version` `0.1.0` 与 commit SHA 记录。仓库首次提交 `90d12d03c4a114bb60a0ce9390f28e7d332c1dcb` 的说明为 “copse2: drive a running Cocos or Pixi game, with the checks that keep it honest”，`author.date` 与 `committer.date` 都是 2026-12-22T15:44:45Z（Asia/Shanghai 为 2026-12-22 23:44:45）。默认分支最新提交是 `6fe96e4f76766f32807449ce1454dc449d01f966`，说明见上，`author.date` 与 `committer.date` 都是 2026-12-22T16:13:45Z（Asia/Shanghai 为 2026-12-23 00:13:45）。仓库 API 的 `created_at` 为 2026-12-22T15:52:22Z（Asia/Shanghai 为 2026-12-22 23:52:22），晚于首次提交时间；`pushed_at` 为 2026-12-22T16:13:47Z（Asia/Shanghai 为 2026-12-23 00:13:47）。`default_branch` 为 `main`，`license.spdx_id` 为 MIT。commit 上 `package.json` 的 `version` 为 `0.1.0`。本条以该 commit 与 `package.json` 版本为准。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-23 打开为 HTTP 200。源码与文档链接都指向 commit `6fe96e4` 或完整 SHA `6fe96e4f76766f32807449ce1454dc449d01f966`。
- 核实日（Asia/Shanghai）：2026-12-23
- 适用阶段：运行时测试、视口回归、手感调参与 CI 自动化回放
- 引擎版本与平台：README 与仓库 description 写面向运行中的 Cocos Creator 3.x 或 PixiJS 8 网页画布游戏。`docs/ENGINES.md` 注记 Pixi 侧基于 pixi 8.14.1 实测，且 Pixi 8 only。已打开文档没有点名微信、抖音等小程序真机运行时。不宣称支持那些运行时。目标项目 Cocos Creator 版本与平台仍待确认。本库的 Cocos Creator 版本与目标平台仍待确认。不把工具声明的 3.x 记为用户项目版本。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：commit 上的 LICENSE 为 MIT License（Copyright (c) 2026 aaron）。README 写 MIT。`package.json` 的 `license` 为 MIT。仓库 API 的 `license.spdx_id` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行、不克隆）：
  1. 不要写成已在本用户环境执行。不要运行 `npm install`、`npm run build`、`claude mcp add` 或 `node .../src/cli.js mcp`。不要启动或附着 Chrome。不要克隆该仓库。
  2. README 安装与构建原句：`npm install && npm run build`。MCP 接入原句：`claude mcp add copse2 -- node /abs/path/to/copse2/src/cli.js mcp`。`docs/MCP.md` 另给 `.mcp.json` 写法：`{ "mcpServers": { "copse2": { "command": "node", "args": ["/abs/path/to/copse2/src/cli.js", "mcp"] } } }`。
  3. `package.json` 没有 `engines` 字段。`devDependencies` 含 `puppeteer-core` `^24.43.1`。`peerDependencies.puppeteer-core` 为 `>=22`，`peerDependenciesMeta.puppeteer-core.optional` 为 true。`CLAUDE.md` 写 `src/drivers/puppeteer.js` Needs `puppeteer-core` (optional peer)。同一文件的 l2 测试写 needs a real Chrome / engine source。已打开文档写 Chrome，没有另写 Chromium 一词。
  4. 无云端账号依赖的句子未在已打开文档中作为产品要求出现。`docs/MCP.md` 写登录场景由用户自己启动 Chrome 并登录。`eval` 与 `input_*` 可驱动运行中页面。`docs/MCP.md` 写 `eval` 返回 `{ok, value}` 或 `{ok:false, error}`。这是文档所述能力，不是本仓库实测。
  5. `.github/workflows/ci.yml` 写 The checks that need no browser，`actions/setup-node` 的 `node-version` 为 22。该 CI 句不作为本条采用理由。

### 本条来源链接

- 仓库主页：<https://github.com/aaronhg/copse2>（2026-12-23 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/aaronhg/copse2>（2026-12-23 经 GitHub 接口读取；`created_at` 2026-12-22T15:52:22Z，`default_branch` main，`license.spdx_id` MIT，`pushed_at` 2026-12-22T16:13:47Z）
- 提交 6fe96e4：<https://github.com/aaronhg/copse2/commit/6fe96e4f76766f32807449ce1454dc449d01f966>（2026-12-23 打开为 HTTP 200）
- commit API 6fe96e4：<https://api.github.com/repos/aaronhg/copse2/commits/6fe96e4>（2026-12-23 经 GitHub 接口读取；完整 SHA `6fe96e4f76766f32807449ce1454dc449d01f966`，`committer.date` 2026-12-22T16:13:45Z）
- commit API 90d12d0：<https://api.github.com/repos/aaronhg/copse2/commits/90d12d0>（2026-12-23 经 GitHub 接口读取；完整 SHA `90d12d03c4a114bb60a0ce9390f28e7d332c1dcb`，`committer.date` 2026-12-22T15:44:45Z）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/aaronhg/copse2/commits?per_page=10>（2026-12-23 经 GitHub 接口读取；最新为 `6fe96e4`，其下为 `90d12d0`）
- Releases API（api.github.com）：<https://api.github.com/repos/aaronhg/copse2/releases>（2026-12-23 经 GitHub 接口读取；空数组）
- Tags API（api.github.com）：<https://api.github.com/repos/aaronhg/copse2/tags>（2026-12-23 经 GitHub 接口读取；空数组）
- docs/MCP.md（commit 6fe96e4 blob）：<https://github.com/aaronhg/copse2/blob/6fe96e4/docs/MCP.md>（2026-12-23 打开为 HTTP 200）
- README（commit 6fe96e4 raw）：<https://raw.githubusercontent.com/aaronhg/copse2/6fe96e4/README.md>（2026-12-23 打开为 HTTP 200）
- README（commit 6fe96e4 blob）：<https://github.com/aaronhg/copse2/blob/6fe96e4/README.md>（2026-12-23 打开为 HTTP 200）
- LICENSE（commit 6fe96e4 raw）：<https://raw.githubusercontent.com/aaronhg/copse2/6fe96e4/LICENSE>（2026-12-23 打开为 HTTP 200，MIT License）
- LICENSE（commit 6fe96e4 blob）：<https://github.com/aaronhg/copse2/blob/6fe96e4/LICENSE>（2026-12-23 打开为 HTTP 200）
- package.json（commit 6fe96e4 raw）：<https://raw.githubusercontent.com/aaronhg/copse2/6fe96e4/package.json>（2026-12-23 打开为 HTTP 200；`version` 0.1.0，`license` MIT）
- package.json（commit 6fe96e4 blob）：<https://github.com/aaronhg/copse2/blob/6fe96e4/package.json>（2026-12-23 打开为 HTTP 200）
- docs/MCP.md（commit 6fe96e4 raw）：<https://raw.githubusercontent.com/aaronhg/copse2/6fe96e4/docs/MCP.md>（2026-12-23 打开为 HTTP 200）
- docs/ENGINES.md（commit 6fe96e4 raw）：<https://raw.githubusercontent.com/aaronhg/copse2/6fe96e4/docs/ENGINES.md>（2026-12-23 打开为 HTTP 200；写 measured on pixi 8.14.1）
- docs/ENGINES.md（commit 6fe96e4 blob）：<https://github.com/aaronhg/copse2/blob/6fe96e4/docs/ENGINES.md>（2026-12-23 打开为 HTTP 200）
- docs/SELECTORS.md（commit 6fe96e4 raw）：<https://raw.githubusercontent.com/aaronhg/copse2/6fe96e4/docs/SELECTORS.md>（2026-12-23 打开为 HTTP 200）
- docs/SCRIPTS.md（commit 6fe96e4 raw）：<https://raw.githubusercontent.com/aaronhg/copse2/6fe96e4/docs/SCRIPTS.md>（2026-12-23 打开为 HTTP 200）
- CLAUDE.md（commit 6fe96e4 raw）：<https://raw.githubusercontent.com/aaronhg/copse2/6fe96e4/CLAUDE.md>（2026-12-23 打开为 HTTP 200）
- CI workflow（commit 6fe96e4 raw）：<https://raw.githubusercontent.com/aaronhg/copse2/6fe96e4/.github/workflows/ci.yml>（2026-12-23 打开为 HTTP 200。未执行）

### Funplay MCP for Cocos v0.8.2（含 v0.8.1 Lite Mode）

- 资源：Funplay MCP for Cocos v0.8.2（仓库 FunplayAI/funplay-cocos-mcp，npm 包 funplay-cocos-mcp）。同一条覆盖 v0.8.1，不另开条目。
- 类型：Cocos Creator 嵌入式 MCP Server 扩展与工作流 Skill，不是基础查阅文档
- 评估：文档核对
- 采用结论：这是已记录的 Funplay MCP for Cocos v0.8.0 的实质更新，不是新项目。本条不改写 2026-12-21 的 v0.8.0 记录，也不改写更早的 v0.7.2、v0.7.5 与 v0.7.8 记录。采用理由只写已打开的 v0.8.1 / v0.8.2 Release 正文、tag 上 CHANGELOG 与 README。不提供玩法建议。未在本用户项目试用。未安装。1. v0.8.1 Lite mode。Release 正文与 tag v0.8.2 上 CHANGELOG `[0.8.1] - 2026-12-22` 都写：Lite mode reduces the default tool list from 42 definitions to three entry points. Choose `lite` under **Funplay → Tool Exposure** and reconnect your MCP client. Core remains the default, and existing projects keep their settings。同一处写 Use `search_tools` to find enabled tools by name or keywords, then `call_tool` to run one。Review the target and arguments before approving a call because it can run scripts or change the project。The MCP Server and Tool Exposure panels estimate the token cost of visible tool definitions. The workflow Skill v5 and built-in prompts include Lite instructions。tag v0.8.2 的 README Lite 节写 Lite lists three entries in `tools/list` by default，三入口为 `get_editor_state`、`search_tools`、`call_tool`。同一节写 The panel estimates about 400 tokens for these definitions versus 6,100 for Core. Actual usage depends on the client, model and search results。这些 token 数字是面板估计，不是本仓库实测。README_CN 对应写在 **Funplay → 工具开放范围** 选择 `lite`，并写批准 `call_tool` 前请核对目标工具和参数。中英原句都记下。2. v0.8.2 客户端配置。Release 正文与 CHANGELOG `[0.8.2] - 2026-12-22` 都写可分别配置 Qoder CN IDE、Qoder CN CLI、Qoder IDE 或 Qoder CLI / App，并新增 WorkBuddy Code IDE 5+、TRAE CLI 2、VS Code Insiders 与 native GitHub Copilot 的独立 setup 选项。Fixed 写 Claude Code setup honors `CLAUDE_CONFIG_DIR`. Kimi Code detects legacy SSE entries, and Kiro recognizes HTTP entries with only a URL。3. 版本并存。2026-12-23 打开的 Cocos 商店页仍显示版本 v0.8.0，最近更新时间 2026-12-18，Creator版本要求 v3.8.8，标价免费。本条的 v0.8.2 以 GitHub Release 与 npm registry 为准，商店页版本与仓库声明并存记下。`https://www.npmjs.com/package/funplay-cocos-mcp` 直接请求返回 HTTP 403，正文是 Cloudflare 拦截页（标题 “Just a moment...”），不记成页面不存在；包与版本以 registry 为准。
- 发布/更新日：轻量 tag `v0.8.2`。`git/ref/tags/v0.8.2` 的 object type 为 commit，SHA 为 `2b72d81fed50361e4afc42c3ec46d8049079f91f`。该提交说明为 “Release v0.8.2”，`committer.date` 为 2026-12-22T13:43:19Z（Asia/Shanghai 为 2026-12-22 21:43:19）。GitHub Release 名称 `v0.8.2`，`published_at` 2026-12-22T13:43:50Z（Asia/Shanghai 为 2026-12-22 21:43:50），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`。CHANGELOG 将 [0.8.2] 记为 2026-12-22。npm registry 包文档的 `time["0.8.2"]` 为 2026-12-22T13:46:19.091Z；`dist-tags.latest` 为 `0.8.2`。tag 上 package.json 的 `version` 为 `0.8.2`；registry 上该版本的 `gitHead` 同为上述 SHA。同一条覆盖的 v0.8.1：轻量 tag `v0.8.1` 指向 commit `6f72981fddfd44b5136a68e5bb8bca16198a091a`，提交说明 “Release v0.8.1”，`committer.date` 2026-12-22T13:25:23Z（Asia/Shanghai 为 2026-12-22 21:25:23）。Release `published_at` 2026-12-22T13:26:12Z（Asia/Shanghai 为 2026-12-22 21:26:12），`prerelease` 为 false，`draft` 为 false。npm `time["0.8.1"]` 为 2026-12-22T13:29:49.928Z。此前 2026-12-21 已归档 v0.8.0。2026-12-23 的 Tags API（`per_page=10`）最新为 `v0.8.2`，其下为 `v0.8.1`、`v0.8.0`。仓库 API 的 `default_branch` 为 `main`，`license.spdx_id` 为 MIT，`pushed_at` 为 2026-12-22T13:43:24Z。
- 来源链接：见下方本条来源链接。除另行注明的 HTTP 403 与一次超时外，下列仓库首页、Release 页、raw、registry 与商店页均在 2026-12-23 用 HTTP GET 打开为 200。除仓库首页、Release 页、商店页、registry 与 Releases API 外，源码与文档链接都指向 tag `v0.8.2`；对照用的 v0.8.1 链接指向该 tag。
- 核实日（Asia/Shanghai）：2026-12-23
- 适用阶段：AI 编码开发、场景/预制体/组件操作与上下文 Token 预算控制
- 引擎版本与平台：商店页写 Creator版本要求 v3.8.8。仓库 README 与 README_CN 的徽章写 Cocos Creator 3.8+。v0.8.2 的扩展 manifest（package.json 的 `editor`）声明 `>=3.8.0`；`readme.en.md` 写 Requires Cocos Creator 3.8.0 or later，`readme.zh.md` 写需要 Cocos Creator 3.8.0 或更高版本。这些是来源声明，并存记下。不覆盖 Cocos Creator 2.x。已打开 README 没有把本扩展写成小程序平台运行时。目标平台待确认。Creator 兼容性（对用户项目）保持待确认。本仓库全局「Cocos Creator 版本：待确认」不因本条改写。不把工具声明的 3.8.0 或商店页的 v3.8.8 记为用户项目版本。README 写明该扩展是 Editor-only。README_CN 写这是一个仅限 Editor 的扩展。商店页「支持平台」一栏写的是 `Android | IOS | HTML5`，不记为该扩展的运行平台。npm 包声明 `engines.node` 为 `>=18`。package.json 的 `engines.node` 同为 `>=18`。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag v0.8.2 的 LICENSE 为 MIT License（Copyright (c) 2026 Funplay）。package.json 的 `license` 字段为 `MIT`。npm 元数据的 `license` 为 MIT。商店页标价为免费。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 不要写成已在本用户环境执行。不要安装或执行该扩展、npm 包、脚本或测试。不要下载 Release ZIP。
  2. 需在 Cocos Creator 中安装扩展。要用 v0.8.2，应以 GitHub Release 的 `Funplay.CocosMcp.v0.8.2.zip` 为准。Release 正文列出 `release-manifest.json` 与 `SHA256SUMS.txt`，校验命令是 `shasum -a 256 -c SHA256SUMS.txt`。Release API 的 zip size 为 290104。本轮没有下载该 ZIP，也没有执行校验命令。
  3. Release 正文写 npm 发布 `funplay-cocos-mcp@0.8.2`，以及 MCP Registry `io.github.FunplayAI/funplay-cocos-mcp` version `0.8.2`。package.json 的 `mcpName` 同为该 Registry 名。本条不执行 npm 安装，也没有打开 MCP Registry 页面。
  4. Lite 模式按 Release 与 README 记录。官方发行说明提醒：批准 `call_tool` 前需审查目标与参数，因为该调用可运行脚本或修改工程。README 写 Review the target and arguments before approving `call_tool`。A blanket approval may also allow writes and script execution。
  5. 默认档仍为 `core`。README 写 The default `core` profile exposes 42 tools。Choose Lite for a smaller tool list, `full` for all 109 tools。这是文档数字，本条不把任一数字当作我方清点。

### 本条来源链接

- 仓库（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp>（2026-12-23 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp>（2026-12-23 打开为 HTTP 200；`default_branch` main，`license.spdx_id` MIT，`pushed_at` 2026-12-22T13:43:24Z）
- Release v0.8.2（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp/releases/tag/v0.8.2>（2026-12-23 第一次打开为 HTTP 200；其后一次重试超时，再重试后仍为 HTTP 200）
- Release v0.8.1（github.com/FunplayAI）：<https://github.com/FunplayAI/funplay-cocos-mcp/releases/tag/v0.8.1>（2026-12-23 打开为 HTTP 200。本条不另开该版本条目）
- Releases API v0.8.2（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/releases/tags/v0.8.2>（2026-12-23 打开为 HTTP 200；`name` v0.8.2，`published_at` 2026-12-22T13:43:50Z，`prerelease` false，`draft` false）
- Releases API v0.8.1（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/releases/tags/v0.8.1>（2026-12-23 打开为 HTTP 200；`published_at` 2026-12-22T13:26:12Z，`prerelease` false）
- Tags API（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/tags?per_page=10>（2026-12-23 打开为 HTTP 200；最新为 `v0.8.2`，其下为 `v0.8.1`、`v0.8.0`）
- git ref v0.8.2（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/git/ref/tags/v0.8.2>（2026-12-23 打开为 HTTP 200；object type 为 commit，SHA `2b72d81fed50361e4afc42c3ec46d8049079f91f`）
- git ref v0.8.1（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/git/ref/tags/v0.8.1>（2026-12-23 打开为 HTTP 200；object type 为 commit，SHA `6f72981fddfd44b5136a68e5bb8bca16198a091a`）
- commit v0.8.2（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/commits/2b72d81fed50361e4afc42c3ec46d8049079f91f>（2026-12-23 打开为 HTTP 200；说明 “Release v0.8.2”，`committer.date` 2026-12-22T13:43:19Z）
- commit v0.8.1（api.github.com）：<https://api.github.com/repos/FunplayAI/funplay-cocos-mcp/commits/6f72981fddfd44b5136a68e5bb8bca16198a091a>（2026-12-23 打开为 HTTP 200；说明 “Release v0.8.1”，`committer.date` 2026-12-22T13:25:23Z）
- CHANGELOG（tag v0.8.2 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.2/CHANGELOG.md>（2026-12-23 打开为 HTTP 200；[0.8.2] 与 [0.8.1] 日期都是 2026-12-22）
- CHANGELOG（tag v0.8.2 blob）：<https://github.com/FunplayAI/funplay-cocos-mcp/blob/v0.8.2/CHANGELOG.md>（2026-12-23 打开为 HTTP 200）
- CHANGELOG（tag v0.8.1 raw，对照）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.1/CHANGELOG.md>（2026-12-23 打开为 HTTP 200；[0.8.1] 日期 2026-12-22）
- README（tag v0.8.2 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.2/README.md>（2026-12-23 打开为 HTTP 200）
- README（tag v0.8.2 blob）：<https://github.com/FunplayAI/funplay-cocos-mcp/blob/v0.8.2/README.md>（2026-12-23 打开为 HTTP 200）
- README_CN（tag v0.8.2 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.2/README_CN.md>（2026-12-23 打开为 HTTP 200）
- LICENSE（tag v0.8.2 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.2/LICENSE>（2026-12-23 打开为 HTTP 200，MIT License）
- LICENSE（tag v0.8.2 blob）：<https://github.com/FunplayAI/funplay-cocos-mcp/blob/v0.8.2/LICENSE>（2026-12-23 打开为 HTTP 200）
- package.json（tag v0.8.2 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.2/package.json>（2026-12-23 打开为 HTTP 200；`version` 0.8.2，`editor` 为 `>=3.8.0`，`engines.node` 为 `>=18`，`mcpName` 为 `io.github.FunplayAI/funplay-cocos-mcp`）
- package.json（tag v0.8.2 blob）：<https://github.com/FunplayAI/funplay-cocos-mcp/blob/v0.8.2/package.json>（2026-12-23 打开为 HTTP 200）
- package.json（tag v0.8.1 raw，对照）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.1/package.json>（2026-12-23 打开为 HTTP 200；`version` 0.8.1，`editor` 为 `>=3.8.0`）
- readme.en.md（tag v0.8.2 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.2/readme.en.md>（2026-12-23 打开为 HTTP 200；写 Cocos Creator 3.8.0 or later）
- readme.zh.md（tag v0.8.2 raw）：<https://raw.githubusercontent.com/FunplayAI/funplay-cocos-mcp/v0.8.2/readme.zh.md>（2026-12-23 打开为 HTTP 200；写 Cocos Creator 3.8.0 或更高版本）
- npm registry 版本 0.8.2：<https://registry.npmjs.org/funplay-cocos-mcp/0.8.2>（2026-12-23 打开为 HTTP 200；`version` 0.8.2，`gitHead` 为上述 SHA，`engines.node` 为 `>=18`）
- npm registry 包文档（含 time 与 dist-tags）：<https://registry.npmjs.org/funplay-cocos-mcp>（2026-12-23 打开为 HTTP 200；`dist-tags.latest` 为 `0.8.2`，`time["0.8.2"]` 为 2026-12-22T13:46:19.091Z）
- npmjs.com 包页（Cloudflare 拦截，不记成不存在）：<https://www.npmjs.com/package/funplay-cocos-mcp>（2026-12-23 直接请求为 HTTP 403）
- Cocos 商店页（store.cocos.com，页面仍显示 v0.8.0）：<https://store.cocos.com/app/detail/8913>（2026-12-23 打开为 HTTP 200；版本 v0.8.0，最近更新时间 2026-12-18，Creator版本要求 v3.8.8）

### Cocos CLI（官方）0.2.0-beta.4

- 资源：Cocos CLI（官方）0.2.0-beta.4（仓库 cocos/cocos-cli）
- 类型：官方 Cocos 引擎 CLI 构建与项目管理工具，不是基础查阅文档
- 评估：文档核对
- 采用结论：这是已记录的 Cocos CLI（官方）0.2.0-beta.1 的累计实质更新，不是新项目。本条不改写 2026-11-13 的 0.2.0-beta.1 记录。采用理由只写已打开的 tag `0.2.0-beta.4` 文档与该 Release 正文，服务于 CLI 项目初始化、场景/资源处理、多平台自动化构建与 CI 集成。不提供玩法建议。未在本用户项目试用。未安装。仍是 beta。Release 正文 “What's Changed” 列出、且本条作为累计工程与构建修复记下的条目包括：`fix(scene): 脚本资产引用降级为占位实例，保留 uuid 不丢引用`（#1046）；`feat(workflow): sync configured repositories during init`（#1060）；`fix(builder): silence repetitive progress heartbeat logs by default`（#1069）；`fix(builder): disable debug mode by default`（#1071）；`feat(workflow): stash local changes before updating repositories with init:update`（#1082）；`feat(builder): serve remote bundles through the built-in server`（#1080）；`fix(builder): honor the iOS splash screen option`（#1095）；`fix(builder): expose native build panel options`（#1111）；`fix(builder): expose platform build options in the CLI`（#1099），其后有 Revert #1117 与 Reapply #1118；`fix(builder): expose Windows build panel options`（#1122）；`fix(builder): preserve sRGB colors in PVRTC textures`（#1129）。同一 Release 还列出 Electron / PinK 目标更新、release helpers、glTF 纹理变换、PVRTexToolCLI 格式名、MD5 路径替换与 Google Play debug keystore 等条目，本条不把未展开核对的条目写成已逐项实测。Release 的 Full Changelog 指向 `0.2.0-beta.3...0.2.0-beta.4`。中间还有 2026-11-20 发布的 0.2.0-beta.2 与 2026-12-08 发布的 0.2.0-beta.3，本条不另开这两版条目。2026-12-23 的 Tags API（`per_page=20`）还列出 `0.2.0-beta.5` 与若干 `1.0.0-alpha.*`。`0.2.0-beta.5` 的 Releases API 为 HTTP 404，不记成已发布的 GitHub Release。对应 tag 指向 commit `05de3b9a6a56add1f7f06f6dcce40d21ab548f3d`，说明为 “chore: bump CLI version to 0.2.0-beta.5”，`committer.date` 为 2026-12-21T09:11:16Z。本条以用户指定并已打开 Release 的 0.2.0-beta.4 为准，不把 beta.5 或 alpha tag 并进本条。Releases API（`per_page=10`）当前最新 Release 仍是 `0.2.0-beta.4`。
- 发布/更新日：轻量 tag `0.2.0-beta.4`。`git/ref/tags/0.2.0-beta.4` 的 object type 为 commit，SHA 为 `a014da7beba333a79dd0c6e72fa45de21c1ba39f`。该提交说明为 “fix(google-play): resolve the bundled debug keystore under static/tools (#1132)”，`author.date` 与 `committer.date` 都是 2026-12-17T09:40:10Z（Asia/Shanghai 为 2026-12-17 17:40:10）。GitHub Release 名称 `0.2.0-beta.4`，`created_at` 2026-12-17T09:40:10Z，`published_at` 2026-12-21T06:42:23Z（Asia/Shanghai 为 2026-12-21 14:42:23），`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`，`assets` 长度为 0。tag 上 package.json 的 `version` 为 `0.2.0-beta.4`。此前 2026-11-13 已归档 0.2.0-beta.1，其 Release `published_at` 仍为 2026-11-12T13:04:57Z。0.2.0-beta.2 的 `published_at` 为 2026-11-20T08:27:47Z。0.2.0-beta.3 的 `published_at` 为 2026-12-08T01:10:44Z。仓库 API 的 `default_branch` 为 `main`，`license.spdx_id` 为 MIT，`pushed_at` 为 2026-12-22T10:18:06Z（Asia/Shanghai 为 2026-12-22 18:18:06）。本条以 GitHub Release 0.2.0-beta.4 的 `published_at` 为准。
- 来源链接：见下方本条来源链接。除另行注明的 HTTP 404 与一次超时外，下列链接均在 2026-12-23 打开为 HTTP 200。除仓库首页、Release 页、仓库 API 与 Releases / Tags API 外，源码与文档链接都指向 tag `0.2.0-beta.4`。
- 核实日（Asia/Shanghai）：2026-12-23
- 适用阶段：CLI 项目初始化、场景/资源处理、多平台自动化构建与 CI 集成
- 引擎版本与平台：tag `0.2.0-beta.4` 的 `engine-compatibility.json` 写 `"stable": "~4.0.0"`，`prereleases` 列出 `4.0.0` alpha `min` 32、`4.0.0` beta `min` 0，以及 experimental 的 `4.1.0` alpha `min` 0。README-zh.md 的引擎徽章指向 `https://github.com/cocos/cocos4`。这是面向 Cocos 4 的来源声明，不是 Cocos Creator 3.x CLI。切勿将其当作 Cocos Creator 3.x CLI 使用。`docs/zh/commands.md` 点名的构建平台示例是 web-desktop、web-mobile、android、ios 等，未点名微信、TapTap 等小游戏目标。已打开的 README-zh.md 与 commands.md 没有把本 CLI 写成微信或 TapTap 构建工具。目标项目引擎版本仍待确认。本库的 Cocos Creator 版本与目标平台仍待确认。不把 `~4.0.0` 记为用户项目版本。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：tag 上 LICENSE 文件为 MIT License（Copyright (c) 2025 SUD）。README-zh.md 许可证节写 MIT License，徽章亦指向 LICENSE。仓库 API 的 `license.spdx_id` 为 MIT。同一 tag 的 package.json 中 `license` 字段为 `ISC`。两处差异并存记下，以官方仓库条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不编译、不执行、不克隆）：
  1. 不要写成已在本用户环境执行。不要克隆该仓库，不要运行 `npm install`、`npm run setup:cli`、`npm link` 或 `cocos` 命令。
  2. README-zh.md 环境要求列出 Node.js 22.17.0、Git、Visual Studio with C++ build tools (Windows 系统)、Xcode (macOS 系统)。安装步骤另有 `npm install -g node-gyp`。`docs/zh/quick-start.md` 写 Node.js 22.17.0 或更高版本。tag 内 `.nvmrc` 为 22.17.0。两处 Node 原句都记下。
  3. README-zh.md 写将已准备好的 Engine SDK 放到 `packages/engine`，或在 CLI 根目录被 Git 忽略的 `config.local.json` 中配置本机地址。原生开发环境链接仍指向 Creator 3.8 英文手册；该链接不记成对现有 3.x 项目的兼容结论。
  4. 仍是 beta。MCP 端口记载与 2026-11-13 记录相同方向：tag 上 `docs/zh/commands.md` 写 `cocos start-mcp-server` 默认端口 3000；README-zh.md 示例仍为 `--port 9527`。`9527` 也是 commands.md 里 preview server 端口的默认值。
  5. package.json 的 `engines` 写 `vscode` `>=1.107.1`、`electron` `43.8.3`、`pink` `>=0.0.2.4`，没有 `engines.node`。bin 为 `cocos`，指向 `./dist/cli.js`。官方仓库与已记录的 `@alanwalk/cocos-cli` 若同时出现在 PATH，仍会争用同一命令名。本条不改写那条第三方 CLI 记录。

### 本条来源链接

- 仓库主页：<https://github.com/cocos/cocos-cli>（2026-12-23 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli>（2026-12-23 经 GitHub 接口读取；`default_branch` main，`license.spdx_id` MIT，`pushed_at` 2026-12-22T10:18:06Z）
- Release 0.2.0-beta.4（github.com/cocos）：<https://github.com/cocos/cocos-cli/releases/tag/0.2.0-beta.4>（2026-12-23 打开为 HTTP 200）
- Releases API 0.2.0-beta.4（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli/releases/tags/0.2.0-beta.4>（2026-12-23 打开为 HTTP 200；`name` 0.2.0-beta.4，`published_at` 2026-12-21T06:42:23Z，`prerelease` false，`draft` false，`assets` 长度为 0）
- Releases API 列表（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli/releases?per_page=10>（2026-12-23 经 GitHub 接口读取；最新 Release 为 `0.2.0-beta.4`，其下为 `0.2.0-beta.3`、`0.2.0-beta.2`、`0.2.0-beta.1`）
- Releases API 0.2.0-beta.3（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli/releases/tags/0.2.0-beta.3>（2026-12-23 打开为 HTTP 200；`published_at` 2026-12-08T01:10:44Z。本条不另开该版本条目）
- Releases API 0.2.0-beta.2（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli/releases/tags/0.2.0-beta.2>（2026-12-23 打开为 HTTP 200；`published_at` 2026-11-20T08:27:47Z。本条不另开该版本条目）
- Releases API 0.2.0-beta.1（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli/releases/tags/0.2.0-beta.1>（2026-12-23 打开为 HTTP 200；`published_at` 2026-11-12T13:04:57Z）
- Releases API 0.2.0-beta.5（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli/releases/tags/0.2.0-beta.5>（2026-12-23 打开为 HTTP 404。有 tag，无 GitHub Release，不记成已发布 Release）
- Tags API（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli/tags?per_page=20>（2026-12-23 打开为 HTTP 200；列出 `1.0.0-alpha.6`、`1.0.0-alpha.3`、`1.0.0-alpha.2`、`0.2.0-beta.5`、`0.2.0-beta.4` 等）
- git ref 0.2.0-beta.4（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli/git/ref/tags/0.2.0-beta.4>（2026-12-23 打开为 HTTP 200；object type 为 commit，SHA `a014da7beba333a79dd0c6e72fa45de21c1ba39f`）
- git ref 0.2.0-beta.5（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli/git/ref/tags/0.2.0-beta.5>（2026-12-23 打开为 HTTP 200；object type 为 commit，SHA `05de3b9a6a56add1f7f06f6dcce40d21ab548f3d`）
- commit 0.2.0-beta.4（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli/commits/a014da7beba333a79dd0c6e72fa45de21c1ba39f>（2026-12-23 打开为 HTTP 200；`committer.date` 2026-12-17T09:40:10Z）
- commit 0.2.0-beta.5（api.github.com）：<https://api.github.com/repos/cocos/cocos-cli/commits/05de3b9a6a56add1f7f06f6dcce40d21ab548f3d>（2026-12-23 打开为 HTTP 200；说明 “chore: bump CLI version to 0.2.0-beta.5”，`committer.date` 2026-12-21T09:11:16Z）
- engine-compatibility.json（tag 0.2.0-beta.4 raw）：<https://raw.githubusercontent.com/cocos/cocos-cli/0.2.0-beta.4/engine-compatibility.json>（2026-12-23 打开为 HTTP 200；`stable` 为 `~4.0.0`）
- engine-compatibility.json（tag 0.2.0-beta.4 blob）：<https://github.com/cocos/cocos-cli/blob/0.2.0-beta.4/engine-compatibility.json>（2026-12-23 第一次请求超时，重试后打开为 HTTP 200）
- LICENSE（tag 0.2.0-beta.4 raw）：<https://raw.githubusercontent.com/cocos/cocos-cli/0.2.0-beta.4/LICENSE>（2026-12-23 打开为 HTTP 200，MIT License，Copyright (c) 2025 SUD）
- LICENSE（tag 0.2.0-beta.4 blob）：<https://github.com/cocos/cocos-cli/blob/0.2.0-beta.4/LICENSE>（2026-12-23 打开为 HTTP 200）
- package.json（tag 0.2.0-beta.4 raw）：<https://raw.githubusercontent.com/cocos/cocos-cli/0.2.0-beta.4/package.json>（2026-12-23 打开为 HTTP 200；`version` 0.2.0-beta.4，`license` ISC）
- package.json（tag 0.2.0-beta.4 blob）：<https://github.com/cocos/cocos-cli/blob/0.2.0-beta.4/package.json>（2026-12-23 打开为 HTTP 200）
- README-zh.md（tag 0.2.0-beta.4 raw）：<https://raw.githubusercontent.com/cocos/cocos-cli/0.2.0-beta.4/README-zh.md>（2026-12-23 打开为 HTTP 200；环境要求写 Node.js 22.17.0）
- README-zh.md（tag 0.2.0-beta.4 blob）：<https://github.com/cocos/cocos-cli/blob/0.2.0-beta.4/README-zh.md>（2026-12-23 打开为 HTTP 200）
- README.md（tag 0.2.0-beta.4 raw）：<https://raw.githubusercontent.com/cocos/cocos-cli/0.2.0-beta.4/README.md>（2026-12-23 打开为 HTTP 404。该 tag 以 README-zh.md 为已打开的仓库说明）
- docs/zh/quick-start.md（tag 0.2.0-beta.4 raw）：<https://raw.githubusercontent.com/cocos/cocos-cli/0.2.0-beta.4/docs/zh/quick-start.md>（2026-12-23 打开为 HTTP 200；写 Node.js 22.17.0 或更高版本）
- docs/zh/commands.md（tag 0.2.0-beta.4 raw）：<https://raw.githubusercontent.com/cocos/cocos-cli/0.2.0-beta.4/docs/zh/commands.md>（2026-12-23 打开为 HTTP 200；构建平台示例含 web-desktop、web-mobile、android、ios）
- .nvmrc（tag 0.2.0-beta.4 raw）：<https://raw.githubusercontent.com/cocos/cocos-cli/0.2.0-beta.4/.nvmrc>（2026-12-23 打开为 HTTP 200；内容为 22.17.0）

## 2026-12-24 新增

本轮 3 条。不是基础查阅资源，不进入基础查阅资源表。评估为文档核对。未在项目试用。未安装。以下依赖与权限只记录已打开文档里的原句。本仓库不安装、不执行第三方程序，不克隆第三方仓库。发行包资产只核了 HTTP 状态，没有下载、没有执行。不提供玩法建议。

### ChatGPT 与 Codex 原生音效生成（OpenAI 官方）

- 资源：ChatGPT 与 Codex 原生音效生成（Generating sound in ChatGPT and Codex，OpenAI 官方）
- 类型：Codex 官方原生音频生成能力（非第三方 skill，也不是基础查阅文档）
- 评估：文档核对
- 采用结论：值得作为单人开发者在 Codex 内起草游戏音效、环境音与器乐配乐的候选能力记录。采用理由只写 2026-12-24 已打开的 OpenAI Help Center 与 Sound System Card。不提供玩法建议。未在本用户项目试用。未登录、未生成音频。1. 能力范围。Help Center 标题为 Generating sound in ChatGPT and Codex。Overview 写 You can generate and layer realistic sound effects, ambience, instrumental music, and speech in high-fidelity stereo for your videos, animations, games, and other creative projects. Simply describe what you want to hear in ChatGPT or Codex。Sound System Card 文首写 Published December 23, 2026，并写 We're bringing high-fidelity sound generation to ChatGPT and Codex so people can create sound effects, ambience, instrumental music and speech for their games, videos and animations。同一卡片写 These capabilities are powered by a new model trained specifically to generate audio from text。2. 迭代调整。Help Center 写 Describe the sound you want and when it should play。示例原句是 “Add quiet rain throughout the scene and a clap of thunder when the sky lights up.” 调整示例原句是 “Make the rain quieter and delay the thunder by two seconds.” 这是文档示例，不是本仓库实测。3. 可用范围。Help Center Availability 写 Sound generation is available globally on all paid ChatGPT plans on web and desktop. It's enabled by default for eligible users. In ChatGPT, use Work with higher reasoning enabled. Sound generation isn't available in Instant. Usage limits apply. This sound generation capability isn't currently available through the API。System Card 写 Sound generation is available in ChatGPT and Codex on paid plans, starting with Go and above。两处付费范围原句并存记下：Help Center 写 all paid ChatGPT plans，System Card 写 Go and above。Help Center 写 web and desktop，没有单独写移动端。4. 明确不支持的输入与输出。Help Center FAQ 写 You can generate instrumental music for creative projects. Standalone songs, lyrics, and singing aren't supported。同一 FAQ 写 voice cloning isn't supported，并写 You can generate dialogue and narration using synthetic voices。另一问写 Sound generation creates new audio from text prompts and doesn't support audio inputs，对应不能编辑已上传音频、不能去背景噪声、不能把音频片段当参考。System Card 写 The model generates new audio from text and does not support editing existing audio recordings。5. 来源标识。System Card 第 4 节写 we use Google DeepMind's SynthID to embed an imperceptible watermark in each clip。同一节写 The watermark can be harder to detect in very short clips or when the audio is mixed with other sounds。已打开的 Help Center 正文没有写 SynthID。本条把水印记为 System Card 陈述。6. 已打开 Help Center 页面显示 Updated: 1 hour ago。本条不把这句相对时间改写成固定日历时刻。中文路径 `https://help.openai.com/zh-cn/articles/20001764-generating-sound-in-chatgpt-and-codex` 于 2026-12-24 打开为 HTTP 404，不记成该说明不存在。
- 发布/更新日：Sound System Card 标明 Published December 23, 2026。Help Center 于 2026-12-24 打开为 HTTP 200，页面写 Updated: 1 hour ago。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-24 打开为 HTTP 200，另行注明的 404 除外。
- 核实日（Asia/Shanghai）：2026-12-24
- 引擎版本与平台：引擎无关。Help Center 写生成结果可用于 games。导出音频能否进入具体工程，仍取决于目标平台音频格式与包体限制。目标 Cocos Creator 版本、TapTap 应用分发或 TapTap 小游戏形态，以及具体小程序平台仍待确认。各小游戏平台、TapTap 应用分发、TapTap 小游戏不是同一件事。本库的 Cocos Creator 版本与目标平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：以 OpenAI 官方条款为准。已打开 Terms of Use 页写 Published: January 1, 2026，Effective: January 1, 2026。System Card 写生成音频嵌入 SynthID 不可感知水印。本条不把服务条款改写成可任意商用的独立授权结论。
- 依赖与权限（仅文档所述，本仓库不安装、不登录、不执行）：
  1. 不要写成已在本用户环境生成或导出音频。不要登录 ChatGPT 或 Codex，不要调用未开放的音频 API。
  2. Help Center 写该能力面向付费 ChatGPT 方案的 web 与 desktop，受用量限制，Instant 不可用，目前不通过 API 提供。System Card 写 paid plans, starting with Go and above。
  3. Help Center 写 If you're using a managed workspace, check with your administrator about access。
  4. 已打开文档写该能力从文本提示生成新音频，不接受音频输入。

### 本条来源链接

- OpenAI Help Center（Generating sound in ChatGPT and Codex）：<https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex>（2026-12-24 打开为 HTTP 200；页面写 Updated: 1 hour ago）
- OpenAI Help Center 短链：<https://help.openai.com/en/articles/20001764>（2026-12-24 打开为 HTTP 200）
- OpenAI Help Center 中文路径：<https://help.openai.com/zh-cn/articles/20001764-generating-sound-in-chatgpt-and-codex>（2026-12-24 打开为 HTTP 404。不记成英文说明不存在）
- OpenAI Sound System Card：<https://deploymentsafety.openai.com/sound>（2026-12-24 打开为 HTTP 200；Published December 23, 2026）
- OpenAI Terms of Use：<https://openai.com/policies/terms-of-use/>（2026-12-24 打开为 HTTP 200；Effective: January 1, 2026）
- ChatGPT pricing：<https://chatgpt.com/pricing>（2026-12-24 打开为 HTTP 200；页面出现 Go、Plus、Pro。本条不以定价页改写 Help Center 与 System Card 的可用范围原句）

### pixelsmith v1.6.0（2026-12-22 重切正式版，commit 5eb75a4）

- 资源：pixelsmith v1.6.0（仓库 lightvu25/pixelsmith，2026-12-22 重切正式版，tag 提交 `5eb75a4ccd489bfa72de69f01224dd3b6239966b`）
- 类型：像素画双模式 2D/3D 混合动作管线、地面锁、2D 特效分表导出 CLI + Agent Skill，不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是对 2026-12-17 已记录的 pixelsmith v1.6.0 的重切正式版补充记录，不改写旧条目。不提供玩法建议。未在本用户项目试用。未安装。采用理由以 2026-12-24 已打开的 tag `v1.6.0` / commit `5eb75a4` 文档为准，并把同日 GitHub Release 正文与默认分支 `main` 的差异一并记下。1. 重切事实。2026-12-17 记录写轻量 tag `v1.6.0` 指向 commit `e1fcf57042d85b9842a857ae984bfc68d67c2443`，Release `published_at` 为 2026-12-16T16:12:27Z。2026-12-24 的 `git/ref/tags/v1.6.0` 仍是轻量标签，object type 为 commit，SHA 已改为 `5eb75a4ccd489bfa72de69f01224dd3b6239966b`。该提交说明为 “Merge pull request #5 from lightvu25/feat/v1-6-0-dual-mode-hybrid-pipeline”，`author.date` 与 `committer.date` 都是 2026-12-21T11:52:36Z（Asia/Shanghai 为 2026-12-21 19:52:36）。Release API 的 `name` 仍为 pixelsmith v1.6.0，`created_at` 为 2026-12-21T11:52:36Z，`published_at` 为 2026-12-22T08:06:41Z（Asia/Shanghai 为 2026-12-22 16:06:41），`updated_at` 为 2026-12-22T08:07:38Z，`prerelease` 为 false，`draft` 为 false，`target_commitish` 为 `main`，`assets` 长度为 0。releases.atom 中 v1.6.0 的 `updated` 为 2026-12-22T08:07:38Z。本条不把这次重切写成合并 PR #6 之后才产生的 `5eb75a4`：PR #6 的合并提交是更晚的 `1df5e48eaddeb73d84ffd71882e89c78980f7b06`，说明为 “Merge pull request #6 from lightvu25/feat/v1-6-0-dual-mode-hybrid-pipeline”，`committer.date` 为 2026-12-22T07:50:45Z。`5eb75a4` 是该合并提交的 parent 之一。2. tag `5eb75a4` 上已打开文档里的增量。CHANGELOG `## 1.6.0` 写 Dual-Mode Pure-2D + Flexible Blender/Python Hybrid character animation pipeline，并列出 Stage-0 Mode Router、hard asymmetric `ground_y` floor lock、optional headless Blender `>= 4.2` / `5.x` 3-pass bridge with pure-Python `python_25d` fallback、SHA-256 2-Stage Body Lock、anchor-tracked 4-beat 2D VFX、combat `beat-strip`、atomic 3-sheet `--split-vfx` + `--combat-events`。同一 CHANGELOG 写 Stage-0 范围为 animated character deliverables，scenes/tilesets/UI/VFX stay `pure_2d`。地面锁原句包括 `0px` downward penetration（`max_y <= ground_y`）、Tier-2 `ground-plane-penetration` 与 `suite-ground-plane-mismatch`。README What's New 与 SKILL.md 写了同一组 Mode 1 `pure_2d` / Mode 2 `hybrid_3d_2d`、`anim lock-body`、`@weapon_tip` 与 `--split-vfx`。tag 上 SKILL.md 为 83 行。`skills/` 目录在该 commit 只有 `pixelsmith`。README Install 写 skill ZIP contains only `SKILL.md`, `references/`, and the 8 bundled MIT pose/motion/craft schematics。3. Release 正文与 tag 树不一致。2026-12-24 打开的 Release 正文标题含 Seamless Joint Shading 与 `/ps-*` Slash Commands，并写 Defaults `joint_shading` to `"seamless"`，以及 Bundled 7 sibling `/ps-*` slash-command workflow skills（`/ps-prepare`、`/ps-draft`、`/ps-build`、`/ps-vfx`、`/ps-comment`、`/ps-review`、`/ps-export`）inside `pixelsmith-skill-v1.6.0.zip`。这些句子出现在 Release 正文。tag `5eb75a4` 的 CHANGELOG、README 与 SKILL.md 没有 `joint_shading`、`/ps-prepare` 或 7 个 `/ps-*` 技能。`skills/ps-prepare/SKILL.md` 等 7 个路径在 `5eb75a4` 的 raw 为 HTTP 404。默认分支 `main` 在 tag 之后还有 20 个提交，其中包括 seamless joint shading、7 个 `/ps-*` 技能、PR #6 合并，以及 2026-12-23 的 README 更新 `04b55ecea3e306d9e7c776bd78c0fc5f4023ac53`。`main` 的 CHANGELOG 现写默认 `joint_shading` 为 `"seamless"`，并写 7 个 sibling `/ps-*` skills；`main` 的 `skills/` 现有 `ps-prepare` 等 7 个目录。本条不把 `main` 上尚未进入 tag `v1.6.0` 的文件写成该 tag 已包含的内容。Release 正文指标 `849 passed, 4 skipped` 与 `848 passed, 5 skipped` 是作者陈述，不写成我方实测。4. 发行资产。Release 正文仍写 `pip install pixelsmith-1.6.0-py3-none-any.whl` 与 unzip `pixelsmith-skill-v1.6.0.zip`。2026-12-24 这三个下载地址的 HEAD 仍为 HTTP 404：`pixelsmith-1.6.0-py3-none-any.whl`、`pixelsmith-skill-v1.6.0.zip`、`SHA256SUMS.txt`。`assets` 长度为 0。本条不把它们写成可下载资产。未安装 wheel，未解压 skill ZIP，未执行。
- 发布/更新日：本条以重切后的 git tag / GitHub Release `v1.6.0` 为准。tag 现指向 commit `5eb75a4ccd489bfa72de69f01224dd3b6239966b`。Release `published_at` 为 2026-12-22T08:06:41Z（Asia/Shanghai 为 2026-12-22 16:06:41）。此前 2026-12-17 已归档当时指向 `e1fcf57` 的同名 tag 与 Release。
- 来源链接：见下方本条来源链接。除另行注明的 HTTP 404 外，下列链接均在 2026-12-24 打开为 HTTP 200。除仓库首页、Release 页、仓库 API、Tags API、Releases API、atom、下载地址与默认分支对照链接外，源码与文档链接都指向 commit `5eb75a4` 或 tag `v1.6.0`。
- 核实日（Asia/Shanghai）：2026-12-24
- 引擎版本与平台：tag `5eb75a4` 的 SKILL.md description 自称 Engine-agnostic，并写 for any game engine。README 标题写 Engine-agnostic 与 `.aseprite` / Unity。已打开的该 commit README、CHANGELOG、LICENSE、pyproject.toml 与 SKILL.md 没有点名 Cocos Creator，也没有点名 Codex。作者自称 Engine-agnostic，本条不改写成兼容 Cocos，也不写成官方支持 Codex。目标 Cocos Creator 版本与平台仍待确认。本库的 Cocos Creator 版本与目标平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：commit `5eb75a4` 的 LICENSE 为 MIT License（Copyright (c) 2026 pixelsmith contributors）。README 的 License 节写 MIT。`pyproject.toml` 的 `license.text` 为 MIT。仓库 API 的 `license.spdx_id` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不下载后执行、不克隆）：
  1. 不要写成已在本用户环境执行。不要安装或执行该项目的 Python 包、wheel、测试或 CLI。不要克隆该仓库。不要解压 skill ZIP。
  2. README Install 原句：Requires **Python 3.12+** (`Pillow>=10.0` and `numpy>=1.24` install automatically)。`pyproject.toml` 的 `requires-python` 为 `>=3.12`，`dependencies` 为 `Pillow>=10.0` 与 `numpy>=1.24`，`project.version` 为 `1.6.0`。
  3. tag 上 CHANGELOG 与 README 写可选无头 Blender `>= 4.2` / `5.x`，未安装时回退 `python_25d`。README Notes 写 `render3d ingest` requires Blender。这是文档所述可选依赖，不是本仓库实测。
  4. Release 正文写 Python `>= 3.12`，Pillow `>= 10.0`，numpy `>= 1.24`。同一正文的 skill ZIP 解压示例指向 `~/.claude/skills` 与 `~/.agents/skills`。本条不执行这些命令。
  5. Release 正文写 Verified on Windows (Python `3.14.2`, Blender `5.3.1`): `849 passed, 4 skipped`。这是作者陈述，不是本仓库实测。

### 本条来源链接

- 仓库（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith>（2026-12-24 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith>（2026-12-24 经 GitHub 接口读取；`default_branch` main，`license.spdx_id` MIT，`pushed_at` 2026-12-23T05:49:53Z）
- Release v1.6.0（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases/tag/v1.6.0>（2026-12-24 打开为 HTTP 200）
- Releases API v1.6.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/releases/tags/v1.6.0>（2026-12-24 经 GitHub 接口读取；`name` pixelsmith v1.6.0，`published_at` 2026-12-22T08:06:41Z，`prerelease` false，`draft` false，`assets` 长度为 0）
- releases.atom（github.com/lightvu25）：<https://github.com/lightvu25/pixelsmith/releases.atom>（2026-12-24 打开为 HTTP 200；v1.6.0 条目 `updated` 2026-12-22T08:07:38Z）
- Tags API（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/tags?per_page=10>（2026-12-24 打开为 HTTP 200；最新为 `v1.6.0`，指向 `5eb75a4ccd489bfa72de69f01224dd3b6239966b`，其下为 `v1.5.0`）
- git ref v1.6.0（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/git/ref/tags/v1.6.0>（2026-12-24 打开为 HTTP 200；object type 为 commit，SHA `5eb75a4ccd489bfa72de69f01224dd3b6239966b`）
- 提交 5eb75a4：<https://github.com/lightvu25/pixelsmith/commit/5eb75a4>（2026-12-24 打开为 HTTP 200）
- 提交 5eb75a4 完整 SHA：<https://github.com/lightvu25/pixelsmith/commit/5eb75a4ccd489bfa72de69f01224dd3b6239966b>（2026-12-24 打开为 HTTP 200）
- commit API 5eb75a4：<https://api.github.com/repos/lightvu25/pixelsmith/commits/5eb75a4ccd489bfa72de69f01224dd3b6239966b>（2026-12-24 经 GitHub 接口读取；说明 “Merge pull request #5 from lightvu25/feat/v1-6-0-dual-mode-hybrid-pipeline”，`committer.date` 2026-12-21T11:52:36Z）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/commits?sha=main&per_page=5>（2026-12-24 经 GitHub 接口读取；最新为 `04b55ecea3e3`，其下为 PR #6 合并 `1df5e48eadde`）
- compare 5eb75a4...main（api.github.com）：<https://api.github.com/repos/lightvu25/pixelsmith/compare/5eb75a4...main>（2026-12-24 经 GitHub 接口读取；`ahead_by` 20）
- PR #6 合并提交：<https://github.com/lightvu25/pixelsmith/commit/1df5e48eaddeb73d84ffd71882e89c78980f7b06>（2026-12-24 经提交列表读取；`committer.date` 2026-12-22T07:50:45Z。该提交不在 tag `v1.6.0` 上）
- README（commit 5eb75a4 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/5eb75a4/README.md>（2026-12-24 打开为 HTTP 200）
- README（commit 5eb75a4 blob）：<https://github.com/lightvu25/pixelsmith/blob/5eb75a4/README.md>（2026-12-24 打开为 HTTP 200）
- CHANGELOG（commit 5eb75a4 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/5eb75a4/CHANGELOG.md>（2026-12-24 打开为 HTTP 200；顶部为 `## 1.6.0`）
- CHANGELOG（commit 5eb75a4 blob）：<https://github.com/lightvu25/pixelsmith/blob/5eb75a4/CHANGELOG.md>（2026-12-24 打开为 HTTP 200）
- LICENSE（commit 5eb75a4 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/5eb75a4/LICENSE>（2026-12-24 打开为 HTTP 200，MIT License）
- LICENSE（commit 5eb75a4 blob）：<https://github.com/lightvu25/pixelsmith/blob/5eb75a4/LICENSE>（2026-12-24 打开为 HTTP 200）
- pyproject.toml（commit 5eb75a4 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/5eb75a4/pyproject.toml>（2026-12-24 打开为 HTTP 200；`project.version` 为 `1.6.0`，`requires-python` 为 `>=3.12`）
- pyproject.toml（commit 5eb75a4 blob）：<https://github.com/lightvu25/pixelsmith/blob/5eb75a4/pyproject.toml>（2026-12-24 打开为 HTTP 200）
- SKILL.md（commit 5eb75a4 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/5eb75a4/skills/pixelsmith/SKILL.md>（2026-12-24 打开为 HTTP 200，83 行）
- SKILL.md（commit 5eb75a4 blob）：<https://github.com/lightvu25/pixelsmith/blob/5eb75a4/skills/pixelsmith/SKILL.md>（2026-12-24 打开为 HTTP 200）
- skills 目录（commit 5eb75a4 API）：<https://api.github.com/repos/lightvu25/pixelsmith/contents/skills?ref=5eb75a4>（2026-12-24 经 GitHub 接口读取；只有 `pixelsmith`）
- ps-prepare SKILL.md（commit 5eb75a4 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/5eb75a4/skills/ps-prepare/SKILL.md>（2026-12-24 打开为 HTTP 404。其余 6 个 `/ps-*` 路径同样为 HTTP 404）
- README（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/README.md>（2026-12-24 打开为 HTTP 200）
- CHANGELOG（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/CHANGELOG.md>（2026-12-24 打开为 HTTP 200）
- LICENSE（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/LICENSE>（2026-12-24 打开为 HTTP 200，MIT License）
- pyproject.toml（tag v1.6.0 raw）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/v1.6.0/pyproject.toml>（2026-12-24 打开为 HTTP 200）
- CHANGELOG（main raw，对照）：<https://raw.githubusercontent.com/lightvu25/pixelsmith/main/CHANGELOG.md>（2026-12-24 打开为 HTTP 200；含 `joint_shading` 与 `/ps-*` 小节。该对照不改写 tag 内容）
- skills 目录（main API，对照）：<https://api.github.com/repos/lightvu25/pixelsmith/contents/skills?ref=main>（2026-12-24 经 GitHub 接口读取；含 `ps-prepare` 等 7 个目录）
- Release 资产 wheel：<https://github.com/lightvu25/pixelsmith/releases/download/v1.6.0/pixelsmith-1.6.0-py3-none-any.whl>（2026-12-24 HEAD 为 HTTP 404）
- Release 资产 skill ZIP：<https://github.com/lightvu25/pixelsmith/releases/download/v1.6.0/pixelsmith-skill-v1.6.0.zip>（2026-12-24 HEAD 为 HTTP 404）
- Release 资产 SHA256SUMS.txt：<https://github.com/lightvu25/pixelsmith/releases/download/v1.6.0/SHA256SUMS.txt>（2026-12-24 HEAD 为 HTTP 404）

### GameDev Craft（commit 7a85bc1）

- 资源：GameDev Craft（仓库 ndragun92/gamedev-craft，commit `7a85bc13fb0fb1f7b204b708a34e40b99a67e4a5`）
- 类型：跨引擎游戏开发与上线验收 Agent Skills 集合，不是基础查阅文档，也不是官方 Codex/Cocos 产品
- 评估：文档核对
- 采用结论：这是已记录的 GameDev Craft（commit `70bd3e4`、`81f8576`）的实质更新，不改写已有条目。不提供玩法建议。未在本用户项目试用。未安装。采用理由只写 commit `7a85bc13fb0fb1f7b204b708a34e40b99a67e4a5` 上已打开的文档，并与已归档的 `81f8576` 对照。1. 不是新增 recovery 技能。`skills/gamedev-craft-recovery/SKILL.md` 在 commit `70bd3e4` 与 `81f8576` 的记录里已经存在。2026-12-24 打开 `81f8576` 与 `7a85bc1` 的该文件均为 HTTP 200。`81f8576` 的 description 写 Build or design checkpoints, retries, respawns, fail-forward outcomes and cutscene skips。`7a85bc1` 的 description 改为 Build or design checkpoints, retries, respawns, pausing, save files, fail-forward outcomes and cutscene skips，并补 Use when ... a save is damaged, time runs on while paused。该 commit 修改的是已有 recovery 技能，不是新建该路径。2. recovery 增量。相对 `81f8576`，`7a85bc1` 的 recovery SKILL.md 从 32 行增至 39 行，新增 `## Protect time and progress`。该节写 Pause the rules, not only the picture，要求 gameplay timers、cooldowns、spawns 与 scripted waits 走会在暂停时停止的 rules clock。同一节写 Reset from one place、Write saves so an interruption cannot destroy them、Read saves as untrusted input。Build it 的实现检查补了 a pause longer than every running timer changes nothing, and a damaged or interrupted save still reaches a usable title screen。`81f8576` 的 README 技能表把 recovery 写成 Shorten retries and make skips, checkpoints and scripted waits reliable。`7a85bc1` 的 README 改为 Shorten retries and make pausing, saves, skips, checkpoints and scripted waits reliable。3. audit 增量。相对 `81f8576`，`7a85bc1` 的 `gamedev-craft-audit/SKILL.md` 从 69 行增至 85 行。description 补 bugs 与 from a running build or from code alone。新增 `## Read the code for faults`，要求在有源码时按 Reset、Clocks、Saves、Ways out、Rules and numbers、Input and feedback、Tests 顺着代码查，而不是抽样文件。证据标签新增 **Traced**：you followed the code from trigger to consequence without running it。Blocker 定义改为 unintended loss of progress, a crash or hard lock，并写 A traced fault qualifies without a reproduction。交付节改为 Lead with the current state, every blocker and the single most valuable next move，Ranked findings 改为 one numbered list for the whole game，次要问题放入 **Also found**。README 写 The audit follows a player's journey through the build, reads any available code for faults such as state that survives a retry, lists blockers ahead of improvements。4. 评估说明。`docs/evaluations.md` 新增 `## Measure the audit against known faults`，写 plant faults you already know about，例子包括 state that survives a retry, a timer that runs while paused, a save field read under the wrong name or a load with no failure path。同一文件为 recovery 增加一条请求：Some players lose their whole save after a power cut, and poison keeps ticking while the game is paused。`docs/example-audit.md` 首句仍写 This is a fictional example。提交说明为 “Strengthen code-only audits and add pause and save safety”，正文写 The recovery skill covers pausing, clean run resets, interrupted writes and damaged or outdated saves，并写 the evaluations explain how to measure an audit with planted faults。5. 中间提交。`7a85bc1` 的 parent 是 `f9ac20eee7e2af6b4f23a5b81975e50df0077030`，说明为 “Explain what GameDev Craft solves with six practical examples”，`committer.date` 为 2026-12-23T09:44:21Z。该提交不另开条目。此前 2026-12-22 记录把默认分支最新提交写成 `81f8576`。2026-12-24 的默认分支最新提交是 `7a85bc1`。
- 发布/更新日：尚未发布 GitHub Release，也没有 tag。2026-12-24 的 Releases 与 Tags 列表都是空数组。本条以 commit `7a85bc13fb0fb1f7b204b708a34e40b99a67e4a5` 为准。该提交 `author.date` 与 `committer.date` 都是 2026-12-23T20:19:46Z（Asia/Shanghai 为 2026-12-24 04:19:46）。仓库 API 的 `default_branch` 为 `main`，`license.spdx_id` 为 MIT，`pushed_at` 为 2026-12-23T20:22:29Z（Asia/Shanghai 为 2026-12-24 04:22:29）。
- 来源链接：见下方本条来源链接。下列链接均在 2026-12-24 打开为 HTTP 200。源码与文档链接都指向 commit `7a85bc1` 或完整 SHA `7a85bc13fb0fb1f7b204b708a34e40b99a67e4a5`。对照用的 `81f8576` 链接单独标明。
- 核实日（Asia/Shanghai）：2026-12-24
- 引擎版本与平台：README 写 The engine, rendering style and target devices come from your project。已打开的 README、LICENSE、audit SKILL.md 与 recovery SKILL.md 没有点名 Cocos Creator。这是通用跨引擎纯文本 SKILL.md 规范，未针对 Cocos Creator 适配或实测。本条不写成兼容 Cocos。本库的 Cocos Creator 版本与目标平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：commit 上的 LICENSE 为 MIT License（Copyright (c) 2026 Nemanja Dragun）。README 写 Skills, code and written documentation are available under the MIT license。同一段写 Game screenshots have separate terms，指向 `assets/README.md`。本轮没有打开 `assets/README.md`，不把截图记成与代码同一份授权结论。仓库 API 的 `license.spdx_id` 为 MIT。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行、不克隆）：
  1. 不要写成已在本用户环境执行。不要运行 `tools/install.py`，不要复制技能进游戏项目，不要克隆该仓库，也不要运行 `python -B -m unittest discover -s tests -v`。
  2. README Installation 原句：Copy its entire folder from `skills/` to the appropriate location in **your game project**. No installer is required。Codex 示例目的地是 `.agents/skills/gamedev-craft-audit/SKILL.md`。Claude Code 示例目的地是 `.claude/skills/gamedev-craft-audit/SKILL.md`。
  3. 可选本地脚本仍要求 Python 3.12 or later，并写 uses the standard library, makes no network requests and copies only skill Markdown。
  4. README 写 20 Agent Skills。Testing and license 写行为评测见 `docs/evaluations.md`。本条未运行这些评测。

### 本条来源链接

- 仓库主页：<https://github.com/ndragun92/gamedev-craft>（2026-12-24 打开为 HTTP 200）
- 仓库 API（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft>（2026-12-24 经 GitHub 接口读取；`default_branch` main，`license.spdx_id` MIT，`pushed_at` 2026-12-23T20:22:29Z）
- 提交 7a85bc1：<https://github.com/ndragun92/gamedev-craft/commit/7a85bc1>（2026-12-24 打开为 HTTP 200）
- 提交 7a85bc1 完整 SHA：<https://github.com/ndragun92/gamedev-craft/commit/7a85bc13fb0fb1f7b204b708a34e40b99a67e4a5>（2026-12-24 打开为 HTTP 200）
- commit API：<https://api.github.com/repos/ndragun92/gamedev-craft/commits/7a85bc13fb0fb1f7b204b708a34e40b99a67e4a5>（2026-12-24 经 GitHub 接口读取；`committer.date` 2026-12-23T20:19:46Z；改动文件为 README.md、docs/evaluations.md、docs/example-audit.md、skills/gamedev-craft-audit/SKILL.md、skills/gamedev-craft-recovery/SKILL.md）
- 默认分支近期提交（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft/commits?sha=main&per_page=5>（2026-12-24 经 GitHub 接口读取；最新为 `7a85bc13fb0fb1f7b204b708a34e40b99a67e4a5`，其下为 `f9ac20eee7e2` 与已归档的 `81f8576c1e7e`）
- Releases API（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft/releases>（2026-12-24 经 GitHub 接口读取；空数组）
- Tags API（api.github.com）：<https://api.github.com/repos/ndragun92/gamedev-craft/tags>（2026-12-24 经 GitHub 接口读取；空数组）
- README（commit 7a85bc1）：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/7a85bc1/README.md>（2026-12-24 打开为 HTTP 200）
- README（commit 7a85bc1 blob）：<https://github.com/ndragun92/gamedev-craft/blob/7a85bc1/README.md>（2026-12-24 打开为 HTTP 200）
- LICENSE（commit 7a85bc1）：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/7a85bc1/LICENSE>（2026-12-24 打开为 HTTP 200，MIT License）
- LICENSE（commit 7a85bc1 blob）：<https://github.com/ndragun92/gamedev-craft/blob/7a85bc1/LICENSE>（2026-12-24 打开为 HTTP 200）
- gamedev-craft-recovery SKILL.md：<https://github.com/ndragun92/gamedev-craft/blob/7a85bc1/skills/gamedev-craft-recovery/SKILL.md>（2026-12-24 打开为 HTTP 200）
- gamedev-craft-recovery SKILL.md raw：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/7a85bc1/skills/gamedev-craft-recovery/SKILL.md>（2026-12-24 打开为 HTTP 200）
- gamedev-craft-audit SKILL.md：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/7a85bc1/skills/gamedev-craft-audit/SKILL.md>（2026-12-24 打开为 HTTP 200）
- gamedev-craft-audit SKILL.md blob：<https://github.com/ndragun92/gamedev-craft/blob/7a85bc1/skills/gamedev-craft-audit/SKILL.md>（2026-12-24 打开为 HTTP 200）
- docs/evaluations.md：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/7a85bc1/docs/evaluations.md>（2026-12-24 打开为 HTTP 200；含 Measure the audit against known faults）
- docs/evaluations.md blob：<https://github.com/ndragun92/gamedev-craft/blob/7a85bc1/docs/evaluations.md>（2026-12-24 打开为 HTTP 200）
- docs/example-audit.md：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/7a85bc1/docs/example-audit.md>（2026-12-24 打开为 HTTP 200；首句 This is a fictional example）
- gamedev-craft-recovery SKILL.md（commit 81f8576 raw，对照）：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/skills/gamedev-craft-recovery/SKILL.md>（2026-12-24 打开为 HTTP 200。该路径在已归档 commit 已存在）
- gamedev-craft-recovery SKILL.md（commit 81f8576 blob，对照）：<https://github.com/ndragun92/gamedev-craft/blob/81f8576/skills/gamedev-craft-recovery/SKILL.md>（2026-12-24 打开为 HTTP 200）
- README（commit 81f8576 raw，对照）：<https://raw.githubusercontent.com/ndragun92/gamedev-craft/81f8576/README.md>（2026-12-24 打开为 HTTP 200；recovery 表行尚未写 pausing, saves）
