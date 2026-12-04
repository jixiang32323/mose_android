# mose_android
Mose 手机版是桌面客户端的 Android WebView 版本，复用同一套界面与本地逻辑，并增加了移动布局和原生安全代理。
## 安装
- 安装包：`dist/Mose-Android-1.0.0.apk`
- SHA-256：`EA856EF615965EB9D07E562BDF0108E654699FDF2BC53D8C254F3E9287A2305C`
- 要求：Android 6.0（API 23）及以上，建议使用 Android 10+ 并保持 Android System WebView 为较新版本。
- 首次安装需要在系统设置中允许“安装未知来源应用”。
- APK 使用 Android Debug 证书签名，适合个人安装；不是应用商店发布签名。
## 已适配的功能
- 对话：流式回答、思考过程（移动端隐藏）、联网检索、复制、重新生成
- 日程：月历、当天议程、即将到来、创建与编辑
- 文档：列表、编辑、自动保存、导出 Markdown、AI 续写/润色/摘要/大纲
- 创作工坊：生成单文件网页、预览、代码编辑、导出 HTML
- 信息查询：搜索与 AI 摘要
- 自动化：工作流模板、审批步骤、资料卡
- 设置：通用、23 个模型、数据导入导出、关于
- 移动端底部导航、单列页面、底部抽屉式弹窗、触摸尺寸适配
## 构建
```powershell
$env:JAVA_HOME = 'C:\Program Files\Java\jdk-17'
$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
node scripts/build-mobile.mjs
cd mobile/android
.\gradlew.bat assembleRelease --no-daemon
```
产物：`mobile/android/app/build/outputs/apk/release/app-release.apk`。
依赖：JDK 17、Android SDK Platform 34、Build Tools 34.0.0、Gradle 8.2、AGP 8.2.2。
## 移动端限制
- 通知使用应用内 Toast，不做后台定时通知；日程提醒循环仅在应用运行时有效。
- 当前没有 iOS 安装包（Windows 环境无法签名和构建 iOS）。
- 外部网页注册、验证码、实名认证仍由用户本人完成。
- 单文件 HTML 预览在 WebView 沙箱内运行；复杂依赖型网页不适合该模式。
- 对话等长列表在移动端按单列滚动，不使用桌面端分栏。
