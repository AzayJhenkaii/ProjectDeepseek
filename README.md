# Project Deepseek

Android 多模型 AI 客户端，使用 Kotlin + Jetpack Compose + Material You 构建。

当前版本：**0.10.0Beta**（versionCode 20）

> 非官方应用，与 DeepSeek / 智谱 / 魔搭官方无关。使用第三方 API 时请遵守对应服务商的条款与计费规则。

---

## 交付物

| 文件 | 说明 |
| --- | --- |
| `ProjectDeepseek-0.10.0Beta.apk` | 官方签名 release APK |
| `ProjectDeepseek-0.10.0Beta-ExamplePlugin.apk` | 可选的示例 Action 插件（约 1.65 MiB），用于验证插件 SDK |
| `DeepSeekClient/` | 完整 Gradle 工程（含 `plugin-sdk` 与 `example-plugin`） |
| `0.10Beta-BLUEPRINT.md` | 0.10Beta 需求蓝图 |

- 包名：`com.material.deepseek`
- versionCode：`20`，versionName：`0.10.0Beta`
- minSdk 26（Android 8.0）/ compileSdk & targetSdk 35（Android 15）
- APK 大小：`65,448,880` 字节（约 `62.4` MiB）
- APK SHA-256：`998B1F5BD6B20799ABD6B5D7DA017BF164EBD54D98B8764A0F2C90C87A83CF61`
- 签名证书 SHA-256：`9738047C6F0A6A51DAA502A6347B73C28C56F0D347A643C0B9978D910F2C08B6`

0.9.3.1Beta 与 0.10.0Beta 使用同一张签名证书，可以直接覆盖安装；首次启动会把旧的线性会话自动迁移为分支树。升级前建议先在「设置 → 数据」导出完整备份。

---

## 0.10Beta 交付范围

| 蓝图项 | 状态 |
| --- | --- |
| #1 会话导入 / 导出 / Markdown | 已包含 |
| #2 语音输入 + 系统 TTS | 已包含 |
| #3 文档上传 + PDF/DOCX/TXT/OCR | 已包含 |
| #4 首屏输入框与推荐栏修复 | 已包含 |
| #5 分享进入 / 分享出去 / 深链 | 已包含 |
| #6 Action 插件 SDK + 管理 UI | 已包含 |
| #7 消息编辑 / 重发 + 分支树 | 已包含 |
| #8 模型选择器刷新状态 | 已包含 |
| #9 多语言（简体中文 / English） | 已包含，设置内切换并跟随系统 |
| Tool 插件 / function calling | 未包含，留待 0.10.x |
| 本地 HTTP 桥接 | 未包含，留待 0.11 |

本次是「核心体验全量 + 多语言」整合包：不改变现有 Material You / Compose / 单 Activity 框架，在原有聊天、图片、联网、用量与浏览器能力上补齐数据迁移、语音、文档、插件与中英文界面。

---

## 快速上手

1. 安装 `ProjectDeepseek-0.10.0Beta.apk`（Android 8.0 及以上）。
2. 打开「设置 → AI 提供商 → 管理 API Key 与模型」，填写至少一个服务商的 Key。
3. 回到聊天页，选择模型后直接发送；需要实时信息时打开输入框上方的「联网」。
4. 可选能力都在设置页：
   - 「语音朗读（TTS）」：自动朗读、语速、试听
   - 「文档与 OCR」：PDF 最大页数、OCR 页数
   - 「Action 插件」：扫描、启用
   - 「本地数据」：完整备份、导入、清空

---

## 0.10Beta 新功能

### 1. 消息编辑、重发与分支

- 只对 **用户消息** 提供「编辑并重发」；助手回复继续使用「重新生成」。
- 每条消息最多 **6 次成功编辑**：
  - 取消、空内容、内容未变化、请求失败都不计数。
  - 只有新回答有正文、流正常结束且没有错误时，才把新版本 `editCount + 1`。
  - 计数随会话持久化，重启后仍生效。
