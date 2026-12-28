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

## 2026-12-28 新增

本轮 3 条。都不是基础查阅资源，不进入基础查阅资源表。评估均为文档核对。未在项目试用，未安装。以下依赖与权限只记录文档所述，本仓库不安装、不执行第三方代码。

### 1. pixelcore v0.4.0

- 资源：pixelcore v0.4.0（`xikhar/pixelcore`）
- 类型：Agent Skill（通用 2D 像素美术 / 特效 / 角色动画与画风一致性生成及自检，非基础查阅资源）
- 评估：文档核对
- 采用结论：候选参考（未试用）。v0.4.0（GitHub Release 发布于 2026-12-27T01:39:50Z）大幅补齐引擎内置机制与一致性控制：
  1. 新增统一机制接口（`createThreads`、`createLobes`、`createMedium`、`createMarks`、`createMembers`、`createBody`）及烟火天气/风场、水体与可交互物质（`createMatter`）、可破坏墙体（`createFracture`）、无缝循环（`createStitch`）和 8–160 px 多视角角色/群体动画。
  2. 新增色板与光照一致性控制：`light: { ramp: true }` 约束光照始终落在材质自身色阶内，配套 `tone.mjs fit` 按场景光照生成色板，以及无浏览器 CLI 预览 `preview.mjs main.js --at 0,1.5,3 --out shots/now.png`，便于 Codex 迭代出图并复核画风。
  3. 扩展至俯视角与平台跳游戏原型支持，并提供 `proveGrid` 关卡可通性校验。跨引擎复用时需通过导出的 PNG/GIF/MP4 或参考图接入目标工程，不直接等同于 Cocos 运行时插件。
- 发布/更新日期：v0.4.0 发布于 2026-12-27（2026-12-27T01:39:50Z）
- 核实日（Asia/Shanghai）：2026-12-28
- 适用阶段：美术与画风定调、角色与特效原型、素材一致性自检
- 引擎版本与平台：WebGL2 独立引擎 + Agent Skill，输出 PNG/MP4/GIF/单页 HTML；可跨引擎作为美术与特效素材/原型管线参考，与 Cocos Creator 具体版本及目标平台解耦。目标 Cocos Creator 版本与分发平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：MIT License（tag `v0.4.0` 的 `LICENSE`，Copyright (c) 2026 Shikhar）。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. 支持通过 `npx skills add xikhar/pixelcore`（或手动复制 `skills/pixelcore/` 到 `.agents/skills/pixelcore/` 等技能目录）安装；需 Node.js 环境以运行内置 CLI（如 `preview.mjs`、`tone.mjs`、`round.mjs`）。
  2. 无浏览器预览与媒体导出（MP4/GIF/PNG）依赖本机对应运行环境，具体升级与已知限制见 `CHANGELOG.md`。
- 本条来源链接：
  - 仓库首页：<https://github.com/xikhar/pixelcore>（2026-12-28 打开为 HTTP 200）
  - Release v0.4.0：<https://github.com/xikhar/pixelcore/releases/tag/v0.4.0>（2026-12-28 打开为 HTTP 200）
  - CHANGELOG（v0.4.0）：<https://github.com/xikhar/pixelcore/blob/v0.4.0/CHANGELOG.md>（2026-12-28 打开为 HTTP 200）
  - README（v0.4.0）：<https://github.com/xikhar/pixelcore/blob/v0.4.0/README.md>（2026-12-28 打开为 HTTP 200）
  - LICENSE（v0.4.0）：<https://github.com/xikhar/pixelcore/blob/v0.4.0/LICENSE>（2026-12-28 打开为 HTTP 200）

### 2. music-skill v0.19.0（含 v0.18.0）

- 资源：music-skill v0.19.0（含 v0.18.0，`owoevan-dev/music-skill`）
- 类型：Agent Skill（通用游戏配乐编曲/混音/母带工作流，非基础查阅资源）
- 评估：文档核对
- 采用结论：候选参考（未试用）。作为按乐谱编曲并产出可编辑工程、MIDI、分轨（stems）与 WAV 的音频管线，近两日连续发布两个实质版本：
  1. v0.18.0（2026-12-25T21:09:14Z）：新增公有领域 16 力度采样钢琴 Salamander Grand Piano（文档说明按原声明成曲无需署名，下载约 483 MB / 安装约 1.2 GB，`--tier lite` 为 127 MB）；新增 `"engine": "clips"` 音轨类型，可把开发者自己的实录音频或音效按小节/拍点或秒数编入曲目（支持增益、淡入淡出、裁剪、循环并随工程打包）；并增强插件扩展与缺插件时的工程降级打开能力。
  2. v0.19.0（2026-12-26T17:23:29Z）：支持用自然语言直接指定编曲投入档位（如“quickly/粗糙初稿”约 5–10 分钟单轮渲染、默认约 10–30 分钟 1–2 轮修订、“polish it/指定轮数”多轮打磨），并支持在 Codex（写入 `~/.codex/AGENTS.md`）与 Claude Code 中设为默认档位，明确给出 Codex 升级命令 `codex plugin marketplace upgrade music-skill` 与 `codex plugin add music-skill@music-skill`。
