# 开源许可与第三方署名

本页列出「视频分割·充电岛」合并版 APP 使用或分发的第三方组件，包含来源链接、原作者署名、许可类型与用途；充电岛侧的参考机制与历史资源说明见第三节。

## 一、随 APP 分发的第三方组件

### FFmpeg
- 来源：https://ffmpeg.org/
- 原作者：FFmpeg Team
- 许可：上游 LGPL-2.1-or-later；经 ffmpeg-kit 以 --enable-version3 构建，随包以 LGPL-3.0 分发
- 用途：无损切割（-c copy 流复制）与转封装
- 版本：随 ffmpeg-kit-min 6.0.4 打包（FFmpeg 6.0 系列）

### ffmpeg-kit（dev.ffmpegkit-maintained:ffmpeg-kit-min:6.0.4）
- 来源：https://github.com/ffmpegkit-maintained/ffmpeg （上游 https://github.com/arthenica/ffmpeg-kit ，2025 年归档）
- 出处：Maven Central 上的社区维护接续构建，保持 com.arthenica.ffmpegkit API 不变；本版用于让原生库满足 16 KB 页对齐要求
- 原作者：上游 Tanersener（Arthenica）；维护分支维护者 Jokobee
- 许可：LGPL-3.0
- 用途：FFmpeg 的 Android / JNI 封装与命令执行

### libc++_shared.so
- 来源：https://github.com/llvm/llvm-project （随 Android NDK 分发）
- 原作者：LLVM Project / The Android Open Source Project
- 许可：Apache-2.0 WITH LLVM-exception
- 用途：C++ 标准运行库，ffmpeg-kit 原生库的运行依赖

### smart-exception（com.arthenica:smart-exception-java / -common:0.2.1）
- 来源：https://github.com/tanersener/smart-exception
- 原作者：Tanersener
- 许可：BSD-3-Clause
- 用途：ffmpeg-kit 的传递依赖（内部异常封装）

### AndroidX / Jetpack
- 组件：androidx.core:core-ktx:1.13.1、androidx.recyclerview:recyclerview:1.3.2（v7.1 新增）及其传递依赖（core、annotation、collection、concurrent、interpolator、lifecycle、arch.core、profileinstaller、startup、tracing、versionedparcelable 等）
- 来源：https://developer.android.com/jetpack/androidx
- 原作者：The Android Open Source Project / Google LLC
- 许可：Apache-2.0
- 用途：FileProvider（APK 安装授权）等基础组件；RecyclerView（v7.1 存储分析页列表复用）

### Kotlin 标准库
- 组件：kotlin-stdlib、kotlin-stdlib-common（由 Kotlin Gradle 插件 2.4.21 自动引入），org.jetbrains:annotations
- 来源：https://kotlinlang.org/
- 原作者：JetBrains s.r.o.
- 许可：Apache-2.0
- 用途：Kotlin 运行时

### Shizuku API（dev.rikka.shizuku:api:13.1.5 / dev.rikka.shizuku:provider:13.1.5）
- 来源：https://github.com/RikkaApps/Shizuku-API
- 原作者：Rikka（RikkaApps）
- 许可：MIT（https://github.com/RikkaApps/Shizuku-API/blob/master/LICENSE）
- 用途：以 shell（ADB）身份访问被系统封锁的 /sdcard/Android/data（v5.3 起本地视频预览识别该目录；api 提供服务绑定与授权，provider 提供 ShizukuProvider 跨进程获取服务 Binder 并转发授权弹窗）
- 运行依赖：需设备安装并启动 Shizuku APP（https://shizuku.rikka.app/ ，Apache-2.0）；APP 仅通过其公开 API 绑定自实现的 UserService，Binder 协议为自有实现

### Guava listenablefuture（com.google.guava:listenablefuture:1.0）
- 来源：https://github.com/google/guava
- 原作者：Google LLC
- 许可：Apache-2.0
- 用途：AndroidX 的传递依赖

### Material Icons
- 来源：https://fonts.google.com/icons
- 原作者：Google LLC
- 许可：Apache-2.0
- 用途：8 个界面矢量图标的路径数据，文件与用途对应如下
  - ic_arrow_back.xml —— 返回箭头（实心）
  - ic_pause.xml —— 暂停（按同一造型等价重绘，非逐字复制）
  - ic_play_arrow.xml —— 播放三角
  - ic_skip_next.xml —— 下一段
  - ic_skip_previous.xml —— 上一段（v3.9 新增，与 ic_skip_next 同源镜像）
  - ic_fullscreen.xml —— 进入全屏
  - ic_fullscreen_exit.xml —— 退出全屏
  - ic_video_placeholder.xml —— 缩略图缺失占位（播放三角）
- 说明：上述每个文件头均标注了来源、出处、原作者与许可；其余 35 个矢量图标均为项目自绘、使用圆弧/贝塞尔曲线与自有坐标，不含第三方路径——包括 14 个业务/启动图标（ic_back、ic_changelog、ic_clean、ic_history、ic_limit、ic_logs、ic_theme、ic_update、ic_rename、ic_storage、ic_settings、ic_launcher_background、ic_launcher_foreground、ic_launcher_monochrome）、2 个充电岛图标（ic_charge、ic_stat_transparent）与 12 个启动图标底色别名（ic_alias_bg_h0–h7、ic_alias_bg_p1–p4）；另有 7 个自绘形状/渐变/玻璃 drawable（bg_dialog、bg_gradient、glass_btn、glass_btn_primary、glass_card、glass_card_dark、pill_badge）

### Priv Kit（io.github.priv-kit:priv-core:0.25.1）
- 来源：https://github.com/priv-kit/priv-kit
- 原作者：lisonge（https://github.com/lisonge）
- 许可：Apache-2.0（https://www.apache.org/licenses/LICENSE-2.0）
- 用途：v11.1.0 起「内置 ADB 授权」改由 Priv Kit 驱动，参考 GKD 同款方案：系统无线调试配对码在应用内「无线调试配对」弹窗（分屏/小窗场景）输入，由 Priv Kit 通过 mDNS 发现本机配对端口并完成 SPAKE2/TLS 配对；启动阶段通过 adbd 以 shell（UID 2000）拉起应用自有特权常驻进程（含 `libprivkitstarter.so` 原生启动器）并 Binder 握手，无需安装、启动或依赖 Shizuku APP
- 包含组件：`priv-core`、`priv-adb-crypto`、`priv-shared`、`libprivkitstarter.so`（均来自上述仓库，Apache-2.0）
- 传递依赖：kotlinx-coroutines-android、kotlinx-serialization-core（https://github.com/Kotlin/kotlinx.coroutines 、https://github.com/Kotlin/kotlinx.serialization ，JetBrains s.r.o.，Apache-2.0）
- 界面参考：特权服务页布局与「配对 / 启动分离」交互参考 GKD（https://github.com/gkd-kit/gkd ，lisonge，Apache-2.0）的「特权服务 → ADB」界面，仅借鉴设计与流程，未引用其代码、图标或素材
- 安全边界：仅放行应用内部白名单命令（在特权进程内以 shell UID 2000 执行），不具备 root 权限，不能读取其他 APP 私有数据；密钥存于应用私有目录 `.priv-kit/adbkey`

### HiddenApiBypass（org.lsposed.hiddenapibypass:hiddenapibypass:4.3）
- 来源：https://github.com/LSPosed/HiddenApiBypass
- 引入形式：本地 AAR `app/libs/hiddenapibypass-4.3.aar`（对应 Maven 坐标 org.lsposed.hiddenapibypass:hiddenapibypass:4.3，同源同版本同许可）
- 原作者：LSPosed（https://github.com/LSPosed）
- 许可：Apache-2.0（https://www.apache.org/licenses/LICENSE-2.0）
- 用途：v11.2.4 起在 ADB 无线配对阶段调用 `HiddenApiBypass.setHiddenApiExemptions("L")`，解锁 Android 9+ 隐藏 API 限制，使 Priv Kit 能调用系统 Conscrypt 的 `exportKeyingMaterial` 完成 TLS 配对；不获取任何额外权限


## 二、LGPL-3.0 合规说明

- 本项目未修改 FFmpeg、ffmpeg-kit、smart-exception 的任何源码或二进制，仅通过公开 API 调用
- FFmpeg 以动态库（.so）形式打包，Java/Kotlin 层通过 ffmpeg-kit 的公开 JNI 接口调用；用户可自行替换为重新构建的库，本项目不设置阻止替换的技术措施
- 源码获取：ffmpeg-kit 上游 https://github.com/arthenica/ffmpeg-kit ；本版维护分支 https://github.com/ffmpegkit-maintained/ffmpeg ；FFmpeg https://ffmpeg.org/download.html ；libc++ https://github.com/llvm/llvm-project
- AAR 坐标：dev.ffmpegkit-maintained:ffmpeg-kit-min:6.0.4（Maven Central）；v6.5 及更早为 com.arthenica:ffmpeg-kit-min:6.0-2
- 许可全文：LGPL-3.0 https://www.gnu.org/licenses/lgpl-3.0.html ；LGPL-2.1 https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html ；Apache-2.0 https://www.apache.org/licenses/LICENSE-2.0
- 使用的是 min 变体（不含 -gpl），未启用 --enable-gpl，不包含 GPL 授权的 FFmpeg 组件
- 16 KB 对齐：v6.6 起全部 arm64 原生库的 ELF LOAD 段按 16 KB 对齐（p_align=0x4000），APK 内未压缩 .so 的 ZIP 偏移也对齐到 16 KB 边界，满足 Android 15+ 的 16 KB 页大小要求

## 三、原创内容

- 业务代码（app/src/main/java/com/tools/videosplit/ 下 60 个 Kotlin 文件）、自绘资源（启动图标、渐变与玻璃质感背景、进度条、14 个业务/启动自绘矢量图标与 12 个启动图标底色别名图标）均为本项目原创，不含第三方素材
- 当前 Android 端 drawable 全量清单（43 个 XML + 62 个 PNG）：Material Icons 路径 8 个（见第一节）+ 自绘矢量图标 16 个（含充电岛 ic_charge、ic_stat_transparent）+ 自绘别名图标 12 个 + 自绘形状/渐变/玻璃 7 个 + 充电岛温度图标 62 个 PNG
- 充电岛（ChargeIsland）业务代码（app/src/main/java/com/chargeisland/app/ 下 4 个 Java 文件：ChargeDataStore.java、ChargingService.java、PowerCurveView.java、PowerReceiver.java；ChargeActivity.kt 位于 com/tools/videosplit/ 目录）为本项目原创；**第三方代码/库：无**——JSON 解析（org.json）与网络请求（HttpURLConnection）均为 Android 系统自带组件
- 充电岛自绘资源：62 个电池温度图标（ic_temp_0–60 与 ic_temp_unknown）、pill_badge、bg_dialog、ic_stat_transparent、ic_charge 等，均为项目原创
- 充电岛参考机制署名（仅参考机制/API 用法，未复制其代码）：
  - 小米超级岛开发指南 — https://dev.mi.com/xiaomihyperos/documentation/detail?pId=2131 （充电岛 v1.3 前的超级岛参数接入；v1.3 起已移除厂商私有参数）
  - Android 实时动态（Live Updates）通知 — https://developer.android.com/develop/ui/views/notifications/live-update
  - VideoSplitter（作者同账号项目）应用内更新机制、通知形态、更新日志页结构的机制参考（充电岛 v1.4–v1.6；两项目现已合并为本 APP）
  - androidx NotificationCompat.EXTRA_REQUEST_PROMOTED_ONGOING — 提升请求 extras key 字面值 `android.requestPromotedOngoing` 的协议来源（充电岛 v1.4 起）
- 历史资源说明：充电岛 v1.0–v2.1 的通知/启动图标曾使用 Material Design `flash_on` 闪电路径（Apache-2.0 设计资源）；v2.2 起已全部替换为项目自绘图标，当前代码无该路径残留
- 图标设计稿由项目自带的 design_icons.py 生成预览，该脚本仅用于开发期出图，不随 APK 分发
- 未内置第三方字体文件，界面文字使用系统字体
- 名称与图标未使用任何第三方商标

## 四、项目自身许可

- 业务代码与资源在 AI 辅助下生成，经维护者审阅
- 当前仓库未附带 LICENSE 文件，README 声明为「纯免费，仅供个人使用，不做任何商用」；该表述是使用声明，不是标准开源许可证
- 如需复用、修改或再分发本项目代码，请先与维护者确认许可方式

## 五、其他说明

- Android SDK、Gradle、Kotlin 编译器、Android Gradle Plugin 等仅用于构建，不随 APK 分发
  - Gradle：https://gradle.org/ ，Gradle Inc.，Apache-2.0
  - Kotlin 编译器 / kotlin-gradle-plugin：https://kotlinlang.org/ ，JetBrains s.r.o.，Apache-2.0
  - Android Gradle Plugin / Android SDK Build-Tools：https://developer.android.com/studio ，The Android Open Source Project / Google LLC，Apache-2.0（SDK 使用另受 Android SDK 条款约束）
  - Pillow（仅 design_icons.py 图标预览使用）：https://python-pillow.org/ ，Jeffrey A. Clark 等，MIT-CMU（HPND）
- Apache-2.0 组件的版权与许可声明以本页及 README 的署名区块为准
- 本页内容与仓库 THIRD_PARTY_NOTICES.md 保持一致

## 六、代码原创性核查记录

### 2026-11-22 全量核查

- 核查范围：`app/src/main/java` 全部 18 个 Kotlin 文件、`app/src/main/res` 下 17 个矢量图标与 8 个形状/渐变资源、`AndroidManifest.xml`、`app/build.gradle.kts`、`design_icons.py`
- 核查方法：
  1. 逐文件检索版权头、许可证标识、外部链接、`TODO/StackOverflow` 等复制痕迹
  2. 逐个比对矢量图标 `pathData` 与 Material Icons 路径：7 个命中并已署名，10 个为自绘（圆弧/贝塞尔 + 自有坐标系）
  3. 对照 `releaseRuntimeClasspath` 依赖树核对随包组件，确认与第一节清单一致，无未声明的第三方库
  4. 通读共享工具与自定义控件（Ui、Theme、Dialogs、PlayerActivity 手势与适配、MediaFiles、StatusBarProgress），确认无整段复制或改写自外部项目
- 结论：未发现复制或改编的第三方业务代码；非原创内容仅为**未修改的二进制依赖**与**7 个图标路径数据**，均已在本页与仓库 THIRD_PARTY_NOTICES.md 署名
- 无第三方字体、图片、音频素材随包分发

### 2026-11-25 增量复核（v7.7–v8.1 改动）

- 复核范围：新增 Nav.kt、ClipRename.kt、SplitRecords.kt（Kotlin 文件 18 → 21，约 8100 行）与自绘图标 ic_rename、ic_storage（矢量图标 17 → 19），以及主页改版、统一返回导航等 15 个文件的重构
- 复核方法：检索版权头、许可标识、外部链接与复制痕迹；核对依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + core-ktx）；检查新增图标文件头的原创声明
- 结论：未发现复制或改编的第三方业务代码；新增图标均为项目自绘；ChangelogActivity 新增的在线更新日志拉取地址仅为网络请求目标，不分发第三方代码，无需署名

### 2026-11-27 合并版全版本核查（v1.0–v1.3）

- 核查范围：以 VideoSplitter 8.6（versionCode 78）源码为底座的合并工程——Kotlin 21 个 + 充电岛 Java 9 个、矢量图标 20 个、充电岛资源 65 个（62 个温度图标等）、内置日志（changelog.md / charge_changelog.md）与本署名文件；覆盖「视频分割」v1.0–v8.6 与「充电岛」v1.0–v4.1 的全部版本历史
- 核查方法：
  1. 逐文件检索版权头、许可证标识、外部链接与复制痕迹
  2. 对照依赖树确认合并后随包组件与第一节一致，无新增第三方库（充电岛侧零第三方依赖）
  3. 逐项核对充电岛参考机制（超级岛指南、Live Updates、更新与通知机制参考、promoted extras 协议字面值）与历史资源（flash_on）均已署名
  4. 核对内置双日志与本页版本记录一致
- 结论：未发现未署名的第三方代码/库/素材/参考机制；合并未引入新的第三方分发组件

### 2026-11-30 逐版本增量复核（排期执行 v3.4–v3.6）

- 复核范围：本轮三个发版版本改动到的全部源码——
  - v3.4（P0-1 更新检查取最高版本）：`MainActivity.kt` 的 `checkUpdate()`（遍历 UPDATE_URLS 取 versionCode 最大者）
  - v3.5（P0-3 充电岛死代码清理与会话统计修复）：`ChargeDataStore.java`、`ChargingService.java`、`ChargeActivity.kt`
  - v3.6（P0-4 广播注册清理与开机恢复链路收束）：`AndroidManifest.xml`、`PowerReceiver.java`
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：`MainActivity.kt` 仅用 Android 系统自带 `org.json.JSONObject` 与 JDK `java.net.URL` / `HttpURLConnection`；充电岛三文件仅用 `com.tools.videosplit.R`（自有）、`java.util.ArrayList`（JDK）与 Android SDK API（`BatteryManager` / `Notification` / `BroadcastReceiver` 等）
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹；改动均为自有业务逻辑（多源取最大值、删除不可达分支、新增会话起点字段），无整段复制或改编自外部项目
  4. 按硬约束对 ChargeIsland 相关改动做全版本历史署名检查：参考机制（超级岛指南、Live Updates、promoted extras 字面值）、历史资源（flash_on）、随包组件清单均已在第一/三/五节署名，无遗漏
