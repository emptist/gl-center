# Mob — BEAM-on-Device 移动框架生态

> 创建日期：2026-12-02
> 定位：Mob 框架完整插件矩阵速查，避免"重复造轮子"
> 触发场景：iOS 真机 crash 调试 → 发现 Mob 生态比想象中大得多，许多场景直接找 `mob_xxx` 包

---

## 1. 框架核心

Mob 是 **BEAM-on-device** 移动框架——OTP runtime 直接嵌入 iOS/Android app bundle，无需后端服务器。UI 用 SwiftUI（iOS）和 Compose（Android）渲染，通过薄 NIF 桥接。

| 包 | 版本 | 下载 | 用途 |
|---|---|---|---|
| [`mob`](https://hex.pm/packages/mob) | 0.7.20 | — | 框架核心：Screen（GenServer）、路由、UI host |
| [`mob_dev`](https://hex.pm/packages/mob_dev) | 0.7.35 | 14k | 开发工具：`mix mob.deploy`、`mix mob.devices`、签名构建 |
| [`mob_new`](https://hex.pm/packages/mob_new) | 0.6.24 | 10k | `mix archive install hex mob_new` 项目脚手架 |

**版本速记**：`mob` 0.7.x 是 **plugin-extraction major**（2026-06），核心平台 API 被拆成 `mob_xxx` 插件。

---

## 2. 插件矩阵（全部 `mob_` 前缀）

### 2.1 平台能力插件（从核心拆出）

这些是 `mob 0.7.0` 从核心模块提取的，功能成熟，稳定：

| 包 | 版本 | 下载 | 功能 | speak_engl 用到? |
|---|---|---|---|---|
| [`mob_speech`](https://hex.pm/packages/mob_speech) | 0.1.1 | 280 | STT：Android SpeechRecognizer / iOS SFSpeechRecognizer | ✅ 已启用 |
| [`mob_biometric`](https://hex.pm/packages/mob_biometric) | 0.2.0 | 2.4k | Face ID / Touch ID / 指纹 | — |
| [`mob_bluetooth`](https://hex.pm/packages/mob_bluetooth) | 0.5.0 | 1.4k | BLE 发现 + SPP/HFP/HID | — |
| [`mob_camera`](https://hex.pm/packages/mob_camera) | 0.2.0 | 3.2k | 拍照 + 实时预览 + 帧流 | — |
| [`mob_location`](https://hex.pm/packages/mob_location) | 0.3.0 | 2.5k | GPS + 网络定位 | — |
| [`mob_notify`](https://hex.pm/packages/mob_notify) | 0.2.1 | 1.2k | 本地 + 推送通知（设备端） | — |
| [`mob_photos`](https://hex.pm/packages/mob_photos) | 0.3.0 | 764 | PhotoLibrary picker | — |
| [`mob_scanner`](https://hex.pm/packages/mob_scanner) | 0.1.8 | 973 | QR / 条码扫描 | — |

### 2.2 媒体与音频

| 包 | 版本 | 功能 | 备注 |
|---|---|---|---|
| [`mob_audio_capture`](https://hex.pm/packages/mob_audio_capture) | 0.2.0 | 全局音频捕获（Android MediaProjection） | 测试探针，meter 其他 app 输出 |
| [`mob_audio_io`](https://hex.pm/packages/mob_audio_io) | 0.1.0 | 低延迟音频流（AAudio / RemoteIO） | C ABI 给自研 DSP |
| [`mob_media`](https://hex.pm/packages/mob_media) | 0.1.0 | PCM / 视频帧解码 | Speech-to-text 前处理 |

### 2.3 安全与存储

| 包 | 版本 | 功能 |
|---|---|---|
| [`mob_secure_store`](https://hex.pm/packages/mob_secure_store) | 0.1.0 | iOS Keychain / Android EncryptedSharedPreferences |

### 2.4 网络与后端

| 包 | 版本 | 功能 |
|---|---|---|
| [`mob_push`](https://hex.pm/packages/mob_push) | 0.2.4 | 服务端 APNs + FCM |
| [`mob_deliver`](https://hex.pm/packages/mob_deliver) | 0.4.0 | OTA BEAM 热更新（JIT screen delivery） |
| [`mob_deliver_server`](https://hex.pm/packages/mob_deliver_server) | 0.2.0 | 服务端签名 + 分发 |

### 2.5 传感器与硬件

| 包 | 版本 | 功能 |
|---|---|---|
| [`mob_sensors`](https://hex.pm/packages/mob_sensors) | 0.2.0 | 全部手机传感器 + 计步历史 |
| [`mob_nfc`](https://hex.pm/packages/mob_nfc) | 0.1.5 | CoreNFC / Android NfcAdapter |
| [`mob_midi`](https://hex.pm/packages/mob_midi) | 0.4.0 | CoreMIDI + android.media.midi |

### 2.6 其他

| 包 | 版本 | 功能 |
|---|---|---|
| [`mob_ash`](https://hex.pm/packages/mob_ash) | 0.1.3 | Ash 资源驱动 Mob 屏幕 |
| [`mob_background`](https://hex.pm/packages/mob_background) | 0.3.1 | iOS silent audio session + Android foreground service |
| [`mob_mishka`](https://hex.pm/packages/mob_mishka) | 0.2.0 | Mishka Chelekom composites |
| [`mob_nx_eigen`](https://hex.pm/packages/mob_nx_eigen) | 0.1.2 | Eigen CPU Nx backend（on-device ML） |
| [`mob_print`](https://hex.pm/packages/mob_print) | 0.1.0 | PDF 打印对话框 |
| [`mob_rapier`](https://hex.pm/packages/mob_rapier) | 0.1.0 | Rapier 3D physics Rustler NIF |
| [`mob_scene3d`](https://hex.pm/packages/mob_scene3d) | 0.2.1 | 声明式 3D 场景（Filament 渲染） |
| [`mob_screencast`](https://hex.pm/packages/mob_screencast) | 0.1.3 | ReplayKit / MediaProjection H264 |
| [`mob_sms`](https://hex.pm/packages/mob_sms) | 0.2.4 | MFMessageComposeViewController |
| [`mob_themes`](https://hex.pm/packages/mob_themes) | 0.1.0 | 默认主题集合 |

---

## 3. 项目结构

```
config :mob, :plugins, [
  :mob_speech,         # 启用 STT
  :mob_biometric,      # 启用 Face ID
  ...
]

config :mob, :trusted_plugins, %{
  mob_speech: "ed25519:...",   # 固定密钥
  ...
}
```

**重要**：`mob.exs` 里的 `:plugins` 和 `:trusted_plugins` 配置决定了编译时会嵌入哪些 native 代码。**每次换设备（或新装）都必须 commit `mob.exs`**——clone 而没有它的项目等于没有插件。

---

## 4. 已踩过的坑

| 坑 | 根因 | 解决 |
|---|---|---|
| `mob_speech` 第一次 STT 启动就 crash | iOS 沙盒需要 `NSMicrophoneUsageDescription` | ios/Info.plist 必须包含此 key |
| `mix mob.deploy` 找不到无线设备 | `ideviceinfo`（libimobiledevice）只走 USB | `devicectl list devices --json-output` 做 fallback |
| provisioning profile 过期（免费 Apple ID） | 7 天自动失效 | `mix mob.provision` 重跑 |
| iOS 启动时 `:os.cmd/1` crash | iOS 沙盒**没有 shell**，`os:cmd` 调 `/bin/sh` → ArgumentError | 全换 BEAM 原生 `file` / `filelib` / `unicode` 模块 |
| `gleam test` runtime 里 `filelib` 未加载 | `filelib` 是 lazy-loaded 模块，gleam test 只加载必要的 | 用 `file` 模块（kernel app 一部分，始终可用） |
| `file:list_dir` 返回 charlist 不是 String | Erlang charlist = `[Int]`，Gleam String = binary | `unicode:characters_to_binary/1` 转换 |

---

## 5. 查 Mob 相关 Hex 包的搜索方式

```
# hex.pm 搜 mob 前缀
https://hex.pm/packages?search=mob_

# 列出所有 mob 包
https://hex.pm/packages?search=mob&sort=recently_updated
```

**当前数量**（2026-12-02）：**36 个** `mob_` 前缀包 + `mob` + `mob_dev` + `mob_new` 三大核心。

## 6. speak_engl 用到的 Mob 组件清单

| 组件 | 用途 |
|---|---|
| `mob` 核心 | Screen (GenServer) 生命周期、UI 渲染、MobViewModel |
| `mob_dev` | 构建、签名、`mix mob.deploy` 部署、`devicectl` 设备发现 |
| `mob_speech` | iOS `SFSpeechRecognizer` / Android `SpeechRecognizer` STT |
| `Mob.Speech` | TTS（iOS `AVSpeechSynthesizer` / Android `TextToSpeech`），emit `{:speech, :done}` |
| `Mob.Audio` | mp3 播放，emit `{:audio, :playback_finished}` |
| `MobSpeech` | STT 高层封装（listen/stop，pause detection → `.final` callback） |
| `mob.exs` | 项目配置（插件激活列表、签名密钥）|
| `iOS/Info.plist` | 权限声明：NSMicrophoneUsageDescription、NSSpeechRecognitionUsageDescription |

---

> **更新规则**：每次 Mob 生态有重大版本变化（核心 0.8.x、新插件、API 破坏性变更），更新此文件。