- 发布/更新日期：v0.18.0 发布于 2026-12-25（2026-12-25T21:09:14Z）；v0.19.0 发布于 2026-12-26（2026-12-26T17:23:29Z）
- 核实日（Asia/Shanghai）：2026-12-28
- 适用阶段：配乐与环境音/音效融合制作、音频原型快速出稿与精修
- 引擎版本与平台：跨引擎音频生产管线（输出 WAV/MIDI/分轨/MP3），仅限器乐（不含人声/作词）；与 Cocos Creator 具体版本及目标平台解耦。目标 Cocos Creator 版本与分发平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：MIT License（tag `v0.19.0` 的 `LICENSE`，Copyright (c) 2026 music-skill contributors）；内置及可选音色库（如 Salamander Grand Piano 等）授权以各组件及原站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. Python 3.10+；通过 Agent Skill / Codex 插件市场安装升级（`codex plugin marketplace upgrade music-skill` 后 `codex plugin add music-skill@music-skill`）。
  2. 设置默认编曲档位时，Agent 会向 `~/.codex/AGENTS.md`（Codex）或 `~/.claude/CLAUDE.md`（Claude Code）追加配置行；安装可选音色库需额外磁盘空间与下载权限。
- 本条来源链接：
  - 仓库首页：<https://github.com/owoevan-dev/music-skill>（2026-12-28 打开为 HTTP 200）
  - Release v0.19.0：<https://github.com/owoevan-dev/music-skill/releases/tag/v0.19.0>（2026-12-28 打开为 HTTP 200）
  - Release v0.18.0：<https://github.com/owoevan-dev/music-skill/releases/tag/v0.18.0>（2026-12-28 打开为 HTTP 200）
  - CHANGELOG（v0.19.0）：<https://github.com/owoevan-dev/music-skill/blob/v0.19.0/CHANGELOG.md>（2026-12-28 打开为 HTTP 200）
  - LICENSE（v0.19.0）：<https://github.com/owoevan-dev/music-skill/blob/v0.19.0/LICENSE>（2026-12-28 打开为 HTTP 200）

### 3. copse2 运行时测试驱动（commit 65cc1a9，含契约 v2→v3 破坏性更新 720ebde）

- 资源：copse2（`aaronhg/copse2`，commit `65cc1a9`，含 `720ebde`）
- 类型：开源工具 / MCP Server（面向运行中 Cocos / PixiJS Canvas 游戏的自动化试玩与 CI 回归测试驱动，非基础查阅资源）
- 评估：文档核对
- 采用结论：候选参考（未试用）。继 2026-12-25 核对的 `29f8c2e` 后，12-26 落地了契约版本 2→3 的破坏性可靠性升级与修复，直接针对 AI 自动化试玩中的“假绿”与挂死问题：
  1. `720ebde`（2026-12-26T03:06:24Z）：在 `run_script` 与 `copse2 run` 中，把 sleep/截图等非 eval 期间产生的延迟运行时报错计入当前步骤失败；当进入游戏的 recipe 超时/损坏或页面无引擎时直接以 `not-entered` 判败（脚本间重载失败记为 `reload-failed` 并继续套件）；`copse2 mcp <url>` 改为等待目标游戏打开而非直接报错 `no open game`；Ctrl-C/SIGTERM/SIGHUP 统一关闭已打开或正在打开的浏览器标签页；MCP 缺少必填参数时明确返回 `bad-arg`；同时移除了 Cocos 侧未使用的 `anchors()` 与部分旧采样器/profile 字段（契约 v2→v3）。
  2. `65cc1a9`（2026-12-26T03:29:35Z）：在无 `UIOpacity` 的 Cocos Creator 2.x 场景下恢复 `snapshot({motion})` 与录制器对 `node.opacity` 的回退读取，并修复 Ubuntu 26.04 下超时检查无法彻底终止子进程的问题。
- 发布/更新日期：2026-12-26（`720ebde` 提交于 2026-12-26T03:06:24Z，`65cc1a9` 提交于 2026-12-26T03:29:35Z）
- 核实日（Asia/Shanghai）：2026-12-28
- 适用阶段：开发自测、Web 预览自动化试玩、CI 回归验证
- 引擎版本与平台：README 标明面向运行中的 Cocos Creator 3.x 或 PixiJS 8 Canvas 游戏，提交记录另明确兼顾无 `UIOpacity` 的 Creator 2.x 遗留属性回退；运行于浏览器/Canvas（CDP/Puppeteer），不直接等同于微信/TapTap 等小游戏原生宿主环境。目标 Cocos Creator 版本与分发平台仍待确认。
- 是否已在项目试用：否
- 是否已安装：否
- 授权：MIT License（commit `65cc1a9` 的 `LICENSE`，Copyright (c) 2026 aaron）。以各站点条款为准。
- 依赖与权限（仅文档所述，本仓库不安装、不执行）：
  1. Node.js 20+（`@types/node ^20.0.0`）、`npm install && npm run build`（使用 `esbuild` 构建注入脚本），可选 peer 依赖 `puppeteer-core >=22` 与本机 Chrome/Chromium（通过 CDP 驱动页面与真实浏览器输入）。
  2. 可作为本地 MCP Server 接入（`node /abs/path/to/copse2/src/cli.js mcp`），向目标游戏页面注入运行时探针（`window.__copse`）。
- 本条来源链接：
  - 仓库首页：<https://github.com/aaronhg/copse2>（2026-12-28 打开为 HTTP 200）
  - Commit 65cc1a9：<https://github.com/aaronhg/copse2/commit/65cc1a9b7e7d9a45dc72a072ee4ec17b03672d2a>（2026-12-28 打开为 HTTP 200）
  - Commit 720ebde：<https://github.com/aaronhg/copse2/commit/720ebde04866a5c3f83962824131c92ff617eedb>（2026-12-28 打开为 HTTP 200）
  - README（65cc1a9）：<https://github.com/aaronhg/copse2/blob/65cc1a9b7e7d9a45dc72a072ee4ec17b03672d2a/README.md>（2026-12-28 打开为 HTTP 200）
  - LICENSE（65cc1a9）：<https://github.com/aaronhg/copse2/blob/65cc1a9b7e7d9a45dc72a072ee4ec17b03672d2a/LICENSE>（2026-12-28 打开为 HTTP 200）
