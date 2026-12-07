# ForwarderLite

基于上游 [pppscn/SmsForwarder](https://github.com/pppscn/SmsForwarder) 裁剪定制的**纯短信接收转发 + 强保活** Android 版本，专注备用机收信转发场景。

## 1. 基本信息

- **项目定位**：短信专版（只接收/读取短信并通过网络通道转发，不主动发短信、不做远控与自动化）
- **应用名称**：`ForwarderLite`
- **包名（`applicationId`）**：`ik.loong.forwarder`（保留 `namespace 'cn.ppps.forwarder'` 以减小与上游的差异面）
- **版本基线**：上游 `3.5.0`（`versionCode = 55`，起始分叉提交 `523b29a1`，并已精选合入后续上游修复）

---

## 2. 功能边界

### 2.1 保留的能力
- **短信输入与匹配**：监听短信/彩信/WAP Push（`SmsReceiver` → `SendWorker` → `Rule` → `SendUtils`），支持多卡槽、关键词/正则/多重匹配、自定义转发模板与正则替换。
- **网络发送通道（15 种）**：钉钉群机器人、钉钉企业内机器人、Email、Bark、Webhook、企业微信群机器人、企业微信应用、Server 酱、Telegram、飞书群机器人、飞书企业应用、PushPlus、Gotify、URL Scheme、Socket。
- **日志与辅助**：短信转发日志查看/搜索/删除/重匹配、重复消息过滤、免打扰时段、失败重试/延时/超时、日志导出、多语言切换。
- **强保活体系（核心硬约束，不可误删）**：前台常驻服务（默认文案`服务正在运行中`）、`Cactus` 保活、无声音乐（唤醒间隔可调）、一像素（Android P 及以下）、开机自启（`BootCompletedReceiver`）、忽略电池优化、隐藏最近任务。

### 2.2 已下线的能力
采用“**总开关锁死 + Manifest 裁剪 + UI 隐藏 + 入口拦截**”下线以下功能（暂不批量删除旧类/旧表，便于后续跟进上游）：
- **其他输入源与主动发信**：通话监听转发、APP 通知监听转发、短信指令、`TYPE_SMS`（短信）发送通道。
- **远控与自动化**：HTTP 服务端与 API、远程控制客户端、一键换新机（`CloneFragment`）、FRP 内网穿透、自动任务（`Tasks` / `autoTaskProcess`）、纯客户端模式、纯任务模式。
- **传感器与设备扫描**：蓝牙扫描、GPS 定位、靠近听筒关屏、已安装应用列表加载。
- **默认外连与官方服务**：隐私协议弹窗跳转、XUpdate 自动检查更新/弹窗、友盟统计（`UMengInit`）、在线 Tips JSON 拉取。

---

## 3. 核心改造清单（差异面地图）

### 3.1 配置锁死与启动链路
- `app/src/main/kotlin/cn/ppps/forwarder/utils/SmsOnlyMode.kt`
  - 全局开关 `SmsOnlyMode.isEnabled = true`。
  - `enforceLockedConfig()` 在启动早期强制关闭非短信、非保活相关开关与全部 HTTP API 开关。
  - `enableSms` 仅在首次启动（`!SharedPreference.preference.contains(SP_ENABLE_SMS)`）时默认置为 `true`，不覆盖用户后续手动关闭或拒绝授权后的状态。
- `app/src/main/kotlin/cn/ppps/forwarder/App.kt`
  - `onCreate()` 在 `initLibs()` 后立即调用 `SmsOnlyMode.enforceLockedConfig()`。
  - 阻断 `Frpclib` 加载、`HttpServerService`、`LocationService`、`BatteryReceiver`、`BluetoothReceiver`、`BluetoothScanService`、`NetworkChangeReceiver`、`LockScreenReceiver`、`ProximitySensorScreenHelper`。
  - 移除 `XUpdateInit.init(this)` 与 `UMengInit.init(this)`，完整保留 `WorkManager`、`ForegroundService` 与 `Cactus` 初始化。
- `app/src/main/kotlin/cn/ppps/forwarder/service/ForegroundService.kt`
  - 启动前台通知后，在 `SmsOnlyMode.isEnabled` 下直接 `return`，不再执行通知监听切换、Cron 任务、应用列表加载、Frpc 自启与警报监听。
- `app/src/main/kotlin/cn/ppps/forwarder/workers/SendWorker.kt`
  - 跳过 `autoTaskProcess(...)`，断绝自动任务后台执行。
- `app/src/main/kotlin/cn/ppps/forwarder/utils/sdkinit/XUpdateInit.kt`
  - `init()` 与 `checkUpdate()` 在 `SmsOnlyMode.isEnabled` 下直接 `return`。

### 3.2 Manifest 组件与权限裁剪
- `app/src/main/AndroidManifest.xml`
  - **已移除组件**：`ClientActivity`、`TaskActivity`、`BluetoothScanService`、`HttpServerService`、`LocationService`、`NotificationService`、`BatteryReceiver`、`BluetoothReceiver`、`CallReceiver`、`LockScreenReceiver`、`NetworkChangeReceiver`、`SimStateReceiver`。
  - **保留组件**：`SplashActivity`、`MainActivity`、`ForegroundService`、`BootCompletedReceiver`、`SmsReceiver` 及通用容器/WebView 组件。
  - **已移除冗余敏感权限**：`SEND_SMS`、`QUERY_ALL_PACKAGES`、`GET_INSTALLED_APPS`、定位权限（精细/粗略/后台）、蓝牙权限、通话/通话记录、`WRITE_CONTACTS`、`GET_ACCOUNTS`、通知监听/取消、电池统计、`WRITE_SETTINGS`、`INSTALL_PACKAGES`、`READ_LOGS`、`REBOOT`、`CAMERA` 及相机硬件声明。
  - **保留权限**：短信接收/读取（`RECEIVE_SMS`、`RECEIVE_MMS`、`RECEIVE_WAP_PUSH`、`READ_SMS`）、联系人读取（`READ_CONTACTS`，用于模板 `{{CONTACT_NAME}}` 匹配）、SIM/网络状态、日志导出存储及保活权限。

### 3.3 UI / UX 裁剪与交互约定
- **启动与弹窗**
  - `SplashActivity.kt`：跳过首次启动隐私政策弹窗，直接进入主界面。
  - `GuideTipsDialog.kt`：改为本地固定文案（不联网拉取），隐藏复选框、关闭按钮与“上一条”，禁止点击外部与返回键取消，**必须连续点击“下一步”10 次才可关闭**（刻意保留的使用门槛）。
- **主界面导航**
  - `MainActivity.kt`：彻底移除侧滑抽屉（`SlidingRootNav` / `DrawerAdapter`），仅保留底栏 4 个 Tab（日志 / 规则 / 发送通道 / 设置），**启动默认首屏落在“发送通道”页（`SendersFragment`）**。
  - `LogsFragment` / `RulesFragment` / `SendersFragment` / `SettingsFragment`：标题栏统一 `disableLeftView()`，移除左上角菜单按钮。
- **各页面专版化**
  - `LogsFragment.kt`：隐藏类型切换栏（固定 `sms`），筛选弹窗自动隐藏应用标题与通话类型项。
  - `RulesFragment.kt` & `RulesEditFragment.kt`：隐藏类型切换栏，固定 `ruleType = "sms"`，隐藏非短信匹配条件，发送通道下拉列表过滤掉 `TYPE_SMS`。
  - `SendersFragment.kt`：新增发送通道列表过滤 `SmsFragment`，并按 `SENDER_FRAGMENT_LIST` 原始索引映射 `KEY_SENDER_TYPE`，防止通道类型错位；历史残留 `TYPE_SMS` 记录仅允许删除，禁止复制/编辑。
  - `SendUtils.kt` & `SmsUtils.kt`：兜底拦截 `TYPE_SMS` 发送，确保不会触发发短信逻辑。
  - `SettingsFragment.kt`：标题栏隐藏“一键换新机（`CloneFragment`）”；所有已下线功能采用**直接隐藏且不初始化**（不采用置灰策略）。
  - `CommonUtils.kt`：`createTagButtons()` 在专版模式下仅输出 `SMS_TAG_MAP + COMMON_TAG_MAP`，不展示通话、APP 通知、定位、电量及依赖后台广播的网络 IP 等失效标签。

### 3.4 品牌与标识替换
- `app/build.gradle`、`utils/Constants.kt`、`core/webview/WebViewInterceptDialog.kt`：包名与通知渠道 ID 更新为 `ik.loong.forwarder`。
- `app/src/main/res/values*/strings.xml`：`app_name` 改为 `ForwarderLite`，前台通知默认文案改为 `服务正在运行中`。

---

## 4. 已合入的上游精选提交

在基线 `523b29a1` 之上、顶层自定义 commit 之下，已 `cherry-pick` 合入以下上游修复与优化（均未引入已下线模块的冗余改动）：

| 提交 | 说明 |
| :--- | :--- |
| `efc00271` | 修复多重匹配换行符问题（#717） |
| `bc68853f` | Cactus 无声音乐唤醒间隔可调，更省电（#615） |
| `63953e3c` | 修复规则免打扰日期段与时间段「与」关系（#753） |
| `7fa7089e` | 修复无摄像头设备闪光崩溃（#749） |
| `65507b7c` | 修复英文环境多重匹配正则错误（#721） |
| `d6eb387a` | 修复自定义标签正则含 `=` 解析失败（#770） |
| `4bc72ba6` | 修复 Android 16/17 中文长短信转发失败（#773 / #775） |

---

## 5. 构建与 GitHub Actions 发布（CI/CD）

### 5.1 环境说明
- 当前本地开发机为 `Linux aarch64`，Android SDK 的 `aapt2` 为 `x86_64` 二进制，因此**不在本机执行 APK 编译**，构建与出包统一走 GitHub Actions。

### 5.2 工作流逻辑（`.github/workflows/Release.yml`）
- 仓库内仅保留 `.github/workflows/Release.yml` 单个工作流（已移除 `APK_Build.yml` 与 `Weekly_Build.yml`）。
- **触发方式**：**仅手动触发（`workflow_dispatch`）**，无 `push` / `pull_request` / 定时自动构建。
- **构建类型**：仅构建 `release` 正式签名包（要求仓库已配置 4 个 Secrets：`SIGNING_KEYSTORE_BASE64`、`SIGNING_STORE_PASSWORD`、`SIGNING_KEY_ALIAS`、`SIGNING_KEY_PASSWORD`）。
- **版本号与 GitHub Release 规则**：
  - `versionCode` 固定来自 `versions.gradle`（当前 `55`），`versionName` 由 `app/build.gradle` 按东八区日期自动生成为 `3.5.0.<yyMMdd>`（例如 `3.5.0.261207`）。
  - 编译完成后从 `build/app/outputs/apk/release/output-metadata.json` 读取 `versionName`：
    - **Tag**：`v<versionName>`（强制更新指向当前构建 commit）
    - **Release 标题**：`Release <versionName>`（如 `Release 3.5.0.261207`）
    - **覆盖策略**：**同天多次构建会清理旧附件并覆盖同日 Release；跨天构建会生成新日期 Tag 与新 Release，不覆盖历史版本。**
  - 产物包含 5 个 ABI 包（`armeabi-v7a`、`arm64-v8a`、`x86`、`x86_64`、`universal`）与 `output-metadata.json`。

---

## 6. 后续维护与上游同步准则

1. **保持单一顶层自定义 Commit**：所有自定义改动汇总在最顶层的单个 commit 中。需要从上游同步补丁时，先将需要的新补丁 `cherry-pick` 到基线之上，再把顶层自定义 commit `cherry-pick` 到最顶部，推送使用 `git push --force-with-lease`。
2. **必须守住的红线**：
   - 不可误伤 `Cactus`、前台服务、无声音乐、一像素、开机启动与电池优化等保活机制。
   - 设置页无关项保持“隐藏且不初始化”，不可改为置灰显示。
   - 启动默认首屏保持“发送通道”页；启动 Tips 保持本地固定文案与“连点下一步 10 次关闭”。
   - 同步上游时注意检查 `AndroidManifest.xml`（防敏感权限或已下线组件回流）及 `build.gradle`（防 `setBuildDir` 变更导致 CI 输出路径失效）。
   - `.gitignore` 保留 `*.keystore`、`*.jks`、`/*.zip`，防止本地签名密钥或产物被误提交。
