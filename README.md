# Project Deepseek

Android 多模型 AI 客户端（Kotlin + Compose + Material You），当前 **0.9.3.1Beta**。

> 非官方应用，与 DeepSeek / 智谱 / 魔搭官方无关。

---

## 交付物

| 文件 | 说明 |
| --- | --- |
| `ProjectDeepseek-0.9.3.1Beta.apk` | 已签名 release APK |
| `DeepSeekClient/` | 完整 Gradle 工程 |

- 包名 `com.material.deepseek`，versionCode 18，versionName `0.9.3.1Beta`
- minSdk 26 / compileSdk & targetSdk 35
- SHA-256：`31511CD4A0FBD29BAC9D7D1C7243B3A2D6FC12A40F137DACC4E1F60B083F43D2`（12.2 MB）

---

## 0.9.3.1Beta：内置浏览器与联网可靠性修复

### 内置浏览器白屏

- 旧实现把自定义 Chrome 131 UA 强塞给系统 WebView 124；部分站点会返回与内核不匹配的脚本，长时间白屏
- `onCreateWindow` 把 `WebViewTransport` 指回当前 WebView，`target=_blank` 链接可能打开空白窗口
- 只有 JS/加载进度，没有 HTTP/SSL/超时错误出口，用户只能看到空白页
- 修复：
  - 使用系统 WebView 的真实 UA（去掉 `wv` 标记）
  - 关闭多窗口，`target=_blank` 留在当前 WebView
  - 增加 `onReceivedHttpError` / `onReceivedSslError` 错误页
  - 30 秒加载超时；加载中显示「正在加载页面…」
  - 顶栏和错误页都提供「用系统浏览器打开」备用入口

### 联网搜索偶发无结果

- **健康检查被当成硬门槛**：`providerHealth == false` 时直接 `return`，一次 `/models` 探测超时会让 DeepSeek 等模型 30 秒内连搜索都不执行
  - 已改为仅作 UI 提示，不再阻断发送
- 搜索请求不区分已发图片：带图消息会跳过联网
  - 已改为带图也可以先联网检索文本
- 360 桌面页被风控时没有二次机会
  - 增加 360 移动页重试
- 同一问题连续重发会反复打搜索引擎
  - 增加 5 分钟内存缓存
- 系统提示词和联网上下文拆成两条 system，部分兼容端点只读第一条
  - 现在合并为一条 system 消息

### 验证

- 0.9.3.1Beta release APK 安装后版本为 versionCode 18
- 内置浏览器实测打开 `deepseek-v4.ai`、`news.aibase.com` 均可加载；慢页面有加载提示，超过 30 秒会显示错误和外部打开按钮（`art/release-browser2.png`）
- 联网搜索沿用 0.9.3 的 360 链路验证：`latest AI news` 返回 AIBase/AI News/AICOPSE/FireNews 等相关来源，并显示「联网来源」
- 搜索结果缓存、360 移动页重试、DeepSeek 健康检查阻断移除均已编译进 release

---

## 0.9.3Beta：联网搜索结果相关性修复（已被 0.9.3.1 取代）

### 问题原因

0.9.2Beta 修好了“解析不到结果”，但又暴露了第二个问题：**Bing 中国站对多词查询会退化成只按第一个词召回**。

- `latest AI news` → 返回的全是 `latest` 的词典释义
- `artificial intelligence news` → 返回的全是 `artificial` 的词典释义
- `2026年 AI 最新进展` → 返回的全是 `2026年` 日历
- `DeepSeek V4 release date` → 只返回 DeepSeek 官网/百科

也就是说，0.9.2 抓到的结果确实“有内容”，但和整句问题不匹配。

### 修复内容

- 搜索源改为 **360 首选 → 百度备用 → Bing 最后兜底**
- 360 结果直接取 `data-mdurl` 真实地址，并过滤 360 翻译/聚合/视频/文库等站内卡片
- 百度结果会把 `/link?url=...` 展开成真实目标地址；触发百度安全验证时自动回退
- 增加**查询词覆盖检查**：
  - 英文按单词检查，并单独检查去掉 latest/news/today 后的实质词，避免“只命中 latest”也被当成相关
  - 中文按单字覆盖，兼容用户不加空格输入（如“人工智能最新消息”）
- Bing 仅作为最后兜底，且必须通过上述相关性检查，不再允许词典/日历结果直接进入上下文

### 验证

- **0.9.3Beta release APK**（versionCode 17）：模拟器内查询 `latest AI news`，360 返回 HTTP 200、解析 6 条，相关性 `1.00`，取前 5 条；来源为 AIBase / AI News / AICOPSE / FireNews / AICodeNews，全部与查询匹配（`art/release-360.png`）
- 本地 mock 模型确认收到联网 system 上下文，并返回第一条来源
- **Debug 包 + 魔搭 Qwen3.8-27B 真实模型**：`latest AI news` 回答逐条引用 AIBase、AI News、AICOPSE、FireNews（`art/dbg-search-answer-v2.png`）；`DeepSeek V4 release date` 返回 DeepSeek V4 发布状态/新闻来源（`art/dbg-search-deepseek2.png`）
- 中文查询“人工智能最新消息”“今天 AI 新闻”“特斯拉 最新消息”“2026年 AI 最新进展”在 360 结果页上的字符覆盖抽样为 `1.00`