- 编辑旧消息不会删除旧回答：旧消息和旧回答保留为兄弟分支，可在 `‹ 1/2 ›` / `版本 n/m` 中切换。
- 分支切换只改变当前展示路径，不复制、不删除消息；发给模型的历史只包含当前 active path。
- 编辑弹窗支持增删图片，默认保留原图，最多 8 张；旧分支仍保留原图。
- 删除带分支的消息时：
  - 「仅删除当前分支」：删除正在显示的版本及其下游，其他版本/分支保留。
  - 「删除整棵子树」：删除该消息的全部同级版本及其下游，需要二次确认。
- 旧版线性会话在首次读取时自动补齐 `parentId` 链，并把最后一条消息设为 `activeLeafId`。备份/导入会保留 `parentId`、`editCount` 与 `activeLeafId`。

入口：长按用户消息 →「编辑并重发」，或消息下方的铅笔按钮。

### 2. 模型状态刷新

- 「模型与思考」面板的「模型」标题右侧新增刷新按钮。
- 点击后按钮显示转圈并禁用，避免并发探测；完成后显示「刚刚刷新」或上次刷新时间。
- 只刷新 **Provider 可达性**，不拉取 `/models` 合并新模型，也不对单个模型发真实对话请求，不消耗额度。
- 手动刷新会并行探测所有已配置 Provider；某个 Provider 超时只标记它自己离线，不清空其他结果。
- 原有的 30 秒自动探测仍保留；手动刷新只是提前触发一次。

### 3. 首屏输入框与推荐栏

- 监听输入框焦点、`WindowInsets.ime` 与 `imePadding`。
- 键盘弹出、输入框获得焦点或已有草稿时，首屏推荐问题栏淡出隐藏，避免把输入框挤出屏幕。
- 失焦且草稿为空时推荐栏恢复；小屏和横屏使用 weight 布局，不硬编码高度。
- 输入区同时处理导航栏与 IME 边距，发送按钮不会被系统手势区遮挡。

### 4. 备份、恢复与导出

完整备份格式：

```text
projectdeepseek-backup-YYYY-MM-DD.zip
├── manifest.json        # schemaVersion=1、appVersion、versionCode、exportedAt、counts、include
├── conversations.json   # 会话树：messages、parentId、activeLeafId、editCount
├── usage.jsonl          # 用量记录（仅完整备份）
├── settings.json        # 非敏感设置（仅完整备份，绝不含 API Key）
└── media/               # 图片/视频文件
    └── <uuid>.<ext>
```

- **导出完整备份**：设置 → 数据 →「导出完整备份（ZIP）」，通过 SAF 选择保存位置。
- **单会话导出**：
  - 聊天页右上角菜单 →「导出当前会话 Markdown」或「导出当前会话 ZIP」。
  - 会话长按菜单也提供 Markdown / ZIP 导出。
  - Markdown 只导出当前 active path，包含标题、时间、消息、图片相对路径、联网来源；历史分支会在文件开头注明。
  - 单会话 ZIP 保留全部分支与媒体，但不含设置和用量。
- **导入**：设置 → 数据 →「导入备份（ZIP）」。
  - 默认「合并导入」：保留现有会话；ID 冲突时重新生成 UUID，并重映射消息/媒体引用。
  - 「覆盖导入」：二次确认后清空本机会话，再写入备份；设置与用量按备份内容恢复。
  - API Key 不包含在备份中，导入不会覆盖本机 Key。
- 安全校验：
  - 最多 200MB；单个 zip 条目最多 100MB。
  - 拒绝绝对路径、`..`、盘符冒号等路径穿越条目。
  - 只接受 `schemaVersion <= 1` 的 manifest。
  - 媒体文件名只保留最后一段，并在写入前校验。
- 注意：备份 ZIP **未加密**，包含会话与图片；请存放在可信位置。导入目前显示忙碌状态，不提供百分比进度。

