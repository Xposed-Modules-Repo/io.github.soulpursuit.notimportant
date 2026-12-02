# 澎湃OS-不重要通知（HyperOS 4 / OS4）

An LSPosed module that restores MIUI's legacy “unimportant notifications” on HyperOS 4 / OS4 (Android 17).

在 Xiaomi 17 Pro Max（`popsicle`，OS4.0.8.0.XPBCNXM，Android 17）上恢复 MIUI 经典「不重要通知」体验。模块不拦截通知，只调用系统原生的折叠与静音能力；被收纳的通知仍完整保留在通知栏的「更多通知」中。

## 功能

- 自动评分 + 逐应用规则（自动 / 重要 / 不重要），判定「重要 / 不重要」。
- 不重要通知：折叠进「更多通知」、不响铃、不振动、不弹 Heads-up、锁屏不显示。
- 「更多通知」内部沿用系统原生分组：同一应用保留组头，点击展开后按时间排列；组内有新通知时该应用组整体按最新时间前移。
- 长按通知菜单只有一个状态按钮：已折叠时显示「设为重要」，未折叠时显示「设为不重要」。
- 设置入口：设置 → 通知与状态栏 → 页面底部「不重要通知」，可调自动分类、首批保护、学习期、收纳阈值、详细日志等。

## 环境

- HyperOS 4 / OS4（Android 17），已在 Xiaomi 17 Pro Max 验证。
- LSPosed（Xposed API 93+）。
- 作用域：`com.android.systemui`、`com.android.settings`。
- 不需要系统签名，也不需要 adb。

## 安装

1. 在 LSPosed 管理器中安装并启用本模块，作用域勾选 `com.android.systemui` 和 `com.android.settings`。
2. 重启手机（或至少重启 SystemUI / Settings）。
3. 打开 设置 → 通知与状态栏 → 底部「不重要通知」，确认「启用不重要通知」已打开。

> 本版包名与配置键均与旧版不同，安装前请先卸载旧版；升级后逐应用规则需要重新设置一次。

## 使用

- 总开关与参数：设置 → 通知与状态栏 → 不重要通知。
- 逐应用规则：设置 → 应用通知管理 → 选择应用 → 通知页底部「不重要通知」。
- 快捷切换：长按通知（或展开悬浮菜单），点击「设为不重要 / 设为重要」。

## 已知限制

- 「更多通知」内的分组只对系统中本来就按组收发的通知生效（同一 `groupKey`）；原本没有分组的孤立通知仍是单行，不会强行按包名合成组。
- group summary 本身不折叠；只抑制“所有子通知均已折叠”的 summary 提醒。
- 国际版 / Lite 版 `shouldSuppressFold() == true` 时模块自动跳过 SystemUI hook。
- 暂不处理状态栏图标、角标、气泡的隐藏。
- 暂不支持工作资料 / 多用户独立规则。
- 不 hook `system_server`；声音/振动抑制依赖 SystemUI 的 `MiuiAlertManager` 早期折叠。

## 链接

- 源码与完整说明：<https://github.com/soulpursuit/hyperOSNotImportant>
- 问题反馈：<https://github.com/soulpursuit/hyperOSNotImportant/issues>
- 许可证：GPL-3.0

## 更新日志

### 0.4.5

- 首个公开发布版本。
- 包名调整为 `io.github.soulpursuit.notimportant`，配置键前缀改为 `hyperos_notimportant_`，使用发布专用签名。
- 由于包名和配置键变化，需要先卸载旧版，逐应用规则需重新设置一次。
- 功能与 0.4.4 相同。

### 0.4.4

- 修复「更多通知」内分组被 MIUI `notifPromoter` 拆散的问题，组头得以保留。

### 0.4.2 / 0.4.3

- 「更多通知」内按应用显示原生组头；补充 SystemUI 重启后的恢复逻辑。
