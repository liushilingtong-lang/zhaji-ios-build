# 炸鸡拱猪 · iOS 工程（源码，尚未生成 IPA）

## 先说清楚：为什么这里没有可直接发送的 `.ipa`

你现在这台是 Windows，本机没有 macOS / Xcode / Apple 签名环境：

- iOS 原生 App 必须在安装了 Xcode 的 Mac 上编译、签名并安装/上传；
- 即使在这边硬凑出一个 `.ipa` 文件，没有 Apple 开发者证书和描述文件，iPhone 也不会允许安装；
- 免费个人 Apple ID 可以给自己的手机装测试版，但 7 天左右过期，而且不能直接发安装包给别人的 iPhone；
- 发给多个同学的 iPhone，需要付费的 Apple Developer Program（TestFlight / Ad Hoc），或第三方签名服务（有账号和稳定性风险，不推荐）。

所以我没有假装交一个“IPA”。我做的是两件能实际落地的事：

1. **iPhone 现在就能用的方式**：服务器部署后，用 Safari 打开网址，把页面添加到主屏幕（PWA 样式/图标/独立窗口）。网页本来就按手机自适应，iPhone 和 Android 共用。`public/manifest.webmanifest`、Apple Touch 图标、主题色等已经做好。
2. **原生 iOS 工程源码**：这里已经生成完整的 Swift / WKWebView 壳（Capacitor 9.2.1 官方模板），在 Mac 上打开 Xcode 工程、选自己的签名 Team，就能装到自己的 iPhone 上测试。以后可以继续构建到 TestFlight。

## 推荐给 iPhone 同学先用：添加到主屏幕

部署好 HTTPS 后（临时 HTTP 也可先直接 Safari 打开）：

1. iPhone 用 **Safari** 打开 `https://你的域名` 或临时地址 `http://47.93.144.127:3000`；
2. 点底部中间的 **分享** 按钮（方框加向上箭头）；
3. 往下滑点 **添加到主屏幕** → 名称默认“炸鸡拱猪” → 点 **添加**；
4. 桌面会出现金绿色的“金”字图标，点击后像 App 一样打开。牌局仍在原服务器上，和电脑浏览器实时同房。

> 如果要在 Linux 服务器上做“PWA 安装”，建议 HTTPS（Safari 打开 HTTP 站点通常也能用“添加到主屏幕”的网页书签，但体验/权限不如 HTTPS 正式）。即使不添加到桌面，iPhone Safari 直接打开共享链接也能玩。

## 目录说明

```text
apps/ios/
├─ capacitor.config.json            # App ID、App 名、远程服务器 URL；server.url 在这里改
├─ package.json / package-lock.json # 可选：在 Mac 上 npm install 后运行 cap sync
├─ ios/
│  ├─ App/App.xcodeproj/             # ★ 在 Mac 上用 Xcode 打开这个工程
│  └─ App/
│     ├─ App/App.swift, AppDelegate.swift, CapacitorView.swift …
│     ├─ App/capacitor.config.json  # 工程内置副本（不跑 cap sync 时 Xcode 用这个）
│     ├─ App/Info.plist             # 允许临时 HTTP、本地网络权限提示
│     └─ App/Assets.xcassets/       # 已换成“炸鸡拱猪”1024 图标 + 深绿金色启动图
│     └─ CapApp-SPM/
│        ├─ Package.swift
│        └─ symlinks/capacitor-ios/  # 已内置的原生运行时，无需先跑 npm install 才能解析
└─ README.md
```

当前 `server.url` 是 `http://47.93.144.127:3000`（与 Android 版同样默认指向你的阿里云公网 IP）。**云上没启动游戏时，iOS 工程装出来也会显示加载失败**；需要先把服务器跑起来。

## 用 GitHub Actions 自动生成未签名 IPA（无需自己的 Mac）

仓库里已准备好手动触发的 workflow：[`.github/workflows/ios-unsigned-ipa.yml`](../../.github/workflows/ios-unsigned-ipa.yml)，并补了共享 Scheme `App.xcscheme`。

1. 在 GitHub 新建一个仓库（只上传 `apps/ios/` 和 `.github/workflows/ios-unsigned-ipa.yml` 即可，无需上传 `node_modules`、服务器数据、截图或服务器发布包）。
2. 把文件推到 GitHub 的 `main` 分支。当前本地目录不是 git 仓库，可在项目根目录执行：

   ```powershell
   git init -b main
   git add .github/workflows/ios-unsigned-ipa.yml apps/ios
   git commit -m "Add unsigned iOS IPA build"
   git remote add origin https://github.com/你的用户名/你的仓库名.git
   git push -u origin main
   ```