### 5. 分享进入、分享出去与深链

**分享进入**

- 注册 `ACTION_SEND` / `ACTION_SEND_MULTIPLE`：
  - 文本：`text/plain`、`text/*`
  - 图片：`image/*`
  - 文档：`application/pdf`、DOCX
- 其他应用分享内容到 Project Deepseek 后：
  - 文本写入输入框（最多 8000 字）。
  - 图片导入后作为待发送图片（最多 8 张）。
  - PDF/DOCX 等文档在本地解析后作为待发送文档（最多 5 个）。
  - 自动切到聊天页并提示导入了多少内容，确认模型后发送。
- 注册 `ACTION_PROCESS_TEXT`：在浏览器或笔记中选中文字，可通过系统文本菜单「用 Project Deepseek 处理」。

**分享出去**

- 消息长按 →「分享」：
  - 有图片时通过 `FileProvider` 分享图片（单张 `ACTION_SEND`，多张 `ACTION_SEND_MULTIPLE`）。
  - 无图片时分享文本。
- 会话可通过 Markdown / ZIP 导出后交给其他应用。

**深链**

```text
projectdeepseek://chat?prompt=...&provider=...&model=...
```

- `prompt` 最多 8000 字；`provider` / `model` 只用于匹配本机已配置的模型，匹配不到时回退默认模型。
- 示例：

```bash
adb shell am start -a android.intent.action.VIEW \
  -d "projectdeepseek://chat?prompt=hello&provider=deepseek&model=deepseek-flash"
```

### 6. Action 插件（独立 APK + AIDL/Binder）

插件系统不把外部 Dex 加载进主进程。插件是独立 APK，通过显式 Binder 服务调用；宿主只传本次动作需要的文本，不传 API Key、会话列表、设置或其他插件数据。插件崩溃或超时不会拖垮聊天主流程。

工程内提供：

- `plugin-sdk/`：AIDL 协议与 `PluginProtocol` 常量，可打包为 AAR。
- `example-plugin/`：可直接安装的示例插件，演示 4 个动作（统计字数、转大写、反转文本、提取摘要）。

**v1 AIDL 契约**

```aidl
interface IDeepSeekPlugin {
    Bundle handshake();               // 返回 manifest JSON
    Bundle invoke(in Bundle request); // requestId/action/text/settings/locale
    void cancel(String requestId);
}
```

- `handshake()` 返回的 Bundle 使用 `manifest` 键，值为 JSON 字符串。
- `invoke()` 请求 Bundle 键：`requestId`、`action`、`text`、`settings`、`locale`。
- 返回 Bundle 键：`result`（纯文本或 Markdown）或 `error`。
- 宿主超时 **15 秒**，结果上限 **256KB**；握手超时 **5 秒**；超时后尽力调用 `cancel`，不等待插件返回。
- `apiVersion` 当前为 1；`minHostVersion` 必须不大于宿主 versionCode（0.10Beta 为 20）。

**插件清单**

```json
{
  "id": "com.example.translate",
  "name": "翻译",
  "version": "1.0.0",
  "apiVersion": 1,
  "minHostVersion": 20,
  "capabilities": ["action"],
  "actions": [
    {"id": "translate", "name": "翻译", "description": "翻译选中文本"}
  ],
  "settings": []
}
```

v1 只执行 `actions`；`settings` 字段保留，宿主暂不渲染插件设置页。`capabilities` 用于未来扩展，当前只支持 `action`。

**插件 Service 最小清单**

```xml
<service
    android:name=".ExamplePluginService"
    android:exported="true"
    android:permission="com.material.deepseek.permission.PLUGIN">
    <intent-filter>
        <action android:name="com.material.deepseek.plugin.BIND" />
    </intent-filter>
</service>
```

清单由 `handshake()` 返回，v1 不读取 `meta-data` 资源。宿主权限 `com.material.deepseek.permission.PLUGIN` 为 signature 级；第三方插件可以声明该 Service，但宿主会校验 manifest、API 版本与签名，并在设置页标记「签名与宿主不同」。

