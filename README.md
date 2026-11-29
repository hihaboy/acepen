<p align="center">
  <img src="assets/app_icon.png" width="128" height="128" alt="满分小笔 AcePen 图标" />
</p>

<h1 align="center">满分小笔 AcePen</h1>

<p align="center">
  专为小学生打造的本地优先 AI 学习助手（Android）<br/>
  <strong>AI 语文 + 英语听默写</strong> · <strong>AI 智能错题本</strong> · <strong>100 分任务闯关</strong>
</p>

<p align="center">
  <a href="https://github.com/hihaboy/acepen/releases/latest">
    <img src="https://img.shields.io/github/v/release/hihaboy/acepen?display_name=tag&sort=semver" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Android%20(arm64)-3DDC84?logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/Package-com.zzboy.acepen-2563EB" alt="Package" />
</p>

---

> **说明**：本仓库为 **满分小笔 AcePen** 的官方安装包发布页与版本更新源，仅发布正式签名 APK、更新日志与使用文档，不包含应用源代码。

## 立即下载

前往 [Releases 最新版本页面](https://github.com/hihaboy/acepen/releases/latest) 下载 `acepen-v*.apk` 并安装。

- **推荐设备**：Android 7.0+（已在小米 17 / HyperOS 深度适配）
- **应用内更新**：安装后可在「设置 → 在线检查更新」自动检测并下载安装后续版本

## 核心功能

### 1. AI 语文 + 英语听默写
- **内置离线词库**：涵盖上海小学统编版五四学制（1–5 年级）、全国统编版六三制（1–6 年级）、牛津上海版英语（1–5 年级）与人教版 PEP 英语（3–6 年级）。
- **自定义词表导入**：支持拍照识图提取课本/老师词单、粘贴文本、导入 TXT / CSV。
- **模拟家长离线双语播报**：调用手机系统离线中/英文语音（零费用），支持语速、遍数、停顿倒计时与屏幕常亮防息屏；英语支持 **中→英（默认）、英→英、英+中→英、英→中** 4 种听写模式。
- **拍照 AI 批改与错词闭环**：拍照逐词核对、支持人工点击改判、错词自动进入**明日重点**、累计错次与**二次错词库**，并按 1 / 2 / 4 / 7 / 15 天记忆曲线定期复默。

### 2. AI 智能错题本
- 拍照/相册自由裁剪录题，后台严格串行队列解析（不并发浪费额度）。
- 一图多题逐题拆分、失败单题独立重试、LaTeX 公式渲染、AI 详情页多轮追问、举一反三变式练习与间隔复习提醒。

### 3. 100 分闯关体验与安全保障
- **100 分任务闯关首页**：今日满分能量环、连续打卡、三大通关任务单、二次错词清零进度。
- **手工配置 AI 模型**：不内置固定密钥，支持任意 OpenAI 兼容 API（Base URL / 加密存储 API Key / 模型列表拉取 / 连接测试）。
- **白天 / 夜晚 / 跟随手机主题**：清朗蓝白浅色模式 + 低蓝光深岩暗色模式（防 HyperOS 系统强制反色）。
- **全量数据备份与恢复**：一键导出 `.zip` 备份包（可选含原图或轻量纯数据，默认不含 API Key 防泄密），恢复前 SHA-256 校验，支持合并导入与覆盖恢复（异常自动回滚）。

## 首次使用配置

1. 安装并打开 **满分小笔 AcePen**。
2. 进入「设置 → AI 服务商与秘钥配置」，填写你自己的 OpenAI 兼容 API Base URL、API Key 与支持视觉识图的模型名（如 `gpt-4o-mini`、`qwen-vl-max` 等），点击「测试连接」通过后保存。
3. 进入「听默写」或「错题本」即可开始每日 100 分闯关。

## 版权与第三方许可

- **满分小笔 AcePen**：Copyright (c) 2026 hihaboy. All rights reserved.
- **第三方开源组件致谢**：详见 [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)。
