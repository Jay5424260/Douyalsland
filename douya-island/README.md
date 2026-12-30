# 豆芽学习岛 DouyaIsland

5 岁孩子综合学习游戏 iOS 版：SwiftUI 壳 + WKWebView 离线网页游戏（11 个场景、预录女孩语音、星星贴纸奖励、进度本地保存）。

- Bundle ID: `com.chao.douya.learningisland`
- 最低 iOS: 15.0，仅 iPhone 竖屏
- 构建: GitHub Actions (macos-15) + XcodeGen，产出未签名 IPA，需用自己的证书签名后安装
- 二进制资源（网页/音频/图标）以 `assets.tar.gz.b64.part*` 形式存放在仓库，CI 构建前解码还原
- 构建产物同时提交到 `dist/ipa.b64.part*`（base64 分片）
