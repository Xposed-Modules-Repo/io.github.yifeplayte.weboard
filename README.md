# WeBoard

<a href="https://github.com/Xposed-Modules-Repo/io.github.yifeplayte.weboard/releases"><img alt="GitHub all releases" src="https://img.shields.io/github/downloads/Xposed-Modules-Repo/io.github.yifeplayte.weboard/total?label=Downloads"></a> <a href="https://github.com/Xposed-Modules-Repo/io.github.yifeplayte.weboard/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.yifeplayte.weboard?label=Release"></a> <a href="https://github.com/YifePlayte/WeBoard/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/YifePlayte/WeBoard?style=flat"></a> <a href="https://github.com/YifePlayte/WeBoard/issues"><img alt="GitHub issues" src="https://img.shields.io/github/issues/YifePlayte/WeBoard"></a> <a href="https://github.com/YifePlayte/WeBoard/blob/main/LICENSE"><img alt="GitHub license" src="https://img.shields.io/github/license/YifePlayte/WeBoard"></a>

用微信输入法（WeType）4.0.5 的拼音引擎接管 Gboard 中文候选的 LSPosed 模块（`io.github.yifeplayte.weboard`）。

> 本仓库仅用于发布模块与更新日志，不包含源代码。源码与问题反馈见 [YifePlayte/WeBoard](https://github.com/YifePlayte/WeBoard)。

## 功能

- 用微信输入法 4.0.5 拼音引擎接管 Gboard 中文候选，支持 26 键与 9 键
- 候选、选词学习、联想、拼写 Plus 与云输入
- 个人词典、常用语、设备关联与跨设备同步
- 剪贴板文字与图片同步
- 模块设置页只用于配置，关闭后不常驻后台；导入、清除、身份与状态同步无需 root，仅重启 Gboard 可选使用 root

## 环境要求

- Android 13+（minSdk 33），仅支持 `arm64-v8a`
- Gboard 与 LSPosed（Xposed API 102）
- 自行准备官方微信输入法 4.0.5 APK：模块不包含、不分发引擎与词库，使用需遵守腾讯条款

## 安装与使用

1. 从 Releases 下载并安装 APK。
2. 在 LSPosed 中启用 WeBoard，作用域勾选 `com.google.android.inputmethod.latin`（Gboard）。
3. 打开 WeBoard，在「微信输入法引擎」导入官方微信输入法 4.0.5 APK。
4. 重启 Gboard 后即可输入中文；已授予 root 时应用内可直接重启 Gboard，无 root 时手动停止 Gboard 即可。
5. 需要跨设备能力时，在「设备关联」中按页面提示关联另一台设备。

## 已知限制

- 引擎库补丁依赖官方微信输入法 4.0.5 固定版本校验，其他版本需等待适配
- Gboard 适配以 18.8.4 为基线；其他版本部分 Hook 失败时会显示提示
- 引擎与词库归腾讯所有，本模块不包含或分发

## 链接

- 源码：https://github.com/YifePlayte/WeBoard
- 问题反馈：https://github.com/YifePlayte/WeBoard/issues
- 上游参考：[yu1745/wetype-ime-linux](https://github.com/yu1745/wetype-ime-linux)、[zhl-HFUT/vtype-linux](https://github.com/zhl-HFUT/vtype-linux)
- 许可：[GPL-3.0](https://github.com/YifePlayte/WeBoard/blob/main/LICENSE)