- v3.6 复核补充：改动仅为 Manifest 静态注册的 action 增删与 `PowerReceiver` 自有分支/注释调整；`PowerReceiver.java` 的 import 收敛为 Android SDK 的 `BroadcastReceiver` / `Context` / `Intent`（移除了未使用的自有 `R` import），无新增依赖、无外部代码片段、无版权头或外部链接。广播行为依据为 Android 平台公开机制（sticky 受保护广播仅动态注册、Direct Boot 阶段凭证加密存储不可用），属平台规则应用而非引用第三方实现。
- 结论：三版均未引入新的第三方代码、库、素材或参考机制，**无未署名项**，无需新增署名条目；本条为逐版本核查留痕。v3.4 已发布 APK 内的署名文件不含本条，自 v3.5 起随包生效，仓库 THIRD_PARTY_NOTICES.md 与 GitHub README 署名栏同步更新

### 2026-11-30 逐版本增量复核（v3.7）

- 复核范围：`GalleryActivity.kt`（新增）、`MainActivity.kt`（二级菜单入口与分类卡文案）、`AndroidManifest.xml`（新增 Activity 注册）
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：`GalleryActivity.kt` 仅用 Android SDK API（`MediaStore` / `ContentResolver.loadThumbnail` / `ImageView` / `LinearLayout` 等平台组件）与自有类（`Ui` / `Nav` / `AppLog` / `PlayerActivity` / `R`）；无任何第三方库引用
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：新增页面为自有业务实现（MediaStore 查询 + 自绘网格卡片），授权引导与「清理原视频」页保持同一自研模式，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v3.7 起随包生效

### 2026-12-02 逐版本增量复核（v9.7）
- 范围：`PlayerActivity.kt`（预览双通道线程/取帧器拆分、取帧器失效自动重建、回退去节流、诊断日志）。
- 复核方法：
  1. 逐文件检索新增 import 与依赖声明：无新增 import，均为既有 Android 系统 API 的调用逻辑调整，非第三方库
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（与 v9.6 一致，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：双通道调度、实例重建、诊断日志均为自有实现，无复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v9.7 起随包生效

### 2026-12-02 逐版本增量复核（v9.6）
- 范围：`PlayerActivity.kt`（拖动预览看门狗兜底、取帧失败自动恢复重试、预览层透明化背景）。
- 复核方法：
  1. 逐文件检索新增 import 与依赖声明：无新增 import，改动均为既有 Android 系统 API 的调用逻辑调整，非第三方库
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（与 v9.5 一致，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：看门狗、失败恢复、代际号逻辑均为自有实现，无复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v9.6 起随包生效

### 2026-12-02 逐版本增量复核（v9.5）
- 范围：`PlayerActivity.kt`（拖动预览改为独立 MediaMetadataRetriever 取帧管线：预览层 ImageView、单线程 Execution、代际号丢弃过期请求、关键帧/精确帧两级取帧、失败回退旧 seek）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：新增 `android.media.MediaMetadataRetriever` 为 Android 系统框架 API，非第三方库，无需署名；无新增 Gradle 依赖
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（与 v9.4 一致，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：取帧调度、代际丢弃、回退逻辑均为自有实现，无复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v9.5 起随包生效

### 2026-12-02 逐版本增量复核（v9.4）
- 范围：`Prefs.kt`（新增 manual_live_notif 布尔偏好）、`ChargingService.java`（ensureStarted/stopManual/手动常驻通知分支）、`ChargeActivity.kt`（实时通知开关按钮与状态刷新）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：无新增第三方依赖，全部为自有类与既有 Android SDK 引用（Prefs 为自有对象，跨包以全限定名引用）
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（与 v9.3 一致，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：开关逻辑、通知构建与 UI 文案均为自有实现，无复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v9.4 起随包生效

### 2026-12-02 逐版本增量复核（v9.3）
- 范围：`ic_launcher_foreground.xml`、`ic_launcher_background.xml`、`ic_launcher_monochrome.xml`（全新「能量切割」图标，纯自绘 Vector 置换）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：图标为纯 VectorDrawable XML 资源置换，无代码改动、无新增 import
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（与 v9.2 一致，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：图形全部为本项目自绘路径数据，无引用外部素材、图标库或设计模板
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v9.3 起随包生效

### 2026-12-02 逐版本增量复核（v9.2）
- 范围：`SplitService.kt`（进度通知标题加「视频分割」前缀；完成通知 BigTextStyle + 子文本提示 + 点击直达分割历史页 `openHistoryIntent`）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：无新增 import（PendingIntent/Intent/BigTextStyle 均为既有 Android SDK 引用；HistoryActivity 为自有类且已在 Manifest 注册）
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1 + recyclerview 1.3.2 + Shizuku api/provider 13.1.5，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：通知文案与跳转调整均为自有实现，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v9.2 起随包生效

### 2026-12-02 逐版本增量复核（v9.1）
- 范围：`Ui.kt`（fontScale 记录与 onResumed 重建检测、TypeScale.sp 缩放辅助、浅色 gray/body/body2 对比度加深）、`PowerCurveView.java`（轴标签对比度与字号跟随系统缩放）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：`Ui.kt` 无新增 import（WeakHashMap/kotlin.math.abs 为既有引用）；`PowerCurveView.java` 无新增 import（Configuration/fontScale 属 Android SDK 既有 API）
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1 + recyclerview 1.3.2 + Shizuku api/provider 13.1.5，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：字号缩放与对比度调整为自有实现（WCAG AA 为公开标准，未复制任何实现代码），无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v9.1 起随包生效

### 2026-12-02 逐版本增量复核（v9.0）
- 范围：`HistoryActivity.kt`（搜索追加日期匹配）、`ChargeHistory.kt`（新增 Stats 数据类与 stats 聚合）、`ChargeHistoryActivity.kt`（新增周期统计卡）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：`ChargeHistory.kt` 无新增 import（sumOf/map/maxOf 为 Kotlin 标准库）；`HistoryActivity.kt` 复用既有 SimpleDateFormat/Date/Locale；`ChargeHistoryActivity.kt` 无新增 import（Ui 主题色/R.drawable 均为既有）
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1 + recyclerview 1.3.2 + Shizuku api/provider 13.1.5，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：日期匹配与统计聚合为自有实现，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v9.0 起随包生效

### 2026-12-02 逐版本增量复核（v8.9）
- 范围：`UpdateManager.kt`（重写为并行探测 + 超时淘汰 + 多源交叉校验 + 诊断结果 FetchResult）、`MainActivity.kt`（checkUpdate 改用 fetchLatestWithDiag 并在弹窗展示源/测速/校验，失败提示可切换网络）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：`UpdateManager.kt` 新增 `java.util.Collections` / `java.util.concurrent.CountDownLatch` / `TimeUnit`，均为 JDK 标准库；`MainActivity.kt` 无新增 import（RichText / UpdateManager 均为自有类）
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1 + recyclerview 1.3.2 + Shizuku api/provider 13.1.5，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：并行探测与交叉校验为自有实现；三个更新源 URL 均为本项目既有 GitHub/jsdelivr 地址，无新增第三方代码或外部素材
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v8.9 起随包生效

### 2026-12-02 逐版本增量复核（v8.8）
- 范围：`ChargeDataStore.java`（新增 `recentAvgWatts` / `estimateEtaByIntegral` 功率积分估算）、`ChargeActivity.kt`（ETA 极慢充定性分支 + 积分校验兜底、仪表满量程滞回平滑 `smoothedRangeW`）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：无新增（梯形积分/滞回/最小二乘均为纯算术，`ArrayList` / `ChargeDataStore` / `BatteryManager` 均为既有 Java 标准库 / 自有类 / Android SDK）
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1 + recyclerview 1.3.2 + Shizuku api/provider 13.1.5，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：积分反推与滞回算法为自有实现，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v8.8 起随包生效

### 2026-12-02 逐版本增量复核（v8.7）
- 范围：`MainActivity.kt`（主页分类数标签文案更正）、`ChargeActivity.kt`（ETA 慢充兜底：新增基于平均功率与估算容量的粗估值分支）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：无新增 `import`（ETA 反推为纯算术，BatteryManager / ChargeDataStore 均为既有 Android SDK / 自有类）
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：反推算法为自有实现，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v8.7 起随包生效

### 2026-12-01 逐版本增量复核（v8.6）
- 范围：`ChargeDataStore.java`（新增 `voltagePoints` 采样、`sampleVoltage` / `estimateFullVoltageMv` / `observedMaxVoltageMv`）、`ChargingService.java`（采样电压、满电持久化）、`Prefs.kt`（满电电压 SP 读写）、`ChargeActivity.kt`（满电电压动态展示）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：无新增 `import`（最小二乘为纯算术，ArrayList / SharedPreferences 均为既有 Android SDK / Java 标准库）
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：预估算法为自有最小二乘实现，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v8.6 起随包生效

### 2026-12-01 逐版本增量复核（v8.5）
- 范围：`ChargingService.java`（第一行标题去掉充放电分级与温度文字，仅保留功率；删除 `tier` 局部变量与 `tempPart`）。
- 复核方法：
  1. 逐文件检索本次变更：全部为删除自有字符串拼接与局部变量，未新增 `import`
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：无新增外部代码、素材或参考机制
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v8.5 起随包生效

### 2026-12-01 逐版本增量复核（v8.4）
- 范围：`ChargingService.java`（移除 v8.2 引入的 RemoteViews 双仪表盘、`drawGaugeBitmap` 离屏绘制与相关 import；功率/温度并入标准标题；新增资格自检日志）、`res/layout/notification_gauge.xml`（删除）。
- 复核方法：
  1. 逐文件检索本次变更：全部为删除自有代码与资源，新增仅 `android.util.Log` 与 `String` 拼接，均为 Android SDK / Java 标准库
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：无新增外部代码、素材或参考机制
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v8.4 起随包生效

### 2026-12-01 逐版本增量复核（v8.3）
- 范围：`ChargeActivity.kt`（删除能量流卡及其 `tvPower` / `powerBarFill` 字段与刷新逻辑，预计行并入能量核心卡）。
- 复核方法：
  1. 逐文件检索本次变更：全部为删除自有布局代码与移动自有 TextView，未新增 `import`
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：无新增外部代码、素材或参考机制
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v8.3 起随包生效

### 2026-12-01 逐版本增量复核（v8.2）
- 范围：`ChargingService.java`（新增 `drawGaugeBitmap` 离屏 Canvas 绘制、`dp` 辅助、buildNotification 叠加 RemoteViews）、`res/layout/notification_gauge.xml`（新增通知仪表盘布局，仅用系统 LinearLayout/ImageView/TextView）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：新增均为 Android SDK（Bitmap / Canvas / LinearGradient / Paint / Path / RectF / Shader / Typeface / RemoteViews / Locale / Gravity），无第三方引用
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：仪表盘绘制为自有 BatteryGaugeView 视觉语言的离屏移植，布局为自绘，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v8.2 起随包生效

### 2026-12-01 逐版本增量复核（v8.1）
- 范围：`BatteryGaugeView.kt`（新增 `lowEndColor` / `fullColor` 端点颜色属性，替换写死的橙红/绿）、`ChargeActivity.kt`（电池状态卡温度条替换为复用仪表控件的 140dp 温度环，20~50℃ 量程 + 中心大字 + 指针）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：无新增 import；温度环复用自有 `BatteryGaugeView`，颜色为 Android SDK 色值，无第三方引用
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：布局与配色均为自有实现，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v8.1 起随包生效

### 2026-12-01 逐版本增量复核（v8.0）
- 范围：`BatteryGaugeView.kt`（`level` 由 Int 改 Float、去掉整数取整；移除 ValueAnimator，改为 onDraw 帧末惯性插值 + `postInvalidateOnAnimation` 自驱动）、`ChargeActivity.kt`（新增 `gaugeRange` / `rangeWindow` 量程自适应、副标题显示满量程）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：`BatteryGaugeView.kt` 移除 `android.animation.ValueAnimator` / `android.view.animation.DecelerateInterpolator`，新增 `kotlin.math.abs`（Kotlin 标准库）；`ChargeActivity.kt` 使用 JDK `java.util.ArrayDeque`，无第三方引用
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：帧插值为通用线性插值写法，量程窗口为自有业务逻辑，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v8.0 起随包生效

### 2026-12-01 逐版本增量复核（v7.9）
- 范围：`BatteryGaugeView.kt`（新增当前值指针 needle 的 Path 绘制与枢轴圆点、ValueAnimator 平滑动画）、`ChargeActivity.kt`（500ms 页面刷新节拍 liveTick / liveBattery、中心大字固定宽度居中）。
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：`BatteryGaugeView.kt` 新增 `android.animation.ValueAnimator`、`android.graphics.Path`、`android.view.animation.DecelerateInterpolator` 与 `kotlin.math`，全部为 Android SDK / Kotlin 标准库；`ChargeActivity.kt` 新增 `android.os.Handler`、`android.os.Looper`，均为 Android SDK 平台类
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：指针为极坐标三角几何的自绘实现，刷新节拍为自有 Handler 定时逻辑，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v7.9 起随包生效

### 2026-12-01 逐版本增量复核（v7.8）
- 范围：BatteryCurveView.java 重命名重写为 PowerCurveView.java（功率曲线，自有代码）；ChargeDataStore.java 增加功率采样序列 powerPoints/powerSnapshot；ChargeActivity.kt 仪表与曲线切换到功率维度；MainActivity.kt 入口副标题文案。
- 结论：全部自有代码修改与新增，无新增第三方 import / 依赖 / 版权头 / 外部链接，无未署名项。

### 2026-12-01 逐版本增量复核（v7.7）
- 范围：PlayerActivity.kt（移除小窗缩略图预览整条管线：previewCard/previewImage/previewTime、thumbCache/thumbWorker/thumbRetriever 及相关方法与 import；定位改为 seek 完成驱动；拖动期间暂停播放松手恢复）。
- 结论：纯删减与自有代码重构，无新增 import / 依赖 / 版权头 / 外部链接，无未署名项。

### 2026-12-01 逐版本增量复核（v7.6）
- 范围：PlayerActivity.kt（移除续播位置恢复逻辑）、Prefs.kt（清理 getResumePosition/saveResumePosition/clearResumePosition 死代码）。
- 结论：纯删减改动，无新增 import / 依赖 / 版权头 / 外部链接，无未署名项。

### 2026-12-01 逐版本增量复核（v7.5）
- 本版改动范围：`ChargeActivity.kt`——实时动态页仪表盘的滚动折叠动画（悬浮 FrameLayout + 中心点插值 + easeInOutCubic 缓动）。
- 逐文件核查：未新增 import（`FrameLayout`/`Gravity` 均为已有引用，`Math.pow` 属 Kotlin/JDK 标准库），未新增第三方依赖、版权头或外部链接，均为自有代码。
- 结论：无未署名项，无需补充署名。

### 2026-12-01 逐版本增量复核（v7.4）
- 本版改动范围：`UpdateService.kt`（更新下载缓存修复）——残留缓存检测清空、`setLength(total)` 截断、段进度与 total 绑定、缓存复用加 meta 版本标记校验。
- 逐文件核查：未新增任何 import（`java.io.RandomAccessFile` 以全限定名调用，属 JDK 平台 API），未新增第三方依赖、版权头或外部链接，均为自有代码。
- 结论：无未署名项，无需补充署名。

### 2026-12-01 逐版本增量复核（v7.3）

- 复核范围：新增 `BatteryGaugeView.kt`（能量核心自绘环形仪表）、重写 `ChargeActivity.kt`（实时动态页全新布局）、`app/build.gradle.kts`（版本号 63→64）、`changelog.md` / `CHANGELOG.md`（新增 v7.3 条目）、`version.json`
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：`BatteryGaugeView.kt` 仅用 Android 平台 Canvas/Paint/RectF/LinearGradient 等 SDK API 与 Kotlin 标准库 `kotlin.math`；`ChargeActivity.kt` 新增 `android.widget.FrameLayout`（Android SDK），**无任何新增第三方库或依赖**
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1 + recyclerview 1.3.2 + Shizuku api/provider 13.1.5，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：环形仪表为本项目自绘 Canvas 实现（参照通用仪表盘绘制思路自行编写，无复制代码片段）；布局与图表改动均为自有业务逻辑
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕

### 2026-12-01 逐版本增量复核（v7.2）

- 复核范围：`GalleryActivity.kt`（移除预览页「Android/data 文件夹」「Shizuku」两个按钮及其专用 UI 代码）、`app/build.gradle.kts`（版本号 62→63）、`changelog.md` / `CHANGELOG.md`（新增 v7.2 条目）、`version.json`
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：本版为纯删减改动，`GalleryActivity.kt` 移除 `DocumentsContract` / `Gravity` / `Toast` / `PackageManager` / `rikka.shizuku.Shizuku` 等 import 及相关字段/方法，**无任何新增 import 或依赖**；底层 `SafVideos.scan` / `ShizukuVideos.scan` 静默合并逻辑保留
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1 + recyclerview 1.3.2 + Shizuku api/provider 13.1.5，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：删减内容为自有 UI 代码，无新增外部代码片段
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕

### 2026-12-01 逐版本增量复核（v7.1）

- 复核范围：新增 `RichText.kt`、`ThumbCache.kt`、`Prefs.kt`、`ChargeHistory.kt`、`IntegrityActivity.kt`、`ChargeHistoryActivity.kt`、`UpdateManager.kt`；改动 `ChargingService.java`、`ChargeDataStore.java`、`MainActivity.kt`、`PlayerActivity.kt`、`HistoryActivity.kt`、`GalleryActivity.kt`、`StorageActivity.kt`、`ChargeActivity.kt`、`SplitService.kt`、`Dialogs.kt`、`Ui.kt`、`App.kt`、`Theme.kt`、`StatusBarProgress.kt`、`AndroidManifest.xml`、`file_paths.xml`、`proguard-rules.pro`、`keep.xml`、`build.gradle.kts`
- 复核方法：
  1. 新增依赖 androidx.recyclerview:recyclerview:1.3.2（Apache-2.0，AndroidX/Jetpack），**已在第一节 AndroidX 条目补充署名**；其余均为平台 API（BatteryManager/BATTERY_PROPERTY_CHARGE_COUNTER、MessageDigest、FileProvider、RecyclerView）与自有代码
  2. 逐文件检索新增 import：android.os.BatteryManager、java.security.MessageDigest、androidx.recyclerview.widget.* 等平台与已署名库 API，无其他第三方引入
  3. 检索版权头、许可证标识、外部链接与复制痕迹：富文本渲染从自有 ChangelogActivity 抽取共享、缩略图缓存与历史持久化为自有实现、充电历史/Binder 统计为自有逻辑；无整段复制或改编自外部项目
