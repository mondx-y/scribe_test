# Scribe

单文件 HTML（localStorage 存储）+ Capacitor 打包安卓 APK，无后端、无账号、数据全在本机。

## 功能

- 发布日历：按天记录发布/计划/连载，格子变色并显示作品名
- 长篇管理：跨平台追踪同一作品，章节数自动取各平台最大值；平台选"已完结"时自动填总篇数
- IP 成长：多平台粉丝数记录
- 收入统计：按平台/作品/月份汇总
- 双主题（甜彩/深色）、中英双语、自动检查 GitHub 新版本

## 文件说明

| 文件 | 作用 |
|---|---|
| `ip-growth-desk.html` | 主程序（唯一需要改的源码），~84KB，改完复制进打包目录 |
| `manifest.json` / `sw.js` / `icon-*.png` | PWA 配套（图标、离线缓存） |
| `Scribe-vX.X.apk` | 各版本打包产物 |
| `build/ipdesk/` | Capacitor 工程（www 为网页拷贝，android 为原生壳） |
| `build/gen_face_icon.py` | 小黄脸图标生成脚本（PIL 绘制各密度 mipmap） |
| `build/test-*.js` | jsdom 功能回归测试 |

## 打包流程（改完 HTML 后）

```bash
# 1. 同步网页文件到打包目录（两处）
cp ip-growth-desk.html build/ipdesk/www/
cp ip-growth-desk.html build/ipdesk/android/app/src/main/assets/public/
cp manifest.json sw.js icon-192.png icon-512.png \
   build/ipdesk/www/ build/ipdesk/android/app/src/main/assets/public/

# 2. 改版本号：ip-growth-desk.html 里 APP_VERSION='x.x.x'（要与 GitHub Release tag 对应）

# 3. 清原生缓存（关键！否则 gradle 全部 UP-TO-DATE 不更新内容）
rm -rf "$GRADLE_USER_HOME/native"

# 4. 构建
JAVA_HOME=build/jdk17 \
ANDROID_HOME="$LOCALAPPDATA/Android/Sdk" \
GRADLE_USER_HOME=build/gradle-home \
"$GRADLE_BIN" -p build/ipdesk/android assembleDebug --no-daemon

# 5. 验证 APK 里的 HTML 和源文件一致
unzip -p build/ipdesk/android/app/build/outputs/apk/debug/app-debug.apk \
  assets/public/ip-growth-desk.html | md5sum
md5sum ip-growth-desk.html   # 两者应相同

# 6. 复制产物
cp build/ipdesk/android/app/build/outputs/apk/debug/app-debug.apk Scribe-vX.X.apk
```

环境变量：

```bash
GRADLE_BIN=~/.gradle/wrapper/dists/gradle-8.7-all/549ctztx5g5jixmk70l9ykwir/gradle-8.7/bin/gradle
```

- JDK 17（build/jdk17）、Gradle 8.7、Android SDK
- 签名：项目自带 debug.keystore（构建目录 android/app/debug.keystore）
- 网络差时 gradle 首次构建可能下载依赖失败，需要代理或重试

## 更新机制（App 内检查更新）

- `ip-growth-desk.html` 里 `GITHUB_REPO = {owner:'mondx-y', repo:'scribe_test'}`
- 启动时静默调 `https://api.github.com/repos/mondx-y/scribe_test/releases/latest`，对比 tag 版本号
- tag 必须是 `vX.Y.Z` 格式（带 v），新版本时顶栏出现"更新"按钮，点击跳转 APK 下载

## 版本记录

| 版本 | 内容 |
|---|---|
| v1.0 | 初版（IP成长台） |
| v1.1 | 手机端适配：底部 6 tab 均分、平台卡 2 列、弹窗贴底、100dvh |
| v1.2 | 删"我的定位"页、6 tab 改 5 项、抽屉式侧边栏（浮层+毛玻璃遮罩） |
| v1.3 | Q 版公仔图标（整图缩放，不抠图） |
| v1.4 | 长篇去连载进度输入（自动取平台最大章节）、已完结自动填总篇数、日历整格变色+显示作品名、手机日历紧凑、右滑开抽屉 |
| v1.5 | 右滑手势修复（touchmove 中触发）、新增 GitHub 检查更新 |
| v1.6 | 改名 Scribe、隐私清理（清空全部 seed/初始数据，首装为纯净空白） |
| v1.6.1 | 中性小黄脸图标、配置 GitHub 仓库 mondx-y/scribe_test |

## 隐私说明

v1.6.1 起 APK 内不含任何示例/初始数据（粉丝、收入、日历、作品等均为空），首次安装即纯净状态。数据只存本机 localStorage。