---

## 0.9.2Beta：联网搜索解析修复（已被 0.9.3 取代）

### 问题原因

0.9.1Beta 只解析 Bing 桌面版结果的 `h2 a`。Bing 对移动 UA 返回的 `li.b_algo` 中，`<h2>` 本身不包含 `<a>`（整条结果被外层 `<a>` 包裹），因此页面虽然 HTTP 200，解析结果却是 **0 条**；上层又把这种情况静默降级为离线回答，最终表现就是“开了联网也完全没用”。

### 修复内容

- 同时兼容桌面版和移动版结果结构：标题取 `h2`，链接依次尝试 `h2 a` → `h2` 外层 `a` → 结果块内 `a`
- 增加 Bing RSS 搜索回退通道；HTML 结构再变化时仍能返回结果
- 搜索词压缩为一行、最多 200 字符，避免长消息触发 414
- 搜索失败或结果为空时在聊天页显示真实原因（此前提示会被 `startStream` 清空）
- 来源标题做二次反转义，修复 `&amp;` 直接显示在来源列表里的问题
- 仍为免费方案：无需搜索 API Key，结果取前 5 条注入模型并展示「联网来源」

### 验证

- **0.9.2Beta release APK**（versionCode 16）：Android 模拟器内请求 Bing 中国站 HTML 返回 HTTP 200、`b_algo=10`，取前 5 条注入；本地 mock 模型确认收到联网 system 上下文并返回第一条来源，聊天页显示 5 条「联网来源」（`art/release-e2e2.png`）
- **Debug 包 + 魔搭 Qwen3.8-27B 真实模型**：搜索后模型基于结果作答并展示来源（`art/111-web-search-fixed.png`）
- 查询 `AI news` 时来源标题中的 `&` 已正确显示，见 `art/release-e2e-ai.png`

---

## 0.9.1Beta：免费联网搜索（历史版本，已被后续版本取代）

- 输入框上方新增「联网」Chip；开启后发送前会先用 **Bing 中国站** 检索实时结果
- 搜索实现：请求 `https://cn.bing.com/search`，用 Jsoup 解析 `li.b_algo` 的标题/链接/摘要，**无需 API Key、无需付费**；当时只解析 `h2 a`，Bing 移动版页面会得到 0 条结果，该缺陷已由 0.9.2 修复
- 结果以 system 上下文注入模型（最多 5 条），要求模型优先依据结果并给出来源 URL
- 助手消息下方显示「联网来源」列表，点击用应用内浏览器打开
- 设置 → 生成参数中可开关「联网搜索」
- 失败时尝试降级为离线回答；但旧版提示会被流式开始清空，0.9.2 已改为可见提示

> Bing HTML 结构可能变化，属于免费抓取方案；0.9.2 已增加 RSS 回退通道。

---

## 0.9Beta：Material You 视觉重做 + 魔粒每日提醒

### 本次修订（2026-11-29）

- **模型与思考合并**：聊天输入框的模型 Chip 现在同时显示当前思考强度，点击打开 Codex 风格底部面板，在同一处切换模型与「关闭 / 低 / 标准 / 极致」；设置页不再重复放置思考开关。
- **用量仪表盘改版**：预算、GLM 额度、魔粒今日用量、限速与模型花费占比统一改为圆环，圆环中心直接显示已用百分比；7 日花费柱状图与价格表保持不变。
- 版本号提升到 versionCode 14，便于覆盖安装。

### 1. 更原生的 Material You

- 默认跟随系统动态取色；卡片改用 `surfaceContainerLow`，用量环使用主题色而非高饱和大色块
- 形状统一为 8/12/16/28dp，页面左右 16dp、组间距 20dp
- 开屏：系统 SplashScreen + 小蓝鲸图标缩放/淡入，再淡出进入对话
- 页面切换改为 M3 fade + 轻微 shared-axis 位移
- 加载统一为 **顶部 3–4dp 线性进度条**：聊天流式/生图、用量页请求时都会显示
- 「关于」改为完整页面，不再是弹窗

### 2. 用量与额度：标签式仪表盘

「用量与限制」标题下不再有小字副标题；顶部是一排标签：

```
[ 总览 ] [ DeepSeek ] [ 智谱 GLM ] [ 魔搭 ]
```

- **总览**：今日花费、请求数、额度重置倒计时、今日剩余预算，以及三列剩余额度（DeepSeek 余额 / GLM 剩余额度 / 魔搭剩余魔粒）；预算以圆环显示已用百分比
- **DeepSeek**：账户余额、赠送/充值、每日预算圆环、充值/用量入口
- **智谱 GLM**：套餐等级、5 小时 / 每周剩余额度、重置时间、控制台入口；每项额度以圆环显示已用百分比
- **魔搭**：剩余魔粒、≈ 标准对话/旗舰次数、≈ 免费额度天数、今日已用圆环、领取状态与一键领取、预警提示