- 结论：新增第三方库已署名，**无未署名项**；本条为逐版本核查留痕

### 2026-12-01 逐版本增量复核（v5.3）

- 复核范围：新增 `VideoAccessService.kt`（手写 Binder 协议 + shell 身份扫描服务）、`ShizukuVideoProvider.kt`（本地 content:// 代理）、`ShizukuVideos.kt`（状态机与绑定门面）；改动 `GalleryActivity.kt`（Shizuku 状态芯片与扫描合并）、`AndroidManifest.xml`（ShizukuProvider / 本地代理 Provider / queries / API_V23 权限）、`app/build.gradle.kts`（新增 Shizuku API 依赖）
- 复核方法：
  1. 新增依赖 dev.rikka.shizuku:api / provider 13.1.5（Maven Central，经阿里云镜像拉取），MIT 许可，本次为新增第三方库，**已在第一节同步署名**
  2. 逐文件检索新增 import：android.os.Binder / android.content.ContentProvider / rikka.shizuku.Shizuku 等平台与已署名库 API，无其他第三方引入
  3. 检索版权头、外部链接与复制痕迹：Binder 事务码约定（destroy=16777114）来自 Shizuku-API 官方 demo 的公开文档约定，未复制任何代码；扫描/删除/代理逻辑均为自有实现；另因构建路径含中文字符导致 AGP AidlCompile 必然失败，改用手写 Binder 协议，未引入临时脚本
- 结论：新增第三方库已署名，**无未署名项**；本条为逐版本核查留痕

### 2026-12-01 逐版本增量复核（v5.2）

- 复核范围：`GalleryActivity.kt`（新增 Android/data 目录授权入口、扫描合并、缩略图检索器兜底）、新增 `SafVideos.kt`（SAF 授权目录扫描工具）
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：仅新增 `android.provider.DocumentsContract`、`android.media.MediaMetadataRetriever` 等平台 API，无第三方库；`app/build.gradle.kts` 依赖无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  2. 核对版权头、许可证标识、外部链接与复制痕迹：SAF 扫描为自有实现（广度遍历 + 扩展名/MIME 判定 + 列降级重试），无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕

### 2026-12-01 逐版本增量复核（v5.1）

- 复核范围：`MainActivity.kt`（onDestroy 收束 ui/worker/thumbWorker，分割进行中对 worker 用 shutdown 温和关闭）、`StorageActivity.kt`（新增 onDestroy 收束 worker/ui）
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：无新增 import，复用既有 `ExecutorService.shutdown/shutdownNow` 与 `Handler.removeCallbacksAndMessages` 平台 API
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：线程池收束为自有生命周期管理（按分割状态选 shutdown/shutdownNow），无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v5.1 起随包生效

### 2026-12-01 逐版本增量复核（v5.0）

- 复核范围：`ChargeDataStore.java`（新增 powerTier 分级）、`ChargingService.java`（通知功率行加分级）、`ChargeActivity.kt`（页面功率格加分级）、`PlayerActivity.kt`（本地视频删除按钮 + content URI 删除流程）、`MediaFiles.kt`（新增 deleteUri / sizeOfUri / sizeOf）、`GalleryActivity.kt`（from_gallery 标记 + 返回重扫）
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：`MediaFiles.kt` 新增 `android.net.Uri` 为 Android SDK 平台 API；其余无新增 import，删除流程复用既有 `MediaStore.createDeleteRequest` / `ContentResolver.delete` 平台能力
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：功率分级与 content URI 删除均为自有实现（阈值分级 + MediaStore 删除 + 系统确认兜底），无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v5.0 起随包生效

### 2026-11-30 逐版本增量复核（v4.9）

- 复核范围：`MainActivity.kt`（P1-5 分割前空间检查：showEstimateDialog 空间分级——严重不足拦截、轻微不足红色二次确认）
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：无新增 `import`，复用既有 `android.os.StatFs` / `fmtSize` / `glassDialog(dangerPrimary)` 平台与自有能力
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：空间分级为自有业务逻辑（StatFs 可用空间对比 + 阈值分级 + 弹窗配置），无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v4.9 起随包生效

### 2026-11-30 逐版本增量复核（v4.8）

- 复核范围：`MainActivity.kt`（P1-4 暂停按钮文案澄清：新增 PAUSE_LABEL/RESUME_LABEL/PAUSED_HINT 常量，统一 5 处按钮文案 + 2 处状态文案；暂停按钮布局权重与内边距调整）
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：无新增 `import`，仅新增字符串常量与既有 `Button` / `LinearLayout.LayoutParams` 属性调整
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：改动为自有文案与布局调整，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v4.8 起随包生效

### 2026-11-30 逐版本增量复核（v4.7）

- 复核范围：`Nav.kt`（重写返回语义：新增 back()，bindSecondary 默认走逐级返回）、`Ui.kt`（topBar 默认返回改 Nav.back）、`LogActivity.kt` / `ChargeActivity.kt` / `PlayerActivity.kt`（页面内返回按钮统一走 Nav.back）
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：无新增 `import`；改用的 `Activity.isTaskRoot` / `finish()` / `OnBackInvokedCallback` 均为 Android SDK 平台 API
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：统一返回为自有导航策略调整（按任务栈深度决定出栈或兜底），无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v4.7 起随包生效

### 2026-11-30 逐版本增量复核（v4.6）

- 复核范围：`UpdateService.kt`（P1-3 镜像失败黑名单 + 冷却期自动恢复 + 并行探测）
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：无新增 `import`；新增逻辑使用 Android SDK `Context.getSharedPreferences` 与 JDK 标准库 `URL` / `Thread` / `java.util.Collections.synchronizedMap`，均为平台自带能力
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：黑名单与并行探测为自有实现（失败时间戳持久化 + 30 分钟冷却 + 多线程 Range 测速排序），无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v4.6 起随包生效

### 2026-11-30 逐版本增量复核（v4.5）

- 复核范围：`MainActivity.kt`（固定顶栏滚动背景由 0xF2 渐变改为出现即不透明 `Ui.pageBg`）
- 复核方法：
  1. 检索新增 `import` 与依赖声明：无新增，仅调整既有 `GradientDrawable` 背景色计算
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：改动为自有背景策略调整（透明 → 实底），无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v4.5 起随包生效

### 2026-11-30 逐版本增量复核（v4.4）

- 复核范围：`MainActivity.kt`（删除首页底部版本信息卡 footerCard 及其版本文案）
- 复核方法：
  1. 检索新增 `import` 与依赖声明：纯删除性改动，无新增 `import`；`versionName()` 仍被顶栏标题使用，函数保留
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：均为自有代码删除，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v4.4 起随包生效

### 2026-11-30 逐版本增量复核（v4.3）

- 复核范围：`ChargeActivity.kt`（移除齿轮入口、设置弹窗 `openSettingsDialog`、状态/提示成员 `tvPromoted`/`tvHint` 及其刷新函数 `updatePromotedUi`/`updateHintState`、系统实时动态跳转 `openPromotedSettings`）
- 复核方法：
  1. 检索新增 `import` 与依赖声明：纯删除性改动，无新增 `import`；`ic_settings` 资源仍被主界面齿轮使用，保留
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：均为自有代码删除，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v4.3 起随包生效

### 2026-11-30 逐版本增量复核（v4.2）

- 复核范围：`MainActivity.kt`（首页分类卡移除「关于与更新」、齿轮菜单更名「设置」并合并更新入口）、`ChargeActivity.kt`（过时注释同步）
- 复核方法：
  1. 检索新增 `import` 与依赖声明：无新增；复用的 ic_update / ic_changelog / ic_logs 图标均已存在，其中 Material Icons 来源项已在本文件第一节登记
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：改动为自有导航结构调整（入口迁移与菜单合并），无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v4.2 起随包生效

### 2026-11-30 逐版本增量复核（v4.1）

- 复核范围：`PlayerActivity.kt`（返回键处理：else 分支由交回 `Nav.backToRoot` 改为 `finish()` 出栈）
- 复核方法：
  1. 检索新增 `import` 与依赖声明：无新增，仅复用既有 `Nav.bindSecondary` 与 Activity 自身 `finish()`
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：改动为自有导航策略调整（三级页面逐级返回），无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v4.1 起随包生效

### 2026-11-30 逐版本增量复核（v4.0）

- 复核范围：`UpdateService.kt`（UpdateState 新增 `friendlyError` 中文映射 + 失败 catch 留日志）、`MainActivity.kt`（下载失败重试弹窗、检查更新失败提示中文化）
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：两文件均无新增 `import`，异常类型（SocketTimeoutException / UnknownHostException / ConnectException / SSLException / EOFException）均为 JDK 标准库，无第三方引用
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：错误映射为自有文案，重试弹窗复用既有 `glassDialog` 与 `downloadUpdate` 自有流程，无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v4.0 起随包生效

### 2026-11-30 逐版本增量复核（v3.9）

- 复核范围：`res/drawable/ic_skip_previous.xml`（新增图标）、`PlayerActivity.kt`（「上一段」按钮与 playPrev）、`MainActivity.kt`（P1-1 分割失败重试入口）
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：`PlayerActivity.kt` / `MainActivity.kt` 均无新增 `import`，仅复用 Android SDK 组件与自有类；新图标 `ic_skip_previous.xml` 的 `pathData` 取自 Google Material Icons（skip_previous），与既有 `ic_skip_next` 同源同许可，已在第一节 Material Icons 清单登记并标注文件头来源
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：播放器上一段按钮为既有 next 机制的镜像扩展；分割失败重试为自有业务逻辑（失败收集 + 结果区按钮复用现有分割流程），无整段复制或改编自外部项目
- 结论：仅新增一枚同源署名图标，未引入新的第三方代码、库、素材或参考机制；除上述图标登记外**无未署名项**；本条为逐版本核查留痕，自 v3.9 起随包生效

### 2026-11-30 逐版本增量复核（v3.8）

- 复核范围：`GalleryActivity.kt`（点击改传完整列表 + 逐段标题）、`PlayerActivity.kt`（新增可选 `titles` extra 与标题逐段刷新）
- 复核方法：
  1. 逐文件检索新增 `import` 与依赖声明：两文件均无新增 `import`，仅复用 Android SDK 组件（`VideoView` / `ImageView` / `Intent` 等）与自有类（`Ui` / `Nav` / `AppLog` / `R`）
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（仍为 ffmpeg-kit-min 6.0.4 + androidx.core:core-ktx:1.13.1）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：连续播放为既有自有机制的入参扩展（列表 + 起始序号 + 逐段标题），无整段复制或改编自外部项目
- 结论：未引入新的第三方代码、库、素材或参考机制，**无未署名项**；本条为逐版本核查留痕，自 v3.8 起随包生效

### 2026-12-02 逐版本增量复核（v9.8）
- 范围：`PlayerActivity.kt`（新增小米相册式胶片条预解码缓存：全片关键帧网格预生成、就近扩散、零延迟上屏、厘秒时间码）。
- 复核方法：
  1. 逐文件检索新增 import 与依赖声明：仅新增 `java.util.concurrent.Executors`、`java.util.concurrent.atomic.AtomicInteger/AtomicReferenceArray`（JDK 标准库）与既有 Android SDK API（`MediaMetadataRetriever` / `Bitmap` / `ImageView`），无任何第三方库
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（与 v9.7 一致，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：胶片条缓存、扩散生成顺序、RGB_565 存储与缓存回退调度均为自有实现，未复制或改编任何外部代码
  4. 参考机制说明：本版拖动预览的手感设计参考了小米相册（com.miui.gallery）「常驻解码会话取帧无冷启动」的机制思路（经对本方提供的安装包做静态拆解确认），仅借鉴机制理念，未使用其任何代码、库或二进制组件，不构成随包分发，特此留痕
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v9.8 起随包生效

### 2026-12-02 逐版本增量复核（v9.9）
- 范围：`PlayerActivity.kt`（胶片条预解码早启：打开瞬间直读元数据启动构建；粗到细两遍生成顺序；拖动需求插队重锚；早启与 prepared 兜底并发的取帧器防泄漏）。
- 复核方法：
  1. 逐文件检索新增 import 与依赖声明：无新增 import，仅既有 Android SDK API（`MediaMetadataRetriever.METADATA_KEY_*`）与 JDK 标准库调用，无任何第三方库
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（与 v9.8 一致，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：早启管线、两遍顺序、需求插队重锚均为自有实现，未复制或改编任何外部代码；机制思路仍为 v9.8 已留痕的小米相册参考（仅理念，无代码/组件）
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v9.9 起随包生效

### 2026-12-02 逐版本增量复核（v1.0.0）
- 范围：`PlayerActivity.kt`（HDR 预览亮度补偿：MediaExtractor 读取 KEY_COLOR_TRANSFER/KEY_PROFILE/KEY_COLOR_STANDARD 判定 HLG/PQ，生成线性光曝光 LUT，胶片条与实时取帧通道生产侧统一应用）。
- 复核方法：
  1. 逐文件检索新增 import 与依赖声明：新增 `android.media.MediaExtractor` / `android.media.MediaFormat` / `android.media.MediaCodecInfo`，均为 Android 系统 API，无任何第三方库
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（与 v9.9 一致，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：HDR 检测、LUT 构建、像素级曝光补偿均为自有实现，未复制或改编任何外部代码；机制参考仍为 v9.8 已留痕的小米相册理念（无代码）
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.0.0 起随包生效

### 2026-12-02 逐版本增量复核（v1.0.1）
- 范围：新增 `RearScreenActivity.kt`（背屏充电面板 UI 与数据刷新）、`RearScreen.kt`（背屏显示器发现 + Shizuku 投放/抢回门面）；`VideoAccessService.kt` 新增 `exec()` 事务（shell 身份执行 am/input 命令）；`ChargingService.java` 插电/拔电投放钩子；`ChargeActivity.kt` 背屏开关；`Prefs.kt` 背屏偏好；`AndroidManifest.xml` 背屏准入 meta-data 与 Activity 声明。
- 复核方法：
  1. 逐文件检索新增 import 与依赖声明：仅新增 android.hardware.display / android.content / android.os 等系统 API 与 `rikka.shizuku`（既有已署名依赖）的既有调用面扩展，无任何新增第三方库
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（与 v1.0.0 一致，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：面板绘制、显示器发现、投放与抢回策略均为自有实现；未复制任何外部代码
  4. 机制说明：小米背屏准入 `miui.rear.policy` 与 `am start --display` 投放、`pm/input` 系统命令用法属 Android/小米系统公开机制的应用（经本机实机验证），参考社区公开结论（MRSS 背屏投屏原理），未使用其代码或二进制
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.0.1 起随包生效

### 2026-12-02 逐版本增量复核（v1.0.2）
- 范围：`RearScreenActivity.kt` 按设计稿重构（顶部状态+电量、紫色功率+自绘功率曲线 SparklineView、三列数据栅格、3 秒均值短窗口算法、占位单元格）。
- 复核方法：
  1. 逐文件检索新增 import 与依赖声明：仅 Android SDK 绘图/控件 API（Canvas/Path/Paint/LinearLayout/TextView），无新增第三方库
  2. 核对 `app/build.gradle.kts` 依赖声明无新增（与 v1.0.1 一致，均已署名）
  3. 检索版权头、许可证标识、外部链接与复制痕迹：布局与自绘曲线均为自有实现，未复制外部代码
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.0.2 起随包生效

### 2026-12-02 逐版本增量复核（v1.0.3）
- 范围：`RearScreenActivity.kt` 背屏面板布局自适应（数据栅格改为三行等权撑满剩余高度、字号放大）；`ChargingService.java` 背屏模式改发极简前台通知（不上岛、不引导）。
- 复核方法：检索 import 与依赖声明无变化（仍为既有 Android SDK 与 rikka.shizuku 调用面）；检索版权头/外部链接无新增；改动均为自有布局与通知分支逻辑。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.0.3 起随包生效

### 2026-12-02 逐版本增量复核（v1.0.4）
- 范围：`RearScreenActivity.kt` 视觉改版（移除功率曲线、字号放大、左侧摄像头区电量环 BatteryRingView、窗口放开挖孔区绘制）。
- 复核方法：检索 import 与依赖声明无变化（仅 Android SDK 绘图/窗口 API）；检索版权头与外部链接无新增；电量环为自绘 Path/PathMeasure 实现，未复制外部代码。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.0.4 起随包生效

### 2026-12-02 逐版本增量复核（v1.0.5）
- 范围：背屏常驻改造——`RearScreenActivity.kt`（常亮/自采样/会话落盘/锁定横屏/防抖抢回）、`RearScreen.kt`（8 秒心跳、wakeNow）、`ChargingService.java`（背屏模式不启动通知与前台服务、充电判定改为供电来源）、`PowerReceiver.java` 与 `App.kt`（开机/插拔/启动三链路直接投放面板）。
- 复核方法：检索 import 与依赖声明无变化；检索版权头与外部链接无新增；改动均为自有逻辑（面板自采样、会话落盘复用既有 ChargeDataStore/ChargeHistory，无外部代码）。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.0.5 起随包生效

