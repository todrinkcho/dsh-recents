# @todrink/dsh-recents

在「新会话」按钮和「工作区」列表之间，放一条 **最近对话** 快捷区：跨全部工作区、按最后活动时间取最近若干条会话（默认 **3 条**，可在设置里改）。

它是 **镜像链接**，不是搬家：会话本体仍旧留在它所属的工作区树里，这条快捷区只提供"我刚在干什么"的入口。点击只做一件事——调宿主自己的 `uiWorkspace.openSession()` 跳过去；置顶、归档、改名、排序一概不碰。

## 条数设置

**设置 → 通用设置 → 最近对话**，一行步进器（`− 3 +`）：

- 范围 **0–20**，默认 3。`0` 表示整块不显示（连标题一起消失）。
- 点一下立即生效：侧栏条数当场变化，不需要刷新，也不需要重启。
- 值存在浏览器 `localStorage` 的 `dsh.recents.limit.v1`（和宿主自己的客户端视图状态同一处），刷新/重开页面保留。
- 另一个窗口改了条数时，本窗口通过 `storage` 事件立即跟上，并重新读取（不读缓存）。
- 上限/下限处的按钮自动置灰。

## 显示规则

| 规则 | 行为 |
| --- | --- |
| 数量 | 默认 3，设置里可调 0–20；0 = 隐藏整块 |
| 范围 | 所有工作区，按 `updatedAt` 倒序 |
| 排除 | 已归档会话、还是空白（`blank`）的新会话、子智能体派生的会话（`origin === 'subagent'`） |
| 不足 | 有几条显示几条；一条都没有 → 整块不渲染（不留空标题） |
| 重复 | 允许：同一条会话在下方工作区树里照常出现 |
| 每行 | 标题（超长省略，hover 显示全名）+ 右侧相对时间（刚刚 / N分钟 / N小时 / N天）+ 状态点 |
| 状态点 | 黄 = 有会话等你处理（`pendingInteraction`）、绿 = 已完成未读（`completionUnread`）、蓝 = 正在跑（转圈用脉冲动画），取 `uiSession.sessionStatus` 快照 |
| 当前会话 | 该行 `aria-current="page"`，文字转 primary 色 |
| 折叠态 | 侧栏收成 48px 图标栏时整块隐藏（`data-rs-compact`） |
| 滚动 | 钉在工作区列表上方，**不随**列表滚动 |
| 语言 | 跟随 `document.documentElement.lang`：中文 / 英文两套词条，不依赖 locale 服务 |

**子智能体会话不进快捷区**：子智能体派生的会话（`byId[id].origin === 'subagent'`）是 Agent 干活用的工作纸，不是主人开的对话，所以既不占名额也不显示。普通 fork 只带 `parentId`、没有 `origin`，照常参与排序。改条数时，被排除的行不计数——「最近 3 条」永远是 3 条你自己的会话。

## 宿主契约（形如 0.2.2-rc.x 实测）

- `sessions.list` 快照：`{ phase, ids, byId }`，`byId[id]` 带 `title` / `displayTitle` / `blank` / `running` / `updatedAt` / `retainedBy.mainView` / `parentId?` / `origin?`（`'subagent'` 表示这条是子智能体派生的会话）。
- `workspaces.list` 快照：`{ items, archivedSessionIds, pinnedSessionIds }`。
- `uiSession.sessionStatus` 快照：`ReadonlyMap<SessionId, { running, pendingInteraction, completionUnread }>`，`subscribe()` 可订阅。
- `uiWorkspace.openSession(sessionId)`：跨工作区跳转，宿主自己处理展开与高亮。
- `settings.general.item`（list slot）：设置里「通用设置」的内容列；注册一项即得一行。设置入口在侧栏底部账号菜单的「设置」项里。
- 注入方式：根上下文声明 `inject: ['slots']`（设置行注册需要）；`ctx.inject(['sessions', 'workspaces', 'uiSession', 'uiWorkspace'], …)` 取数据，四个访问点全部可选链，字段改名时退化成"少几行"，不会抛。

> 未声明 `slots` 就直接 `ctx.slots.inject(...)` 会抛 `cannot get property "slots" without inject`，整个 client 插件条目失败——侧栏块也会跟着消失。这是踩过的第四个坑。

## 为什么是插入 DOM 而不是注册 slot