3. 打开 GitHub 仓库 → **Actions** → 左侧 **Build unsigned iOS IPA** → **Run workflow** → 选 `main` → 绿色 **Run workflow**。
4. 等待 macOS 运行器（`macos-15-intel`，x64 + Xcode，同样可编译 iPhone 的 arm64 真机包；比 arm64 runner 更容易排到队）完成。成功后在该次运行页面底部 **Artifacts** 下载 `ios-unsigned-ipa-<运行编号>.zip`，解压得到 `ZhajiGongzhu-ios-unsigned.ipa`。
5. 这个 IPA 是 **arm64 真机未签名包**，不能直接点开安装。把 IPA 放到 Windows，用 **Sideloadly / AltStore** 等工具登录自己的 Apple ID 重签后侧载到 iPhone；免费 Apple ID 通常约 7 天过期，需重新签名安装。建议先看运行日志 Summary 里的 SHA-256。
6. 若编译失败，下载同一次运行的 `xcodebuild-log-<运行编号>` Artifact，把其中报错发回即可继续定位。第一次云端构建可能需要按 Xcode 实际报错微调少量工程设置。

> 这个 workflow 只生成**未签名** IPA，不需要 Apple Developer 证书；适合用免费 Apple ID 给自己手机侧载测试。稳定分发给多台 iPhone 仍需付费 Apple Developer 的 TestFlight / Ad Hoc。私有仓库的 macOS Actions 会消耗较多免费额度；具体以 GitHub 当前计费为准。

## 在 Mac 上构建（需要你或朋友有一台 Mac）

### 准备

- macOS，安装 Xcode（从 Mac App Store；版本需支持 iOS 16+ / Swift 5.9+，以当前 Xcode 为准）；
- 首次打开 Xcode，同意许可并安装 iOS 平台组件；
- 一台可以连线的 iPhone；或者用 Xcode 模拟器先看界面（模拟器不能连同学一起真机打牌）。

### 打开与修改服务器地址

直接双击：

```text
apps/ios/ios/App/App.xcodeproj
```

或 Mac 终端：

```bash
open apps/ios/ios/App/App.xcodeproj
```

如果需要换成局域网地址 / 自己的域名：

1. 只改文件的话：同时改 `apps/ios/capacitor.config.json` 和 `apps/ios/ios/App/App/capacitor.config.json` 里的 `server.url`，然后回 Xcode 重新 Run；
2. 或在 Mac 上：

```bash
cd apps/ios
npm install
npm run sync          # 等价于 npx cap sync ios，会同步根目录的 capacitor.config.json
open ios/App/App.xcodeproj
```

Android 版是原生设置页可以在 App 内随时改地址；iOS 当前这份模板地址写死在配置里，要换服务器需要改配置后重新在 Mac 签名构建（或者在 Mac 上继续加一个原生设置页）。

### 签名并装到自己的 iPhone

1. Xcode 左侧选 `App` 工程 → TARGETS 的 `App` → **Signing & Capabilities**；
2. 勾选“Automatically manage signing”，**Team** 选你的 Apple ID（免费个人开发者也可以：Xcode → Settings → Accounts 添加 Apple ID）；
3. 如果提示 `com.zhajigongzhu.app` 已被占用，把 **Bundle Identifier** 改成一个你自己的唯一值，例如 `com.你的名字拼音.zhajigongzhu`；
4. 用数据线连接 iPhone，解锁并信任电脑；iPhone 设置 → 隐私与安全性 → 打开 **开发者模式**，按提示重启；
5. Xcode 顶部运行目标选你的 iPhone → 点 ▶ Run（⌘R）；
6. 第一次若提示未受信任的开发者：iPhone 设置 → 通用 → VPN 与设备管理 → 信任你的开发者证书；
7. 打开 App，等待加载出服务器上的登录页。

免费 Apple ID 的签名有效期较短（一般约 7 天），过期要重新 Run；要发安装包给多台同学的 iPhone，需要加入付费 Apple Developer Program 后用 TestFlight 或 Ad Hoc 分发（并收集设备/发邀请），这不是“微信发一个 IPA 文件点开就装”能解决的。

### 关于安全配置

当前 `Info.plist` 为临时 HTTP 试玩开启了 ATS 允许明文，并加入本地网络权限说明，便于连接房主电脑局域网。以后换成 HTTPS 域名后，建议把 `NSAllowsArbitraryLoads` 去掉并只用 HTTPS。App 模板是 Capacitor 远程 WebView 模式，页面更新只需更新服务器，不需要重装 App。

## 本机验证情况

- ✅ 已生成完整的 Capacitor iOS 工程与 Xcode `.xcodeproj`、Swift 源码、SPM 运行库依赖、图标和启动图；
- ✅ 已检查 `Info.plist` 格式、工程内无临时绝对路径、配置文件指向默认公网地址；
- ❌ 没有 macOS / Xcode，**未实际编译、未签名、未真机运行**；用 Mac 首次打开若 Xcode 报版本/签名/依赖问题，把报错发我，我按报错继续修。