### 2026-12-02 逐版本增量复核（v1.0.6）
- 范围：`ChargeActivity.kt`（移除两个开关及其逻辑）、`RearScreenActivity.kt`（未充电显示放电功率、预计充满/耗尽动态切换、放电采样与剩余电荷量兜底）。
- 复核方法：检索 import 与依赖声明无变化（移除代码后仍可编译，无残留引用）；检索版权头与外部链接无新增；估算算法复用既有 ChargeDataStore.dischargeRate 与 BatteryManager 电荷量属性，均为自有实现。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.0.6 起随包生效

### 2026-12-02 逐版本增量复核（v1.0.7）
- 范围：`RearScreenActivity.kt`（功率采样改为充放电都执行、耗尽时间紧凑格式与列宽调整）。
- 复核方法：检索 import 与依赖声明无变化；检索版权头与外部链接无新增；改动为自有采样调用位置与字符串格式调整。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.0.7 起随包生效

### 2026-12-02 逐版本增量复核（v1.0.8）
- 范围：`RearScreenActivity.kt`（锁屏之上显示 setShowWhenLocked/setTurnScreenOn、PARTIAL_WAKE_LOCK 唤醒锁、onPause 失焦抢回去除充电门控）。
- 复核方法：检索 import 与依赖声明无变化（仅使用 Android SDK 的 Activity/PowerManager API）；检索版权头与外部链接无新增；改动均为自有保活逻辑。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.0.8 起随包生效

### 2026-12-02 逐版本增量复核（v1.0.9）
- 范围：新增 `RearScreenWatchdogReceiver.kt`（Alarm 兜底广播）；`RearScreen.kt`（进程级看门狗 HandlerThread + 长效 PARTIAL_WAKE_LOCK、forceShow 强制重投、AlarmManager 调度）；`RearScreenActivity.kt`（sVisible 可见性标志、生命周期维护）；`App.kt`（进程启动初始化看门狗）；`AndroidManifest.xml`（注册看门狗 Receiver）。
- 复核方法：检索 import 与依赖声明无变化（仅 Android SDK 的 AlarmManager/PendingIntent/HandlerThread/PowerManager API）；检索版权头与外部链接无新增；force-stop 压制 subscreencenter 为自有 shell 保活逻辑，未引入第三方代码。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.0.9 起随包生效

### 2026-12-03 逐版本增量复核（v1.1.0）
- 范围：`ChargeDataStore.java`（放电观测会话字段、start/endDischargeSession、recentAvgWatts、estimateDrainMinutes 稳定估算）；`RearScreenActivity.kt`（「已充时长/记录时间」动态格、统一估算调用）；`ChargeActivity.kt`（主界面耗尽估算统一）。
- 复核方法：检索 import 与依赖声明无新增（仅 Android SDK BatteryManager API）；检索版权头与外部链接无新增；估算算法为自有实现，未引入第三方代码/库/素材。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.1.0 起随包生效

### 2026-12-03 逐版本增量复核（v1.1.1）
- 范围：`RearScreenActivity.kt`、`ChargeActivity.kt`（补回 sampleVoltage 电压采样与满电时 Prefs.setFullVoltageMv 持久化，取更高值更新）。
- 复核方法：检索 import 与依赖声明无新增（仅复用已有 ChargeDataStore.sampleVoltage / Prefs.setFullVoltageMv 自有实现）；检索版权头与外部链接无新增。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.1.1 起随包生效

### 2026-12-03 逐版本增量复核（v1.1.2）
- 范围：`RearScreenActivity.kt` / `ChargeActivity.kt`（满电判定加 plugged 前提）；`RearScreen.kt`（动态注册 SCREEN_OFF/USER_PRESENT 接收器、forceShowInternal 支持绕过节流、锁屏场景双重 force-stop + 投放）。
- 复核方法：检索 import 与依赖声明——新增 android.content.BroadcastReceiver / IntentFilter，均为 Android SDK；SCREEN_OFF 动态注册为系统标准机制；force-stop subscreencenter 为自有 shell 保活逻辑。版权头与外部链接无新增。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.1.2 起随包生效

### 2026-12-03 逐版本增量复核（v1.1.3）
- 范围：`RearScreen.kt`（setExactAndAllowWhileIdle 精确 Alarm、Shizuku shell 加 Doze 白名单 cmd/dumpsys deviceidle whitelist）；`RearScreenWatchdogReceiver.kt`（每次触发重新注册 Alarm 形成唤醒链、仅在需重投时重置 Shizuku binder）；`ShizukuVideos.kt`（新增 resetService 强制重连）。
- 复核方法：检索 import 与依赖声明无新增第三方（仅 Android SDK AlarmManager）；deviceidle whitelist 为 Shizuku shell 执行的系统命令，非第三方库；版权头与外部链接无新增。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.1.3 起随包生效

### 2026-12-03 逐版本增量复核（v1.1.4）
- 范围：`ChargeActivity.kt`（整页写死背屏深色板：黑底/紫功率/绿电量/灰标签白数值，新增 darkTopBar 深色顶栏，状态胶囊/卡片/对话框深色化）；`PowerCurveView.java`（night 字段去 final，新增 setForceNight 强制夜间渲染）。
- 复核方法：检索 import 与依赖声明无新增（仅 Android SDK View/Graphics API 与既有自有控件）；颜色均为自有色板常量，未引入第三方代码/库/素材；版权头与外部链接无新增。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.1.4 起随包生效

### 2026-12-03 逐版本增量复核（v1.1.5）
- 范围：新增 `RearGuardService.kt`（背屏保活前台服务，最低优先级静默通知）；`RearScreen.kt`/`RearScreenActivity.kt`/`RearScreenWatchdogReceiver.kt`/`App.kt`/`AndroidManifest.xml` 调整为拉起该服务并改用前台服务豁免下的 startActivity 抢回面板。
- 复核方法：检索新增 import 仅为 Android SDK 标准类（android.app.Notification*/Service、android.content.*、android.os.*），无第三方依赖声明、版权头或外部链接；静默通知使用项目自有透明图标 `ic_stat_transparent.xml`（既有资源），未引入第三方素材。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕，自 v1.1.5 起随包生效