**编译、安装与启用**

```powershell
cd DeepSeekClient
& "D:\Deepseek Harness\DSH Profiles\tools\gradle-8.11.1\bin\gradle.bat" :example-plugin:assembleRelease
adb install -r example-plugin\build\outputs\apk\release\example-plugin-release.apk
```

1. 安装插件 APK。
2. 打开 App → 设置 → 插件 →「扫描已安装插件」。
3. 打开插件右侧开关。
4. 回到聊天，长按消息 →「插件动作」→ 选择动作。
5. 结果可复制或插入输入框。

启动时宿主会在后台自动扫描一次，避免重启后必须先进入设置页才能使用已启用插件；设置页仍可手动重新扫描。

**安全边界**

- 插件运行在自己的 APK 沙箱，网络/文件权限由插件自己声明。
- 宿主只传当前消息文本，不传 Key、历史、其他插件数据。
- 宿主展示签名验证状态；未验证插件需要用户手动启用。
- 插件如果申请网络权限，可能上传你交给它的文本；只启用信任的插件。
- 不做 DexClassLoader、不做插件热更新；插件升级必须重新安装 APK。
- 不包含官方插件索引、签名下载和 in-app 安装器；当前通过系统安装器侧载。

### 7. 语音输入

- 使用系统 `SpeechRecognizer`（按界面语言选择 `zh-CN` / `en-US`），不保存录音。
- 设备没有 `RecognitionService` 但存在系统语音输入 Activity 时，自动回退到 `ACTION_RECOGNIZE_SPEECH`；两者都没有时才提示缺少语音服务。
- 输入框麦克风按钮：点击开始/停止；实时 partial results 写入草稿，最终结果追加到原草稿。
- 首次使用请求 `RECORD_AUDIO` 权限；拒绝时保留文字输入。
- 设备没有识别引擎时隐藏麦克风按钮，并提示「当前设备缺少语音识别引擎」。
- `ERROR_NO_MATCH`、`ERROR_SPEECH_TIMEOUT`、网络错误、识别器忙等都有独立提示，不阻塞聊天。

### 8. TTS 朗读

- 使用系统 `TextToSpeech`，中文优先；不联网、不保存音频。
- 每条助手消息有「朗读 / 停止」按钮；系统 TTS 不可用时按钮置灰并提示安装中文语音引擎。
- 设置 → 语音朗读（TTS）：
  - 自动朗读新回复（默认关）
  - 语速 0.8–1.5
  - 试听 / 停止
- 朗读前会移除 Markdown 标记、代码块、链接 URL、图片语法；单次最多 6000 字。
- 离开聊天页会停止当前朗读。

### 9. 文档上传与 OCR

支持格式：

- TXT / Markdown / JSON / CSV / LOG / XML / HTML：自动识别 UTF-8（含 BOM）与 GB18030/GBK/Big5。
- PDF：优先用 PDFBox 提取文本层；文本层不足时，用系统 `PdfRenderer` 渲染页面并走 ML Kit 中文 OCR。
- DOCX：解压 `word/document.xml`，提取正文段落。
- 图片（PNG/JPG/JPEG/WebP/BMP）：ML Kit 中文 OCR。
- 通过「文档」入口选择的图片会做 OCR；通过「相册」入口选择的图片仍作为图片附件发给视觉模型。

限制与行为：

- 单文件最大 20MB；每条消息最多 5 个文档；图片附件最多 8 张。
- 提取文本最多保留 80,000 字；超出会截断并提示。
- PDF 默认最多解析 100 页（设置可调 1–1000）；扫描件默认 OCR 前 20 页（可调 1–50）。
- 长文档按约 700 字切块，依据当前问题做关键词匹配，取 Top 6 片段注入 system 上下文，最多约 6000 字。
- 当前分支出现过的文档会参与检索（按 id 去重，最多 8 份）；原文件不会上传，只发送提取文本与文件名。
- 附件卡片显示文件名/页数/大小/OCR 标记；点击可预览提取文本，可随时移除。
- 只上传文档、不输入文字时，会自动使用「请阅读并总结我上传的文档。」作为提示。

