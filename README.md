# TV 云同步 32 位构建

本仓库用于发布 32 位 Android TV APK。源码改动保存在 [TV-cloud](https://github.com/zhao968/TV-cloud) 的补丁中，基于 [wobuhui666/TV](https://github.com/wobuhui666/TV) 的 `ui/apple-tv-redesign` 分支。

APK 的服务器地址由用户在登录窗口自行填写；未内置任何服务地址或账号。仅提供登录，不提供注册。后台现有接口列表可在来源配置页通过“拉取接口”选择。

安装包使用独立签名和 `com.zhao968.android.tv` 包名，可与原版并存。HTTP 会明文传输密码及所选网盘 Cookie；登录窗口会显示风险提示，Cookie 同步默认关闭。

最新安装包放在 GitHub Releases 的 `v5.8.7-cloud3-32bit` 版本中。此版点击观看历史时直接按原集数和时间点续播，兼容云同步后播放链接变化；同时保留此前的接口弹窗与即时同步修复。与前版使用同一签名，可覆盖升级。该仓库不存放签名密钥、登录信息或网盘 Cookie。
