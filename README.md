# 三重奏 <img alt="version" src="https://img.shields.io/badge/v12.2.1-378-blue?style=flat-square">

**视频无损分割 + 充电监控 + 小米背屏面板**，一个 APP，统一主题与功能入口。

[下载最新版](../../releases/latest) · [更新日志](CHANGELOG.md) · [署名与声明](THIRD_PARTY_NOTICES.md)

## 主要功能

| 场景 | 能力 |
| --- | --- |
| 视频分割 | 关键帧对齐无损切割、长段自适应重切、删除原视频、分割历史与连续播放、存储分析、命名模板、状态栏进度 |
| 充电监控 | 实时功率 / 电流 / 电压 / 温度 / 电量、充满与耗尽预估、功率曲线、会话统计、充电历史 |
| 背屏面板 | 小米妙享背屏常驻面板、充电动画、相机避让、锁屏点亮未解锁时保持显示 |
| 通知与自启 | 插电自动显示实时通知、拔电自动收起、开机自启、后台保活 |
| 在线更新 | 启动静默检测、多源更新、SHA-256 校验、一键下载安装 |
| 隐私与备份 | 分割历史/隐藏视频支持 4 位 PIN 或指纹访问锁、配置备份与恢复、完整性校验 |
| 主题外观 | 预设主题 / 壁纸取色 / 自定义色、深浅色模式、桌面图标底色跟随主题 |

包名 `com.tools.combo`，可与「视频分割」「充电岛」单功能版并存安装。

## 下载

前往 [Releases](../../releases/latest) 下载最新 `VideoCombo-x.y.z.apk` 直接安装。Release 是唯一的正式下载渠道，每个版本都附有 SHA-256 校验信息。

## 仓库结构

根目录只保留最新版与文档/元数据，历史安装包已归档，避免文件列表冗长：

| 路径 | 说明 |
| --- | --- |
| `VideoCombo-12.2.1.apk` | 最新 Android 安装包（对应 versionCode 378） |
| `version.json` | Android 应用内更新元数据 |
| `desktop-version.json` | 桌面端更新元数据 |
| `CHANGELOG.md` | 全版本更新日志 |
| `THIRD_PARTY_NOTICES.md` | 第三方组件与署名声明 |
| `archive/apk/` | 历史 Android 安装包归档（仅作留档；下载请一律使用 Releases） |

<details>
<summary>更新源与版本规则</summary>

应用内检查更新读取 Release 上的 `version.json`，直连失败时自动回退镜像源。字段说明：`versionCode`（整数递增）、`versionName`、`url`（APK 地址）、`notes`（更新说明）。

版本号 `v主.次.修 (versionCode N)` 为三段式语义化版本：主版本仅在架构级重构/起点递增（可超个位数）、次版本在功能/行为明显变化时递增且修订归零、修订位在小修复/小调整时递增；修订满 10 进次、次满 10 进主，次/修恒个位（如 `10.1.9 → 10.2.0 → 11.0.0`）；`versionCode` 每次发版 +1。历史版本已按此规则统一重排，新旧映射见仓库根目录「版本号重排映射表.md」。

</details>

<details>
<summary>署名与声明</summary>

第三方组件、参考机制与逐版本核查记录见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

v11.1.0 起内置 ADB 授权改用 **Priv Kit**（https://github.com/priv-kit/priv-kit ，原作者 lisonge，Apache-2.0），参考 GKD 方案实现免 Shizuku 的无线调试配对与 shell 特权服务；完整第三方署名见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

「片段库」界面栅格（8dp 基准间距、48dp 最小触控目标、四级文字层级）参考 **Google Material Design 3** 的公开设计规范（https://m3.material.io ，文档授权 CC BY 4.0），仅借鉴设计原则，未引用其代码、字体或图标素材；本项目排版实现全部自研。

纯免费，仅供个人使用，不做任何商用。

</details>