原来的余额/GLM/魔粒三张卡不再纵向堆叠，统一收进仪表盘；下方保留限速、Token、价格、7 日图表与模型统计。限速与模型花费占比也使用圆环。

### 3. 魔粒每日提醒 + 一键领取 + 状态检查

- WorkManager 每天 **00:05（UTC+8）** 检查一次；未领取则发送通知「魔搭魔粒待领取」
- 通知点击直达「用量与限制」页的魔搭仪表盘
- **一键领取**（用户主动点击，不在后台静默领取）：
  1. 用已保存的 ModelScope 令牌作为 `Cookie: m_session_id=...` 调用 `GET /api/v1/users/login/info`
  2. 再查 `GET /openapi/v1/magicubes/transactions`，确认当天是否存在 `EARN daily_active` 流水
  3. 只有流水确认才显示「今日已领取」；如果没检测到新额度，会提示并给出「打开魔粒页」按钮手动领取
- 仪表盘显示：今日已领 / 待领取、已领金额、今日已用、今日剩余限额、余额预警
- 设置中可开关「每日领取提醒」；Android 13+ 会请求通知权限

> 该领取机制依赖 ModelScope 网页登录态的非公开副作用，平台改版可能失效；因此不默认后台自动领取，必须由用户点击。

### 4. 内容说明换行

「内容由 AI 生成，请自行甄别」从原来与按钮同一行，改为输入框下方**独立一行**，全宽显示；魔粒预警也在下方单独一行，避免截断。

### 5. 关于页面

- 应用图标、名称、版本、版本号
- 「检查更新」按钮
- 列表项（点击应用内浏览器打开）：
  - GitHub 仓库 `https://github.com/AzayJhenkaii/ProjectDeepseek`
  - Releases / 更新日志
  - GitHub Issues
- 开源许可与免责声明
- 设置页、侧边栏的「关于」都进入该页面

### 6. Provider 调整

- 移除长期未使用的**阿里云百炼** Provider（旧配置启动时清理）
- 保留：DeepSeek、智谱 GLM、魔搭 ModelScope，以及自定义兼容端点
- 「生成」图片模型选择只列出实际开启 Photo Generate 且已配置的服务，不再显示已废弃/不可用的 Provider
- ModelScope 图片生成暂不支持：其 API-Inference 目前提供的是图像编辑模型，App 仍只对智谱 CogView 开放文生图

---

## 验证与限制

- **开屏**：系统 Splash + 小蓝鲸动画（`art/105-splash.png`）
- **仪表盘**：总览 / DeepSeek / 智谱 GLM / 魔搭 四个标签可切换，剩余余额、今日限额、魔粒领取状态正常（`art/108-dashboard.png`）；预算圆环中心显示已用百分比（`art/110-dashboard-ring.png`）
- **魔粒仪表盘**：326.5 魔粒、≈326 次标准对话、≈1.3 天额度、今日已用 23.5、今日剩余限额 226.5、今日已领取 250（`art/109-magicube-dashboard.png`）
- **一键领取**：点击后调用 login/info + 流水校验，今日已领取时保持「今日已领取」，不会误报新领取
- **WorkManager**：`dumpsys jobscheduler` 已注册 `MagicubeReminderWorker`，每天 00:05 检查
- **关于页**：完整页面、GitHub/Releases/Issues 入口（`art/106-about.png`）
- **说明换行**：`art/107-chat-disclaimer.png`
- **联网搜索（0.9.3.1）**：360 链路和 `latest AI news` 来源验证沿用 0.9.3（`art/release-360.png`）；本轮增加缓存、360 移动页重试、移除 Provider 健康检查阻断
- **本次修订**：内置浏览器改用系统 WebView 真实 UA、修复 target=_blank 空白弹窗、增加 HTTP/SSL/超时错误页与外部浏览器出口；已通过 `:app:assembleRelease`，APK 为 versionCode 18
- 魔粒领取依赖非公开登录副作用，可能被平台调整或风控；不承诺长期可用
- 视频生成仍为占位；GLM Coding Plan 未开通时显示「未开通 / 免费模型可用」

---

## 构建

```powershell
$env:JAVA_HOME="D:\Java"
$env:ANDROID_HOME="D:\Deepseek Harness\DSH Profiles\android-sdk"
$env:GRADLE_USER_HOME="D:\Deepseek Harness\DSH Profiles\.gradle-home"
cd DeepSeekClient
D:\Deepseek Harness\DSH Profiles\tools\gradle-8.11.1\bin\gradle.bat :app:assembleRelease
```

签名：`keystore.properties` + `release.keystore`（口令 `deepseek2024`，别名 `deepchat`）。

## 免责声明

个人学习/自用项目，与各服务商官方无关；请遵守服务条款并自行承担内容责任。魔粒提醒与领取功能可能受平台规则限制。