已知限制：

- 加密/损坏 PDF 可能无法解析。
- DOCX 只提取正文段落，不保证表格、页眉页脚、脚注完整。
- 扫描件 OCR 质量取决于清晰度、倾斜与版式；低质量图片可能识别失败。
- 中文 OCR 模型随 APK 打包，不依赖 Google Play 服务；APK 因此增大到约 62 MiB。首次 OCR 在低端机上可能较慢。

---

### 10. 多语言（简体中文 / English）

- **入口**：设置 → 外观 →「语言 / Language」。
  - 跟随系统（默认）
  - 简体中文
  - English
- 切换后立即生效，不重启 Activity，也不丢当前会话、模型、草稿或 API Key；选择会写入设置并随完整备份恢复。
- 覆盖范围：聊天输入栏与消息操作、模型选择/刷新状态、设置页、用量与魔粒、关于页、内置浏览器、文档/OCR、插件管理、通知与更新提示。
- 模型/Provider 的 API ID、协议字段、用户输入、模型回复和插件返回文本不翻译；仅翻译界面文案。
- 英文文案较长时输入栏按可用宽度收缩模型 Chip，联网/生成 Chip 固定保留；中文界面不受影响。

---

## 既有能力（0.9.x 延续）

- 多提供商：DeepSeek、智谱 GLM、魔搭 ModelScope、自定义 OpenAI 兼容端点。
- 流式对话、思考过程展示、温度/思考强度、系统提示词。
- 图片理解与 CogView / OpenAI Images 图片生成；聊天输入框直接生图。
- 免费联网搜索（360 首选、百度备用、Bing 兜底），结果去重/相关性过滤并显示来源。
- 用量与额度仪表盘：DeepSeek 余额、GLM 套餐额度、魔搭魔粒、预算环、7 日花费与模型占比。
- 魔搭魔粒每日提醒、一键领取与余额预警（依赖非公开网页登录态，平台改版可能失效）。
- 应用内浏览器：系统 WebView 真实 UA、HTTP/SSL/超时错误页、外部浏览器出口。
- Material You 动态取色、深浅色主题、主题色种子、开屏动画与页面过渡。
- 会话搜索/重命名/删除、消息复制、图片预览、联网来源跳转、应用内检查更新。

0.9.3.1Beta 修复的内置浏览器白屏、`target=_blank` 空白页、HTTP/SSL/超时无出口，以及联网搜索被健康检查阻断、360 移动页重试、搜索缓存等问题，均保留在 0.10Beta 中。

---

## 数据与隐私

- 会话、消息、分支、图片、用量默认只保存在本机应用私有目录。
- API Key 使用 Android Keystore 派生密钥进行 AES 加密后保存；不会写入备份。
- 文档解析、OCR、语音识别与 TTS 均使用本地/系统能力；原文件不上传。
- 聊天请求只发送当前 active path 的消息、系统提示词、当前文档提取文本与联网搜索上下文到用户配置的模型服务商。
- 分享、Markdown/ZIP 导出会把内容交给用户选择的外部应用或位置，请自行确认接收方。
- 插件只接收用户主动交给它的当前消息文本；插件自身的网络行为由其权限与实现决定。

---

## 构建

环境：

- JDK 17
- Android SDK Platform 35 / Build Tools 35.0.0
- Gradle 8.11.1（工程未附带 wrapper，可使用本机 Gradle）
- Kotlin 2.0.21、AGP 8.7.3、Compose BOM 2024.12.01

本仓库使用的构建命令：

