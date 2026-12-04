# TV 云同步 32 位构建

本仓库用于发布 32 位 Android TV APK。源码改动保存在 [TV-cloud](https://github.com/zhao968/TV-cloud) 的补丁中，基于 [wobuhui666/TV](https://github.com/wobuhui666/TV) 的 `ui/apple-tv-redesign` 分支。

APK 的服务器地址由用户在登录窗口自行填写；未内置任何服务地址或账号。仅提供登录，不提供注册。后台现有接口列表可在来源配置页通过“拉取接口”选择。

安装包使用独立签名和 `com.zhao968.android.tv` 包名，可与原版并存。HTTP 会明文传输密码及所选网盘 Cookie；登录窗口会显示风险提示，Cookie 同步默认关闭。

最新安装包放在 GitHub Releases 的 `v5.8.7-cloud2-32bit` 版本中。cloud2 修复来源配置弹窗按钮文字，并在登录同步后立即启用接口和刷新历史。cloud3 的历史续播、cloud4 的登录同步排队及 cloud5 的变更后即时同步及 cloud6 的历史直达播放器补丁已在 TV-cloud 发布；本仓库尚未上传这些版本的安装包。该仓库不存放签名密钥、登录信息或网盘 Cookie。
