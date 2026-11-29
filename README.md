# Project Deepseek

Android 多模型 AI 客户端（Kotlin + Compose + Material You），当前 **0.9.1Beta**。

> 非官方应用，与 DeepSeek / 智谱 / 魔搭官方无关。

---

## 交付物

| 文件 | 说明 |
| --- | --- |
| `ProjectDeepseek-0.9.1Beta.apk` | 已签名 release APK |
| `DeepSeekClient/` | 完整 Gradle 工程 |

- 包名 `com.material.deepseek`，versionCode 15，versionName `0.9.1Beta`
- minSdk 26 / compileSdk & targetSdk 35
- SHA-256：`6C0D588AF6A8D3914AF7978B62F038BF08FA1FD3DDBC1882A3459AEB163A7A14`（12.2 MB）

---

## 0.9.1Beta：免费联网搜索

- 输入框上方新增「联网」Chip；开启后发送前会先用 **Bing 中国站** 检索实时结果
- 搜索实现：请求 `https://cn.bing.com/search`，用 Jsoup 解析 `li.b_algo` 的标题/链接/摘要，**无需 API Key、无需付费**
- 结果以 system 上下文注入模型（最多 5 条），要求模型优先依据结果并给出来源 URL
- 助手消息下方显示「联网来源」列表，点击用应用内浏览器打开
- 设置 → 生成参数中可开关「联网搜索」
- 失败时自动降级为离线回答，并在聊天页提示

> Bing HTML 结构可能变化，属于免费抓取方案；若失效请反馈，可切换到备用搜索源。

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
- **联网搜索**：用真实查询抓取 Bing 中国站页面，解析出标题/链接/摘要（测试查询返回 3 条有效结果）；App 内「联网」Chip 开启后注入 5 条上下文并展示「联网来源」
- **本次修订**：模型/思考合并选择器、模型 Chip 首次对话同步、圆环仪表盘、免费联网搜索已通过 `:app:assembleRelease`，APK 为 versionCode 15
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
