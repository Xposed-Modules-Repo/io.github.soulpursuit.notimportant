# 澎湃OS-不重要通知（HyperOS 4 / OS4）

An LSPosed module that restores MIUI's legacy “unimportant notifications” on HyperOS 4 / OS4 (Android 17).

在 Xiaomi 17 Pro Max（`popsicle`，OS4.0.8.0.XPBCNXM，Android 17）上恢复 MIUI 经典「不重要通知」体验，支持逐应用与逐通知类别规则。模块不拦截通知，只调用系统原生的折叠与静音能力；被收纳的通知仍完整保留在通知栏的「更多通知」中。

## 功能

- 自动评分 + 逐应用规则（自动 / 重要 / 不重要），判定「重要 / 不重要」。
- 逐类别规则：长按菜单类别操作条或类别设置页，可单独设置该类别的重要/不重要；优先级为类别规则 > 应用规则 > 系统/自动规则。
- 不重要通知：折叠进「更多通知」、不响铃、不振动、不弹 Heads-up、锁屏不显示。
- 「更多通知」内部沿用系统原生分组：同一应用保留组头，点击展开后按时间排列；组内有新通知时该应用组整体按最新时间前移。
- 长按通知菜单：应用状态按钮（设为重要 / 设为不重要）+ 下方类别操作条（显示类别名称，可直接切换该类别）。
- 设置入口：设置 → 通知与状态栏 → 页面底部「不重要通知」，可调自动分类、首批保护、学习期、收纳阈值、详细日志等。

## 环境

- HyperOS 4 / OS4（Android 17），已在 Xiaomi 17 Pro Max 验证。
- LSPosed 需支持 libxposed Modern API 101+（`targetApiVersion=102`，推荐使用支持 API 102 的最新版）；仅支持 legacy API 82 的旧框架无法加载本模块。
- 作用域：`com.android.systemui`、`com.android.settings`。
- 不需要系统签名，也不需要 adb。

## 安装

1. 安装 APK（0.5.0 及之后版本签名一致，可直接覆盖升级）。
2. 在 LSPosed 管理器中启用本模块，作用域勾选 `com.android.systemui` 和 `com.android.settings`。
3. 重启手机（或至少重启 SystemUI / Settings）。
4. 打开 设置 → 通知与状态栏 → 底部「不重要通知」，确认「启用不重要通知」已打开。

> 0.6.0 起模块入口迁移到 `META-INF/xposed/java_init.list`（Modern API）。0.4.5 起包名为 `io.github.soulpursuit.notimportant`，可直接覆盖升级；0.4.4 及更早版本使用旧包名，需先卸载再安装。规则保存在系统设置中，正常升级不会丢失。

## 使用

- 总开关与参数：设置 → 通知与状态栏 → 不重要通知。
- 逐应用规则：设置 → 应用通知管理 → 选择应用 → 通知页底部「不重要通知」。
- 快捷切换：长按通知（或展开悬浮菜单），点击「设为不重要 / 设为重要」；下方类别操作条可单独设置当前类别。
- 类别规则：设置 → 应用通知管理 → 选择应用 → 点进通知类别 → 底部「不重要通知 → 类别过滤规则」。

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

### 0.6.1

- 修复 OS4.0.8 上不重要通知 Heads-up 拦截失效：`VisualInterruptionDecisionProviderImpl$DecisionImpl` 构造器变为 `(String, boolean)`，旧代码按 3 参数构造会抛 `NoSuchMethodError`；现按运行时构造器签名自动适配。
- 减少设置页进程中对 `MiuiBaseNotifUtil` 的无意义探测日志。
- 功能、配置键与已有规则不变，可直接覆盖 0.5.0。

### 0.6.0

- 从 legacy Xposed API 82 迁移到 libxposed Modern API 102（`minApiVersion=101` / `targetApiVersion=102`）。
- 入口改为 `META-INF/xposed/java_init.list`，作用域与模块描述改由 `META-INF/xposed/scope.list`、`android:description` 提供；旧的 `assets/xposed_init` 与相关 meta-data 已移除。
- 功能、配置键与判定逻辑保持不变。

### 0.5.0

- 新增按「通知类别」单独设置重要/不重要：类别规则优先于应用规则。
- 长按菜单新增类别操作条（类别名称过长自动滚动；无类别时显示「类别：无 / 无法单独设置」）。
- 通知类别设置页底部新增「类别过滤规则」（自动 / 重要 / 不重要）。
- 修改类别规则后立即重新分类，无需手动刷新。

### 0.4.5

- 首个公开发布版本。
- 包名调整为 `io.github.soulpursuit.notimportant`，配置键前缀改为 `hyperos_notimportant_`，使用发布专用签名。
- 由于包名和配置键变化，需要先卸载旧版，逐应用规则需重新设置一次。
- 功能与 0.4.4 相同。

### 0.4.4

- 修复「更多通知」内分组被 MIUI `notifPromoter` 拆散的问题，组头得以保留。

### 0.4.2 / 0.4.3

- 「更多通知」内按应用显示原生组头；补充 SystemUI 重启后的恢复逻辑。