侧栏在「新会话」和「工作区」之间 **没有 slot**；而 `sidebar.workspaces` 是 `single` slot，整个浏览区归宿主或接管该 slot 的侧栏折叠类插件所有。所以本模块把一个容器插进侧栏列：

```
sidebar root (flex column)
├─ logoRow            (可能被顶栏类插件压成 0 高)
├─ newSessionRow      ← 新会话
├─ [data-rs-list]     ← 本插件插在这里
└─ scrollRegion       ← 工作区（含标题、树、滚动）
    └─ scrollArea …
```

定位算法 **不靠 CSS-module 类名**：从 `[data-slot="sidebar.workspaces"]` 向上走，直到某个祖先同时包含 `[data-slot="sidebar.session.action"]`（新会话槽），此时当前节点就是工作区子树的最外层，把容器 `insertBefore` 到它前面即可。容器对 React 来说是外来的兄弟节点，React 按引用维护自己的子节点，不会动它；`MutationObserver` 在每次变更后复核位置，被挤掉或次序错了就重新插。

样式全部走宿主 token（`--dsw-alias-label-*`、`--dsw-alias-interactive-bg-hover`、`--dsw-radius-sm`、`--dsw-alias-state-*`、`--dsh-sidebar-inline-padding`、`--dsh-sidebar-row-padding`），所以暗色主题与换肤自动跟随。几何：行高 32、圆角 8（`--dsw-radius-sm`）、标题左缘 20px（= inline 8 + row padding 12，与「工作区」标题同列）、行盒 x=8 宽 264（与宿主会话行同宽）。

## 已知坑（踩过四次）

`client.js` 被模块加载器当成 **经典脚本**注入到同一作用域，所以**顶层不能有 `const`/`let`/`function` 重名**——只要同时装了另一个也改侧栏的插件，两边各写一个顶层 `const STYLE_ID` 就会整模块报 `SyntaxError: Identifier 'STYLE_ID' has already been declared`，插件静默消失（`data-rs` 不出现、无块、无样式）。现在整个文件包在 IIFE 里。

第二个：在 `apply` 里访问 `ctx.slots` 而根 `inject` 没声明 `'slots'`，会抛 `cannot get property "slots" without inject`，整个插件条目加载失败。

第三个：CSS 模板串注释里不要写反引号（会提前闭合字符串）。

第四个：设置行注册在 `settings.general.item`；设置面板的 section 标签是「通用设置」而不是「通用」，写自动化脚本时别按精确词匹配。

## 验证要点

- 挂载：`data-rs` / `data-rs-list` / 样式节点都在，父节点是侧栏 root，前一个兄弟是 `newSessionRow`，后一个兄弟是 `scrollRegion`。
- 镜像语义：三行内容与侧栏工作区树里的同一条会话一致；点击任一行都能跨工作区跳到该会话正文，该行出现 `aria-current="page"`。
- 状态点：`data-rs-status` 取值 pending / done / running 时颜色与动画都来自宿主 token（不做硬编码）。
- 折叠：宿主侧栏切到图标栏时 `data-rs-compact` 置位、整块隐藏；展开后恢复。
- 子智能体过滤（`tools/test-recents-filter.cjs`，纯 Node 跑真源码）：喂一份混着 `origin:'subagent'`、普通 fork、空白、已归档的 `sessions.list` 快照，断言快捷区只出主人自己开的会话、条数在过滤后生效、0 条时整块消失。
- 条数设置（`tools/probe-settings.mjs`，headless 一次跑完）：打开账号菜单 →「设置」→「通用设置」→ 找到 `.rs-set-row`；连点 `+` 三次得到 4/5/6 行并与 `localStorage` 同步；点到 0 时块消失且 `−` 置灰；点到 20 时 `+` 置灰；回到 3 后关闭设置、刷新页面仍是 3 行。

未覆盖：hover 底色与 tooltip 的观感、暗色主题、空态（全是空白或归档会话时整块消失）。条数设置只在本浏览器的当前源生效：桌面端在 `file://` 下共享，Web 端按访问域名各自独立；换端口访问 `127.0.0.1:<port>` 会读到另一份 localStorage（同端口刷新不受影响）。

## 与其它改侧栏的插件共存

- 与顶栏导航类插件互不依赖：本块随流排在侧栏列里，图标行是 `position: fixed`；折叠态各自查各自的属性。
- 与接管 `sidebar.workspaces` 的折叠类插件共存：本块插在它外面，不碰它渲染的任何节点；「工作区树里同一会话照常出现」是刻意保留的重复。