```powershell
$env:JAVA_HOME="D:\Java"
$env:ANDROID_HOME="D:\Deepseek Harness\DSH Profiles\android-sdk"
$env:GRADLE_USER_HOME="D:\Deepseek Harness\DSH Profiles\.gradle-home"
cd DeepSeekClient

# 主 APK
& "D:\Deepseek Harness\DSH Profiles\tools\gradle-8.11.1\bin\gradle.bat" :app:assembleRelease

# 示例插件（可选）
& "D:\Deepseek Harness\DSH Profiles\tools\gradle-8.11.1\bin\gradle.bat" :example-plugin:assembleRelease
```

通用环境也可以直接执行：

```bash
gradle :app:assembleRelease
gradle :example-plugin:assembleRelease
```

输出：

- `DeepSeekClient/app/build/outputs/apk/release/app-release.apk`
- `DeepSeekClient/example-plugin/build/outputs/apk/release/example-plugin-release.apk`

签名使用工程根目录的 `keystore.properties` 与 `release.keystore`。请自行保管 keystore 和密码；不要把签名文件提交到公开仓库。

工程结构：

```text
DeepSeekClient/
├── app/                  # 主应用（Compose UI、聊天、设置、文档、备份）
├── plugin-sdk/           # AIDL 插件协议 AAR
├── example-plugin/       # 示例 Action 插件 APK
├── build.gradle.kts
├── settings.gradle.kts
└── keystore.properties   # 本地签名配置
```

---

## 兼容性与升级

- 支持 Android 8.0（API 26）到 Android 15（API 35）。
- 0.9.x → 0.10Beta：同签名可直接覆盖安装；旧会话在首次读取时自动迁移为 `parentId` 树。
- 0.10Beta → 0.9.x 不建议直接降级：旧版本会把分支消息当线性列表读取，可能显示错乱。降级前请保留 0.10Beta 导出的 ZIP。
- 备份 schemaVersion 为 1；后续版本会按版本号做迁移。
- 覆盖导入会清空本机会话，操作前建议先导出完整备份。

---

## 已知限制与后续计划

- 未包含 **Tool 插件 / function calling 循环**，当前只有 Action 插件。
- 未包含 **本地 HTTP 桥接**（127.0.0.1 服务）。
- 未包含官方插件索引、签名下载、in-app 安装器与插件设置 schema 渲染。
- 英文翻译覆盖主要 UI；Provider/API 返回的原始错误、用户内容与插件返回文本保持原文。
- 备份 ZIP 未加密，也没有百分比进度；超大备份导入可能耗时。
- 语音识别与 TTS 依赖系统引擎；部分国产 ROM 或模拟器可能没有中文引擎，此时对应按钮会隐藏或提示。
- 视频生成仍为占位；GLM Coding Plan 未开通时显示「未开通 / 免费模型可用」。
- 联网搜索、魔粒领取依赖第三方网页/非公开接口，平台改版后可能失效。

后续 0.10.x 计划：Tool 插件、插件设置页与官方索引；0.11 评估本地桥接与 Provider 插件。

---

## 版本历史

| 版本 | 主要内容 |
| --- | --- |
| 0.10.0Beta (20) | 中英文运行时切换、语音识别系统 Activity 回退；编辑/分支、模型状态刷新、首屏输入修复、备份/导入/导出、分享/深链、Action 插件、语音/TTS、文档/OCR |
| 0.9.3.1Beta (18) | 内置浏览器白屏/超时/外链出口、联网搜索阻断修复、360 移动页重试与缓存 |
| 0.9.3Beta (17) | 联网搜索结果相关性与多源回退 |
| 0.9.2Beta (16) | 联网搜索解析与 RSS 回退 |
| 0.9.1Beta | 免费联网搜索 |
| 0.9Beta (14) | Material You 视觉重做、用量仪表盘、魔粒每日提醒 |

---

## 免责声明

本项目为个人开发的非官方客户端，不隶属于 DeepSeek、智谱 AI 或魔搭 ModelScope。模型输出、第三方接口、联网搜索结果与插件行为均不代表本项目立场；请自行判断内容并遵守相关服务条款。