### 2026-12-03 逐版本增量复核（v1.1.6）
- 范围：仅修改 `RearScreenActivity.kt`（onWindowFocusChanged/ensureVisible 以窗口可见性替代焦点判定，新增 panelWindowShown 私有方法，引用 android.view.View 常量）。
- 复核方法：检索新增引用均为 Android SDK 标准类，无新增依赖声明、版权头或外部链接。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-04 逐版本增量复核（v1.1.7）
- 范围：P1 色彩收口（纯设计 token 改动）——`Ui.kt` 默认主题色板与新增 info/videoAccent 状态色 token、`Theme.kt` 预设文案、`MainActivity.kt` 主题色板默认预览圆点、`ChargeActivity.kt`/`RearScreenActivity.kt` 功率高亮与晕染描边、`bg_gradient.xml`（day/night）与 `glass_btn_primary.xml`（day/night）资源色值。
- 复核方法：检索全部改动仅涉及 Android SDK 标准类与项目自有资源（GradientDrawable/ColorStateList 等），无新增 import 依赖库、无版权头、无外部链接、无字体/图标素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-04 逐版本增量复核（v1.1.8）
- 范围：P2 层级压缩——`MainActivity.kt` 首页两张入口卡改名（片段库/能量中枢）与设置菜单移除充电历史条目；`ChargeActivity.kt` 页面升级为能量中枢（顶栏文案）并新增背屏投放开关行与充电历史入口行，调用 RearScreen.forceShow/hide/ensureWatchdog、RearGuardService.ensureStarted、Prefs.setRearScreenEnabled（均为项目内既有 API）。
- 复核方法：检索全部改动仅涉及 Android SDK 标准类与项目内自有类/资源，无新增 import 依赖库、无版权头、无外部链接、无第三方素材。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-04 逐版本增量复核（v1.1.9）
- 范围：P3 图标与动效——\`Ui.kt\` 新增 tabularNums 助手与 staggerIn 时长 300→200；\`RearScreenActivity.kt\`/\`ChargeActivity.kt\` 动态数值 TextView 启用 tnum；\`MainActivity.kt\` 四处面板切换动效 220~260→200；\`PlayerActivity.kt\` 暂停指示淡出 450→200；另修正双份 CHANGELOG 中 v1.1.4/v1.1.7/v1.1.8 条目标签为规范集（优化/新增/调整）。
- 复核方法：检索全部改动仅涉及 Android SDK 标准 API（TextView.fontFeatureSettings、View.animate）与项目内自有代码，无新增依赖库、无版权头、无外部链接、无第三方素材；自适应图标 monochrome 已于 v9.3 存在，本版无图标资源改动。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-04 逐版本增量复核（v1.2.0）
- 范围：\`UpdateManager.kt\` notes 字段注释与换行归一化（replace \r\n→\n）；双份 CHANGELOG 修正近期条目标签；version.json notes 改为规范标签条目。纯 Kotlin 标准字符串处理，无新资源与依赖。
- 复核方法：检索改动仅涉及 Kotlin 标准库与项目内既有类，无新增 import 依赖库、无版权头、无外部链接、无第三方素材。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-04 逐版本增量复核（v1.2.1）
- 范围：新增 ChargeTrendView.kt（纯 Canvas 自绘趋势图，调用 Android SDK Canvas/Paint/LinearGradient 与项目内 Ui/ChargeHistory token）、ChargeHistoryActivity.kt 插入趋势卡。
- 复核方法：检索新增 import 均为 Android SDK 标准类与项目内自有类，无第三方图表库、字体或素材引入、无版权头与外部链接。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-04 逐版本增量复核（v1.2.2）
- 范围：IntegrityActivity.kt（顶栏新增「重新校验」胶囊按钮 + generation 防旧结果覆盖 + 三段状态汇总卡 + 异常优先排序 + tabular-nums）、MainActivity.kt 完整性校验条目副标题文案。全部调用项目内既有 API（Ui.topBar/withAlpha/pressable/tabularNums、AppLog.click）与 Android SDK 标准类。
- 复核方法：检索改动无新增 import 依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-04 逐版本增量复核（v1.2.3）
- 范围：UpdateManager.kt FetchResult 新增 probeReport()（逐源健康明细渲染，✓/✗ 前缀避免 RichText 误判）、MainActivity.kt 检查更新 sourceLine 接入明细 + 入口副标题文案。全部使用 Kotlin 标准库与项目内既有类，无新增依赖。
- 复核方法：检索改动无新增 import 依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.2.4）
- 范围：SplitService.kt finishNotify 的 stopForeground 由 STOP_FOREGROUND_DETACH 改 STOP_FOREGROUND_REMOVE + 显式 cancel(NOTI_ID)，onDestroy 兜底 cancel(NOTI_ID)。仅 Android SDK 标准 API，无新增依赖。
- 复核方法：检索改动无新增 import 依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.2.5）
- 范围：MainActivity.kt 进度卡新增更新日志区（updateNotesBox/updateNotesText，RichText 渲染 + ScrollView 限高），downloadUpdate 增加 notes 参数并在开始/完成/失败各阶段控制显隐，两处下载触发点与重试传递 notes。全部 SDK 标准类与项目内自有代码，无新增依赖。
- 复核方法：检索改动无新增 import 依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.2.6）
- 范围：ChargeActivity.kt「电池状态」卡片替换为背屏同款面板——新增 PanelRingView（自绘 Canvas 电量环）、panelCellLabeled/avgWattsPanel 助手、3×3 数据栅格与状态/电量/功率控件，render() 复用既有采样与 ETA 填充；移除旧 BatteryGaugeView 温度仪表与满电电压位（满电电压采样副作用保留）。画面与数据逻辑均复刻自项目内自有背屏代码、未引用任何第三方组件。
- 复核方法：检索改动仅涉及 Android SDK 标准类与项目内自有类（ChargeDataStore/Prefs/Ui），无新增 import 依赖库、无版权头、无外部链接、无第三方素材。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.2.7）
- 范围：RearScreen.kt 新增相机占用避让——引入 android.hardware.camera2.CameraManager.AvailabilityCallback（Android SDK 标准 API，无需 CAMERA 权限）监听摄像头占用；新增 cameraBusy 门控接入看门狗/心跳/锁屏重投/唤醒/失焦抢回各入口，相机释放后延时恢复投放。
- 复核方法：检索改动仅涉及 Android SDK 标准类（CameraManager/Collections.synchronizedSet/HashSet）与项目内自有类（Prefs/AppLog/RearGuardService），无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.2.8）
- 范围：Ui.kt 新增公共 easeInOutCubic 缓动函数；MainActivity.kt 顶栏标题下滑改用该缓动、更新日志区规格调整；ChargeActivity.kt 功率环折叠改用公共缓动函数；RichText.kt render() 对无「- 」前缀标签行走 tagLine 高亮。
- 复核方法：检索改动仅涉及 Android SDK 标准类与项目内自有类（Ui/RichText/Prefs），无新增 import 依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.2.9）
- 范围：RearScreen.kt 新增相机 APP 前台检测——ActivityManager.getRunningAppProcesses()（Android SDK 标准 API，无需权限）检测 FOREGROUND/VISIBLE 相机进程，新增 shouldYield() 统一门控合并摄像头占用与前台检测，接入全部抢占入口并加 4 秒宽限期。
- 复核方法：检索改动仅涉及 Android SDK 标准类（ActivityManager/CameraManager）与项目内自有类（Prefs/AppLog/ShizukuVideos），无新增 import 依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.3.0）
- 范围：MainActivity.kt 新增二级菜单固定顶栏 subFixedBar/subFixedTitle 与子页标题渐变锚点，滚动监听统一走 Ui.easeInOutCubic，openSubMenu/showHome 接管固定栏显隐与底部滚动 spacer。
- 复核方法：检索改动仅涉及 Android SDK 标准类（TextView/ImageView/LinearLayout/GradientDrawable/FrameLayout）与项目内自有类（Ui/MainActivity/AppLog/Prefs），复用已有 drawable 资源，无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.3.1）
- 范围：MainActivity.kt 新增主页内嵌更新提示卡（横条 + 展开板块：进度/取消/日志），checkUpdate 静默分支改为显示横条，downloadUpdate 进度/日志改写入板块并新增 onCancelled 回调；UpdateService.kt/UpdateState 新增 cancelRequested 取消标志与 DownloadCancelled 异常，下载循环关键点检查取消。
- 复核方法：检索改动仅涉及 Android SDK 标准类（TextView/ImageView/LinearLayout/ScrollView/GradientDrawable/ProgressBar）与项目内自有类（Ui/RichText/UpdateManager/UpdateState/SmoothProgressBar/AppLog），复用已有 drawable 资源（glass_btn/glass_card），无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.3.2）
- 范围：MainActivity.kt 顶栏标题改为真·折叠标题栏——新增 applyFoldTitle() 与标题屏幕坐标锚点测量（getLocationOnScreen），顶栏标题位移跟随原标题上移并按 Ui.easeInOutCubic 缩小、原标题透明避免重影；fixedBar 开启 clipChildren/clipToPadding 允许标题飞出栏外绘制。
- 复核方法：检索改动仅涉及 Android SDK 标准类（TextView/LinearLayout/GradientDrawable/View.getLocationOnScreen）与项目内自有类（Ui/MainActivity/AppLog），复用已有 drawable 资源与公共缓动函数，无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.3.3）
- 范围：MainActivity.kt 新增 conciseNotes() 主页更新日志精简函数（逐行截取首个整句或「：」前成因、超 60 字省略），showUpdateNotice 与 downloadUpdate 的主页板块渲染改走精简版；设置页 ChangelogActivity 不改动，保持完整详细。
- 复核方法：检索改动仅涉及 Kotlin 标准库（Regex/StringBuilder/String 处理）与 Android SDK 标准类（TextView），无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.3.4）
- 范围：MainActivity.kt 两处修复——subFixedBar 返回钮新增 subBackBtn 字段并随下滑与标题同步淡入淡出（openSubMenu 重置 alpha=0）；showHome 返回主页时显式调用 applyFoldTitle(0) 复位折叠标题（滚动位置已为 0 时 scrollTo 不触发监听导致标题滞留顶栏小字状态）。
- 复核方法：改动仅涉及 Android SDK 标准类（ImageView/View.alpha）与项目内自有方法（applyFoldTitle/Ui.easeInOutCubic），无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.3.5）
- 范围：MainActivity.kt 更新提示去重——revealNoticePanel 展开板块时隐藏横条行 updateNoticeBar（下载期间只保留板块内进度/取消/日志），collapseUpdateNotice 与下载失败回调恢复横条行，dismissUpdateNotice 复位横条态。
- 复核方法：改动仅涉及 Android SDK 标准类（LinearLayout visibility）与项目内自有方法，无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.3.6）
- 范围：MainActivity.kt 新增内部类 FoldSmoother（Choreographer 逐帧指数趋近、帧率无关、65ms 时间常数）与 homeFold/subFold 两个平滑器；renderHomeFold/renderSubFold 按平滑进度绘制标题位移/字号/透明度/顶栏实底；滚动监听改 chaseTo、openSubMenu 复位改 snap。视觉上标题过渡与功率环同源的顺滑手感。
- 复核方法：改动仅涉及 Android SDK 标准类（Choreographer/FrameCallback）与 Kotlin 标准库（kotlin.math），无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.3.7 · 全 APP 极简化重排）
- 范围：Ui.kt 设计系统——heroPanel 去卡片化（去渐变底/描边/投影/径向光晕，纯排版页头）、sectionTitle 去竖条与渐隐线、tile/tileWide 毛玻璃改 softFill 超柔和填充（无描边无投影）、图标底改纯色淡底圆形、arrowChip 去圆形底衬、emptyState 按钮去描边；新增 Ui.softFill 共享卡底。MainActivity——glassCardBg/glassCard 改 softFill 并去投影、primaryBtnBg 胶囊化去描边、主页分类卡图标底纯色化、pickBtn 去投影、留白间距放宽（页头收窄/卡片间距 18dp）；drawable——glass_card/glass_btn/glass_btn_primary 去描边（按钮胶囊化）。ChargeActivity 深色设计稿页与 Dialogs 对话框保持原样。
- 复核方法：改动全部为自绘 Drawable/布局参数调整，仅涉 Android SDK 标准类（GradientDrawable/TextView 等），无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-06 逐版本增量复核（v1.4.0）
- 范围：MainActivity.kt 更新板块三处——applyPhase 增加板块展开门控（noticePanelUp 时旧进度区隐藏）、revealNoticePanel 展开时立即收起 progressSection/progressCard、下载回调（onProgress/onDone/onFail/onCancelled）不再写旧进度区控件并回到「就绪」状态；新增 downloadedApk/updateNoticeCancel 字段，下载完成后板块按钮切换「立即安装」可重新唤起系统安装页。
- 复核方法：改动仅涉 Android SDK 标准类（TextView/View.visibility）与项目内自有方法，无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.4.1）
- 范围：MainActivity.kt 状态栏透明化（边缘到边缘）——window.statusBarColor/navigationBarColor 置透明、setDecorFitsSystemWindows(false)、按 insets 给 pages/fixedBar/subFixedBar 让位内边距、浅深主题切换系统图标明暗标志；主页与设置子页共用同一沉浸顶区。
- 复核方法：改动仅涉 Android SDK 标准类（Window/WindowInsets/View systemUiVisibility），无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.4.2）
- 范围：①ShizukuVideos 新增 requestPermission 授权申请流程（rikka.shizuku 既有依赖的 Shizuku.requestPermission/OnRequestPermissionResultListener API，30s 节流）与授权成功回调接线；RearScreen 未授权分支明示日志并发起授权；App/MainActivity 接线自动补授权与授权后重投。②子页 hero 返回栏交叉淡化（renderSubFold 驱动 alpha）。
- 复核方法：改动仅涉既有第三方依赖 rikka.shizuku 的官方公开 API 调用（该依赖已在第一节清单署名）与 Android SDK 标准类，无新增依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.4.3）
- 范围：①默认主题换「电光蓝」——Ui.kt 默认分支色值（accent/sub/btnText/tag/playerAccent/deepAccent/ripple）与 drawable/bg_gradient.xml（浅色渐变）、values(-night)/styles.xml 窗口背景同步换冷调蓝；能量中枢/背屏/播放域琥珀标识保持。②莫奈取色——Theme.kt 新增 monet 开关与 monetBase()（WallpaperManager.getWallpaperColors 系统公开 API，饱和度/明度归一化），Theme.save/setMonet 持久化；MainActivity 主题弹窗新增「莫奈取色」单元格与待应用状态机。
- 复核方法：改动仅涉 Android 系统公开 API（WallpaperManager/WallpaperColors/Color HSV）与项目内自有派生函数，无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.4.4）
- 范围：①背屏/能量中枢背屏同款面板跟随主题取色——RearScreenActivity 与 ChargeActivity 的功率数字、W 单位、电量%、电量环改用主题派生色（Theme.shade 夜间明亮变体，与主界面深色模式口径一致；默认主题保持琥珀/电量绿）；Theme.kt 新增 revision 修订号，RearScreenActivity 在 onResume 检测变化重建面板。②主题弹窗新增桌面壁纸缩略图（WallpaperManager.fastDrawable 系统公开 API，圆角裁切）与当前配色四枚派生色点预览。
- 复核方法：改动仅涉 Android 系统公开 API（WallpaperManager/Bitmap/Canvas/Paint）与项目内既有 Theme.shade 派生函数，无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.4.5）
- 范围：背屏面板布局调整——RearScreenActivity 顶部状态行移除状态圆点与状态文字（保留电量%），栅格「充电方式」格位改为「充电状态」并承载完整充电状态文案；ChargeActivity 背屏同款面板同步调整（移除 panelDot/panelState，panelPlug 改充电状态）。纯界面布局与文案调整，无新增 API。
- 复核方法：改动仅涉项目内自有视图代码，无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.4.6）
- 范围：①桌面图标底色跟随主题色——activity-alias 方案：12 组自适应图标变体（4 预设精确色 + 8 个 45° 色相桶）由脚本生成（基于项目自有 ic_launcher_background 模板改渐变色相），Manifest 移除 MainActivity LAUNCHER 类别并新增 13 个别名，Theme.kt 新增 iconAliasKey/applyLauncherIcon（PackageManager.setComponentEnabledSetting 切换）。②预设色板 9→5、自定义区实时 HEX 预览、Dialogs.kt customView 内嵌 ScrollView 限高（修复按钮遮挡）。无新增外部依赖。
- 复核方法：改动仅涉 Android 系统公开 API（PackageManager/ComponentName/ScrollView）与项目自有矢量资源变体，无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。
### 2026-12-07 逐版本增量复核（v1.4.7）
- 范围：主页更新板块日志区高度自适应——MainActivity 更新板块的日志滚动容器由固定 150dp 改为按内容实测高度自适应（封顶 150dp 可滚动），新增 fitNoticeNotesHeight 辅助函数（View.measure 本地实测）。纯项目内自有 UI 布局调整，无新增外部依赖。
- 复核方法：改动仅涉 Android 系统公开 API（ScrollView/View.measure）与项目自有视图代码，无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。
### 2026-12-07 逐版本增量复核（v1.4.8）
- 范围：背屏面板整体放大——RearScreenActivity 字号调整（电量 17→21、功率 46→60、单位 18→24、栅格标签 9→11、数值 16→20、预计充满 14→17、占位同步）与边距收紧（左右 -2dp）。纯项目内自有 UI 尺寸调整，无新增外部依赖。
- 复核方法：改动仅涉项目自有视图代码的字号与边距常量，无新增 API、第三方依赖库、版权头、外部链接、第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。
### 2026-12-07 逐版本增量复核（v1.4.9）
- 范围：①背屏防溢出回调——RearScreenActivity 字号由 v1.4.8 值适度下调（功率 60→52、电量 21→19、单位 24→20、标签 11→10、数值 20→18、预计充满 17→16、占位同步）并加 includeFontPadding=false 收紧行高。②主页更新板块跨版本日志——MainActivity 新增 parseChangelogEntries/buildNoticeNotes（解析内置 changelog.md 自有条目，按 versionCode 过滤当前安装版本之后的全部版本），「更新日志」标题加版本号/版本区间。全部为项目自有代码与 Android 系统 API（PackageManager/assets），无新增外部依赖。
- 复核方法：无新增第三方依赖库、无版权头、无外部链接、无第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。
### 2026-12-07 逐版本增量复核（v1.5.0）
- 范围：背屏面板内容上移与字号自适应——RearScreenActivity 顶部/底部边距收紧至 6dp；基准字号上调（功率 58、电量 21、单位 23、栅格标签 11、数值 20、预计充满 17.5）；新增 collectTexts/fitPanelTexts 自适应（栅格临时 WRAP_CONTENT 测自然高度，超出面板可用高度时全部文本按 0.72~1.0 等比缩小）。纯项目自有 UI 逻辑，无新增外部依赖。
- 复核方法：改动仅涉 Android 系统 API（View.measure/TextView）与项目自有代码，无新增第三方依赖库、版权头、外部链接、第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。
### 2026-12-07 逐版本增量复核（v1.5.1）
- 范围：背屏字号双向自适应——fitPanelTexts 由「仅放不下时缩小（0.72~1.0）」改为双向（0.72~1.18，有富余时等比放大占满面板），顶部/底部边距 6dp→4dp。纯项目自有 UI 逻辑调整，无新增外部依赖。
- 复核方法：无新增第三方依赖库、版权头、外部链接、第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。
### 2026-12-07 逐版本增量复核（v1.5.2）
- 范围：背屏字号再放大——fitPanelTexts 放大上限 1.18→1.30（真机实测无截断）；右上角电量% 基准字号 21→30。纯项目自有 UI 常量调整，无新增外部依赖。
- 复核方法：无新增第三方依赖库、版权头、外部链接、第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。
### 2026-12-07 逐版本增量复核（v1.5.3）
- 范围：背屏字号配比调整——数值 20→24、电量% 30→32、功率 58→62、单位 23→25、标签 11→8.5、预计充满 17.5→22、占位同步；自适应（0.72~1.30）不变，靠配比实现数值/电量观感放大。纯项目自有 UI 常量调整，无新增外部依赖。
- 复核方法：无新增第三方依赖库、版权头、外部链接、第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。
### 2026-12-07 逐版本增量复核（v1.5.4）
- 范围：背屏顶部布局重排与自适应加固——RearScreenActivity 电量%移入功率行右侧（顶部两行并一行），功率基准 62→70；fitPanelTexts 修正可用高度口径（扣内容区 padding）、预留 6% 渲染余量、布局未就绪自动重试（最多 6 次）。纯项目自有 UI 逻辑，无新增外部依赖。
- 复核方法：无新增第三方依赖库、版权头、外部链接、第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。
### 2026-12-07 逐版本增量复核（v1.5.5）
- 范围：背屏栅格列宽统一与温度显示优化——三行列权重统一为 [1.05, 0.95, 1.25]（列起点对齐、温度列加宽），cell() 增加 valueSize 参数、温度值 24→21。纯项目自有 UI 常量调整，无新增外部依赖。
- 复核方法：无新增第三方依赖库、版权头、外部链接、第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。
### 2026-12-07 逐版本增量复核（v1.5.6）
- 范围：①能量中枢背屏同款面板移除顶部电量%/电量环/功率块（ChargeActivity 删 pTop/pMid 构建与 panelPct/panelWatts/panelRing 字段及刷新引用）；②已充时长格式超 1 小时改时:分（RearScreenActivity 与 ChargeActivity 两处同步）。纯项目自有 UI 调整，无新增外部依赖。
- 复核方法：无新增第三方依赖库、版权头、外部链接、第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。
### 2026-12-07 逐版本增量复核（v1.5.7）
- 范围：背屏电量环充电动画——BatteryRingView 新增 setCharging（充电时 ValueAnimator 无限循环驱动 flowPhase，onDraw 沿 PathMeasure 轨道画流光弧段；onDetachedFromWindow 取消）与进度平滑过渡（setProgress 450ms ValueAnimator）。纯项目自有绘制逻辑（Android 系统 API ValueAnimator/PathMeasure），无新增外部依赖。
- 复核方法：无新增第三方依赖库、版权头、外部链接、第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。
### 2026-12-07 逐版本增量复核（v1.5.8）
- 范围：①背屏数字滚动——RearScreenActivity 新增 RollTextView（继承 TextView，覆写 setText 触发 260ms 上下滚动切换，onDraw 自绘双行 + DST_IN 渐变遮罩上下边缘模糊；onMeasure 按 fontMetrics 撑高），替换功率/电量/全部栅格数值控件，兼容 fitPanelTexts 缩放。②电量环充电光波重做——充电时三段光波沿顺时针从未充满端流向进度头覆盖未充入弧段，未充电时为进度头渐隐流光；进度平滑过渡保留。纯项目自有绘制逻辑（Android 系统 API ValueAnimator/PathMeasure/PorterDuff），无新增外部依赖。
- 复核方法：无新增第三方依赖库、版权头、外部链接、第三方素材引入。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.5.9）
- 范围：v1.5.9 为崩溃修复版——RollTextView 字段改可空（String?）、setText 构造期空安全防护、onDraw/rollTextNow 同步适配。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 RearScreenActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.6.0）
- 范围：v1.6.0 修复 RollTextView 覆写 setText 未调用 super.setText 导致超类内部文本状态为空、非 weight 控件 wrap_content 测宽为 0（顶部大功率数字与电量百分比不可见）。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 RearScreenActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.6.1）
- 范围：v1.6.1 修复 RollTextView 边缘渐隐改用文字画笔垂直渐变 shader（弃用 saveLayer+DST_IN，规避 HyperOS 硬件渲染整层压暗），增加 clipRect 窗口裁剪；充电流光高亮化（全亮电量色+白色高光芯）并改为流向当前电量位置 smoothstep 渐隐融入。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 RearScreenActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.6.2）
- 范围：v1.6.2 修复背屏数值黑字不可见——本 ROM 上 TextView.setTextColor(int) 不回写 getPaint()，自绘 onDraw 拿到恒黑画笔；新增 RollTextView.drawColor 显式绘制色（accent/batteryColor/valueWhite 四处赋值），绘制时直接 paint.color = drawColor，边缘渐隐 shader 亦改用 drawColor 构建；滚动进度改 SystemClock wall-clock 驱动；标签字号 8.5→13sp。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 RearScreenActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.6.2 收尾）
- 范围：v1.6.2 收尾——滚动窗口高度系数 1.45→1.2、渐隐带 0.16→0.14，修复标签加大后顶部被父级裁切；纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 RearScreenActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.6.3）
- 范围：修复 BatteryRingView 未充电流光丢失——setCharging 不再在停止充电时取消动画，首次进入未充电页面也启动持续流光；onAttachedToWindow 恢复动画。新增 formatDuration 统一充放电记录时长格式。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 RearScreenActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.6.4）
- 范围：BatteryRingView 未充电分支改为整体贯穿式扫光（12 段渐亮光带遍历完整 PathMeasure 轨道）；新增 formatEta 统一预计充满/耗尽为 00:00 时:分格式。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 RearScreenActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.6.5）
- 范围：未充电扫光限制在 PathMeasure 未点亮弧 [当前电量, 100%] 内，首尾渐隐重置；纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 RearScreenActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.6.6）
- 范围：未充电流光改为从进度弧边缘逐段生长、逆时针绕未点亮弧、100% 端渐隐重置；纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 RearScreenActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.6.7）
- 范围：真机定位锁屏点亮未解锁时背屏无法恢复——相机占用/前台/shell 探测三条让出路径均不再 finish 面板、仅暂停抢占并保留任务；screenOffReceiver 增加 ACTION_SCREEN_ON 延时重投；AndroidManifest 为 RearScreenActivity 增加独立 task（singleTask + taskAffinity）与 showWhenLocked/turnScreenOn 属性，修复相机退出瞬间背屏闪出应用主页。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 AndroidManifest.xml、RearScreen.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.6.8）
- 范围：能量中枢页面配色主题化——ChargeActivity 的 darkAccent 改为 panelAccent 派生，能量卡渐变/描边、返回胶囊与历史箭头改用主题色 alpha；BatteryGaugeView 渐变/端点/指针/光晕改用主题色；PowerCurveView 新增 setAccentColor 并由宿主注入主题色；充电状态文字改用 panelBattery。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 ChargeActivity.kt、BatteryGaugeView.kt、PowerCurveView.java 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.6.9）
- 范围：能量中枢从固定深色背屏风格整体迁移到全 App 主题令牌（Ui.bg/cardBg/line/accent/gray/body/ok/night），仪表与功率曲线跟随深浅主题，系统栏改走 Ui.edgeToEdge，按钮改程序化主题背景。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 ChargeActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.7.0）
- 范围：ChargeActivity 数据栅格卡片改为 Ui.cardBg/Ui.line 主题令牌，移除最后一处写死背屏底色；ScrollView 关闭常驻垂直滚动条。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 ChargeActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-07 逐版本增量复核（v1.7.1）
- 范围：能量中枢功率仪表重构为双针半圆仪表——BatteryGaugeView 重写（180° 分段刻度带逐段点亮、目标针+实际欠阻尼弹簧双针、弧形进度与实际针同弹簧值驱动）；PowerCurveView 重写（平滑贝塞尔曲线与渐变面积同步生长、探针沿线滑动、虚线十字与浮层读数跟随、触摸拖动回看）；ChargeActivity 量程口径改为有线 100W/无线 50W/未充电取本次实际功率峰值（移除 v8.0 观测窗口与 v8.8 滞回机制）。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 BatteryGaugeView.kt、PowerCurveView.java、ChargeActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-08 逐版本增量复核（v1.7.2）
- 范围：双针仪表手感与布局优化——BatteryGaugeView 弹簧刚度/阻尼调软（k 110→42、c 13→7.2，滑行过渡约 1.2s）；ChargeActivity 仪表放大至 300dp（gaugeBox/gaugeWrap/stage 三处同步、收起态 minScale 0.28→0.22），大数字单独居中半圆内部、副标题移至枢纽下方独立展示（bottomMargin 70dp）。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 BatteryGaugeView.kt、ChargeActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-08 逐版本增量复核（v1.7.3）
- 范围：仪表与曲线优化——BatteryGaugeView 移除目标针/实际针/枢纽圆及相关 Paint/Path，刻度小格改为按覆盖比例连续渐变点亮（lerpColor 增加 alpha 插值）；PowerCurveView 曲线数据过滤到最近 3 分钟（180s）、纵轴上限改取窗口内峰值、空态文案调整。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 BatteryGaugeView.kt、PowerCurveView.java 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-08 逐版本增量复核（v1.7.4）
- 范围：功率曲线窗口 3 分钟→10 秒（PowerCurveView 过滤阈值与空态文案）；能量卡顶部留白收窄（BatteryGaugeView 圆心 cy 0.62h→0.52h，ChargeActivity 数字 translationY -40→-70dp、副标题 bottomMargin 70→100dp）。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 BatteryGaugeView.kt、ChargeActivity.kt、PowerCurveView.java 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-09 逐版本增量复核（v1.7.5）
- 范围：PowerCurveView 曲线动画平滑化重构——时间基缓动（lastAnimMs + dt 驱动，帧率无关）、纵轴上限指数平滑（shownMaxW 升快降慢）、固定 10 秒窗口 + 平滑右边界（shownWindowEndMs）、空态不重置生长状态避免重复动画、状态切换不清空 shader 避免闪烁、拖动索引改按时间戳二分匹配。样式/数据结构/交互均未改。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 PowerCurveView.java 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-09 逐版本增量复核（v1.7.6）
- 范围：曲线数据更新稳定性优化——纵轴改离散档位 + 升/降滞回（NICE_MAXES / AXIS_HEADROOM / AXIS_UP_HOLD_MS / AXIS_DOWN_HOLD_MS），窗口右边界匀速跟随（WINDOW_CATCHUP_DIVISOR），探针读数改 trueWattsAt 真实采样值插值（替代 maxW × 曲线 y 反算），新增 niceLevelFor 助手。样式/数据结构/交互不变。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 PowerCurveView.java 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-09 逐版本增量复核（v1.7.7）
- 范围：PowerCurveView 窗口右边界匀速推进速率由 dt×1000ms 调整为 dt×88ms（新增 WINDOW_SCROLL_RATE_MS 常量），追平机制不变。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 PowerCurveView.java 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-09 逐版本增量复核（v1.7.8）
- 范围：功率曲线改为静态快照——PowerCurveView 全量重写为静态绘制（去掉生长/窗口跟随/探针缓动/纵轴过渡等动画状态，窗口 10s→60s，探针取采样原值），ChargeActivity render() 不再每 500ms invalidate 曲线、仅 onResume 进入时刷新一次（post 补首帧）。样式/数据结构/拖动交互保留。纯项目自有代码修改，无新增 import、依赖、版权头或外部链接。
- 复核方法：核查 PowerCurveView.java、ChargeActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-09 逐版本增量复核（v1.7.9）
- 范围：视频分段拍摄时间处理——MainActivity 新增 takenTimeMs（MediaStore DATE_TAKEN → 容器 creation_time 兜底）、segmentTakenTimes（按分段顺序累加各段实际时长），exportParts 写入 MediaStore.DATE_TAKEN 并在写流后 update 补写；import 新增 SimpleDateFormat/Date（JDK 标准库）。样式/数据结构/交互不变。纯项目自有代码修改，无新增第三方依赖、版权头或外部链接。
- 复核方法：核查 MainActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-09 逐版本增量复核（v1.8.0）
- 范围：①删除链路修复——MainActivity doDelete 改为媒体库 content uri 直删为主、失败转系统删除确认（createDeleteRequest），deleteByPath 走 MediaFiles.delete 统一通道，新增 onActivityResult 的 REQ_SYS_DELETE 回调与明确 UI 反馈；MediaFiles.deleteUri 增加 SAF document uri（DocumentsContract.deleteDocument）支持与删除后校验。②多段合成功能——MainActivity 新增选片/确认/无损拼接（FFmpegKit concat demuxer，-c copy）/复用 splitOne 切段/FileProvider 路径配置（file_paths.xml merge_work）；使用 JDK 与 AndroidX FileProvider / FFmpegKit 既有依赖。纯项目自有代码修改，无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 MainActivity.kt、MediaFiles.kt、file_paths.xml、build.gradle.kts、changelog 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-09 逐版本增量复核（v1.8.1）
- 范围：①多段合成错误线程修复——MainActivity 新增 applyPhaseUi（后台线程统一切回主线程刷新阶段控件），startMerge 两处阶段切换改用之；runConcat 增加 CountDownLatch 超时兜底。②删除后仍在回收站修复——MediaFiles 新增 DeleteResult/MediaState/toMediaUri（MediaStore.getMediaUri 折算 picker/documents uri）/stateOf（_ID、IS_TRASHED、OWNER_PACKAGE_NAME、DATA）/deleteOwned/purgeIfTrashed，deleteUri 改为按 owner 选通道并删除后复核，delete(path) 增加删除前记录 _ID、删除后复核与同目录 .trashed-* 残留清理；MainActivity 新增 verifyDeleted、PlayerActivity 系统确认后复核。全部使用 Android SDK 既有 API（MediaStore/DocumentsContract/FileProvider/FFmpegKit 既有依赖），无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 MediaFiles.kt、MainActivity.kt、PlayerActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-09 逐版本增量复核（v1.8.2）
- 范围：①FileProvider 删除修复——MediaFiles 新增 localFileOf（file_paths.xml 私有目录白名单映射），deleteUri/doDelete/uriToPath 支持本应用 content uri 直接删真实文件；MainActivity/PlayerActivity 的系统删除确认加白名单守卫，避免把非媒体库 uri 交给 createDeleteRequest。②合成分段拍摄时间——splitOne 新增 takenOverride/sourceCleaned 参数，startMerge 取第一段源视频 takenTimeMs 作为基准并传入，report 结果卡区分临时文件已清理。③中间文件清理——startMerge finally 与 App.onCreate 清理 merge_work。全部为 Android SDK / androidx 既有 API 与项目自有代码，无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 MediaFiles.kt、MainActivity.kt、PlayerActivity.kt、App.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-09 逐版本增量复核（v1.8.3）
- 范围：①合成分割思路重构——MainActivity 新增 splitConcatDirect（ffmpeg concat demuxer + segment muxer 一次成段，按总时长/总量换算 segment_time，-c copy 不重编码，尾段自动接续下一段视频），startMerge 改为优先连续切段、失败回退原 runConcat+splitOne；showMergeConfirm 文案同步。②存储治理——App.onCreate 清理 merge_work 与 split_output 半成品；结果卡 sourceCleanedText 区分「源视频未修改」。全部为项目自有代码与 ffmpeg-kit 既有依赖，无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 MainActivity.kt、App.kt、build.gradle.kts、changelog 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-09 逐版本增量复核（v1.8.4）
- 范围：①SAF 直读零落盘——MainActivity 新增 mediaSpecUri（从 content uri 读编码规格），startMerge 改用 FFmpegKitConfig.getSafParameterForRead 生成 saf:N 参数写入 concat 清单，不再复制源视频；复制落盘降为编码不兼容时的回退通道。②拍摄时间——baseTaken 直接取自第一段源视频在媒体库的 DATE_TAKEN，不依赖临时副本。全部使用 ffmpeg-kit（既有依赖，已署名 LGPL-3.0）、Android SDK 与项目自有代码，无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 MainActivity.kt 本版全部改动与依赖声明，ffmpeg-kit SAF API 为既有依赖内置能力，无需新增署名。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-09 逐版本增量复核（v1.8.5）
- 范围：①直读通道修复——MainActivity 新增 resolveReadablePath（媒体库 uri 折算 + DATA 列解析 + raw: documentId 解析 + 可读性校验，复用 MediaFiles.stateOf/localFileOf），startMerge 的 concat 清单改为写真实绝对路径，SAF 参数仅作个别源的占位；未超上限分支改为按原路径 runConcat 直接拼接导出。全部使用 Android SDK（MediaStore / DocumentsContract）与 ffmpeg-kit（既有依赖，已署名 LGPL-3.0），无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 MainActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-09 逐版本增量复核（v1.8.6）
- 范围：①拍摄时间修复——MainActivity 新增 patchMp4CreationTime（自写的 MP4 box 遍历，仅改写 mvhd/tkhd/mdhd 的 creation_time/modification_time 定长字段，不触碰媒体数据、不重编码、不增加体积），在 splitConcatDirect / splitOne / 未超上限单文件导出三处按段调用；takenTimeMs 增加媒体库 uri 折算查询 DATE_TAKEN、带时区 creation_time 解析、文件修改时间兜底；exportParts 增加 DATE_TAKEN 回读复核与重写。②全部为项目自有代码 + Android SDK（MediaStore/DocumentsContract/RandomAccessFile），无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 MainActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-10 逐版本增量复核（v1.8.7）
- 范围：①拍摄时间自检——MainActivity 新增 TimeCheck、selfCheckTakenTimes（逐段比对计划值 / 相册 DATE_TAKEN / 容器 creation_time，3 秒容差，不一致就地修正后复读）、containerTakenMs、albumTakenMs、parseContainerDate（把原 takenTimeMs 内的容器时间解析抽为单一函数，保证两处判定口径一致）；exportParts 末尾统一触发自检，结果存入 lastTimeChecks；report 结果卡新增校验结论行与「查看 / 重新校验拍摄时间」入口；showTimeCheckDialog（逐段明细 + 复制）与 recheckTakenTimes（工作线程重校验）。全部为项目自有代码与 Android SDK（MediaStore / MediaMetadataRetriever / ClipboardManager），无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 MainActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-10 逐版本增量复核（v1.8.8）
- 范围：①切割期间阻止息屏——MainActivity 新增 updateKeepScreenOn（按 splitting / merging 状态 addFlags / clearFlags FLAG_KEEP_SCREEN_ON），在 startMerge、splitOne 起止、onResume 接入，无任务时立即恢复系统息屏。②合成源纳入清理页——新增 recordMergeSources（把合成用到的源片按 displayName + querySize 登记到 SplitRecords），startMerge 三条导出分支统一登记；DeleteActivity 文案补充「合成分割的源视频」。③合成命名统一——新增 mergeStem（取第一个源视频文件名套命名模板 + uniqueStem 去重），splitConcatDirect 与未超上限单文件导出改用它，splitOne 新增 nameOverride 参数（兼容模式中间文件 merged.mp4 不再当输出名）。全部为项目自有代码与 Android SDK（WindowManager / MediaStore），无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 MainActivity.kt、DeleteActivity.kt、SplitRecords 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-10 逐版本增量复核（v1.8.9）
- 范围：①MediaFiles.deleteUri 新增 deleteByAllFilesAccess——非自有媒体项在已获「所有文件访问」时直接删底层文件（DATA 列路径），再按 _ID 清媒体库记录并 MediaScannerConnection.scanFile 触发刷新，回收站残留（.trashed-*）一并清理，彻底绕开部分 ROM 会立即回 cancelled 的系统删除确认弹窗；②PlayerActivity.requestSystemDelete 把 content uri 统一折算为「带 _ID 的媒体库 uri」并记录发起失败的异常信息；onActivityResult 记录返回码。全部为项目自有代码与 Android SDK（Environment / MediaStore / MediaScannerConnection），无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 MediaFiles.kt、PlayerActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-10 逐版本增量复核（v1.9.0）
- 范围：①MediaFiles 回收站残留清理加固——trashResiduesOf 同时识别 `.trashed-<到期>-<原名>` 与 `.<原名>`（点前缀隐藏副本），clearTrashedResidue 改为带 context 并重试 3 轮（应对 ROM 异步改名），逐条 dropRecordOf 清除改名后的媒体库记录；②DeleteActivity 残片全量扫描——scanTrashed 增加点前缀视频文件识别（videoExts 白名单），scan 取消「必须有分割记录」的短路并新增「回收站残片 / 隐藏残片」分类与排序。全部为项目自有代码与 Android SDK（MediaStore / File），无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 MediaFiles.kt、DeleteActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-10 逐版本增量复核（v1.9.1）
- 范围：①新增 HiddenVideosActivity——递归扫描公共目录下点前缀视频文件（videoExts 白名单），列表展示第一帧封面 / 大小 / 所在目录 / 回收站或隐藏类型，支持全选批量永久删除；点击条目以整份列表为序列进入 PlayerActivity 连续播放；复用「所有文件访问」授权门控与 glassDialog 确认。②MainActivity 片段库新增「隐藏视频」入口，AndroidManifest 注册 activity；PlayerActivity.doDeleteGallery 支持绝对路径来源（隐藏视频页送的是路径而非 content uri）。全部为项目自有代码与 Android SDK（MediaMetadataRetriever / Environment），无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 HiddenVideosActivity.kt、MainActivity.kt、PlayerActivity.kt、AndroidManifest.xml 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-10 逐版本增量复核（v1.9.1 追加）
- 范围：DeleteActivity 收窄范围——恢复「无分割记录即返回」闸门、移除无关残片分类（残片交给 HiddenVideosActivity），并新增 playFrom 预览入口（以本页列表为播放序列跳转 PlayerActivity，返回后自动重扫）。全部为项目自有代码与 Android SDK，无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 DeleteActivity.kt 本版改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-11 逐版本增量复核（v1.9.2）
- 范围：新增共享工具 VideoSort（统一排序偏好持久化到 Prefs.videoSortMode、统一拍摄时间读取与格式化、统一分段切换控件），五个视频入口（GalleryActivity / HiddenVideosActivity / DeleteActivity / HistoryActivity / StorageActivity）接入排序选项并在每条展示拍摄时间与文件大小。全部为项目自有代码与 Android SDK（MediaStore.DATE_TAKEN / MediaMetadataRetriever.METADATA_KEY_DATE / DateFormat），无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 VideoSort.kt、Prefs.kt 及五个页面本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-11 逐版本增量复核（v1.9.3）
- 范围：①Prefs 新增 video_sort_asc 全局方向偏好（默认 false=降序，保持旧行为）；②VideoSort 新增 asc/setAsc、通用有序比较器 comparator（空值 key<=0 恒排末尾、相同值按 tie 名称次级排序、方向只作用于非空值）、sortBar 改为字段按钮与方向按钮互不干扰；③五个视频入口（GalleryActivity / HiddenVideosActivity / DeleteActivity / HistoryActivity / StorageActivity）排序逻辑统一改用 comparator，DeleteActivity 抽取 sortedTargets 让 scan 与切换共用一套逻辑。全部为项目自有代码与 Android SDK（kotlin.collections.sortedWith / Comparator），无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 VideoSort.kt、Prefs.kt 及五个页面本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-11 逐版本增量复核（v1.9.4）
- 范围：①重构 MediaFiles 统一永久删除内核 deletePermanently——先 unlink 物理文件本体（绕过 MediaStore 的「移入回收站/改名」语义）、再按 _ID/DATA/DISPLAY_NAME 三路清媒体库记录、触发媒体扫描、多轮清除 .trashed-* 与 .<原名> 点前缀残片及其媒体库记录，最后校验本体与残片均不存在；②所有删除入口（Gallery/HiddenVideos/Delete/History/Storage/Player/MainActivity）统一收敛到该内核；③移除 MainActivity 与 PlayerActivity 的 createDeleteRequest 系统删除确认（=移入回收站语义），改为引导「所有文件访问」授权后由内核重试。全部为项目自有代码与 Android SDK（File.delete / MediaStore / MediaScannerConnection / Environment.isExternalStorageManager），无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 MediaFiles.kt、MainActivity.kt、PlayerActivity.kt 本版全部改动与依赖声明，无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-12 逐版本增量复核（v1.9.5）
- 范围：①Ui 新增 WCAG 对比度工具（relative luminance / ensureContrast）与按底色自适应的浅色文字色（toneGray/toneSub/toneBtn/toneAccent，按 base+night 缓存）；②夜间自定义主题的 title/accent/sub/btnText/deepAccent/primaryBtn 改用 Theme.soft 的绝对明度派生；③新增 Ui.drawable(context, resId)：按用户锁定的深浅色覆写 uiMode 后再取带 -night 限定符的资源，替换全项目 glass_btn / glass_card / bg_gradient 的取图点（MainActivity / HistoryActivity / HiddenVideosActivity / DeleteActivity / IntegrityActivity / ChargeHistoryActivity / LogActivity）；④MainActivity.primaryBtnBg 渐变起点改用 Ui.primaryBtn；⑤Ui.arrowChip 透明度 0x99→0xC0；⑥MediaFiles 残片扫描扩展为 trashDirsOf/allResiduesOf（逐级向上 6 层覆盖 .globalTrash 等跨目录回收站）。全部为项目自有代码与 Android SDK（android.graphics.Color 的 HSV 转换、android.content.res.Configuration、Context.createConfigurationContext），无新增第三方库、素材、版权头或外部链接。
- 复核方法：核查 Ui.kt / MainActivity.kt / MediaFiles.kt 及六个页面的本版改动与依赖声明（新增 import 逐一比对 Android SDK 归属），无新增第三方引用。
- 结论：未引入新的第三方代码、库、素材或需署名的随包组件，**无未署名项**；本条为逐版本核查留痕。

### 2026-12-12 逐版本增量复核（v1.9.6）
- 范围：①MainActivity 新增 `signatureMismatch(apk)`：用 `PackageManager.getPackageArchiveInfo(path, GET_SIGNING_CERTIFICATES)` 取待安装包签名，与 `getPackageInfo(packageName, GET_SIGNING_CERTIFICATES)` 取到的自身签名比对（`apkContentsSigners` 按 toCharsString 排序后比较），不一致则中止安装并给出处理办法；②InstallResultReceiver 新增顶层函数 `humanizeInstallFailure(raw)`，把 `PackageInstaller.EXTRA_STATUS_MESSAGE` 的技术原因映射为可操作文案，并写入 Prefs 由主页 onResume 弹窗；③Prefs 新增 installFail / clearInstallFail。
- 依赖核查：仅使用 Android SDK（android.content.pm.PackageManager、PackageInstaller、android.content.pm.Signature），无新增第三方库、素材、版权头或外部链接。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-12 逐版本增量复核（v1.9.7）
- 范围：MediaFiles.trashDirsOf(f) 在原有「源文件祖先链逐级向上找回收站」的基础上，追加存储根（Environment.getExternalStorageDirectory / /storage/emulated/0 / /sdcard）下各已知回收站位置，重点纳入 HyperOS 固定全局回收站 `<root>/DCIM/.globalTrash`；改用 LinkedHashMap 按绝对路径去重，allResiduesOf/clearResidues/删除校验自动受益。未改任何对外签名。
- 依赖核查：仅使用 Android SDK（android.os.Environment、java.io.File、java.util.LinkedHashMap/ArrayList），无新增第三方库、素材、版权头或外部链接。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-12 逐版本增量复核（v1.9.8）
- 范围：①App.kt 新增 Application.ActivityLifecycleCallbacks 统计「本应用主屏 Activity 是否 resumed」，以区分用户是否在其他应用（如游戏）主屏；②RearScreen.cameraSessionViaShell() 在该状态且面板在屏、摄像头未占用时跳过 `dumpsys activity activities` 探测，其余后台场景 8 秒内复用上次结果；③RearScreen.attempt() 在面板已可见时跳过心跳式跨屏 `am start`；④local.properties 的 sdk.dir 改为 ASCII 别名 `D:/VCTool/sdk`。未改任何对外签名。
- 依赖核查：新增 import 全部来自 Android SDK / Kotlin 标准库（android.app.Activity、android.app.Application.ActivityLifecycleCallbacks、android.os.Bundle），无新增第三方库、素材、版权头或外部链接。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-13 逐版本增量复核（v1.9.9）
- 范围：①MediaFiles 把回收站目录名抽为 `trashNames` 常量并新增公开方法 `trashDirPaths()`，供扫描侧判断条目是否位于系统回收站目录，原有 `trashDirsOf()` 改为复用同一常量；②HiddenVideosActivity 的 `Item` 增加 `inTrash` 字段，`scan()` 标记回收站来源，`render()` 拆分为「系统回收站」与「隐藏文件」两组并抽出 `groupHeader()` / `itemRow()`，`playFrom()` 改为按 Item 定位索引。新增 import `android.graphics.Typeface`（Android SDK）。未改任何对外签名。
- 依赖核查：新增 import 全部来自 Android SDK / Kotlin 标准库，无新增第三方库、素材、版权头或外部链接。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-13 逐版本增量复核（v2.0）
- 范围：①Ui.kt 新增 `Grid` 栅格令牌（maxContent 560 / side 18 / gap 10 / groupGap 22 / listTop 6 / listBottom 28 / cardPad 12 / touch 48 / thumbAspect 16:9）与 `sidePad()` / `thumbHeight()` / `libCard()` / `libThumb()`；②新增四级文字角色 `textPage()` / `textSection()` / `textBody()` / `textMeta()`，`emptyState()` 增加 `tone` 参数并新增 `loadingState()` / `errorState()`；③GalleryActivity、HistoryActivity、HiddenVideosActivity、StorageActivity、DeleteActivity、MainActivity 二级菜单改用上述令牌与组件，仅调整布局与样式，未改任何数据查询、排序、扫描、删除与点击逻辑。新增 import：`android.widget.ProgressBar`（以全限定名使用）、`android.graphics.drawable.GradientDrawable`，均来自 Android SDK。
- 依赖核查：无新增第三方库、字体、图标或位图素材；所有缩略图/图标仍为项目原有资源。
- 设计参考：栅格与触控尺度参考 Google Material Design 3 公开规范（https://m3.material.io ，文档 CC BY 4.0），仅借鉴原则，未复制其代码或素材。
- 结论：**无未署名项**；本条为逐版本核查留痕。
### 2026-12-13 逐版本增量复核（v2.0.1）
- 范围：RearScreenActivity 背屏面板左侧圆环重写——原 `BatteryRingView`（沿摄像头竖条画整圈圆角矩形路径、PathMeasure 分段、充电流光）整体替换为 `DualRingView`：上环电量、下环左侧温度、下环右侧功率三路 Canvas 圆弧，环心与半径按 `Display.cutout` 挖孔矩形推算（本机 0,0-296,596）并夹取在竖条内，绘制值改由 wall-clock 帧间插值。同时移除 `android.graphics.Path`、`android.graphics.drawable.GradientDrawable` 两个已不再使用的 import；未新增任何 import、依赖或资源。右侧功率、数据栅格与采样统计逻辑未改。
- 依赖核查：无新增第三方库、字体、图标、位图素材或外部链接；圆弧、光晕、配色全部由项目自有代码绘制，无第三方绘制库（未使用 MPAndroidChart 等）。
- 另：本版新增「背屏定位图」开关（`Prefs.rearCalibEnabled`）与 `CalibView` 覆盖层（坐标网格 + 当前圆环几何，Canvas 自绘），以及 `ChargeActivity` 的一行设置项；全部为项目自有代码，无新增 import、依赖或素材。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-13 逐版本增量复核（v2.0.2）
- 范围：只改更新检查链路。`UpdateManager` 的 `SourceProbe` 增加 `versionName` 字段（同 versionCode 时参与多源一致性校验），新增 `priorityOf()` 按 `UPDATE_URLS` 顺序选源（raw 主源优先，避免选中 CDN 里已撤回发布、下载地址失效的旧条目），`readInfo` 结果增加 versionCode 回校验；`MainActivity` 增加 `lastSilentCheckAt` 与回前台 10 分钟限频的静默补检，静默检测在已有待提示版本时直接跳过。
- 另：`RearScreenActivity` 只调整 `DualRingView` 的三个几何比例常量（环心 x、环半径、上下环心 y），未新增绘制逻辑与依赖。
- 依赖核查：未新增任何 import、第三方库、字体、图标、位图素材或外部链接；网络仍用平台自带 `HttpURLConnection`，解析仍用平台 `org.json`。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-13 逐版本增量复核（v2.0.3）
- 范围：只改 `RearScreenActivity` 里 `DualRingView.onSizeChanged` 的半径推导——原来取「挖孔竖条宽度 × 0.446」，现改为「(下环心 − 上环心) / 2 − 描边/2」，使上下两环外缘相切，并用 `minOf` 以屏幕四边兜底；圆心比例、绘制、映射、流光与面板右侧全部未动。
- 依赖核查：未新增任何 import、第三方库、字体、图标、位图素材或外部链接；圆弧仍由平台 `Canvas.drawArc` 自绘。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-13 逐版本增量复核（v2.0.4）
- 范围：只改 `RearScreenActivity` 背屏面板的圆环绘制——`DualRingView` 新增 `Tween`（wall-clock + easeInOutCubic 补间）、`ticker`（16ms 自驱重绘）、`drawFlow()` / `flowShader()`（上环彗星流光：SweepGradient 沿弧做「电量色→白」连续过渡 + 同色光晕，单次 drawArc，无分段接缝），并把流光的 `ValueAnimator` 换成 wall-clock 相位；`setValues` 增加温度上下限与会话功率峰值三个量程参数；`refresh()` 增加会话级温度上下限统计（随 `ChargeDataStore.sessionStartMs` 复位）。未新增任何依赖。
- 依赖核查：未新增 import（`SystemClock`/`pow` 均以全限定名或纯算术实现）、无第三方库、字体、图标、位图素材或外部链接；圆弧仍由平台 `Canvas.drawArc` 自绘。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-13 逐版本增量复核（v2.0.5）
- 范围：仍只改 `RearScreenActivity` 的 `DualRingView`——温度环量程由「本次会话上下限」改为固定 30~45℃，新增文件级 `private enum TempBand`（Kotlin 不允许在 inner class 内定义 enum）与 `tempPalette()`/`tempFlashDim()`：越界时整半圈点亮并按余弦包络呼吸；`arc()` 增加 `dim` 亮度系数，主弧与光晕同比缩放；新增 `ColorTween`（300ms smoothstep）为温度弧与电量环做颜色过渡；`drawFlow()` 改名 `drawChargeFlow()`，改为沿整圈匀速转动的 SweepGradient 彗星并新增 `chargeFade` 淡入淡出；`setValues` 去掉温度上下限两个参数，`refresh()` 移除会话温度极值统计。
- 依赖核查：未新增任何 import 语句、第三方库、字体、图标、位图素材或外部链接（`kotlin.math.cos`/`PI` 为 Kotlin 标准库全限定调用，与在用的 `kotlin.math.sqrt` 同源）；圆弧仍由平台 `Canvas.drawArc` 自绘，流光仍用平台 `SweepGradient`。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-13 逐版本增量复核（v2.0.6）
- 范围：仍只改 `RearScreenActivity` 的 `DualRingView`——充电动画由「SweepGradient 彗星流光」改为 `drawChargeDots()`：三个绿色亮点沿电量环等分 120° 匀速旋转，实心圆（外光晕 + 偏白亮核），无拖尾、无渐变；删除 `flowShader()`/`flowShaderRef`/`flowShaderTail`/`flowMatrix`/`chargeFade`/`battColorTween` 与 `chargeGreen` 常量，电量填充色回归主题 `batteryColor`；新增 `ringBright()` 用平台 `android.graphics.Color.colorToHSV/HSVToColor` 提亮三路圆弧（色相不变），轨道透明度 12%→18%。
- 依赖核查：未新增任何 import 语句（`Color` 早已在文件头导入，`Math.toRadians` 来自 JDK `java.lang`）、无第三方库、字体、图标、位图素材或外部链接；圆弧仍由平台 `Canvas.drawArc` 自绘，亮点为 `Canvas.drawCircle`。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-13 逐版本增量复核（v2.0.7）
- 范围：① `Prefs` 新增背屏效果预览总开关与分项 bitmask 常量/读写；② `MainActivity` 首页新增「背屏」分类卡，`openSubMenu` 条目改为 Any 并新增 SwitchEntry 开关行与 `buildSwitchTile`/`buildRearMenuEntries`；③ `ChargeActivity` 移除能量中枢里背屏投放/定位图两行及其状态胶囊字段与刷新方法；④ `RearScreenActivity.DualRingView.setValues` 增加掩码参数、onDraw 绿点受 dotsEnabled 控制、`refresh()` 预览模式注入演示数据。
- 依赖核查：未新增任何 import 语句、第三方库、字体、图标、位图素材或外部链接；开关行仍用平台 `TextView`/`ImageView`/`GradientDrawable` 自绘，图标复用已有 `R.drawable.*` 资源。位运算为 Kotlin 标准库。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-13 逐版本增量复核（v2.0.8）
- 范围：仅 `MainActivity`——`SwitchEntry` 增加 `enabled` 门控；`buildSwitchTile` 由文字状态胶囊改为 iOS 拨动开关（`FrameLayout` + 两个 `View` + `GradientDrawable`，`ValueAnimator` 驱动 thumb 平移与 track 颜色 `lerp`），整行单一 `OnClickListener`；`buildRearMenuEntries` 总开关联动清空/恢复 mask、分项开关增 `enabled` 守卫；`openSubMenu` 收集刷新闭包统一重绘。
- 依赖核查：未新增任何 import（`ValueAnimator`/`DecelerateInterpolator`/`Color`/`FrameLayout`/`View`/`GradientDrawable`/`ViewOutlineProvider` 均为已导入或平台/android.graphics 全限定调用）、无第三方库、字体、图标、位图素材或外部链接；开关完全由平台 View 与 Drawable 自绘。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-13 逐版本增量复核（v2.0.9）
- 范围：仅 `MainActivity.buildRearMenuEntries` 与 `Prefs`、`RearScreenActivity.refresh`——背屏预览与效果预览互斥（onToggle 里互相关闭对方）；删除效果预览里的「定位网格」分项与 `EFF_GRID`/`EFF_ALL` 常量，`wantCalib` 简化为只读 `rearCalibEnabled`；打开效果预览不再回填 `EFF_ALL`，`rearEffectMask` 默认值改 0。
- 依赖核查：未新增任何 import、第三方库、字体、图标、位图素材或外部链接；改动均为 Prefs 读写与布尔/位运算（Kotlin 标准库）。
- 结论：**无未署名项**；本条为逐版本核查留痕。

### 2026-12-29 全区间补核（v1.2.8–v12.9.2，versionCode 20–424）
- 补核方法：对当前 60 个 Kotlin 文件与 4 个 Java 文件的全部 import、`app/build.gradle.kts` / `build.gradle.kts` / `settings.gradle.kts` / `app/libs/` 依赖声明、`app/src/main/res/` 全部 43 个 XML 与 62 个 PNG 资源作全量静态扫描，并逐条比对 CHANGELOG 中 versionCode 20–424 共 405 个版本的变更描述。
- 当前源码第三方 import 白名单：`priv.kit.core`、`com.arthenica.ffmpegkit`、`rikka.shizuku.Shizuku`、`kotlinx.coroutines.runBlocking`、`androidx.core`；其余均为 Android SDK / Kotlin 标准库 / `java.*` / `org.json` / 项目自有类，全部对应第一节已署名组件。
- 关键版本：v11(350) 引入 Kadb、v11.1(354) 引入 Priv Kit 并移除 Kadb、v11.2.4(360) 引入 HiddenApiBypass、v11.3.3(365) 移除 Kadb；v12.8(414)–v12.9.2(424) 顶部悬浮窗与玻璃胶囊均为平台 API 自绘。全部第三方项均已在第一节署名。
- 逐版本核查结论（按 versionCode 升序）：
- v1.2.8 (versionCode 20) · 2026-11-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v1.2.9 (versionCode 21) · 2026-11-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v1.3 (versionCode 22) · 2026-11-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v1.3.1 (versionCode 23) · 2026-11-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v1.3.2 (versionCode 24) · 2026-11-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v1.3.3 (versionCode 25) · 2026-11-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v1.3.4 (versionCode 26) · 2026-11-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v1.3.5 (versionCode 27) · 2026-11-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v1.4 (versionCode 28) · 2026-11-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v1.4.1 (versionCode 29) · 2026-11-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v1.4.2 (versionCode 30) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v1.5 (versionCode 31) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v1.5.1 (versionCode 32) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2 (versionCode 33) · ≤2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.1 (versionCode 34) · ≤2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.1.1 (versionCode 35) · ≤2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.1.2 (versionCode 36) · ≤2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.1.3 (versionCode 37) · ≤2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.1.4 (versionCode 38) · ≤2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.1.5 (versionCode 39) · ≤2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.2 (versionCode 40) · ≤2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.2.1 (versionCode 41) · ≤2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.2.2 (versionCode 42) · ≤2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.2.3 (versionCode 43) · ≤2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.2.4 (versionCode 44) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.2.5 (versionCode 45) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.3 (versionCode 46) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.3.1 (versionCode 47) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.3.2 (versionCode 48) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.4 (versionCode 49) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.5 (versionCode 50) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.5.1 (versionCode 51) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.5.2 (versionCode 52) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.5.3 (versionCode 53) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.5.4 (versionCode 54) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.6 (versionCode 55) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.6.1 (versionCode 56) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.6.2 (versionCode 57) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.6.3 (versionCode 58) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.6.4 (versionCode 59) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.7 (versionCode 60) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.8 (versionCode 61) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.8.1 (versionCode 62) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.8.2 (versionCode 63) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.8.3 (versionCode 64) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.8.4 (versionCode 65) · 2026-11-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v2.9 (versionCode 66) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3 (versionCode 67) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.0.1 (versionCode 68) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.0.2 (versionCode 69) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.0.3 (versionCode 70) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.0.4 (versionCode 71) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.0.5 (versionCode 72) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.0.6 (versionCode 73) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.0.7 (versionCode 74) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.0.8 (versionCode 75) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.0.9 (versionCode 76) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.1 (versionCode 77) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.1.1 (versionCode 78) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.1.2 (versionCode 79) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.1.3 (versionCode 80) · 2026-11-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.1.4 (versionCode 81) · 2026-11-19：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.1.5 (versionCode 82) · 2026-11-19：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.1.6 (versionCode 83) · 2026-11-19：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.1.7 (versionCode 84) · 2026-11-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.1.8 (versionCode 85) · 2026-11-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.2 (versionCode 86) · 2026-11-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.2.1 (versionCode 87) · 2026-11-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.2.2 (versionCode 88) · 2026-11-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.2.3 (versionCode 89) · 2026-11-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.3 (versionCode 90) · 2026-11-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.3.1 (versionCode 91) · 2026-11-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.3.2 (versionCode 92) · 2026-11-21：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.3.3 (versionCode 93) · 2026-11-22：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.3.4 (versionCode 94) · 2026-11-22：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.4 (versionCode 95) · 2026-11-22：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.5 (versionCode 96) · 2026-11-22：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.5.1 (versionCode 97) · 2026-11-22：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.5.2 (versionCode 98) · 2026-11-22：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.6 (versionCode 99) · 2026-11-22：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.7 (versionCode 100) · 2026-11-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.7.1 (versionCode 101) · 2026-11-24：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.7.2 (versionCode 102) · 2026-11-24：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.8 (versionCode 103) · 2026-11-24：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.8.1 (versionCode 104) · 2026-11-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.9 (versionCode 105) · 2026-11-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v3.9.1 (versionCode 106) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v4 (versionCode 107) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v4.0.1 (versionCode 108) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5 (versionCode 109) · ≤2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.0.1 (versionCode 110) · ≤2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.0.2 (versionCode 111) · ≤2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.0.3 (versionCode 112) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.0.4 (versionCode 113) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.0.5 (versionCode 114) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.0.6 (versionCode 115) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.0.7 (versionCode 116) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.0.8 (versionCode 117) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.0.9 (versionCode 118) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.1 (versionCode 119) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.1.1 (versionCode 120) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.1.2 (versionCode 121) · 2026-11-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.1.3 (versionCode 122) · 2026-11-28：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.1.4 (versionCode 123) · 2026-11-28：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.1.5 (versionCode 124) · 2026-11-28：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.1.6 (versionCode 125) · 2026-11-28：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.1.7 (versionCode 126) · 2026-11-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.1.8 (versionCode 127) · 2026-11-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.1.9 (versionCode 128) · 2026-11-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.2 (versionCode 129) · 2026-11-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.2.1 (versionCode 130) · 2026-11-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.2.2 (versionCode 131) · 2026-11-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.2.3 (versionCode 132) · 2026-11-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.2.4 (versionCode 133) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.2.5 (versionCode 134) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.2.6 (versionCode 135) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.3 (versionCode 136) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.4 (versionCode 137) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.5 (versionCode 138) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.6 (versionCode 139) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.6.1 (versionCode 140) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.6.2 (versionCode 141) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.6.3 (versionCode 142) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.6.4 (versionCode 143) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.6.5 (versionCode 144) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.6.6 (versionCode 145) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.6.7 (versionCode 146) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.6.8 (versionCode 147) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.7 (versionCode 148) · 2026-11-30：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.8 (versionCode 149) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.8.1 (versionCode 150) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v5.9 (versionCode 151) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6 (versionCode 152) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.0.1 (versionCode 153) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.0.2 (versionCode 154) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.0.3 (versionCode 155) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.0.4 (versionCode 156) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.1 (versionCode 157) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.1.1 (versionCode 158) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.1.2 (versionCode 159) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.1.3 (versionCode 160) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.1.4 (versionCode 161) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.1.5 (versionCode 162) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.1.6 (versionCode 163) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.2 (versionCode 164) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.2.1 (versionCode 165) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.2.2 (versionCode 166) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.2.3 (versionCode 167) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.2.4 (versionCode 168) · 2026-12-01：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.2.5 (versionCode 169) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.2.6 (versionCode 170) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.2.7 (versionCode 171) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.3 (versionCode 172) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.4 (versionCode 173) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.4.1 (versionCode 174) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.5 (versionCode 175) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.6 (versionCode 176) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.6.1 (versionCode 177) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.6.2 (versionCode 178) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.6.3 (versionCode 179) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.7 (versionCode 180) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.7.1 (versionCode 181) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.7.2 (versionCode 182) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.8 (versionCode 183) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.8.1 (versionCode 184) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.8.2 (versionCode 185) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.8.3 (versionCode 186) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.9 (versionCode 187) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.9.1 (versionCode 188) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.9.2 (versionCode 189) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.9.3 (versionCode 190) · 2026-12-02：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.9.4 (versionCode 191) · 2026-12-03：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.9.5 (versionCode 192) · 2026-12-03：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.9.6 (versionCode 193) · 2026-12-03：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.9.7 (versionCode 194) · 2026-12-03：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.9.8 (versionCode 195) · 2026-12-03：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v6.9.9 (versionCode 196) · 2026-12-03：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7 (versionCode 197) · 2026-12-03：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.0.1 (versionCode 198) · 2026-12-03：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.0.2 (versionCode 199) · 2026-12-04：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.0.3 (versionCode 200) · 2026-12-04：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.0.4 (versionCode 201) · 2026-12-04：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.0.5 (versionCode 202) · 2026-12-04：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.1 (versionCode 203) · 2026-12-04：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.2 (versionCode 204) · 2026-12-04：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.3 (versionCode 205) · 2026-12-04：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.3.1 (versionCode 206) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.4 (versionCode 207) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.4.1 (versionCode 208) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.4.2 (versionCode 209) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.4.3 (versionCode 210) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.4.4 (versionCode 211) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.5 (versionCode 212) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.6 (versionCode 213) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.6.1 (versionCode 214) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.6.2 (versionCode 215) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.6.3 (versionCode 216) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.6.4 (versionCode 217) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v7.6.5 (versionCode 218) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8 (versionCode 219) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.0.1 (versionCode 220) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.0.2 (versionCode 221) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.0.3 (versionCode 222) · 2026-12-06：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.0.4 (versionCode 223) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.0.5 (versionCode 224) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.1 (versionCode 225) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.2 (versionCode 226) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.2.1 (versionCode 227) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.3 (versionCode 228) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.3.1 (versionCode 229) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.3.2 (versionCode 230) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.3.3 (versionCode 231) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.3.4 (versionCode 232) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.3.5 (versionCode 233) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.3.6 (versionCode 234) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.3.7 (versionCode 235) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.3.8 (versionCode 236) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.3.9 (versionCode 237) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.4 (versionCode 238) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.5 (versionCode 239) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.6 (versionCode 240) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.6.1 (versionCode 241) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.6.2 (versionCode 242) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.6.3 (versionCode 243) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.6.4 (versionCode 244) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.6.5 (versionCode 245) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.6.6 (versionCode 246) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.6.7 (versionCode 247) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.6.8 (versionCode 248) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.6.9 (versionCode 249) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.7 (versionCode 250) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.7.1 (versionCode 251) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.7.2 (versionCode 252) · 2026-12-07：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.8 (versionCode 253) · 2026-12-08：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.8.1 (versionCode 254) · 2026-12-08：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.8.2 (versionCode 255) · 2026-12-08：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.8.3 (versionCode 256) · 2026-12-08：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.8.4 (versionCode 257) · 2026-12-09：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.8.5 (versionCode 258) · 2026-12-09：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.8.6 (versionCode 259) · 2026-12-09：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.8.7 (versionCode 260) · 2026-12-09：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.8.8 (versionCode 261) · 2026-12-09：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.8.9 (versionCode 262) · 2026-12-09：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.9 (versionCode 263) · 2026-12-09：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.9.1 (versionCode 264) · 2026-12-09：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.9.2 (versionCode 265) · 2026-12-09：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.9.3 (versionCode 266) · 2026-12-09：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.9.4 (versionCode 267) · 2026-12-09：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v8.9.5 (versionCode 268) · 2026-12-10：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9 (versionCode 269) · 2026-12-10：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.1 (versionCode 270) · 2026-12-10：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.1.1 (versionCode 271) · 2026-12-10：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.1.2 (versionCode 272) · 2026-12-10：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.2 (versionCode 273) · 2026-12-10：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.3 (versionCode 274) · 2026-12-11：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.4 (versionCode 275) · 2026-12-11：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.4.1 (versionCode 276) · 2026-12-11：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.4.2 (versionCode 277) · 2026-12-12：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.4.3 (versionCode 278) · 2026-12-12：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.4.4 (versionCode 279) · 2026-12-12：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.4.5 (versionCode 280) · 2026-12-12：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.4.6 (versionCode 281) · 2026-12-13：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.4.7 (versionCode 282) · 2026-12-13：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.5 (versionCode 283) · 2026-12-13：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.5.1 (versionCode 284) · 2026-12-13：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.5.2 (versionCode 285) · 2026-12-13：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.5.3 (versionCode 286) · 2026-12-13：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.5.4 (versionCode 287) · 2026-12-13：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.5.5 (versionCode 288) · 2026-12-13：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.6 (versionCode 289) · 2026-12-13：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.6.1 (versionCode 290) · 2026-12-13：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.7 (versionCode 291) · 2026-12-13：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.8 (versionCode 292) · 2026-12-14：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.8.1 (versionCode 293) · 2026-12-15：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.8.2 (versionCode 294) · 2026-12-15：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.8.3 (versionCode 295) · 2026-12-16：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.8.4 (versionCode 296) · 2026-12-16：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.9 (versionCode 297) · 2026-12-16：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.9.1 (versionCode 298) · 2026-12-16：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.9.2 (versionCode 299) · 2026-12-16：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.9.3 (versionCode 300) · 2026-12-16：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.9.4 (versionCode 301) · 2026-12-16：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.9.5 (versionCode 302) · 2026-12-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.9.6 (versionCode 303) · 2026-12-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.9.7 (versionCode 304) · 2026-12-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v9.9.8 (versionCode 305) · 2026-12-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10 (versionCode 306) · 2026-12-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.0.1 (versionCode 307) · 2026-12-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.0.2 (versionCode 308) · 2026-12-17：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.1 (versionCode 309) · 2026-12-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.1.1 (versionCode 310) · 2026-12-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.1.2 (versionCode 311) · 2026-12-18：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.1.3 (versionCode 312) · 2026-12-19：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.1.4 (versionCode 313) · 2026-12-19：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.1.5 (versionCode 314) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.1.6 (versionCode 315) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.1.7 (versionCode 316) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.1.8 (versionCode 317) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.1.9 (versionCode 318) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.2 (versionCode 319) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.3 (versionCode 320) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.4 (versionCode 321) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.4.1 (versionCode 322) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.4.2 (versionCode 323) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.4.3 (versionCode 324) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.4.4 (versionCode 325) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.4.5 (versionCode 326) · 2026-12-20：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.4.6 (versionCode 327) · 2026-12-21：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.5 (versionCode 328) · 2026-12-22：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.5.1 (versionCode 329) · 2026-12-22：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.5.2 (versionCode 330) · 2026-12-22：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.5.3 (versionCode 331) · 2026-12-22：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.5.4 (versionCode 332) · 2026-12-22：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.5.5 (versionCode 333) · 2026-12-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.6 (versionCode 334) · 2026-12-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.6.1 (versionCode 335) · 2026-12-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.6.2 (versionCode 336) · 2026-12-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.6.3 (versionCode 337) · 2026-12-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.6.4 (versionCode 338) · 2026-12-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.6.5 (versionCode 339) · 2026-12-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.6.6 (versionCode 340) · 2026-12-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.7 (versionCode 341) · 2026-12-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.7.1 (versionCode 342) · 2026-12-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.7.2 (versionCode 343) · 2026-12-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.7.3 (versionCode 344) · 2026-12-23：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.7.4 (versionCode 345) · 2026-12-24：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.7.5 (versionCode 346) · 2026-12-24：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.7.6 (versionCode 347) · 2026-12-24：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.7.7 (versionCode 348) · 2026-12-24：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v10.7.8 (versionCode 349) · 2026-12-24：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11 (versionCode 350) · 2026-12-24：无新增未署名第三方代码、库、字体或素材；新增 Kadb（Apache-2.0，已署名）内置 ADB 客户端，移除后不再随包分发；**无未署名项**。
- v11.0.1 (versionCode 351) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.0.2 (versionCode 352) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.0.3 (versionCode 353) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.1 (versionCode 354) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；新增 Priv Kit（Apache-2.0，作者 lisonge，已署名）与 GKD 界面参考，移除 Kadb；**无未署名项**。
- v11.1.1 (versionCode 355) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.2 (versionCode 356) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.2.1 (versionCode 357) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.2.2 (versionCode 358) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.2.3 (versionCode 359) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.2.4 (versionCode 360) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；新增 HiddenApiBypass 4.3（Apache-2.0，LSPosed，已署名，以本地 AAR 引入）；**无未署名项**。
- v11.2.5 (versionCode 361) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.3 (versionCode 362) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.3.1 (versionCode 363) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.3.2 (versionCode 364) · 2026-12-25：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.3.3 (versionCode 365) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；移除 Kadb，改用 priv-core 0.25.1 + HiddenApiBypass 4.3（均已署名）；**无未署名项**。
- v11.3.4 (versionCode 366) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.4 (versionCode 367) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.5 (versionCode 368) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.6 (versionCode 369) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.7 (versionCode 370) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.8 (versionCode 371) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v11.9 (versionCode 372) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12 (versionCode 373) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.0.1 (versionCode 374) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.1 (versionCode 375) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；指纹解锁使用系统平台 BiometricPrompt，未引入第三方库；**无未署名项**。
- v12.1.1 (versionCode 376) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.2 (versionCode 377) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.2.1 (versionCode 378) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；移除指向 Priv Kit 文档站的外链，改为内置教程页，无新增第三方；**无未署名项**。
- v12.2.2 (versionCode 379) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.2.3 (versionCode 380) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.2.4 (versionCode 381) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.3 (versionCode 382) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.4 (versionCode 383) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.4.1 (versionCode 384) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.4.2 (versionCode 385) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.4.3 (versionCode 386) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.4.4 (versionCode 387) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.4.5 (versionCode 388) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.4.6 (versionCode 389) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.4.7 (versionCode 390) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.4.8 (versionCode 391) · 2026-12-26：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.4.9 (versionCode 392) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.5 (versionCode 393) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.5.1 (versionCode 394) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.5.2 (versionCode 395) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.5.3 (versionCode 396) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.5.4 (versionCode 397) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.5.5 (versionCode 398) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.5.6 (versionCode 399) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.5.7 (versionCode 400) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.5.8 (versionCode 401) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.5.9 (versionCode 402) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.6 (versionCode 403) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.6.1 (versionCode 404) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.7 (versionCode 405) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.7.1 (versionCode 406) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.7.2 (versionCode 407) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.7.3 (versionCode 408) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.7.4 (versionCode 409) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.7.5 (versionCode 410) · 2026-12-27：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.7.6 (versionCode 411) · 2026-12-28：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.7.7 (versionCode 412) · 2026-12-28：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.7.8 (versionCode 413) · 2026-12-28：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.8 (versionCode 414) · 2026-12-29：无新增未署名第三方代码、库、字体或素材；新增顶部悬浮窗与 GlassCapsuleDrawable 液体玻璃，纯平台 API 自绘；**无未署名项**。
- v12.8.1 (versionCode 415) · 2026-12-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.8.2 (versionCode 416) · 2026-12-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.8.3 (versionCode 417) · 2026-12-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.8.4 (versionCode 418) · 2026-12-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.8.5 (versionCode 419) · 2026-12-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.8.6 (versionCode 420) · 2026-12-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.8.7 (versionCode 421) · 2026-12-29：无新增未署名第三方代码、库、字体或素材；**无未署名项**。
- v12.9 (versionCode 422) · 2026-12-29：无新增未署名第三方代码、库、字体或素材；顶部悬浮窗接入紧凑型 RollTextView 逐位滚轮，纯项目自有代码；**无未署名项**。
- v12.9.1 (versionCode 423) · 2026-12-29：无新增未署名第三方代码、库、字体或素材；固定胶囊总宽、内部三段等权分配，纯布局调整；**无未署名项**。
- v12.9.2 (versionCode 424) · 2026-12-29：无新增未署名第三方代码、库、字体或素材；竖/横屏独立固定宽度模型，纯布局调整；**无未署名项**。
### 2026-12-29 逐版本增量复核（v13，versionCode 426）
- 范围：新增 `BatteryHealth.kt`（系统电量计读取与快照缓存）、`BuiltInAdb.kt` 白名单新增固定 sysfs 节点与 `dumpsys battery` 过滤命令、`ChargeHistory.kt` 会话扩展与 CSV 两列、`ChargeHistoryActivity.kt` 电池卡片、`RearScreenActivity.kt` / `ChargingService.java` 拔电边沿异步采集。
- 依赖核查：新增 import 全部来自 Android SDK（android.content.Context、org.json、java.io.File、java.util.concurrent）与项目自有类；无新增第三方库、字体、图标、位图素材或外部链接；内置 ADB 白名单仅开放固定电量计节点，未引入第三方代码。
- 结论：**无未署名项**；本节首段文件计数同步为 60 个 Kotlin。
### 2026-12-29 逐版本增量复核（v13.0.1，versionCode 427）
- 范围：新增 `BatteryHealth.kt` 中 dumpsys battery 的 Charge counter / level 电量计折算与相邻采样增量校准、充电历史等效循环折算、标称容量兜底；`BuiltInAdb.kt` 白名单新增一条固定 `dumpsys battery | grep -E Charge counter|level:` 命令；`ChargeHistoryActivity.kt` 卡片口径说明。
- 依赖核查：新增 import 全部来自 Android SDK（android.os.Build 等）与项目自有类；无新增第三方库、字体、图标、位图素材或外部链接；白名单仅开放固定 dumpsys 过滤命令，未引入第三方代码。
- 结论：**无未署名项**；源码文件计数保持 60 个 Kotlin。
## 七、桌面端（VideoComboDesktop）第三方组件与代码署名

> 本节随桌面端 v1.1.0 新增。Android 端不包含下列桌面端组件，本署名文件各副本保持同一份内容。

### Pulse（yftx888/Pulse）— 充电检测模型移植
- 来源：https://github.com/yftx888/Pulse
- 原作者：yftx（Copyright (c) 2026 yftx）
- 许可：MIT License（许可全文见下）
- 用途：桌面端「充电监控」的电池/充电检测模型移植自其 `src/power_state.h`（ClassifyBattery / AcDischargeDebounce / BatteryRateKnown）与 `src/metrics.cpp`（ReadBattery / UpdateBattery）：
  - `src/main/kotlin/com/tools/desktop/PulsePower.kt`：按原规则逐条改写为 Kotlin（方向冲突、插电放电、未知速率、纯电池判定、去抖时序），仅做语言移植与可空/命名调整，未改变判定分支与阈值
  - `src/main/kotlin/com/tools/desktop/Battery.kt`：按 UpdateBattery 流程实现 30s 指数平滑、剩余/充满/到 20% 估算、拔电后平均功率（离电积分）与系统续航兜底
  - `src/main/kotlin/com/tools/desktop/PulseNative.kt`：对齐其取数路径，用 Win32 电源 API（CallNtPowerInformation / GetSystemPowerStatus / PowerGetActiveScheme / PowerReadFriendlyName / PowerGetEffectiveOverlayScheme）读取原始数据
- 未包含：Pulse 的界面渲染、网络延迟探测、Energy Meter/GPU 功耗、帧数（ETW）、任务栏嵌入等其余模块
- MIT 许可全文（原样保留）：

```
MIT License

Copyright (c) 2026 yftx

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### JNA（net.java.dev.jna:jna:5.14.0）
- 来源：https://github.com/java-native-access/jna
- 原作者：Todd Fast、Timothy Wall 及 JNA 贡献者
- 许可：Apache-2.0 或 LGPL-2.1-or-later（双许可，任选其一；本项目按 Apache-2.0 署名）
- 用途：在 JVM 中直接调用 Win32 电源 API（powrprof.dll / kernel32.dll）；随桌面端可执行 jar 分发

### 桌面端既有组件（仅列出，不随 Android 分发）
- JavaFX / OpenJFX 21.0.2 — https://openjfx.io/ — Oracle / OpenJFX 社区 — GPL-2.0 with Classpath Exception — 随 jpackage 产物分发
- Kotlin 标准库 1.9.24 — https://kotlinlang.org/ — JetBrains s.r.o. — Apache-2.0
- FFmpeg — https://ffmpeg.org/ — FFmpeg Team — LGPL-2.1-or-later — 以外部命令行程序方式调用，不随包分发二进制
